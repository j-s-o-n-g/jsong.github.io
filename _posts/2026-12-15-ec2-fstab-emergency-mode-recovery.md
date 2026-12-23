---
published: false
title: "EC2 Unreachable After Reboot: Recovering an Instance Stuck in Emergency Mode from a Bad fstab Entry"
date: 2026-12-15
categories: [Cloud]
tags: [aws, ec2, linux, fstab, systemd, ebs, troubleshooting, ssm, ec2rescue]     # TAG names should always be lowercase
comments: true
---

I reproduced a classic EC2 boot failure in my own AWS account and worked it the way a Cloud Support Engineer would: start from the customer's report, test their theory against the evidence, find the first point of failure, and give them a safe, step-by-step recovery. I then recovered the same failure a second time with the AWS Systems Manager runbook `AWSSupport-ExecuteEC2Rescue` and compared what the automation actually changed with what I did by hand.

> The AWS console in the screenshots is in Korean. Each caption explains what is on the screen. The account name and ID are masked. All resources used here have been deleted.
{: .prompt-info }

---

## What This Lab Shows

| Skill | Where it appears |
| --- | --- |
| Reading EC2 status checks, instance screenshots and the system log | Symptoms, Diagnosis |
| Testing a customer's hypothesis with evidence instead of following it | Diagnosis 1 |
| Reading systemd boot output and finding the *first* failure | Diagnosis 2 |
| Offline root-volume repair with a rescue instance (EBS detach/attach, NVMe naming, XFS duplicate UUID) | Manual recovery |
| Using and auditing an AWS-managed automation runbook | Automated recovery |
| Writing customer-facing recovery guidance | Guidance to the customer |

---

## The Case

A customer runs two Amazon Linux 2023 `t3.micro` instances in `ap-northeast-2a`: `lab1-victim`, their production server, and `lab1-rescue`, another instance in the same Availability Zone. They open a case:

> "After a kernel update and reboot, I can't SSH into my EC2 instance anymore. It's a production server, so this is urgent. Should I roll back the kernel?"

---

## Symptoms

- EC2 Instance Connect fails with *"Failed to establish an SSH connection to the instance."*
- The console shows the instance as **Running**, and status checks are **3/3 passed**.
- The instance screenshot is stuck on the GRUB line and the AWS logo.

<img src="/assets/img/ec2-fstab-lab/16-ssh-failed.jpg" width="700" alt="EC2 Instance Connect error: failed to establish an SSH connection">
*EC2 Instance Connect cannot reach SSH.*

<img src="/assets/img/ec2-fstab-lab/17-status-checks-passed.jpg" width="700" alt="Instance list showing 3/3 checks passed and all three status checks passed">
*System, instance and EBS status checks all pass while SSH is down.*

**Why 3/3 passed but SSH is dead:** status checks look at the underlying host, network reachability and the attached EBS volumes. They don't check whether `sshd` started inside the OS. A passing status check is not the same as a healthy service.

---

## Diagnosis

### 1. Testing the customer's theory: is it the kernel?

The customer believed the kernel update broke the boot. Before agreeing to a rollback, I checked whether the kernel actually failed.

<img src="/assets/img/ec2-fstab-lab/18-grub-kernel.jpg" width="700" alt="Instance screenshot showing GRUB booting Amazon Linux 6.18.65-133.195">
*GRUB booted `6.18.65-133.195.amzn2023.x86_64`, the same version the customer's `uname -r` showed before the change.*

```text
[    2.711398] ena 0000:00:05.0 ens5: renamed from eth0          <- NIC driver loaded
[    2.900298] zram_generator::config[1659]: ...                  <- already in user space (systemd)
[   93.819301] cloud-init[1726]: Cloud-init v. 22.2.2 running 'init' ... Up 93.78 seconds.
[   93.861399] cloud-init[1726]: ci-info: |  ens5  | True | 172.31.0.76 | ...   <- got an IP address
```

