Put below code in build.gradle file of main Application and sync it.

buildscript {
    repositories {
        mavenCentral()
    }
     dependencies {
         classpath 'com.android.tools.build:gradle:1.0.0'
     }
 }

allprojects {
     repositories {
         mavenCentral()
     }
}
