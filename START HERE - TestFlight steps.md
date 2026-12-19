# Peacewise: getting to TestFlight with a cloud build (no Xcode needed)

Your Mac can't run the Xcode that Apple now requires, so a GitHub cloud Mac builds the app
and uploads it to TestFlight for you. You do the one-time setup below, then press one button.

Never paste your key, password or codes into a chat. They only go into Apple's and GitHub's own pages.

## Part 1: Apple (one time)

1. **Register the bundle ID**
   1. Go to developer.apple.com/account and choose **Certificates, Identifiers & Profiles › Identifiers**.
   2. Press **+**, choose **App IDs**, then **App**, then **Continue**.
   3. Description: `Peacewise`. Bundle ID: **Explicit**, `com.peacewise.app`.
   4. Press **Continue**, then **Register**.
   - If the bundle ID is taken, use `com.mofuhealth.peacewise` and tell Claude, so the project can be changed to match.
2. **Create the app**
   1. Go to appstoreconnect.apple.com › **Apps** and press **+ › New App**.
   2. Fill in the form:
      - **Platform:** iOS
      - **Name:** Peacewise (if the name is taken, try Peacewise: Wishes & Wills)
      - **Language:** English (U.S.)
      - **Bundle ID:** the one from step 1
      - **SKU:** `peacewise-ios`
   3. Press **Create**.
3. **Create an API key** so the cloud Mac can sign and upload for you
   1. In App Store Connect, go to **Users and Access › Integrations › App Store Connect API › Team Keys**, then press **+**.
   2. Name: `GitHub`. Access: **Admin** (needed so Apple can create the signing certificate). Press **Generate**.
   3. Press **Download** next to the new key. You can only download it once. Keep the `.p8` file somewhere safe.
   4. Write down the **Key ID** (next to the key) and the **Issuer ID** (at the top of the page).
4. **Find your Team ID**: developer.apple.com/account › **Membership details** › **Team ID** (10 letters and numbers).

## Part 2: GitHub (one time)

1. Open the **peacewise-ios** repository on GitHub, then **Settings › Secrets and variables › Actions**.
2. Press **New repository secret** four times, once for each of these:

| Name | Value |
|---|---|
| `ASC_KEY_ID` | the Key ID from Part 1, step 3 |
| `ASC_ISSUER_ID` | the Issuer ID from Part 1, step 3 |
| `APPLE_TEAM_ID` | the Team ID from Part 1, step 4 |
| `ASC_KEY_P8` | open the `.p8` file in TextEdit, select all, copy and paste the whole thing, including the BEGIN and END lines |

## Part 3: Build and upload (every time)

1. In the repository, open the **Actions** tab.
2. Click **Build and upload to TestFlight** on the left, then **Run workflow**, then the green **Run workflow** button.
3. Wait about 10–15 minutes for a green tick. If you get a red cross, click it and send Claude a screenshot.
4. After Apple processes the build (10–30 minutes, and you'll get an email), go to App Store Connect › your app › **TestFlight**.
5. Under **Internal Testing**, press **+** and add yourself. Then install the **TestFlight** app on your iPhone and accept the invite.

Build numbers go up by themselves on every run, so you can press Run workflow as often as you like.

## If you have a Mac with Xcode 26 or newer

You can also build locally: open `ios/App/App.xcodeproj`, choose your team under **Signing & Capabilities**, choose **Product › Archive**, then **Distribute App › App Store Connect › Upload**.
