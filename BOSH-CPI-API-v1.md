# Glossary

- `Cloud ID` is an ID (string) that BOSH Director uses to reference any created infrastructure resource; typically CPI methods return cloud IDs and later receive them. For example AWS CPI's `#create_vm` method would return `i-f789df` and `#attach_disk` would take it.

- `cloud_properties` is a hash that can be specified for several objects (resource pool, stemcell, network) to provide infrastructure specific settings to the CPI for that object. For example resource pool's `cloud_properties` for AWS can specify `instance_type`:

```
resource_pools:
- name: large_machines
  cloud_properties:
    instance_type: r3.8xlarge
```

# Stemcell management

## create_stemcell

#### Arguments
- `image_path` (string) path to a stemcell image on a local FS extracted from the stemcell tarball
- `cloud_properties` (hash) cloud properties hash extracted from the stemcell tarball

#### Returned
- `cid` (string) cloud ID of the created stemcell (e.g. stemcells in AWS CPI are made into AMIs so cid would be `ami-83fdflf`)

[Example create_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/create_stemcell.go)

## delete_stemcell

#### Arguments
- `stemcell_cid` (string) cloud ID returned from `create_stemcell`

#### Returned
No return value

[Example delete_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/delete_stemcell.go)


# VM management

## create_vm

#### Arguments
- `agent_id` (string) id selected by the BOSH Director for the VM's agent
- `stemcell_cid` (stirng) cloud ID of the stemcell to use as a base image for new VM
- `cloud_properties` (hash) cloud properties hash specified in the deployment manifest under VM's resource pool
- `networks` (array of hashes) array of network hashes that specify networks VM must be configured
- `disk_cids` (array of strings) array of `disk_cid`s for each disk that created VM will be most _likely_ attached; they could be used to optimize VM placement so that disks are located nearby
- `environment` (hash) resource pool's env hash specified in deployment manifest

#### Returned
- `vm_cid` (string) cloud ID of the created VM

## delete_vm

#### Arguments
- `vm_cid` (string) cloud ID returned from `create_vm`

#### Returned
No return value

## has_vm

#### Arguments
- `vm_cid` (string) cloud ID returned from `create_vm`

#### Returned
- `exists` (bool) represents if VM with given cloud ID still exists

## reboot_vm

## set_vm_metadata

## configure_networks


# Disk management

## create_disk

## delete_disk

## attach_disk

## detach_disk

## get_disks


# Disk snapshots

## snapshot_disk

## delete_snapshot


# Misc

## current_vm_id

## ping
