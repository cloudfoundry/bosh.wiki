## AWS CPI code change 

### change 
* make change, e.g. 
  ```
  edit aws_cpi/lib/cloud/aws/helpers.rb
  ```
* commit

### new CPI version 
* update aws_cpi/lib/cloud/aws/version.rb 
* build gem 
  ```
  rake build 
  ```
* revert unwanted external gem updates 
* update CHANGELOG 
* commit CHANGELOG + version.rb + Gemfile.lock + vendored gems 

## Update director 

### include new aws cpi gem 
* copy bosh_aws_cpi gem into director/vendor/cache 
* update Gemfile & Gemfile.lock 
* commit 

## Update deployer 

### include new aws cpi gem 
* copy bosh_aws_cpi gem into director/vendor/cache 
* update bosh_deployer.gemspec & Gemfile.lock 
* bundle 
* commit 

### release new bosh_deployer gem 
* edit deployer/lib/version.rb 
* build the gem
  ```
  rake build 
  ```
* update CHANGELOG 
* commit version.rb + Gemfile.lock 
* push to rubygems
  ```
  gem push ... 
  ```

## bosh release 
* make the 'src_alt' test directory for the bosh release
  ```
  mkdir bosh-release/src_alt 
  ```
* set up the 'src_alt' directory to bring in your local bosh code
  ```
  ln -s ~/cf/bosh ~/cf/bosh-release/src_alt/bosh 
  ```
* create the bosh release tarball
  ```
  cd ~/cf/bosh-release/ 
  bosh create release --force --with-tarball 
  ```

## build micro bosh stemcell 
* build the bosh micro stemcell using the agent's rake task (assumes Linux)
  ```
  cd ~/cf/bosh/agent 
  rake stemcell2:micro[aws,~/cf/bosh-release/micro/aws.yml,~/cf/bosh/release/dev_release/<latest>.tgz]
  ```

## deploy micro bosh 
* install the newly created bosh_deployer gem
  ```
  cd ~/cf/bosh/deployments
  gem install bosh_deployer
  ```
* prepare the deployment
  ```
  bosh micro deployment <deployment-name>
  ```
* deploy the new micro bosh stemcell
  ```
  bosh micro deploy <path-to-stemcell>
  ```

## run BAT against the new micro bosh (optional testing)
* go to the test directory
  ```
  cd ~/cf/bosh/bat 
  ```
* set environment 
* execute the bat tests
  ```
  rake bat 
  ```

NB: if not working on Linux, you'll need to copy the bosh release tarball to a Linux environment with bosh source code to run the stemcell builder rake task when **building micro bosh stemcell**.  After building the stemcell tarball, you can copy it back to your non-Linux environment.