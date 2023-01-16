## `build_upload_firebase`

Run with `bundle exec fastlane android build_upload_firebase --env android.{ENV TYPE}` available `ENV TYPE` are:
- `staging`
- `preprod`
- `production`

Read values from `.env.android.{ENV Type}`. Create and upload the specified build to Firebase Distribution.

Steps:
1. `build_apk`
    1. Set up localization.
    2. Modify the build number with the commits number.
    3. Create a `Release` build on local machine.
2. `upload_firebase`
    1. Upload the build to Firebase Distribution.

## `production`

Run with `bundle exec fastlane android production`.

Create and upload production build to Play Store.

Steps:
1. Set up `production` environment.
2. Set up localization.
3. Modify the build number with the commits number.
4. Create a `Release` build on local machine.
5. Upload to Play Store.

## `staging`/`preprod` (Deprecated & replaced by Firebase Distribution)

Run with `bundle exec fastlane android staging` or `bundle exec fastlane android preprod`.

Create and upload a build with the production app's identification and staging/preprod environment to Play Store.

This is the original method (2022) the testers test the app.

Steps:
1. Set up the environment.
2. Set up localization.
3. Modify the build number with the commits number.
4. Create a `Release` build on local machine.
5. Upload to Play Store.
