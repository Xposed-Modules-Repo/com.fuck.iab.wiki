# Building from source

## 1. Build Frida GumJS devkit

```
export ANDROID_NDK_ROOT=/path/to/android/ndk
./build-frida-gum.sh /path/to/frida-gum .
```

## 2. Build Frida scripts

```
cd scripts
npm install
npm run build:all
```

## 3. Build the project

Build the Android project using Android Studio or Gradle.