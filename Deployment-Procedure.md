# ExactAbstract Deployment Procedures
## Development Branching

When working on any code the steps are as follows:

1. Clone the GitHub repository to your development machine
1. Pull the latest changes from the GitHub repository to your local repository
1. Create and checkout a git branch to contain your work.  Name the branch something descriptive that indicates the work to be done.
1. Work on the code, committing changes as needed to capture and checkpoint your work.  Make sure your commit messages capture the work that was done in that commit.
1. When you are ready for others to review your code (your feature is complete, or bug is fixed) push your branch up to the GitHub repository and create a Pull Request in GitHub.  Describe your feature/bugfix/code change in the Pull Request subject and description.
1. Await the peer review of the other members.

## Committing to Master

1. Once a branch is submitted for code review via a Pull Request, at least one other member of the team should review and comment on the submission.  Ideally, the code should be reviewed by two other members of the team (especially for larger changes), but a small change might only require review and comment from one other member.
1. Once the proper number of other team members have reviewed the code, and all requested changes have been made, one of the reviewers should merge the code into the master branch.  Once the code is merged into master the submitted branch can be deleted.

## Deploying To QA

1. Once a feature is merged into master it is ready to be deployed to the staging environment.  The staging environment is where QA will work to test the software to validate features/bugfixes/regression.
1. To deploy the latest master branch to staging utilize the Jenkins deployment pipeline.  **TBD - fill in more here once we have Jenkins setup**
1. Once the latest master is deployed to staging QA can run tests and validate the build.  Once the build is validated it is cleared to be deployed to production.

## Deploying to Production

1. To deploy to production utilize the Jenkins deployment pipeline. **TBD - fill in more here once we have Jenkins setup**
1. Once the code is deployed to production run the QA smoke tests to verify that the production deployment was successful.

# Notes about Deployments
Each stage in the deployment pipeline is checkpointed by a human.  The code does not automatically deploy to staging or production, but can be deployed using Jenkins when the team is ready.

# Further Code Review
Utilizing a branch "code_review" and a pull request, Jeremy is able to give feedback as to improvements that can made to development.  This branch is to be used as feedback and comments only, and should not be merged into master at any point.

# Future Testing
With the completion of the Jenkins setup, the team will write unit tests to be integrated with commits to ensure code changes does not create obvious issues within the system.