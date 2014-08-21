## Overview

The purpose of this assignment is to learn how to convert a Web application to a native Android application. The process for iOS is similar but will not be covered.

This assignment builds on the gift assignment.

## Related Article

[Buck: How we build Android apps at Facebook](https://www.facebook.com/notes/facebook-engineering/buck-how-we-build-android-apps-at-facebook/10151454619998920) (Note: we will not use Buck in this course.)

## Assignment folder

Create a directory named _mobile_ for the work you do for this assignment. Copy the contents the gift folder into the mobile folder.

## Install the Android SDK

Install the Android SDK but do not install Eclipse (unless you want to). To avoid installing Eclipse, do not download the SDK bundle. Instead, download the _SDK for an existing IDE_.

The standard IDE to use for developing Android applications is Eclipse. However, Eclipse consumes a lot of memory and can run slowly on many computers. For this reason, we will omit Eclipse and rely on the command line interface to the Android SDK tools.

Do not locate the Android SDK inside your course repository. In other words, do not store the SDK folder anywhere under ~/405.

Modify your environment as follows.

* Set an environmental variable named ANDROID_SDK_HOME that points to the location of the Android SDK on your system.
* Append ${ANDROID_SDK_HOME}/tools to your system path, where ${ANDROID_SDK_HOME} is the folder location of the Android SDK on your system. Use %ANDROID_SDK_HOME%/tools if you are on Windows.
* Append ${ANDROID_SDK_HOME}/platform-tools to your system path. Use %ANDROID_SDK_HOME%/platform-tools if you are on Windows.

In Windows, you need to go through the Control Panel to set your environment. Alternatively, run a script each time you start a terminal session that makes the above settings.

In OS X, you can accomplish the above by adding the following to ~/.bash_profile. You should restart the terminal program to make sure these settings take effect.

~~~~
export ANDROID_SDK_HOME=$HOME/android-sdk-macosx
export PATH=$PATH:$ANDROID_SDK_HOME/tools
export PATH=$PATH:$ANDROID_SDK_HOME/platform-tools
~~~~

The above configuration for OS X assumes that you located the Android SDK in your home directory. If you located it somewhere else, then adjust ANDROID_SDK_HOME accordingly.

If you're working from the lab computers, do the following instead:

~~~~
export ANDROID_SDK_HOME=$HOME
export PATH=$PATH:/share/android-sdks/tools
export PATH=$PATH:/share/android-sdks/platform-tools
~~~~

Don't forget to restart your terminal session to make sure the new settings are loaded. You might need to logout and log back in again.

Run the Android SDK Manager as follows.

    android sdk

In the SDK manager window, install the Android SDK Tools, Android SDK Platform-tools, Android SDK Build-tools, and the most recent Android target (API 19 at the time of this writing).
