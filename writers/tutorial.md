This page will explain to you how to create your own story, step-by-step.

This page is intended as a tutorial, not as documentation. When new concepts are introduced, we will link to the relevant page for in-depth learning. This page is intended for non-programmers.

# Basic architecture

This section will explain to you how you should setup your folder for it to be recognized as a Story.

A story contains Chapters, which themselves contain Stages. A Chapter is nothing more than a folder than contains multiple Stages and a special settings file.

# What is VNScript?

VNScript is a simplified language that is used to create stories. Don't run away! I swear, it's simple. VNScript is composed of three parts:
 - a **header**
 - some **commands**
 - every command can have **parameters**

Let's begin with the header. Here is the example of the header of a Stage:

    STAGE|1|Prologue

It's made of up to 3 parts:
 - the file type in uppercase; here, a Stage.
 - the version of VNScript; here 1,
 - the name; here, Prologue.

Why do we use this? The file type must be provided because VNScript doesn't use the same commands everywhere. The version is provided to check that the program can open the file (if we change VNScript, the API will tell you that you need to upgrade, instead of telling you that your whole file is written badly!).

In the case of a Stage, the file in which you will write it will probably be called `prologue.txt`. But imagine if the game tells the player the current stage is `prologue.txt`! That would be ugly and un-professional. That is why you must provide a name. Even though, when writing, you will always refer to this stage as `prologue.txt`, the game will display the name you chose. An other good thing, if you decide the change the name of the Stage, you can change it there instead of changing it everywhere in the save file!

# Chapters

Location: `chapters/`

A Chapter is composed of:
 - One or more stage file
 - A `settings.txt` file

Let's first learn how to use the `settings.txt` file. Here I will only present what is mandatory in this file, but you can 

# Stages

This section will cover globally the VNScript language. Don't worry, it's made so that you should be able to understand it in around 15 minutes. We will introduce you to the basic commands, but others exist. To check them out, see the VNScript Documentation page. You can also refer to that page when you forgot what certain options do.

# Simple resources

## Images

# Actors

## Creating an Actor

## Using Emotions

# Advanced Story settings
