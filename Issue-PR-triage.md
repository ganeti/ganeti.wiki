# Overview of outstanding Issues and PRs
* Goal 1: reduce open Issues and PRs
* Goal 2: make selections for upcoming releases

| Issue/PR | comment | suggestion |
|---|---|---|
| [#1433 Support Live Migration with QEMU 4.2+ (use QMP for migration parameters)](https://github.com/ganeti/ganeti/pull/1433) | future-proof | Release 3.0 |
| [#1395 add VLAN aware bridging](https://github.com/ganeti/ganeti/pull/1395) | Sascha uses it in production. Maybe enhancement: check that the bridge has no VLAN assigned itself (security risk -> instance tap will inherit this automatically without Ganetis knowlage). Per default VLAN 1 is assigned. | Release 3.0 |
| [#1373 FIX: correctly return 400 bad request on request parse error.](https://github.com/ganeti/ganeti/pull/1373) | very small change; dunno if vailid | |
| [#1371 Add support for pass *_ARGS to programs under systemd](https://github.com/ganeti/ganeti/pull/1371) | PR from centos package maintainer, who uses native systemd. Recently on ML user struggling with passing --no-voting --yes-do-it to wconfd/luxid in a two node cluster. unfortunately native systemd is not used anywhere else | accept for Release 3.0 because it touches only systemd code |
| [#1296 fixes for drbd >= 8.4: add drbdsetup new-device and new-mirror for network part assembling of drbd](https://github.com/ganeti/ganeti/pull/1296) | Apollon considered this for 2.16.1; sounds vailid | consider for Release 3.0 |
| [#1256 Feature kvm ifdown script](https://github.com/ganeti/ganeti/pull/1256) | Sascha's use case: implement anti spoofing rules (MAC, IP, ARP) per instance tap (via ebtables). rule creation via custom ifup (implemented), rule deletion via custom ifdown (not implemented yet). workaround: use a hook (problem: tap interface not in hook env); probably can solve other issues with openvswitch?|  |
| [#1274 Feature/limit disk io](https://github.com/ganeti/ganeti/pull/1274) | Ansgars patch; Sascha would prefer limit per instance not per instance disk. Sascha has used cgroups as an alternative |  |
| [#1386 KVM nodes: configurable node memory reservation](https://github.com/ganeti/ganeti/issues/1386) | this would enable htools QA (if there is any) with nodes <=4GB RAM. | |
| [#1384 Make "--no-*-check" the default or cluster-wide configurable](https://github.com/ganeti/ganeti/issues/1384) | reduce boilerplate | consider for Release 3.0 |
| [#1383 be able to set defaults base on the instance variant](https://github.com/ganeti/ganeti/issues/1383) | Sascha uses HV params per OS and OS+variant; already implemented? | close |
| [#1382 retrieve the largest common cpu flag set from all cluster nodes](https://github.com/ganeti/ganeti/issues/1382) | final solution can be hard? But CPU flags are important (security); Sascha has a very handy [script](https://github.com/ganeti/ganeti/files/4426995/qemu-common-cpu.sh.gz) for testing the cluster; maybe ship this script as a first step without any Ganeti integration | consider for Release 3.0 |
| [#1350 Native virtio-rng support for KVM](https://github.com/ganeti/ganeti/issues/1350) | there is a [fork/branch](https://github.com/nkorb/ganeti/tree/feature/virtio-rng) | consider for Release 3.0 |
| [#1000 gnt-instance replace-disks -s / -a fails if vm is running and secondary lvm-vol is gone](https://github.com/ganeti/ganeti/issues/1000)] | annoying bug specially in two node clusters; probably related to [#1372](https://github.com/ganeti/ganeti/issues/1372) | |
| [#1321 Support non-x86 architectures for KVM](https://github.com/ganeti/ganeti/issues/1321) | ARM is probably coming to KVM? | |
| [#1252 Cannot override --prealloc-wipe-disks at instance level (per disk template?)](https://github.com/ganeti/ganeti/issues/1252) | also setting per disk template makes sense: Sascha's use-case is no preallocation, but wipe with DRBD and not with rbd/sharedfile | |
| [#1250 UNIX socket address max length is 108 chars; ganeti should validate input](https://github.com/ganeti/ganeti/issues/1250) | Iustin and Apollon already agreed on a simple solution; sounds simple to implement? | |
| [#1242 master-failover does not check serial_no of config.data](https://github.com/ganeti/ganeti/issues/1242) | sounds important not to vote for master only, but also agree on most recent serial number | |
| [#1231 Live migration fails with permission error on /var/run/ganeti/kvm-hypervisor](https://github.com/ganeti/ganeti/issues/1231) | I think this is not fixed and happens every time on dist-upgrade (qemu version upgrade). Relay annoying. | |
| [#1210 Mark Ganeti-handled SSH keys as such](https://github.com/ganeti/ganeti/issues/1210) | nice, simple: .ssh/authorized_keys by using key comment | |
| [#950 gnt-instance migrate endless copying memory](https://github.com/ganeti/ganeti/issues/950) | post-copy migration is still in the attic branch, but might be really useful | |
| [#915 Reduce LVM space taken by export snapshot](https://github.com/ganeti/ganeti/issues/915) | discussed by gnt-backup users on ML | |
| [#822 Don't override disk_cache settings for RBD disks](https://github.com/ganeti/ganeti/issues/822) | seems valid | RBD needs some love |
| [#783 PATCH - gnt-instance shrink](https://github.com/ganeti/ganeti/issues/783) | shrinking may be disastrous, but no way to shrink is a one-way | | 
| [#758 gnt-instance console does hang if another console is running](https://github.com/ganeti/ganeti/issues/758) | very simple solution: use locking (i.e. with FLOCK(1) in shell scripts); more sophisticated: attach something like SCREEN(1) permanently to every console and then just connect/disconnect from screen (advantage: see console history in scroll back buffer; attach multiple gnt-instance consoles sharing a single screen session) | |
| [#700 error removing disk of running instance and missing confirmation dialog](https://github.com/ganeti/ganeti/issues/700) | this seems still valid; if instance is running something like hot-plug should be used | |
| [#621 Document the OOB script interface](https://github.com/ganeti/ganeti/issues/621) | Sascha has a sample script | |
| [#600 Don't create block device for RBD/Gluster if `access=userspace`](https://github.com/ganeti/ganeti/issues/600) | userspace access is not complete; there are code paths where Ganeti tries to map a kernel RBD: AFAIK os create and one other place | RBD needs some love |
| [#505 Use DRBD 8.4's support for changing network options on the fly](https://github.com/ganeti/ganeti/issues/505) | can this improve disconnect/connect cycles while transitioning from/to primary/primary for life migration? | |
| [#432 Rename instance without shutdown](https://github.com/ganeti/ganeti/issues/432) | probably easy, but not for file/sharedfile (disk directory contains instance name; possible solution: use instance uuid and symlink the name for the admin user) | |
[#298 Feature request - Add DRBD parameters to allow online verification](https://github.com/ganeti/ganeti/issues/298) | AFAIK can be done via custom DRBD parameters
[#28 online disk grow/resizing with qemu/KVM](https://github.com/ganeti/ganeti/issues/298) | Sascha uses this in a hook for years, probably easy task? | |
[#1317 Add support for RBD snapshots in gnt-backup](https://github.com/ganeti/ganeti/issues/1317) | rbd supports grouping images, so that they can be consistently snapshotted | RBD needs some love |