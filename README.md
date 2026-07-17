# LFCS Notes

Study log for the Linux Foundation Certified System Administrator (LFCS) exam.
Practicing on Ubuntu 22.04 (Jammy) LTS, arm64, running in UTM on Apple Silicon.

## Setup

- Host: MacBook Air (2025, Apple Silicon)
- Hypervisor: UTM (virtualized, not emulated)
- Guest: Ubuntu Server 22.04 LTS arm64
- Access: SSH from Ghostty (Mac Terminal) — VM console reserved for
  recovery/troubleshooting only
- Snapshots taken at clean/patched checkpoints via `qemu-img snapshot`

## Exam domains (weighting)

- [ ] **Operations Deployment (25%)** — boot process, GRUB, systemd,
      services, scheduling, containers, kernel modules
- [ ] **Networking (25%)** — netplan/nmcli, routing, firewall, DNS,
      SSH, persistent config
- [ ] **Storage (20%)** — partitions, LVM, filesystems, mounting,
      fstab/UUIDs, quotas
- [ ] **Essential Commands (20%)** — file ops, permissions, SUID/SGID/
      sticky bit, find/grep/awk/sed, archiving, scripting basics
- [ ] **Users and Groups (10%)** — local accounts, sudo, environment
      profiles, resource limits, ACLs

## Structure

lessons/    dated session logs, one per study session
domains/    running reference notes per domain
snippets/   reusable configs and one-liners
