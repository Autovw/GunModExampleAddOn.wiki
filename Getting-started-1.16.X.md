## About
This tutorial will cover how to create an add-on for MrCrayfish's Gun Mod using [Autovw's template](https://github.com/Autovw/GunModExampleAddOn). \
It is recommended to have at least some experience in Java or Minecraft modding. This is *not* a Java tutorial. \
I will be using IntelliJ IDEA in this tutorial, but use whatever you like.

## Requirements
* [GitHub account](https://www.github.com/join)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/download) or [Eclipse IDE](https://www.eclipse.org/downloads/).
* Java Development Kit 8 (JDK8) \
  *Choose a download source below*
  * [AdoptOpenJDK](https://adoptopenjdk.net/?variant=openjdk8&jvmVariant=hotspot)
  * [Adoptium](https://adoptium.net/?variant=openjdk8&jvmVariant=hotspot)
  * [Oracle](https://www.oracle.com/java/technologies/downloads/#java8)
* [Blockbench](https://www.blockbench.net) *(Used to create models)* \
*Note: Blockbench is also available as web-version, but downloading it is recommended.*
* [Git](https://git-scm.com/downloads) \
*Help, what's git? Git is a version control system that makes working on and contributing to open-source projects a million times easier.* 

## Create a repository

Make sure you are logged in to GitHub and go to the [GunModExampleAddOn repository](https://github.com/Autovw/GunModExampleAddOn). \
Click on the green button that says 'Use this template', follow the steps, and create the repository.

## Clone the repository locally

**Clone manually using the Git command-line** \
Go to the directory where you want to have the cloned repository and open Git Bash there and enter the command below:
```
git clone https://www.github.com/your-username/repository-name.git
```

**Clone using Git / [GitHub Desktop](https://desktop.github.com)** \
File > Clone repository > select the repository > Clone.

**Clone using Git / IntelliJ IDEA** \
File > New > Project from Version Control... > *enter your repository URL* > Clone.

## Importing the project into your IDE

**IntelliJ IDEA** \
Go into the repository folder and press right-click and select 'Open as IntelliJ IDEA Project'. \
Or... \
Open IntelliJ IDEA: File > Open... > *navigate to the folder* > OK.

Make sure to press 'Trust project' when the pop-up 'Trust Gradle project' comes up.

**Eclipse** \
Open Eclipse: Import... > General / Existing Projects into Workspace > Next > *navigate to the folder* > Finish. \
Or... \
Open Eclipse: File > New... > Project > General / Project > *follow the steps* > right-click on the new project and choose: 'Import > General > File System...' > *navigate to the folder* > Finish. \
~~If that doesn't work then just switch to IntelliJ IDEA.~~

Do whatever Eclipse wants you to do to import a Gradle project.

## Importing the Gradle project

This process should start automatically depending on which IDE you are using. \
Depending on your internet connection this should only take up to a couple of minutes.

### Done? [Move on to the next page](https://github.com/Autovw/GunModExampleAddOn/wiki/Creating-your-own-add-on)!
