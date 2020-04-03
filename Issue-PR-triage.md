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
