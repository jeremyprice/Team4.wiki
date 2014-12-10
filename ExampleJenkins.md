# Example Pipeline

## Overall Pipeline
This is an example Jenkins pipeline based on an existing product under active development.

The overall pipeline in Jenkins looks like this: ![Jenkins Example Pipeline](http://i.imgur.com/HgyXpt8.png)
The three stages of the pipeline consist of:

1. **Build**  This stage checks out the latest code from version control, builds it, and runs the automated test suite.
1. **Staging deploy**  This stage deploys the package built in the **build** stage to the staging environment.
1. **Production deploy**  This stage deploys the package built in the **build** stage to the production environment.

Each stage is a manual step that must be initiated by the user.  Each pipeline is numbered based on how many times the pipeline has been executed.

## Build stage
The configuration for the build stage consists of the following items:

1. Integration with the Git version control.  URL set to the GitHub repository [[https://github.com/jeremyprice/Team4]], branch set to `master`
1. If we want to integrate automated build pipelines, the Build Trigger for this step can be set to "Build when a change is pushed to GitHub"
1. In order to capture build information into the package be sure to enable "Set jenkins user build variables"
1. The build step should be a shell script akin to the following (this script uses pyjojo for the heavy lifting):

        # Sets the build ID to job_name-build_number
        JOJO_BUILD_ID=${JOB_NAME}-${BUILD_NUMBER}
        # This is where the jojo deployer config is stored. Managed by inf-salt.
        export JOJODEPLOYER_CONFIG=/etc/jojodeployer_config.yaml
        # Start env.
        cd /usr/local/jojodeployer/
        source bin/activate
        # What environment do we install to?
        environment=staging
        projectname=ExactAbstract
        app_buildscript=ExactAbstract
        app_deployscript=ExactAbstract_deploy

        # Build RPM
        bin/python jojodeployer/build.py build --projectname ${projectname} --buildscript ${app_buildscript} --environment production --buildid ${JOJO_BUILD_ID}
        # Export variables for downstream jobs
        echo "JOJO_BUILD_ID=$JOJO_BUILD_ID" >> ${WORKSPACE}/build.properties
1. An email notification can be useful if the build failed (especially if this build automatically kicks off when something is committed to master).
1. Finally, we have to pass the build parameters on to other projects when this one build successfully.  The following screenshot shows how to set that up: ![Trigger definition](http://i.imgur.com/ldGAmZZ.png)