# Glossary

- `Cloud ID` is an ID (string) that BOSH Director uses to reference any created infrastructure resource; typically CPI methods return cloud IDs and later receive them. For example AWS CPI's `create_vm` method would return `i-f789df` and `attach_disk` would take it.

- `cloud_properties` is a hash that can be specified for several objects (resource pool, stemcell, network) to provide infrastructure specific settings to the CPI for that object. For example resource pool's `cloud_properties` for AWS can specify `instance_type`:

```
resource_pools:
- name: large_machines
  cloud_properties:
    instance_type: r3.8xlarge
```

# Stemcell management

## create_stemcell

Creates a reusable VM image in the IaaS from the stemcell image. It's used later for creating VMs. For example AWS CPI creates an AMI and returns AMI ID.

###### Arguments
- `image_path` (string) path to the stemcell image on a local FS extracted from the stemcell tarball
- `cloud_properties` (hash) cloud properties hash extracted from the stemcell tarball

###### Returned
- `stemcell_cid` (string) cloud ID of the created stemcell (e.g. stemcells in AWS CPI are made into AMIs so cid would be `ami-83fdflf`)

###### Related
- light stemcells

[Example create_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/create_stemcell.go)

## delete_stemcell

Deletes previously created stemcell. Assume that none of the VMs require presence of the stemcell.

###### Arguments
- `stemcell_cid` (string) cloud ID of the stemcell to delete; returned from `create_stemcell`

###### Returned
No return value

[Example delete_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/delete_stemcell.go)


# VM management

## create_vm

Creates a new VM based on the stemcell. Created VM must be accessible on the provided networks.

Make sure to properly delete created resources if VM cannot be successfully created. 

###### Arguments
- `agent_id` (string) id selected by the BOSH Director for the VM's agent
- `stemcell_cid` (stirng) cloud ID of the stemcell to use as a base image for new VM
- `cloud_properties` (hash) cloud properties hash specified in the deployment manifest under VM's resource pool
- `networks` (hash) networks hash that specifies which VM networks must be configured (e.g. `{"net1": { ... }, "net2": { ... }}`
- `disk_cids` (array of strings) array of `disk_cid`s for each disk that created VM will most _likely_ be attached; they could be used to optimize VM placement so that disks are located nearby
- `environment` (hash) resource pool's env hash specified in deployment manifest

###### Returned
- `vm_cid` (string) cloud ID of the created VM

###### Agent communication

For the BOSH Agent to successfully start on the created VM, several communication settings must be exposed which include network configuration, message bus location, agent id, etc. Each infrastructure might have a different way of exposing such settings. For example AWS CPI uses instance user metadata and BOSH Registry. vSphere CPI uses CDROM drive. Most CPIs choose to communicate with default BOSH Agent hence communication settings follow certain format:

```
# BOSH Agent infrastructure settings
```

## delete_vm

Deletes the VM. Assume that all disks were detached.

To avoid losing track of VMs, make sure to raise an error if VM deletion is not absolutely certain.

###### Arguments
- `vm_cid` (string) cloud ID of the VM to delete; returned from `create_vm`

###### Returned
No return value

## has_vm

Checks for VM presence.

###### Arguments
- `vm_cid` (string) cloud ID of the VM to check; returned from `create_vm`

###### Returned
- `exists` (bool) returns true if VM is present

## reboot_vm

Reboots the VM. 

Waiting for the VM to finish rebooting is not required because BOSH Director waits until VM's agent returns a ping via NATS.

###### Arguments
- `vm_cid` (string) cloud ID of the VM to reboot; returned from `create_vm`

###### Returned
No return value

## set_vm_metadata

Sets VM's metadata.

###### Arguments
- `vm_cid` (string) cloud ID of the VM to modify; returned from `create_vm`
- `metadata` (hash) metadata hash

###### Returned
No return value

## configure_networks

Modifies VM network configuration. Assume that VM can be either on or off. 

Some infrastructures do not support network reconfiguration while VM is powered on. It's safe to power off the VM, then reconfigure networks and power it back on. Waiting for the VM to finish powering on is not required because BOSH Director waits until VM's agent returns a ping via NATS.

For infrastructures that do support network reconfiguration or when VM cannot be reconfigured to a new state from its current state, `Bosh::Clouds::NotSupported` error should be raised. BOSH Director will delete the VM (via `delete_vm`) and create a new VM with desired network configuration (via `create_vm`).

###### Arguments
- `vm_cid` (string) cloud ID of the VM to modify; returned from `create_vm`
- `networks` (array of hashes) array of network hashes that specify networks VM must be configured

###### Returned
No return value


# Disk management

## create_disk

Creates disk with specific size. Disk does not belong to any given VM.

###### Arguments
- `size` (integer) size of the disk in MiB
- `vm_cid` (string) cloud ID of the VM created disk will most _likely_ be attached; it could be used to optimize disk placement so that disk is located near the VM

###### Returned
- `disk_cid` (string) cloud ID of the created disk

## delete_disk

Deletes disk. Assume that disk was detached from all VMs.

To avoid losing track of disks, make sure to raise an error if disk deletion is not absolutely certain.

###### Arguments
- `disk_cid` (string) cloud ID of the disk to delete; returned from `create_disk`

###### Returned
No return value

## has_disk

Checks for disk presence.

###### Arguments
- `disk_cid` (string) cloud ID of the disk to check; returned from `create_disk`

###### Returned
- `exists` (bool) returns true if disk is present

## attach_disk

Attaches disk to the VM.

###### Arguments
- `vm_cid` (string) cloud ID of the VM
- `disk_cid` (string) cloud ID of the disk

###### Returned
No return value

## detach_disk

Detaches disk from the VM.

###### Arguments
- `vm_cid` (string) cloud ID of the VM
- `disk_cid` (string) cloud ID of the disk

###### Returned
No return value

## get_disks

Returns list of disks _currently_ attached to the VM.

###### Arguments
- `vm_cid` (string) cloud ID of the VM

###### Returned
- `disk_cids` (array of strings) array of `disk_cid`s that are currently attached to the VM


# Disk snapshots

## snapshot_disk

## delete_snapshot


# Misc

## current_vm_id

## ping
