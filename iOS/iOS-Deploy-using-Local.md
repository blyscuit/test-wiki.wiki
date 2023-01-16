## TestFlight and App Store

### `app-store-api-key.json` (Recommended)

1. Download the file `app-store-api-key.json` from [easyHotel Apple App Store Connect - App Manager API Key for Fastlane](https://start.1password.com/open/i?a=PX7P5IIAQZCO7O3ANSUHUYJQKY&v=qdf2xgcqvypv7www7mgum6lcly&i=6otubc6lug24yvb4xwrw6snnie&h=easyhotel.1password.com) and put it in the root of this project.
2. Run in terminal `bundle exec fastlane ios build_upload_testflight --env ios.production`.
3. Commits number is used to the specifiy the build version, running on the same commit when there is already a build on TestFlight will result in failure.

### Apple ID Login (Required Apple Developer Access)

1. Update `CFBundleShortVersionString` and `CFBundleVersion` to match TestFlight supported version.
2. Run `bundle exec fastlane ios production`.
3. Enter information as prompted.

## Firebase Distribution

1. Download the Service Account json file from https://start.1password.com/open/i?a=PX7P5IIAQZCO7O3ANSUHUYJQKY&v=qdf2xgcqvypv7www7mgum6lcly&i=xqpppbiuu4nfx3gxuzvmjplb7q&h=easyhotel.1password.com.
2. Run `export GOOGLE_APPLICATION_CREDENTIALS={LOCATION OF THE SERVICE ACCOUNT JSON FILE}`
3. In the same terminal, run `bundle exec fastlane ios build_upload_adhoc_firebase --env ios.{ENV TYPE}` available `ENV TYPE` are:
    - `staging`
    - `preprod`
    - `production`
4. If the upload fails because versioning error, update `CFBundleShortVersionString` and `CFBundleVersion` before repeating step 3.
