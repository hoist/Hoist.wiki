# Hoist internal information

### Infrastructure and Deployments
  Hoist's docker infrastructure is controlled and scripted through [Terraform](http://terraform.io/) scripts, check out the terraform repository for all the information about updating/modifying the infrastructure

  [Hoist Terraform Repository](https://github.com/hoist/terraform)

  Deployment details are also found in the terraform repository

### Docker
  We use docker-compose to allow all our applications to be run on developer machines.

  This relies on running the set of standard components. Check out the instructions here and then against each project you want to run.

  [Hoist services repository](https://github.com/hoist/services#test-docker-compose-test-stack)

### Issues

  All issues are to be found here, we don't raise/maintain issues against separate projects unless they're for external developers (then they should link to an issue in this repository)

### Applications
  All applications should be runnable with docker-compose locally as long as you have the standard stack started. Here are the current projects.

* ##### portal.hoist.io _([repository](https://github.com/hoist/portal.hoist.io))_

  the basic developer portal.

* ##### bouncer.hoist.io _([repository](https://github.com/hoist/bouncer.hoist.io))_

  manages user flow through authentication on behalf of applications

* ##### hoist.io _([repository](https://github.com/hoist/hoist.io))_

  the marketing site.

* ##### api.hoi.io _([repository](https://github.com/hoist/api.hoi.io))_

  developer api to subscribe and consume events in Hoist

* ##### executor _([repository](https://github.com/hoist/executor))_

  The process that runs Hoist code on behalf of users

* ##### git.hoi.io _([repository](https://github.com/hoist/git.hoi.io))_

  listens for git pushes and deploys code pushed up

* ##### broker _([repository](https://github.com/hoist/broker))_

  standard API library for interacting with events and rabbitmq

* ##### hoist-connect _([repository](https://github.com/hoist/hoist-connect))_

  the core JavaScript library that is exposed as the global `Hoist` variable in executors.

* #### pipelines

  these libraries are designed to be consumed by more than one wrapper library (API/hoist-connect/portal for example) and abstract the implementation details, they also rely on the calling library to manage context/session

    * ##### hoist-events-pipeline _([repository](https://github.com/hoist/hoist-events-pipeline))_
    raises events using broker

    * ##### hoist-connector-pipeline _([repository](https://github.com/hoist/hoist-connector-pipeline))_
    proxies to individual connector libraries based on keys

    * ##### hoist-data-pipeline _([repository](https://github.com/hoist/hoist-data-pipeline))_
    interacts with the applications data store allowing the saving and querying of arbitary data

    * ##### hoist-bucket-pipeline _([repository](https://github.com/hoist/hoist-bucket-pipeline))_
    interacts with buckets (contexts). Allowing saving or removal of buckets


* #### connectors

  each connector project represents a different SaaS API that Hoist can connect to. [TODO:]~~Base API is described in the base-api-project~~

  * ##### hoist-connector-angel-list _([repository](https://github.com/hoist/hoist-connector-angel-list))_

  * ##### hoist-connector-chargify _([repository](https://github.com/hoist/hoist-connector-chargify))_

  * ##### hoist-connector-highrise _([repository](https://github.com/hoist/hoist-connector-highrise))_

  * ##### hoist-connector-mashape _([repository](https://github.com/hoist/hoist-connector-mashape))_

  * ##### hoist-connector-myob-accountright _([repository](https://github.com/hoist/hoist-connector-myob-accountright))_

  * ##### hoist-connector-myob-essentials _([repository](https://github.com/hoist/hoist-connector-myob-essentials))_

  * ##### hoist-connector-quickbooks-online _([repository](https://github.com/hoist/hoist-connector-quickbooks-online))_

  * ##### hoist-connector-resourceguru _([repository](https://github.com/hoist/hoist-connector-resourceguru))_

  * ##### hoist-connector-salesforce _([repository](https://github.com/hoist/hoist-connector-salesforce))_

  * ##### hoist-connector-slack _([repository](https://github.com/hoist/hoist-connector-slack))_

  * ##### hoist-connector-vend _([repository](https://github.com/hoist/hoist-connector-vend))_

  * ##### hoist-connector-workflowmax _([repository](https://github.com/hoist/hoist-connector-workflowmax))_

  * ##### hoist-connector-xero _([repository](https://github.com/hoist/hoist-connector-xero))_
