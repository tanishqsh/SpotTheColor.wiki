
# Welcome To TheLabs Android in 60.

_Note: This is for complete beginners, scratch-android students._

**Pre-requisities: Android Studio 2.0+, Android SDK 4.0 and above.**

Installing Android Studio: [Android Studio Installation](https://developer.android.com/studio/install.html)
Android Studio requires a JDK to be setup on Windows Platform, for MAC, the operating system comes with a pre-installed one. Here are some of the links for understanding how to setup JDK: [For Windows](https://www.youtube.com/watch?v=xWa8Rf9cBps) | [For MacOS](https://www.youtube.com/watch?v=xWa8Rf9cBps).

Read further once you have finished installing Android Studio on your device.

## Open Android Studio

![Open Android Studio For The First Time](https://s27.postimg.org/g3e47ly3n/0.png)

## Configure Your New Project

![Configure](https://s27.postimg.org/ii5zs1ecj/1.png)
* **Application Name:** This will appear in your drawer and everywhere the android application is mentioned. Enter: `SpotTheColor`
* **Company Domain:** It is used to create the package name of your application. Enter: `thelabs.in`.
* **Project Location:** This is where all your files/project structure will be store. Do not alter anything here.
* Click **next**

## Select Form Factors

![Form Factor](https://s27.postimg.org/nfjkd5gbn/2.png)

We are basically developing for only Phones/Tablets above API 15 Honeycomb. So, tick-mark it and uncheck all other platforms and click **next**.

## First Activity

![First Activity](https://s27.postimg.org/lz81v0der/3.png)

We will be starting out with the **Empty Activity**, so select it and click **next**.

## Customising the first activity

![Naming Activity](https://s27.postimg.org/734gqavoj/4.png)

* **Activity Name:** Give your activity a name (this is your java file name). Enter `MainActivity`. 
* **Generate Layout:** Check It to generate XML file for your activity.
* **Layout Name:** Giving a name to XML file. Enter `activity_main`
* **Backwards Compatibility:** Yes.

**Click finish and let the Gradle build your project. Grad a cup of coffee, things are now going to be interesting.**

## MainActivity.java Opens

![MainActivity](https://s27.postimg.org/w5blgvrhf/7.png)

If you have created the same domain, same file name, you can copy paste the exact code down below into your MainActivity.java, replacing all the current code. The explanation will follow.

Find complete code at `MainActivity.java` in the `<> Code` section of this Wiki. Click Here: MainActivity.java.

* [MainActivity.java (Full Code | Copy in your MainActivity.java)](https://github.com/tanishqsh/SpotTheColor/blob/master/MainActivity.java)

This is what it will look like:
![Final MainActivity.java Code](https://s29.postimg.org/58glhkkif/Screen_Shot_2017_01_12_at_9_51_07_PM.png)

### Explanation of the code

Explained in comments.

## activity_main.xml Layout file

![MAINXML](https://s23.postimg.org/ruucyz97v/Screen_Shot_2017_01_12_at_10_07_26_PM.png)

This is the layout of your MainActivity.class. Find the complete Code at activity_main.xml. **Copy & Paste the entire code in your activity_main.xml**.

* [activity_main.xml (Full Code | Copy in your activity_main.xml)](https://github.com/tanishqsh/SpotTheColor/blob/master/activity_main.xml)


This is how your final layout will look like.

![Your Final Layout](https://s27.postimg.org/dknd9t61v/11.png)

### Explanation of Activity & layout

Explained in comments of Java file

## Create a new activity GameActivity

Create a new **Empty Activity** with name: `GameActivity` and layout file as: `activity_game.xml`

![New Activity Create](https://s29.postimg.org/q3jrn8m2f/Screen_Shot_2017_01_12_at_10_14_24_PM.png)
![Enter the same values](https://s29.postimg.org/y7rvrz8hj/Screen_Shot_2017_01_12_at_10_14_58_PM.png)

Enter the same values and **Click Next**.

Find the code for both of them here:
* 1. [GameActivity.java](https://github.com/tanishqsh/SpotTheColor/blob/master/GameActivity.java). 
* 2. [activity_game.xml](https://github.com/tanishqsh/SpotTheColor/blob/master/activity_game.xml)

**Copy the code from these two files exactly in your Android Studio.**


**Final Layout Look Of Game Activity**
[![14.png](https://s27.postimg.org/48wpz444j/image.png)](https://postimg.org/image/p5sy3s25b/)

## You are ready to run your app. 

**Make sure you switch on the developer mode in your phone, connect it with your laptop with USB and switch on USB debugging in developer settings of your phone.**

Game Screen at Run time:

[![16106804_10209242019266729_2121512402_o.png](https://s27.postimg.org/49g2efmoj/16106804_10209242019266729_2121512402_o.png)](https://postimg.org/image/uhr73t6rz/)

Try and understand the code completely.

