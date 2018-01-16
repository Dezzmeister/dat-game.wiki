### **Why are we using Java 10?**
Because it is cool. Also, Java 10 is scheduled to be released in March and our stupid game will not be done by then. By the time it is released, we will already be using it.

# **Using Java 10 in Eclipse**
## **Getting the JDK**
Java releases come in two forms: the JRE and the JDK. The JDK includes the JRE, and more features for developers (for example, the JDK allows you to create Javadocs but the standard JRE does not). Although it is not (officially) a release, Java 10 can be found on http://jdk.java.net/10/.
Visit the website, click "Accept License Agreement," and download the appropriate **JDK** for your OS. If you're on Windows, it should be an exe file; if you're on a Mac, it should be a dmg file. If you see "Windows
tar.gz (sha256) 190 MB", **scroll down because these are the wrong files.**
Download the JDK and install it. **Copy the path you install it to.**
Open cmd and type
*** 
`java -version` 
***
If you see something like "java version 10-ea," you're good. If not, you need to "set the PATH variable." (Google it - you will also need the path you copied earlier).
## **Screwing around with Eclipse**
Open Eclipse, click File, and click Import.