<img src="/assets/img/ec2-fstab-lab/21-systemlog-cloud-init.jpg" width="700" alt="System log showing cloud-init running and ens5 with IP 172.31.0.76">
*cloud-init ran and the NIC got its private IP.*

A kernel problem usually stops the boot early, with messages like `Kernel panic` or `VFS: Unable to mount root fs`. Here the kernel finished its job, systemd started, and the network came up. That also explains the passing status checks. **The kernel is not the cause, so rolling it back would not fix anything.**

### 2. Finding the first failure

<img src="/assets/img/ec2-fstab-lab/20-systemlog-first-failure.jpg" width="700" alt="System log with a TIME line followed by several DEPEND lines">
*The first `TIME` line is the root cause. The `DEPEND` lines after it are consequences.*

```text
[ TIME ] Timed out waiting for device ...c0425-18a9-4faa-9265-9f3e2fcb565c.   <- first failure (cause)
[DEPEND] Dependency failed for syst...c0425-18a9-4faa-9265-9f3e2fcb565c.     <- consequence
[DEPEND] Dependency failed for /data.                                         <- consequence
[DEPEND] Dependency failed for loca...s.target - Local File Systems.          <- consequence
```

- `TIME` means systemd gave up waiting. `DEPEND` means a unit failed *because* something before it failed. There is only one root cause: the first `TIME` line.
- The gap between about 2.9 s and 92.3 s matches systemd's default 90-second device timeout.
- What gets mounted at boot is decided by `/etc/fstab`, so the `/data` entry became my prime suspect.

<img src="/assets/img/ec2-fstab-lab/22-emergency-mode.jpg" width="700" alt="System log ending in emergency mode with the root account locked">
*`local-fs.target` failed, so systemd dropped into emergency mode. `sshd` never starts there, and the root account is locked by default on Amazon Linux.*

Because root is locked, even the EC2 Serial Console would not give a usable emergency shell. The fix has to be done **offline**: take the root volume to another instance and repair it there.

---

## Root Cause

After attaching the root volume to the rescue instance, the `/etc/fstab` looked like this:

```text
     2  UUID=68223bd3-3ea1-42ea-9add-5a21554e7232     /           xfs    defaults,noatime  1   1
     3  UUID=4FEE-614E        /boot/efi       vfat    defaults,noatime,uid=0,gid=0,umask=0077,shortname=winnt,x-systemd.automount 0 2
     4  UUID=108c0425-18a9-4faa-9265-9f3e2fcb565c  /data  xfs  defaults  0  2
```

- The UUID on line 4 matches the device in the system log (`...c0425-18a9-...`).
- `blkid` found no disk with that UUID anywhere.
- The line has no `nofail`, so systemd treats `/data` as required for boot. A missing disk becomes a failed boot.

---

## Guidance to the Customer

Root is locked, so the repair has to be done from another instance. I sent the customer these steps:

1. **Snapshot** the current root volume first, so every later step can be rolled back.
2. **Stop** the instance. Stop, not terminate. Without an Elastic IP, the public IP will change on the next start.
3. Write down the root device name (`/dev/xvda`), then detach the volume.
4. Attach it to another instance **in the same AZ** (`ap-northeast-2a`) as `/dev/sdf`.
5. Mount it, fix `/etc/fstab`, and verify the file.
6. Unmount, detach, reattach to the original instance **as `/dev/xvda`**, and start it.

If the `/data` disk is attached for real later, add `nofail` to that entry.

---

## Manual Recovery

On the rescue instance, the volume attached as `/dev/sdf` shows up as `nvme1n1`, because `t3` is a Nitro instance and EBS volumes appear as NVMe devices.

The first mount attempt failed:

```bash
sudo mkdir -p /mnt/rescue
sudo mount /dev/nvme1n1p1 /mnt/rescue
# mount: /mnt/rescue: wrong fs type, bad option, bad superblock on /dev/nvme1n1p1 ...
sudo dmesg | tail -n 3
# XFS (nvme1n1p1): Filesystem has duplicate UUID 68223bd3-3ea1-42ea-9add-5a21554e7232 - can't mount
```

