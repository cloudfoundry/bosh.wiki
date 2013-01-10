## AWS CPI code change 

### change 
* make change 
  e.g. edit aws_cpi/lib/cloud/aws/helpers.rb 
* git commit 

### new CPI version 
* update aws_cpi/lib/cloud/aws/version.rb 
* build gem 
  rake build 
* revert unwanted external gem updates 
* update CHANGELOG 
* git commit 
  CHANGELOG + version.rb + Gemfile.lock + vendored gems 

## Update director 

### include new aws cpi gem 
* copy bosh_aws_cpi gem into director/vendor/cache 
* update Gemfile & Gemfile.lock 
* git commit 

## Update deployer 

### include new aws cpi gem 
* copy bosh_aws_cpi gem into director/vendor/cache 
* update bosh_deployer.gemspec & Gemfile.lock 
* bundle 
* git commit 

### release new bosh_deployer gem 
* edit deployer/lib/version.rb 
* rake build 
* update CHANGELOG 
* git commit 
  version.rb + Gemfile.lock 
* gem push ... 

## bosh release 
* mkdir bosh-release/alt_src 
* ln -s ~/cf/bosh ~/cf/bosh-release/alt_src/bosh 
* cd ~/cf/bosh-release/ 
* bosh create release --force --with-tarball 

## build micro bosh stemcell 
* cd ~/cf/bosh/agent 
* rake stemcell2[aws,~/cf/bosh-release/micro/aws.yml,~/cf/bosh/release/dev_release/<latest>.tgz] (assumes Linux)

## deploy micro bosh 
* gem install bosh_deployer (newly created gem) 
* bosh micro deployment 
* bosh micro deploy <new micro bosh stemcell> 

## run BAT against the new micro bosh (optional testing)
* cd ~/cf/bosh/bat 
* set environment 
* rake bat 

NB: if not working on Linux, you'll need to copy the bosh release tarball to a Linux environment with bosh source code to run the stemcell builder rake task when **building micro bosh stemcell**.  After building the stemcell tarball, you can copy it back to your non-Linux environment.