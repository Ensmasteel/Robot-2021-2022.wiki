# The Software's code 

## Quick introduction

The software is the heart of the robot project. You can build the most perfect robot in terms of mechanics and electronics, without a good software the robot will not perform as you planned. Worst, it can completely crash and burn your components. So in order to build a correct and performant software, you may follow this wiki guide !

### Warning

As you may see when you'll start coding, a robot software is based on real time and robustness. So it's clearly different from a classic software and uses completely different code notions and habits. 

Furthermore, the code has been written by several person and will be used by other ones, so if you want to participate, be sure that your code is correctly documented and readable ! 

Finally, if you have any question or remarks about the code, do not **hesitate asking someone who set up the part of code your reading!**

You may find below the general principles and advice about coding the robot software. 


# Table of contents

- [Setting up you code environment](#setting-up-your-code-environment)
   - [Why not use Arduino's IDE](#why-not-use-arduino-ide)
   - [Installing a code editor](#installing-a-code-editor)
   - [Setting up PlatformIO](#settting-up-platformio)
   - [Install and use git](#install-and-use-git)
   - [Create your github account](#create-your-github-account)
- [Set up your project repository](#set-up-your-project-repository)
- [Read the already existing code](#read-the-already-existing-code)
- [Coding in C++](#coding-in-c++)
   - [General considerations](#general-consideration)
   - [Good pratices and advice](#good-practices-and-advices)
   - [Documentation](#documentation)
   - [Unit tests](#unit-tests)

# Setting up you code environment

In order to code software for the robot, you have to install a correct component suite to code, debug and compile C++, with correct plug-ins to send the software on microcontrollers like Arduino cards or Rapberry ones. Like most robotics projects, the Ensmasteel bot is set up with Arduino-like cards. Raspberries are good cards but it's not micro-controllers, it is mini computer with embedded operating system (OS) like linux suite (generally Rasbian one). So, in order to set up a robust, smart and fast code, you may use Arduino cards. The main language used to programm and control the robot is C++, one of the most powerful language and lightweight.

To set correctly up your coding environment, please follow this tutorial !

## Why not use Arduino's IDE

To be clear, Arduino **is NOT** a programming language. It is a platform "framework" used to universalise the control of number microchips like the Atmega328 embedded in the Arduino nano, uno, ...). The language behind any Arduino project is the C++, and the arduino layer may be seen as an interface between your operating system and the microchip system. This interface is incarned by the `Arduino.h` library embedded in the Arduino IDE. **BUT** we will see that you may **NOT** use the Arduino IDE. 

In fact the Arduino IDE embeddes number of useful functionnalities like direct compilation and sending operations, but it clearly become a harsh moment when your project comes with **BIG** folders and high number of files (for example the ensmasteel's project code is composed by nearly 30 different files). Furthermore, the IDE in itself is not userfriendly, and lacks a lot of useful functionnalities like autocompletion of code, or embedded unit testing framework. 

So in order to code in an easier wey, we mainly use Visual Studio Code and the PlatformIO plug-in. You can also use CLion powered by JetBrains but the software is not free to use. 

To be instantly clear, Visual Studio Code is not an IDE (integrated development environment). That is to say you cannot just install the software and start directly coding and compiling it. You'll have to correctly set it up and install the correct plug ins to transform it into an IDE.

## Installing a code editor

It is pretty easy to install VSC and platformIO. To install VSC (and not Visual Studio ! Visual studio is an IDE, but really inadapted to arduino projects in addition to being very heavy !). 

First, go to the Visual Studio downloading page and select the good one for your system configuration and download it. 

When you install the software suite, be sure that the PATH box is checked, and follow the first tutorial to see what incredible possibilities this environment offers !

Now you have a correct editor, but you still can't compile and execute directly C++ code. If you want to only code on your PC for tests, you have to get the C/C++ compiler plug-in in VSC, or download a compiler like GCC or mygwin for windows. 

To install plug ins in VSC, go to the extension tab (`ctrl`+`shift`+`x`), search for C/C++ compiler in the research bar and click on `install`. 

## Setting up PlatformIO

In order to correctly compile your code into a programm that your arduino card will understand and execute, you have to install the PlatformIO plug-in. Follow the tutorial for installing C/C++ plug in and search for platformIO instead.

Now you have install the platforIO plusg-in, you have a complete IDE for Arduino projects. Follow the tutorial offered by PlatformIO to familiarize with the environment and the pio project structure. Navigate in the different tabs offered by the plug-in to see the possibilities offered and how to deal with them.

Now that you have a correct code environment, you will have to start coding and participate to the ensmasteel software, and for that you will need git !

## Install and use git

Every Ensmasteel's code and projects are set up with git and GitHub. Git is a little program that you have to install. It provides great version control on code, and possibility to share it easily with other members of the association. Git is often provided within IDEs but not always. To ensure that you have or not git installed on your PC, open a command prompt (tap `cmd` in the windows search bar in windows, right click and select `open in terminal` on linux) and tap `git`+`enter` and see what your machine answer. If git is not recognize as a command, your PC has not git install and you'll have to download and install it. If git is recognize, congrats you have nothing more to do here! 

### Install and use git 

In order to install git, go to the git download page and install the right version for your system. When you have done it, verify git is recognize by your system with calling `git` in the command prompt. When you're sure git is correctly recognized by your system, you are ready to start using it !

To fully understand and see the possibilities offered by git, call `git --help` in your command prompt and read the help within git. For our use, we mainly use only three or four command :

- `git clone <URL of the remote repository>` : this operation will set up your local repository and clone the remote one. In order to use this you'll have to have a GitHub account and be authorized by the Ensmasteel GitHub account to have access to the robot repository. 

- `git init` : this function initialize the folder where you are running git, and set it up as a git repository. Use that function when you want to create a new empty git repository !

- `git pull` : this function download the version of the branch you are currently using, and will show you the changes that git have saved on it. Use this function when someone have made changes on your branch or on the master one to have the complete and correct code 

- `git commit <your commit message written within quotation marks>` : this function enables you to correctly say to git what to send on the branch with a little precision message. Use this function before using the `push` one.

- `git push -m origin <your branch name>` : this function will send your changes on the remote repository in order to share your work with everyone within the project. 

-`git branch <your branch name>` : this function is used to create or change the branch you are working on. 

- `git checkout` : this function will show you on which branch you are currently working, and the status of that branch

- `git status` : this function will show you on which branch you are currently working, what are the files added and the changes you've made since the last commit. 

- `git add <directory or filename>` : add the complete folder or the file named <filename> to the git repository. If you don't do that command, the file will never be synchronized with the remote repository.

Now you have correctly installed VSC, PlatformIO **AND** git, you can create your GitHub account !

## Create your github account

In order to participate to the development process you'll have to sign up on GitHub. When you're registered, ask the Ensmasteel's account administrator to add you as a collaborator to the robot repository, clone the repo on your machine and there you go! After that you can synchronized GitHub and VSC in the VCS tab (VCS = Version Control System), in order to hit git purpose with easier commands directly within VSC !
 
If you don't want to proceed that way, you can download the GitHub desktop application or GitKraken to help you with git !

# Set up your project repository

Now you have git correctly installed on your machine, your accredited as a collaborator to the robot repo on GitHub and you are ready to start coding ! But before you go you'll have to correctly set up your local repository ! 

1. Create an empty folder named as you want 
2. Right click inside of it and select `git bash here`
3. Enter `git clone <URL of the robot repo` and follow the instruction of the prompt
4. (optional) Set up a new branch wih `git branch <your branch name>` and do your first commit with `git commit "First commit !"` 
5. Pull the master branch to have the complete code of the project with `git pull origin master` 
6. Now you are up-to-date !!

When you have done this you are ready to read the existing code and modify it !

# Read the already existing code

Now that you have the existing code on your personal machine, you can start reading it. The source code of the Ennsmasteel bot is divided into packages grouping the main functionnalities together, like the actuators, communication standards, error managers and more. In order to make it easy to read, you can observ that the code is commented and correctly documented on the Internet. The complete documentation of the code and the robot API can be found at this URL : //TODO insert the api doc url

If you encounter any difficulty reading the code or understandinng it, send a message to your mates and they will be happy to help you !

Once you have read and understand the main parts of the code, you will have to start modifying it. In order to herlp you you'll find a little C++ guide just below.


# Coding in C++

The C++ coding language is pretty complex to use and understand at first sight. In order to help you this section is set up for you !

## General considerations

C++ is a compile language and very powerful when well used ! If you have any knowledge in Object Oriented Programmation you may better understand the following explanations. If you have not, here are some tips and notions : 

1. In OOP, code is not witten in functions but in classes. Each classes embeddes a number of variables and functions inside, that cannot be used outside the class or with other instances. For example : 

```
class Manager
{
public:
    Manager(Stream* serControllerStream, HardwareSerial* serDebug = &Serial);
    void Update();
private:
    HardwareSerial* serialDebug;
    Communication comController;
```

In this class declaration, you can see that Manager is the class name, and two important key words : `public :` and `private`. Those two key words define two different scope. Everything that is public can be called outside the class (for example the robot class can call the function update) and everything that is private cannot. For instance, the robot class cannot call the manager's serialDebug variable, but the manager itself can.

## Good pratices and advice

## Documentation

## Unit tests