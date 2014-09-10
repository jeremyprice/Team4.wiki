# Team 4 Infrastructure
In order to accomplish our software project, "tweetification", we need to have development and deployment infrastructure resources.  This page captures our discussion and decisions related to the infrastructure for the project.

## Needs
We need to have three different environments for the project:

1. Development - We should have multiple instances of development VMs (one per developer).  These environments would mirror the Staging and Production environments.  The Development machines will be used by developers for active development on a feature, bugfix, deployment script, etc.
1. Staging - Once a feature or code change has been tested and verified by the developer in the Development environment it should be deployed to staging for more testing.  Typically, Staging is used as an environment for QA to run test suites to verify features and regression testing.  We would only need one Staging environment.
1. Production - Once a feature or code change passes QA testing and is signed off the code should be deployed to the Production environment.  The Production environment is typically the only entry point that a customer or user would interact with.  We should only need one Production environment.

**Total number of needed machines: 6**
## Goals
In addition to our necessary infrastructure nodes, we have some other nodes that would be "nice-to-have":

1. Jenkins - Build and deployment host.  This node would automatically build new Pull Requests (PRs) and automatically run unit/functional tests to verify the PR in a pristine environment.  The same host could be used as a deployment pipeline to facilitate the deployment of code to Staging and Production environments.  We would only need one [Jenkins](http://jenkins-ci.org/) box.

> JCP Any others?

**Total number of needed + goal machines: 7**

## Implementation Options
We have a few options for platforms on which to create our infrastructure nodes:

1. Rose-Hulman VM infrastructure - **TODO: Please fill in more info on the capabilities here**
1. Rackspace cloud - Existing cloud infrastructure that can be used to spin up all the infrastructure nodes in public facing, or private only, networking setups.  **Jeremy** will look into how many nodes he can spin up and what infrastructure is currently available.

## Notes/Open Discussion Items

1. Each machine will be CentOS 6.5 or Ubuntu 14.04 - **Any votes on this?  Which one is the team more familiar with?**
1. Each machine should have at least 1GB RAM, and 20GB disk space.
