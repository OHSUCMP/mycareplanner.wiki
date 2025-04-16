_(note: this file has been copied from the COACH repo, and should be updated to reflect specifics relating to MyCarePlanner)_

## Step 1: Development

During active development of features or bug-fixes, follow these guidelines:

* Create an issue to track the work
* Perform the work in a branch. Ideally, this will be a branch of main, but during active sandbox testing "develop" can be used. It may be helpful to put the issue number in the commit messages for the branch, or name the branch for the issue.
* When the work is complete, create a [Pull Request](https://github.com/OHSUCMP/mycareplanner/pulls) for it. Begin the PR description with the issue number, and keep the description short. (e.g. "#81: Low BP logic in graph display") This is what gets automatically copied to release notes. Having a PR ensures the work is added to the notes, while a direct commit to main does not. (I am not sure what happens when the PR is created against the develop branch instead of main. I will update these instructions when I find out.)
* Merge the PR or tag another developer if review is required.
* Continue creating branches for each issue and creating Pull Requests when merging.

## Step 2: Merge and test the main branch in POC

Everything should be merged up to main for server testing. Github Actions will create a [Docker image](https://github.com/OHSUCMP/mycareplanner/pkgs/container/mycareplanner) when a push to main occurs.

Once the action completes successfully, ssh to mccecare.ohsu.edu and do the following:

```
cd /usr/local/mcc_staging/docker
docker stop mycareplanner-poc
docker rm mycareplanner-poc
sh ./rebuild_mycareplanner.sh main
docker start mycareplanner-poc
```

Update the [wiki](https://github.com/OHSUCMP/mycareplanner/wiki/) folder by adding a new Testing Notes document, and update the [Sidebar](https://github.com/OHSUCMP/mycareplanner/wiki/_Sidebar/_edit) to add the new version to the top of the list. The new candidate version should follow [semantic versioning principles](https://semver.org/). Add testing instructions for the POC and other environments. Let the OHSU team know the POC instance is ready for testing, and provide a deadline of one week for completion. **During this time, no additional commits should be made to main except bug fixes. If active development is occurring, merge it to the develop branch in the meantime.** (Epic team will not need notification at this point, but we might want to include other sites if they want to test.) If bugs are found, repeat this step with new PRs to main.

## Step 3: Cut a New Release

Once POC testing is complete using what's current on `main`, it's time to craft a new release. First, edit the _.env_ file and set version to match the new release version in the `REACT_APP_VERSION` property. (e.g. change `build: v2.9.0-SNAPSHOT (forked @ v2.4.2)` to `build: v2.9.0 (forked @ v2.4.2)`). Commit and push to main. (No PR is needed for this.) Draft a new release at this [link](https://github.com/OHSUCMP/mycareplanner/releases/new).

Under "Choose a Tag", type in the new release version and select 'Create a new Tag':


Provide a release name following this format:

```
MyCarePlanner Version 2.9.0
```
Press the "Generate Release Notes" button to populate the change information. Additional notes should also be added here if there are breaking changes. It is also a good idea to check the commit log and make sure all important changes are documented in the release notes.

Publish the release. Once GitHub actions have completed, update the MyCarePlanner _.env_ file to a new snapshot version assuming only patches will be needed (e.g. 1.4.1-SNAPSHOT) and commit and push to master. This version does not have to match what the next release version will actually be. Make your best guess, then adjust the version in your next release if more than patches were done.

To deploy the release to POC, ssh to _mccecare.ohsu.edu_ and do the following, checking out a new branch for the tagged release:

```
cd /usr/local/mcc_staging/docker
docker stop mycareplanner-poc
docker rm mycareplanner-poc
sh ./rebuild_mycareplanner.sh v2.9.0
docker start mycareplanner-poc
```

Update the [Testing Notes](https://github.com/OHSUCMP/mycareplanner/wiki/Testing-Notes) document if needed, and let the team know that POC is ready for testing. This communication should include the Epic team. If additional bugs are found, make changes to the repository and start the process over with sandbox testing.

## Step 4: Deploy to Production

Once MyCarePlanner on POC is thoroughly tested, push the release to production. This will be essentially the same process as the POC deployment. ssh to _mccecare.ohsu.edu_ and do the following:

```
cd /usr/local/mcc_prod/docker
docker stop mycareplanner-prod
docker rm mycareplanner-prod
sh ./rebuild_mycareplanner.sh v2.9.0
docker start mycareplanner-prod
```



