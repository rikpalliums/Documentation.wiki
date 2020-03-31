This document will guide you through executing your first transaction on the Violas Blockchain. Before you follow the steps to execute your first transaction, we recommend that you read the following documents to familiarize yourself with the key aspects of the Libra ecosystem and the Violas protocol:

* [Violas Website](violas.io)
* [Violas White Paper](https://violas.io/documents/Violas-WhitePaper-EN.pdf)


You can interact with the blockchain, either through an SDK or through a command-line interface (CLI).

# Violas SDK
This SDK allows any client to communicate with an authenticated Violas node in a straightforward way.
In this section, we will take a look at how to interact through the Linux and Android platforms.
 
<img src="https://i.ibb.co/WyswmzD/SDK-structure.png" width="338">

## Linux Client
We assume the following conditions:
* You are running on a Linux (e.g. Ubuntu 18.04) system.
* You have a stable connection to the internet.
* `git` and `apt` are installed on your system.

### Clone the Violas SDK Demo repository
`git clone https://github.com/palliums/SDKDemo.git`

_**TODO: Provide a valid git**_

### Install Dependencies
`sudo apt install openjdk-11-jre openjfx`

### Run the Demo
`./run_SDK_Demo.sh`

This script export the correct Library Path and runs the _Demo.java_ file in the directory.
If everything goes well, you will see the following result:
_**TODO: show the outprint result**_

Let's break down the execution.