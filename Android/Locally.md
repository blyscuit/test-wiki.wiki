## Play Store

1. Download the file `play-store-key.json` from [easyHotel Fastlane Supply JSON Key](https://start.1password.com/open/i?a=PX7P5IIAQZCO7O3ANSUHUYJQKY&v=qdf2xgcqvypv7www7mgum6lcly&i=di3e2ahg6qm6bysk6erkizg7ja&h=easyhotel.1password.com) rename and put it in the folder `./fastlane/play-store-key.json`.
2. Run in terminal `bundle exec fastlane android production`.
3. Commits number is used to the specifiy the build version, running on the same commit when there is already a build on Play Store will result in failure.

## Firebase Distribution

1. Download the Service Account json file from https://start.1password.com/open/i?a=PX7P5IIAQZCO7O3ANSUHUYJQKY&v=qdf2xgcqvypv7www7mgum6lcly&i=xqpppbiuu4nfx3gxuzvmjplb7q&h=easyhotel.1password.com.
2. Run `export GOOGLE_APPLICATION_CREDENTIALS={LOCATION OF THE SERVICE ACCOUNT JSON FILE}`
3. In the same terminal, run `bundle exec fastlane android build_upload_firebase --env android.{ENV TYPE}` available `ENV TYPE` are:
    - `staging`
    - `preprod`
    - `production`
4. If the upload fails because versioning error, update `versionCode` and `versionName` before repeating step 3.
