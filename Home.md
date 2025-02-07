# WaxdScannerPOC: Official Fingerprint Scanning Integration Guide

Welcome to the official documentation for WaxdScannerPOC. This guide provides comprehensive instructions to integrate fingerprint scanning capabilities into your Android applications, leveraging the FingerprintScannerSDK for enhanced security and user experience.

### Table of Contents
1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Firebase Setup Guide](#firebase-setup-guide)
4. [Installation](#installation)
5. [Usage Guide](#usage-guide)
6. [API Reference](#api-reference)
7. [Snapshots](#snapshots)
8. [Contributing](#contributing)
9. [FAQ](#faq)
10. [Support](#support)

### Introduction
FingerprintScannerSDK is a robust and lightweight SDK designed to seamlessly integrate fingerprint scanning functionality into Android applications. It enables developers to implement biometric authentication for user registration and transaction authorization. The SDK supports cloud synchronization, allowing offline registration with automatic data sync when internet connectivity is available. This ensures that users can register on one device and authenticate transactions across multiple devices.

# Waxd Scanner POC ![](https://jitpack.io/v/legend295/FingerprintScannerSDK.svg)

### Getting Started
Before diving into the integration process, ensure your development environment is set up correctly. You'll need Android Studio and a minimum SDK version supported by the library.

### How to Integrate FingerprintScannerSDK into Your Project
#### 1. Add Dependencies:

Update your project's build.gradle and settings.gradle files to include the FingerprintScannerSDK.

In your build.gradle file, add:

```bash
dependencies {
      implementation 'com.github.legend295.FingerprintScannerSDK:scanner:latestVersion'
}
```
In your settings.gradle file, add:

```bash
maven {
      url 'https://jitpack.io'      
}

```

#### 2. Start the Fingerprint Scanning Process

To start the fingerprint scanning process, use the following code snippet. Add this code to any view's click event in your Activity or Fragment:


```
 FingerprintScanner.Builder(context)
                        .setUniqueId('User's unique ID')
                        .setPhoneNumber('User Phone number')
                        .setScanningType('Scanning Type')
                        .setKey('Encryption/Decryption key')
                        .setThemeOptions('themeOptions')
                        .setCustomData(JSONObject().apply {
                           // your custom data
                        })
                        .newRelicToken('New Relic Token')
                        .skipLocation(true/false)
                        .start('your activity', 'result launcher')
```

* For user registration, set ```ScanningType.REGISTRATION```

* For fingerprint verification, set ```ScanningType.VERIFICATION```

* Unique Id: It is the unique identity which is used as primary key to fetch data from Firebase.

* Set Key: This property contains the key needed to both encrypt and decrypt fingerprint files. Therefore, files are encrypted using the same key prior to being uploaded to Firebase storage. Additionally, the files are decrypted using the same key.

* Set Theme Options: ThemeOptions Class provides functionality to change the application theme color - 
```
ThemeOptions().apply {
        buttonColor = R.color.black
        buttonTextColor = R.color.white
        messageColor = R.color.black
        titleTextColor = R.color.black
        contentTextColor = R.color.black
        buttonBackground = 'Custom button background'
        popUpBackground = 'Custom Pop-up background'
    }
```

* Set Custom Data: This property holds extra user-related information. Data can be transmitted as a key-value pair in a JSON object.

* New Relic Token: This property contains the token key which will help us to track any crash or logs in the running application. This token is provided by us.

* Skip Location: This property is a boolean (true or false). If set to true, all location checks are bypassed, allowing the application to function without retrieving the user’s location. If set to false, the app will request permission to store the location and retrieve it accordingly. While the application will continue to function even if the location is not obtained, the Firebase database will not store the user's location.


#### 3. Register the Launcher for Results

In the same Activity or Fragment, register the launcher to handle the scanning results:

```
 private val scanningLauncher =
        registerForActivityResult(ActivityResultContracts.StartActivityForResult()) {
            if (it.resultCode == RESULT_OK) {
                val list: ArrayList<File>? = it.data?.serializable(ScannerConstants.DATA)
                val isVerified: Boolean? =
                    it.data?.getBooleanExtra(ScannerConstants.VERIFICATION_RESULT, false)
               // isVerified will contain the result for fingerprint verification, this will be returned when Scanning type is VERIFICATION
            }
        }
```

* The ```list``` variable will contain the scanned files data.

#### 4. Confirm Imports

Ensure you have the following imports in your code:

```
import com.scanner.activity.ScannerActivity
import com.scanner.utils.constants.ScannerConstants
```

#### 5. Build and Run Your Project

After successfully building your project and adding the above code snippets, run your project to see the results.

### Firebase Setup Guide

Firebase integration helps to save the user and fingerprints over the cloud for offline and online sync. It includes, saving all the user attributes, fingerprints and transactions.

#### 1. Add Firebase to your Android project
Step 1: Create a Firebase project
> Before integrating Firebase into your Android app, you need to create a Firebase project.

Step 2: Register your app with Firebase
> To use Firebase in your Android app, you must register your app with your Firebase project. This process is also known as "adding" your app to the project.

* Go to the [Firebase console](https://console.firebase.google.com/?_gl=1*17ml1o9*_ga*Mjc0OTYyMzM3LjE2NzQ2MjQ4ODA.*_ga_CW55HF8NVT*MTcxODEwNjM4NC4xMzcuMS4xNzE4MTA3NDAxLjYwLjAuMA..)

* In the project overview page, locate the center section and click on the Android icon or select Add app to start the setup process. Then, enter your app's package name in the Android package name field.

* Enter your app's package name in the "Android package name" field, making sure it matches the exact package name used by your app. This value is case-sensitive and cannot be modified after registration. (Optional) You can also provide additional app details, such as the App nickname and Debug signing certificate SHA-1.

* Click "Register app".

Step 3: Add a Firebase configuration file
1. Download and add the Firebase Android configuration file ('google-services.json') to your app:
* Click "Download google-services.json" to obtain your Firebase Android config file.
* Move your config file into the module (app-level) root directory of your app.

2. To make the values in your google-services.json config file accessible to Firebase SDKs, you need the [Google services Gradle plugin](https://developers.google.com/android/guides/google-services-plugin) (google-services).

Add the Google Services Gradle Plugin

To make the values in your google-services.json file accessible to Firebase SDKs, you need to add the Google services Gradle plugin.

* In your root-level (project-level) Gradle file (project/build.gradle.kts or project/build.gradle), add the Google services plugin as a dependency:
```
plugins {
  id 'com.android.application' version '7.3.0' apply false
  // ...

  // Add the dependency for the Google services Gradle plugin
  id 'com.google.gms.google-services' version '4.4.2' apply false
}
```
* In your module (app-level) Gradle file (usually project/app-module/build.gradle.kts or project/app-module/build.gradle), add the Google services plugin:
```
plugins {
  id 'com.android.application'

  // Add the Google services Gradle plugin
  id 'com.google.gms.google-services'
  // ...
}
```

Step 4: Add Firebase SDKs to your app
* In your module (app-level) Gradle file (usually project/app-module/build.gradle.kts or project/app-module/build.gradle), add the dependencies for the [Firebase products](https://firebase.google.com/docs/android/setup#available-libraries) that you want to use in your app. We recommend using the [Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom) to control library versioning.

```
dependencies {
  // ...

  // Import the Firebase BoM
  implementation(platform("com.google.firebase:firebase-bom:33.1.0"))

  // When using the BoM, you don't specify versions in Firebase library dependencies

  // TODO: Add the dependencies for any other Firebase products you want to use
  // See https://firebase.google.com/docs/android/setup#available-libraries
  // For example, add the dependencies for Firebase Authentication and Cloud Firestore
  implementation("com.google.firebase:firebase-auth")
  implementation("com.google.firebase:firebase-firestore")
}
```
By using the [Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom), your app will always use compatible versions of Firebase Android libraries.

* After adding the dependencies for the products you want to use, sync your Android project with the Gradle files.

### Usage Guide
This section walks you through the basic setup and usage of the fingerprint authentication feature. Detailed steps include initializing the library, setting up callbacks, and customizing the authentication flow.

### API Reference
Detailed documentation of all the classes, methods, and interfaces available in FingerprintScannerSDK. This section is essential for understanding how to effectively use the library.

### Snapshots
Find the snapshots showing the demonstration how the scanner works along with fingerprints. 

![GitWiki](https://github.com/legend295/WaxdScannerPOC/assets/39184558/64ca29cc-0030-4494-81a4-294ee0065563)
![GitWiki1](https://github.com/legend295/WaxdScannerPOC/assets/39184558/f80e2d95-7363-4197-8ec7-dfa3ef4f7f84)
![GitWiki2](https://github.com/legend295/WaxdScannerPOC/assets/39184558/45377c3a-eda5-440b-a88d-6b2fd4904d71)


### Contributing
Contributions are what make the open-source community such a powerful place to learn, inspire, and create. Any contributions to improve this SDK are greatly appreciated. This section details how to contribute.

### FAQ
Please reach out the development team for any questions regarding the integration and usage of FingerprintScannerSDK.

### Support
Need help? This section provides information on how to seek support, including how to report issues or get in touch with the development team.

---

By leveraging FingerprintScannerSDK, you're on your way to implementing advanced security features in your app with ease. Happy coding!