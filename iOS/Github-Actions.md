## TestFlight and App Store

### Workflow Dispatch

1. Navigate to the GitHub Actions page.
2. Select the workflow `Deploy iOS Production to TestFlight`.
3. Run the workflow by selecting `Run workflow`. 
4. Commits number is used to the specifiy the build version, running on the same commit when there is already a build on TestFlight will result in failure.
5. Navigate to https://appstoreconnect.apple.com/apps/1492316252/testflight/ios to manage the TestFlight release.
6. Navigate to https://appstoreconnect.apple.com/apps/1492316252/appstore/ios/version/deliverable to manage App Store release. 

## Firebase Distribution

### Push

`staging` iOS app is deployed by the workflow `Deploy iOS Staging (or Specified) to Firebase` automatically on merge and push to `main` branch.

### Workflow Dispatch

1. Navigate to the GitHub Actions page.
2. Select the workflow `Deploy iOS Staging (or Specified) to Firebase`.
3. Run the workflow by selecting `Run workflow`. 
4. Select a `Build Environment` and the branch to run on.
5. Commits number is used to the specifiy the build version, running the same environment on the same commit when there is already a build on Firebase will result in failure.
