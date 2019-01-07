# **INTRODUCTION**

_**Library_For_You**_ is an Open Source Android library that allows developers to easily get all data from rss news pages, all video on youtube from key-search, and several image processing algorithms.
Besides, We support 133 kinds of screens, help you in multi-screen design from 120dp to 1440dp.
Feel free to use it all you want in your Android apps provided that you cite this project and include the license in your app. Support Sdk Version 16 to lastest.

# **FEATURE**
* Currently supporting data from 6 major Vietnam news sites and 4 international famous news sites: VNExpress, Dan Tri, 24H, Tuoi Tre, Vietnam.net, Stars, The New York Times, Mail Online, HuffPost, WSJ (The Wall Street Journal)
* Only 2 lines of code retrieve all related videos via keywords.
* Make sure the data retrieval speed is the fastest
* Image processing: Dividing the bitmap into a 2-dimensional array, increasing or decreasing the three major RGB colors

# **HOW TO USE**

## _Add to build.gradle:_
allprojects {
        repositories {
            maven { url 'https://jitpack.io' }
        }
    }
dependencies {
        implementation 'com.github.duongtainhan:Library_For_You:1.98'
}