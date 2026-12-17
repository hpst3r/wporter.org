---
title: "Creating a cloud-init VM template for AlmaLinux 10 on Proxmox VE"
date: 2026-02-26T22:30:00-00:00
draft: false
categories:
  - Linux
  - Proxmox
---

Quick example. This will:

- Download the latest AlmaLinux 10 cloud-init ISO from repo.almalinux.org
- Resize the base disk to 32G (filesystem expands on first boot)
- Create a VM with:
  - 2 vCPU of type Host (best performance - might need to change for compatibility)
  - 2G of memory
  - the QEMU guest agent enabled
  - OVMF UEFI firmware and Q35 machine type
  - an EFI disk without pre-enrolled Secure Boot keys
  - a virtio network device on the provided bridge

```sh
vmid=9001
image_name="AlmaLinux-10-GenericCloud-latest.x86_64.qcow2"
storage="local-lvm"
bridge="vmbr0"

wget https://repo.almalinux.org/almalinux/10/cloud/x86_64/images/AlmaLinux-10-GenericCloud-latest.x86_64.qcow2 -O $image_name

qemu-img resize $image_name 32G

qm create $vmid --name "almalinux-10-genericcloud" --ostype l26 \
  --cpu host --socket 1 --cores 2 \
  --memory 2048 \
  --agent 1 \
  --bios ovmf --machine q35 --efidisk0 "$storage":0,pre-enrolled-keys=0 \
  --net0 virtio,bridge=${bridge}

qm set $vmid --sata0 "$storage":cloudinit
--
qm importdisk $vmid $image_name $storage

qm set $vmid --scsihw virtio-scsi-single --scsi0 ${storage}:vm-${vmid}-disk-1,discard=on,cache=writeback,iothread=1,ssd=1

qm set $vmid --boot order=scsi0

qm template $vmid
```