<img src="/assets/img/ec2-fstab-lab/35-rescue-mount-duplicate-uuid.jpg" width="700" alt="lsblk showing two disks with the same UUID, mount failing, and dmesg reporting a duplicate XFS UUID">
*`mount` only says "wrong fs type". The real reason is in `dmesg`.*

Both instances were launched from the same AMI, so their root filesystems share the same XFS UUID, and XFS refuses to mount a duplicate. `nouuid` tells XFS to skip that check:

```bash
sudo mount -o nouuid /dev/nvme1n1p1 /mnt/rescue
```

<img src="/assets/img/ec2-fstab-lab/36-rescue-mount-nouuid.jpg" width="700" alt="Volume mounted with nouuid and the victim's fstab printed">

Then I backed up the file, commented out only the bad line, and validated it before touching the instance again:

```bash
sudo cp -p /mnt/rescue/etc/fstab /mnt/rescue/etc/fstab.bak-20261214
sudo sed -i 's|^UUID=108c0425-18a9-4faa-9265-9f3e2fcb565c|#&|' /mnt/rescue/etc/fstab
sudo findmnt --verify --tab-file /mnt/rescue/etc/fstab
# Success, no errors or warnings detected
sync; sudo umount /mnt/rescue
```

<img src="/assets/img/ec2-fstab-lab/37-rescue-fstab-fixed.jpg" width="700" alt="Diff between the backup and the fixed fstab, and findmnt verify success">

After reattaching the volume as `/dev/xvda` and starting the instance, SSH worked again:

```text
$ systemctl is-system-running   -> running
$ systemctl is-active sshd      -> active
$ systemctl --failed            -> 0 loaded units listed.
```

<img src="/assets/img/ec2-fstab-lab/44-victim-recovered.jpg" width="700" alt="Victim instance after recovery: running, sshd active, no failed units, data line commented">
*No data was lost because the original root volume was reused. The public IP changed because there was no Elastic IP.*

### Gotchas

| What happened | Why | Fix |
| --- | --- | --- |
| A normal stop took several minutes | The OS was in emergency mode and didn't respond to the shutdown request normally | Wait. If it hangs longer, use a force stop |
| Attached as `/dev/sdf`, but no `sdf` in the OS | Nitro instances expose EBS as NVMe | Find it with `lsblk -f` (`nvme1n1`) |
| `mount: wrong fs type, bad option...` | Same AMI means duplicate XFS UUID | `mount -o nouuid` |
| The system log still showed the previous boot | Console output is captured periodically, not in real time | Check the timestamps and fetch it again |

---

## Automated Recovery with `AWSSupport-ExecuteEC2Rescue`

I broke the instance the same way again (with a different random UUID) and ran the Systems Manager automation runbook `AWSSupport-ExecuteEC2Rescue`, passing only `UnreachableInstanceId`.

**What the runbook does:** creates a temporary VPC with CloudFormation, launches a helper instance, stops the target and creates a **backup AMI**, attaches the target's root volume to the helper, runs EC2Rescue for Linux, restores the volume, starts the target, and deletes the temporary resources. It took about 15 minutes with no manual steps.

> Step 1, `assertInstanceIsWindows`, shows as failed. That's expected: it is the branch that sends a Linux instance down the Linux path.
{: .prompt-tip }

The child runbook (`AWSSupport-StartEC2RescueWorkflow`) carries its script as base64. Decoded, the repair runs inside a chroot of the target volume:

```bash
chroot "${EC2RESCUE_OFFLINE_SYSTEM_ROOT}" /bin/bash
ec2rl run --remediate --fstabfailures --rebuildinitrd --selinuxpermissive --udevnetpersistent --no=duplicatefsuuid,duplicatepartuuid
```

<img src="/assets/img/ec2-fstab-lab/52-ssm-output.jpg" width="700" alt="Runbook output listing EC2Rescue modules, including fstabfailures SUCCESS /etc/fstab rewritten">
*The output reports `fstabfailures [SUCCESS] /etc/fstab rewritten`.*

