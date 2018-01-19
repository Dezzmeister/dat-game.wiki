### **Why are we using Java 10?**
Because it is cool. Also, Java 10 is scheduled to be released in March and our stupid game will not be done by then. By the time it is released, we will already be using it.

# **Using Java 10 in Eclipse**
## **Getting the JDK**
Java releases come in two forms: the JRE and the JDK. The JDK includes the JRE, and more features for developers (for example, the JDK allows you to create Javadocs but the standard JRE does not). Although it is not (officially) a release, Java 10 can be found on http://jdk.java.net/10/.
Visit the website, click "Accept License Agreement," and download the appropriate **JDK** for your OS. If you're on Windows, it should be an exe file; if you're on a Mac, it should be a dmg file. If you see "Windows
tar.gz (sha256) 190 MB", **scroll down because these are the wrong files.**
Download the JDK and install it. **Copy the path you install it to.**
Open cmd and type
#
`java -version` 
#
If you see something like "java version 10-ea," you're good. If not, you need to "set the PATH variable." (Google it - you will also need the path you copied earlier. Even if you don't need to do this step, keep the copied path because you will need it.)
## **Screwing around with Eclipse**
### Git
#
Open Eclipse, click **File**, and click **Import**.
***
Within the new window that appears, expand **Git** and double-click **Projects from Git**.
***
Double click **Clone URI**.
***
In the new window, paste **https://github.com/Dezzmeister/dat-game.git** into the **URI** field. Click **Next**.
***
Uncheck **master** and click **Next**.
***
In the **Directory** field, enter a local directory without spaces. Example: **C:\git\dat-game** is fine, but **C:\Users\Tree Sap\git\dat-game** is not. Click **Next** twice, then click **Finish**.
#
### configuring some stuff
#
Right click on the project folder, go to **Build Path**, and click **Configure Build Path**. Find the **Libraries** tab and click on **JRE System Library** in **Modulepath**. (If there is no JRE, you will have to click **Modulepath**, **Add Library**, **JRE System Library**, **Next**, and proceed from there.)
Click **Edit**, **Alternate JRE**, and **Installed JREs**. 
***
Click **Add**, then **Next**. In the new window, click **Directory** and navigate to the directory in which you installed the JDK. Click the **jdk-10** folder, and click **Finish** twice.
***
You should be back to the project properties window. Find the **Builders** section and uncheck any builders. If you get a warning message, ignore it. Click **Apply and Close**.
***
Navigate to the folder where the project is located. In the project folder, there will be a file titled **build.bat**. Open the file in Notepad and replace the path with the **path of your project's src folder**. If your project was located at **C:\git\dat-game**, you would replace the path with **C:\git\dat-game\src**. Save and close the file.
***
You should be finished configuring things.
# building and running this project
If you change some code, the project will not reflect your changes until you run **build.bat**, located in the project folder. After you do that, you can run the project in Eclipse. Every time you make a change in the code and you would like to test it, you **MUST** run build.bat before you click **Run** in Eclipse. It is also worth noting that building projects with many large files will be much slower with this setup as opposed to using Eclipse's default incremental **Java Builder**. However, it was disabled because Eclipse does not yet support Java 10 Early Access.
***
**Eclipse will tell you that you have errors if you try to use new Java 10 features. If everything has been set up correctly, you should be able to build and run your code anyway.**
***
If you don't want to have to run the batch file every time you want to test your program, you replace the batch file with:
###
`@echo off`
`cd C:\java\eclipse-workspace\LinegameEditor2`
`java -jar prebuild.jar C:\java\eclipse-workspace\LinegameEditor2\src`
`javac -source 10 -d bin @args.txt`
`exit`
###
(replace the paths of course), then
go to Project->Properties->Builders and add a custom builder that calls the batch file. Then you can just click **Run** and your program will build and run.
