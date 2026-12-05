GAMBAGA LOCAL PRISONS REPORT GENERATOR - CLOUD APK BUILD

You can build the APK using GitHub Actions from your phone; no laptop is required.

PART 1 - CREATE A GITHUB ACCOUNT
1. Open https://github.com in Chrome.
2. Sign up using your email account and verify it.
3. Create a new repository named Gambaga-Report-Generator.
4. Set it to Private, then create the repository.

PART 2 - UPLOAD THE PROJECT FILES
1. Open the new repository.
2. Use Add file > Upload files.
3. Extract this ZIP on your phone using Files or a ZIP app.
4. Upload the contents of the GambagaReportAndroid folder, including the hidden .github folder.
   If the phone file picker hides .github, use GitHub's web editor to create
   .github/workflows/build-apk.yml and paste the contents from this ZIP.
5. Commit the uploaded files to the main branch.

PART 3 - BUILD THE APK
1. In the repository, open the Actions tab.
2. Select "Build Gambaga Android APK".
3. Tap Run workflow, choose main, then Run workflow.
4. Wait for the workflow to finish successfully.
5. Open the completed workflow run and find Artifacts.
6. Download "gambaga-report-generator-apk".
7. Extract the downloaded artifact ZIP. It contains app-debug.apk.

PART 4 - INSTALL
1. Tap app-debug.apk.
2. If Android asks, allow Chrome or Files to install unknown apps.
3. Confirm Install.
4. Open Gambaga Report Generator.

NOTES
- The APK is a debug build for direct installation/testing, not a Play Store release.
- Keep the GitHub repository private.
- The report form is bundled and works offline.
- Report history is stored locally on that phone. It is not shared across officers/devices.
- Keep devices protected; this app is not an encrypted central inmate-record system.
