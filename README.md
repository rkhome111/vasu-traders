# Vasu Traders

This standalone Android Studio project builds `com.vasutraders`. Customers can register, browse the priced catalog, choose quantities, review their cart and delivery address, and follow submitted orders.

## Local emulator

Register Android package `com.vasutraders` in the Vasu Traders Firebase project
(`vasu-traders-1aa66`), add the signing certificate's SHA-1 and SHA-256 fingerprints,
and place the downloaded configuration at `app/google-services.json`. Enable
Phone sign-in and allow SMS to India in Firebase Authentication. Use the debug
signing fingerprints when testing a debug build.

Run the backend with the Traders database and customer identity token configuration in
[`cab-api/docs/traders-deployment.md`](../cab-api/docs/traders-deployment.md).
To point the debug app at that backend on the Android emulator host, build with:

```sh
./gradlew -PtradersDebugApiRoot=http://10.0.2.2:8094 :app:assembleDebug
```

The debug APK is under `app/build/outputs/apk/debug`. Use a Firebase test phone
number and its configured code to exercise sign-in without sending real SMS.
Signup verifies the mobile number before collecting the customer profile. Login
uses an OTP when starting a new session. The app restores the saved session on
relaunch and renews it in the background until the customer signs out or the
identity is no longer valid.

## Google Play release

The app targets Android 16 (API level 36). Build a signed Android App Bundle with the
app’s dedicated PKCS#12 upload key. Use the `upload` alias and the same password for
the store and key. The local signing files created for this app are under
`~/Library/Application Support/Vasu Traders Upload Signing/customer`.

```sh
signing_dir="$HOME/Library/Application Support/Vasu Traders Upload Signing/customer"
export TRADERS_UPLOAD_STORE="$signing_dir/upload.p12"
export TRADERS_UPLOAD_PASSWORD="$(cat "$signing_dir/password.txt")"
./gradlew :app:bundleRelease
```

The signed bundle is `app/build/outputs/bundle/release/app-release.aab`.
Builds default to `https://api.vasucabs.com` and support another deployed HTTPS API
origin via `-PtradersApiRoot`. Deploy the Traders API and schema v2 first. SMS verifies the mobile number for both sign-in and registration.
Add the Play App Signing certificate fingerprints to Firebase for Play installs.

Publish the Traders account page and use its `#privacy` and `#delete-account`
links in Play Console. The app links to `https://vasucabs.com/traders-account.html`
by default. Set `-PtradersAccountUrl` if you host the page on another domain.
Provide a dedicated customer account under App access and
complete the Data safety and store listing fields before submission.
