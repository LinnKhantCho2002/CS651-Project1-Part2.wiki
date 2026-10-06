# Special Issues

**PDF:** [Special-Issues.pdf](https://github.com/LinnKhantCho2002/CS651-Project1-Part2/raw/main/Special-Issues.pdf) — the full write-up below.

## Special Issue 1: Stopped instance, data preservation, AMI

**If I stop the EC2 instance, my data will still be there when I restart.** Stopping is not deleting: the root EBS volume persists and the Docker image built on the instance is kept. Everything is restored on the next start. What is lost: RAM contents, and the public IP (see Issue 2). To be safe, I pushed the source to GitHub and keep the Dockerfile so I can rebuild the image.

**A snapshot/AMI matters for durability.** EBS volumes are replicated inside the Availability Zone, but they are not backups. A snapshot of the root volume (or a full AMI from the configured instance) gives me a point-in-time image I can relaunch from if the volume is ever corrupted or the instance is accidentally terminated.

**Key distinctions:** Stop = data preserved, can restart. Terminate = instance and (by default) root volume gone; snapshots/AMI are the only recovery path. Data on EBS is protected by AZ-level replication.

## Special Issue 2: Changing public IP, reboot options, Elastic IP

**When the instance reboots, the public IP changes** (a fresh IP is assigned from the pool), which breaks the demo URL. In the video I allocated an **Elastic IP** and associated it with the instance to keep a stable address.

**Elastic IP cost:** an Elastic IP is free while it is attached to a running instance; if it is allocated but left unattached (or attached to a stopped instance), AWS charges an hourly fee. So I release it when I no longer need it.

**Alternatives if no Elastic IP:** reuse the site through the fresh public IP (update the URL everywhere), or point a DNS name (Route 53 / Dynamic DNS) at the new IP on each boot.

## Part 2 cost

- EC2 t3.micro + EBS in Learner Lab: **$0** actual spend (covered by the sandbox).
- Elastic IP attached to the running instance: **no charge**; unattached EIPs accrue hourly fees, so release them when unused.
