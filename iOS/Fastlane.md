## `build_upload_adhoc_firebase`

Run with `bundle exec fastlane ios build_upload_adhoc_firebase --env ios.{ENV TYPE}` available `ENV TYPE` are:
- `staging`
- `preprod`
- `production`

Read values from `.env.ios.{ENV Type}`. Create and upload the specified build to Firebase Distribution.

Steps:
1. `set_up_build`
    1. Set up localization.
    2. Update app's name to match the environment.
    3. Update app's identification to match the environment.
    4. Modify the build number with the commits number.
    5. Replace Firebase Configuration file with the environment.
2. Sync certificate and provisioning profile with github.com:easyhoteluk/easyhotel.mobile-app-certificates.
3. Build `Release` `Adhoc` version of the app.
4. Upload to Firebase Distribution.

## `build_upload_testflight`

Run with `bundle exec fastlane ios build_upload_testflight --env ios.{ENV TYPE}` available `ENV TYPE`:
- `production`

Read values from `.env.ios.{ENV Type}`. Create and upload the specified build to TestFlight.

Steps:
1. `set_up_build`
2. Sync certificate and provisioning profile with github.com:easyhoteluk/easyhotel.mobile-app-certificates.
3. Build `Release` `Appstore` version of the app.
4. Upload to TestFlight.

`staging` and `preprod` `ENV TYPE` are not available at the moment due to extra setup requires on the App Store Connect.

## `production`

Run with `bundle exec fastlane ios production`.

Create and upload production build to AppStore.

Steps:
1. Set up `production` environment.
2. Set up localization.
3. Increase build number by one.
4. Sync certificate and provisioning profile with github.com:easyhoteluk/easyhotel.mobile-app-certificates.
5. Build `Release` `Appstore` version of the app.
6. Upload to AppStore.

## `staging`/`preprod` (Deprecated & replaced by Firebase Distribution)

Run with `bundle exec fastlane ios staging` or `bundle exec fastlane ios preprod`.

Create and upload a build with the production app's identification and staging/preprod environment to TestFlight.

This is the original method (2022) the testers test the app.

Steps:
1. Set up the environment.
2. Set up localization.
3. Increase build number by one.
4. Sync certificate and provisioning profile with github.com:easyhoteluk/easyhotel.mobile-app-certificates.
5. Build `Release` `Appstore` version of the app.
6. Upload to TestFlight.
