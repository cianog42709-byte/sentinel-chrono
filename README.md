plugins {
    id 'com.android.application'
}
android {
    namespace 'com.sentinel.chrono'
    compileSdk 34
    defaultConfig {
        applicationId "com.sentinel.chrono"
        minSdk 26
        targetSdk 34
        versionCode 1
        versionName "4.5"
    }
    buildTypes {
        debug { minifyEnabled false }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
}