### "Success" is not the end: what did it actually change?

The instance booted, so I compared the fstab EC2Rescue had saved with the new one:

```text
< #
< UUID=68223bd3-... /          xfs   defaults,noatime  1   1
< UUID=4FEE-614E    /boot/efi  vfat  defaults,...,x-systemd.automount 0 2
< #UUID=108c0425-... /data     xfs   defaults  0  2
< UUID=07ff3f7a-...  /data     xfs   defaults  0  2
---
> UUID=68223bd3-... /          xfs   defaults,noatime,nofail 1  0
> UUID=4FEE-614E    /boot/efi  vfat  defaults,...,x-systemd.automount,nofail 0  2
> UUID=07ff3f7a-...  /data     xfs   defaults,nofail 0  2
```

<img src="/assets/img/ec2-fstab-lab/56-ec2rl-fstab-diff.jpg" width="700" alt="EC2Rescue fstabfailures log and a diff of fstab before and after">

- It added `nofail` to **every** entry, including root.
- It changed the root entry's fsck pass from `1` to `0`.
- It removed every comment line, including the line I had commented out during the first recovery.
- **The broken `/data` line is still there.** The system boots because of `nofail`, but it still waits for a disk that doesn't exist. `systemd-analyze` showed `graphical.target` reached in 4.3 s while the boot only counted as finished at 1 min 33 s.

The runbook made the instance *bootable*. It did not remove the root cause. A person still has to review the diff and clean up.

### Manual vs. Automated

| | Manual (rescue instance) | Automated (`AWSSupport-ExecuteEC2Rescue`) |
| --- | --- | --- |
| Prerequisites | A second instance in the same AZ | None (temporary VPC and helper are created and deleted) |
| Backup | Snapshot taken by a person | Backup AMI created automatically (left in the account) |
| How fstab is changed | Only the bad line is commented out, original kept as `.bak` | Every entry gets `nofail`, root fsck set to 0, comments removed |
| Root cause removed | Yes | No, the system only becomes bootable |
| Knowledge needed | Root device name, NVMe naming, XFS duplicate UUID | Runbook parameters, IAM permissions, VPC limits |
| Best for | You know the cause and want minimal change | Cause unknown, or a fast first recovery under pressure, followed by cleanup |

---

## Preventing It Next Time

1. **Use `nofail` on non-root mounts** so a missing data disk can't stop the boot. Consider `x-systemd.device-timeout=10s` to shorten the wait.
2. **Validate before rebooting:** `sudo findmnt --verify` and `sudo mount -a` after every fstab edit.
3. **Snapshot before changes** such as fstab edits or kernel updates. AWS Backup or Data Lifecycle Manager can automate this.
4. **Prepare the EC2 Serial Console:** allow it at the account level and keep an emergency OS user with a password. With root locked, the serial console alone doesn't get you into emergency mode.
5. **Use an Elastic IP or DNS** for production. The public IP changed on every stop/start in this lab.
6. **Set up SSM Session Manager** as a second access path besides SSH. It won't help if the OS doesn't boot, but it covers many other lockouts.

---

## What I Learned

- **Test the customer's theory against evidence.** The boot timeline and the kernel version showed the kernel was fine, which avoided a pointless rollback.
- **Read the log from the first failure.** All the `DEPEND` lines were consequences. The cause was one `TIME` line.
- **Status checks passing doesn't mean the service is up.**
- **When an error message is vague, check `dmesg`.** `mount` said "wrong fs type"; the kernel log said "duplicate UUID".
- **Audit automation, even when it reports success.** EC2Rescue saved the boot but left the root cause, removed comments and changed the root fsck setting.
- **Respect the shared responsibility model.** Support doesn't log in to the customer's OS. The job is to give the customer a safe procedure they can run themselves: snapshot first, stop rather than terminate, and warn them about the IP change.
