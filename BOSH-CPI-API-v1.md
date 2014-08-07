# Stemcell management

## create_stemcell

#### Arguments
- `image_path` path to a stemcell image on a local FS extracted from the stemcell tarball
- `cloud_properties` cloud properties extracted from the stemcell tarball

#### Returned
- `cid` stemcell's cloud ID in the cloud (e.g. stemcells in AWS CPI are made into AMIs so cid would be `ami-83fdflf`)

[Example create_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/create_stemcell.go)

## delete_stemcell

#### Arguments
- `stemcell_cid` cloud ID returned from `create_stemcell`

#### Returned
No return value

[Example delete_stemcell.go](https://github.com/cppforlife/bosh-warden-cpi/blob/master/action/delete_stemcell.go)
