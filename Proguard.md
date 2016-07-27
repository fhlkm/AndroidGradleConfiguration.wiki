## In gradle Proguard is used to shrink android app.

     buildTypes {
        debug{
            shrinkResources true
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro','proguard-gson.pro'
        }
        release {
            shrinkResources true
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }

## MinifyEnabled
In order to turn on code shrinking , we have to set **minifyEnabled** true.
And then **shrinkREsources** to turn on to shrink resource. Make sure you apps works before add **shrinkResources**.

## ResConfigs

        defaultConfig {
        resConfigs "en"
        applicationId "common.tpd.android.samsungpay.com.gradlesetting"
        minSdkVersion 22
        targetSdkVersion 24
        versionCode 1
        versionName "1.0"
        manifestPlaceholders =  [launchActivityName: "common.tpd.android.samsungpay.com.demo.MainActivity", launchAppName: "GradleDemo"]
    }
**resConfigs "en"**, can only keep English resource in your project and the others will be removed

## getDefaultProguardFile(‘proguard-android.txt') 
getDefaultProguardFile(‘proguard-android.txt') method gets the default ProGuard settings from the Android SDK tools/proguard/ folder
## 'proguard-gson.pro'
Proguard-gson.pro is a customerd ProGuard rules.

     -keep class sun.misc.Unsafe { *; }

-keep : Specifies classes and class members (fields and methods) to be preserved as entry points to your code

Reference:

[Android](https://developer.android.com/studio/build/shrink-code.html)

[ProGuard](http://proguard.sourceforge.net/#manual/usage.html#keepnames)

