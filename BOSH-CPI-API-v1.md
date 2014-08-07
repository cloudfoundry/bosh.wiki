# Glossary

- `Cloud IDs` are ids that BOSH Director receives from CPI methods, saves to DB and passes back into CPI methods

# Stemcell management

## create_stemcell

#### Arguments
- `image_path` path to a stemcell image on a local FS extracted from the stemcell tarball
- `cloud_properties` cloud properties hash extracted from the stemcell tarball

#### Returned
- `cid` cloud ID of the created stemcell (e.g. stemcells in AWS CPI are made into AMIs so cid would be `ami-83fdflf`)

[Example create_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/create_stemcell.go)

## delete_stemcell

#### Arguments
- `stemcell_cid` cloud ID returned from `create_stemcell`

#### Returned
No return value

[Example delete_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/delete_stemcell.go)


# VM management

## create_vm

#### Arguments
- `agent_id` (string) id selected by the BOSH Director for the VM's agent
- `stemcell_cid` (stirng) cloud ID of the stemcell to use as a base image for new VM
- `resource_pool` (hash) resource pool hash specified in the deployment manifest
- `networks` (array of hashes) array of network hashes that specify networks VM must be configured
- `disk_cids` (array of strings) array of `disk_cid`s for each disk that created VM will be most _likely_ attached
- `environment` (hash) resource pool's env hash specified in deployment manifest

#### Returned
- `vm_cid` cloud ID of the created VM

## delete_vm

## has_vm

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
