## TestFlight and App Store

### Workflow Dispatch

1. Navigate to the GitHub Actions page.
2. Select the workflow `Deploy Android Production to PlayStore`.
3. Run the workflow by selecting `Run workflow`. 
4. Commits number is used to the specifiy the build version, running on the same commit when there is already a build on PlayStore will result in failure.
5. Navigate to https://play.google.com/console/u/2/developers/8167743978398563732/app/4972029437453770264/tracks/internal-testing to manage the internal release.
6. Navigate to https://play.google.com/console/u/2/developers/8167743978398563732/app/4972029437453770264/tracks/production to manage PlayStore release. 

## Firebase Distribution

### Push

`staging` Android app is deployed by the workflow `Deploy Android Staging (or Specified) to Firebase` automatically on merge and push to `main` branch.

### Workflow Dispatch

1. Navigate to the GitHub Actions page.
2. Select the workflow `Deploy Android Staging (or Specified) to Firebase`.
3. Run the workflow by selecting `Run workflow`. 
4. Select a `Build Environment` and the branch to run on.
5. Commits number is used to the specifiy the build version, running the same environment on the same commit when there is already a build on Firebase will result in failure.
