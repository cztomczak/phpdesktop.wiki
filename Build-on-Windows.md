This page provides step by step instructions on how to build PHP Desktop Chrome from sources.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Requirements](#requirements)
- [Download PHP Desktop sources](#download-php-desktop-sources)
- [Download CEF sources / prebuilt binaries](#download-cef-sources--prebuilt-binaries)
- [Build cefclient and copy CEF files to phpdesktop](#build-cefclient-and-copy-cef-files-to-phpdesktop)
- [Download PHP binaries](#download-php-binaries)
- [Build phpdesktop-chrome project](#build-phpdesktop-chrome-project)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Requirements

These instructions are for building Chrome 57 branch ("phpdesktop-chrome57/" directory).

Requirements:
  * Visual Studio 2015 Community Edition with Update 3 
  * [Windows SDK 10.0.14393](https://www.google.com/search?q=Win+10.0.14393+SDK&hl=en&sa=X&as_q=&spell=1&ved=0ahUKEwjR197myOnSAhVhYZoKHX9jB8YQBQgRKAA)

## Download PHP Desktop sources

Clone git repository.

## Download CEF sources / prebuilt binaries

If you would like to use CEF prebuilt binaries then go to [Spotify Automated CEF Builds](http://opensource.spotify.com/cefbuilds/index.html). You have to download CEF for the same branch and revision that phpdesktop uses. See phpdesktop-chrome57/cef/README.txt or appropriate. Look for CEF version in that file. In our case for phpdesktop-chrome57/ branch it is 3.2987.1596.gc2b4638 as of writing. Choose "Standard Distribution" binaries.

If you would like to build CEF from sources then see  [CEF Branches and building](https://bitbucket.org/chromiumembedded/cef/wiki/BranchesAndBuilding) (external) wiki page.

## Build cefclient and copy CEF files to phpdesktop

The CEF binaries downloaded from Spotify after extracting have the "cef_binary_3.2987.1596.gc2b4638_windows32" directory. From now on we will refer to this directory as "cef_binary/" directory.

1. Install CMake 2.8.12.1 or newer from http://www.cmake.org/ . During installation choose an option to add cmake to user's PATH.
2. Install Ninja from http://martine.github.io/ninja/ . Put ninja.exe in your PATH or copy it to the build/ directory you will be creating in next step.
3. In "cef_binary/" create a "build" directory and enter it
4. Execute `"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\vcvars32.bat"` (with quotes) - this sets environment variables for VS2015 for current session - all further commands need to be executed in current command window
5. Execute
`cmake -G "Ninja" -DCMAKE_BUILD_TYPE=Release -DUSE_SANDBOX=OFF ..`
6. Execute `ninja cefclient`
7. Go to the "cef_binary/build/tests/cefclient/Release/" directory and run cefclient.exe to see if it works fine
8. Create "phpdesktop-chrome57/Release/" directory and copy files and subdirectories from the "cef_binary/Release/" and "cef_binary/Resources/" directories. Exclude ".lib" files. You may also copy cefclient.exe and cefclient.pdb from the "cef_binary/build/cefclient/" directory.
9. Copy "cef_binary/build/libcef_dll_wrapper/libcef_dll_wrapper.lib" and "cef_binary/Release/libcef.lib" to the "phpdesktop-chrome57/lib/Release/" directory.
10. To clean the build directory just delete it. To only clean ninja build and keep cmake files intact type `ninja -t clean cefclient`. If you need DEBUG binaries re-run commands starting from step 6 with `DCMAKE_BUILD_TYPE=Debug` and replace any "Release" directories mentioned with a "Debug" directory.

If you're building with version of CEF different from README.txt (eg. upgrading to a newer CEF) then delete the "phpdesktop-chrome57/cef/include/" directory and copy the "cef_binary/include/" directory (ignore the "capi" subdirectory). Also overwrite "phpdesktop-chrome57/cef/README.txt" file with "cef_binary/README.txt".

## Download PHP binaries

Go to http://windows.php.net/download/ and:
  * For PHP 5.4 download "VC9 x86 Non Thread Safe" zip file
  * For PHP 5.6 download "VC11 x86 Non Thread Safe" zip file

Extract it and put binaries in phpdesktop-chrome47/php/ directory.

If you want to support Windows XP download PHP 5.4 binaries and additionally move all DLL extensions from php/ext/ directory to the root php/ directory. See Issue 34 for why it needs to be done so. You will also have to create/modify php.ini and set extension_dir option:

```
extension_dir=./
```

## Build phpdesktop-chrome project

  1. Go to phpdesktop-chrome47/ directory
  1. Open phpdesktop-chrome.sln file in Visual Studio
  1. Change configuration to Release
  1. Build phpdesktop-chrome project. This will generate Release/phpdesktop-chrome.exe executable.
  1. Run phpdesktop-chrome.exe executable
