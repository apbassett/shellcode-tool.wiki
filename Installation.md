# Installation Instructions

## Step 1: Prerequisites
* You have access to a Linux system that you plan to install on
* You have installed gcc-multilib (sudo apt-get install gcc-multilib)
* You have installed Python 3.

## Step 2: Clone the Repository and Edit Permissions
* Clone the shellcode-tool repository to the directory of your choice
* Ensure that your environment is setup such that shellcode.py will be able to:
  * Execute shell commands with (Subprocess)[https://docs.python.org/3/library/subprocess.html]
  * Read, write, create, and remove files
  * Execute binaries in the current directory