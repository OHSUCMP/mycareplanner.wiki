_(note: this file has been copied from the COACH repo, and should be updated to reflect specifics relating to MyCarePlanner)_

## Step 1: Development

During active development of features or bug-fixes, follow these guidelines:

* Create an issue to track the work
* Perform the work in a branch. Ideally, this will be a branch of main, but during active sandbox testing "develop" can be used. It may be helpful to put the issue number in the commit messages for the branch, or name the branch for the issue.
* When the work is complete, create a [Pull Request](https://github.com/OHSUCMP/mycareplanner/pulls) for it. Begin the PR description with the issue number, and keep the description short. (e.g. "#81: Low BP logic in graph display") This is what gets automatically copied to release notes. Having a PR ensures the work is added to the notes, while a direct commit to main does not. (I am not sure what happens when the PR is created against the develop branch instead of main. I will update these instructions when I find out.)
* Merge the PR or tag another developer if review is required.
* Continue creating branches for each issue and creating Pull Requests when merging.

## Step 2: Merge and test the main branch

Everything should be merged up to main for server testing. Github Actions will create a [Docker image](https://github.com/OHSUCMP/mycareplanner/pkgs/container/mycareplanner) when a push to main occurs.

Once the action completes successfully, ssh to coach-dev and do the following:

```
cd /usr/local/public-coach
docker compose pull
```

Make any necessary changes to application.properties at /usr/local/public-coach/docker_data/coach. You only need to make changes here if you need to override values that differ from the source application properties file at src/main/resources in the COACH repository.

```
sudo systemctl restart coach-docker
```

Update the [wiki](https://github.com/OHSUCMP/coach/wiki/) folder by adding a new Testing Notes document, and update the [Sidebar](https://github.com/OHSUCMP/coach/wiki/_Sidebar/_edit) to add the new version to the top of the list. The new candidate version should follow [semantic versioning principles](https://semver.org/). Add testing instructions for the sandbox and other environments. Let the OHSU team know the sandbox is ready for testing, and provide a deadline of one week for completion. **During this time, no additional commits should be made to main except bug fixes. If active development is occurring, merge it to the develop branch in the meantime.** (Epic team will not need notification at this point, but we might want to include other sites if they want to test.) If bugs are found, repeat this step with new PRs to main.

## Step 3: Release COACH and deploy to POC

Once sandbox testing is complete, make a release for POC. First, edit the _.env_ file and set version to match the new release version in the `REACT_APP_VERSION` property. (e.g. Change 1.4.0-SNAPSHOT to 1.4.0). Commit and push to main. (No PR is needed for this.) Draft a new release at this [link](https://github.com/OHSUCMP/mycareplanner/releases/new).

Under "Choose a Tag", type in the new release version and select 'Create a new Tag':


Provide a release name following this format:

```
MyCarePlanner Version 2.9.0
```
Press the "Generate Release Notes" button to populate the change information. Additional notes should also be added here if there are breaking changes. For example, for release 1.4.0, which includes changes to the REDCap integration, the changes to application.properties should be documented here. It is also a good idea to check the commit log and make sure all important changes are documented in the release notes.

Publish the release. Once Github actions have completed, update the COACH pom to a new snapshot version assuming only patches will be needed (e.g. 1.4.1-SNAPSHOT) and commit and push to master. This version does not have to match what the next release version will actually be. Make your best guess, then adjust the version in your next release if more than patches were done.

To deploy the release to POC, ssh to coach-dev and do the following, checking out a new branch for the tagged release:

```
cd /usr/local/coach/coach
git checkout master
git pull
git tag (to see the tags available)
git checkout tags/v1.4.0 -b v1.4.0 (replace with the version of interest)
```
Make any necessary changes to application.properties at /usr/local/coach/conf/coach. This file is used IN PLACE of the application properties file at src/main/resources in the COACH repository, so all key/value pairs must be present. Then restart:

```
sudo systemctl restart coach-forking
```

Update the [Testing Notes](https://github.com/OHSUCMP/coach/wiki/Testing-Notes) document if needed, and let the team know that POC is ready for testing. This communication should include the Epic team. If additional bugs are found, make changes to the repository and start the process over with sandbox testing.

## Step 4: Deploy to Production

Once the sandbox is thoroughly tested, push the release to production. This will be essentially the same process as the POC deployment. ssh to coach and check out a new branch for the tagged release:

```
cd /usr/local/coach/coach
git checkout master
git pull
git tag (to see the tags available)
git checkout tags/v1.4.0 -b v1.4.0 (replace with the version of interest)
```

Make any necessary changes to application.properties at /usr/local/coach/conf/coach. This may have different settings than POC. Restart the app. This may need to be timed after hours to avoid interruption. If there are additional things that require production testing, update the notes and let all parties know, including other sites.



