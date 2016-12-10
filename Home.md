# ROS workshop (11.12.2016)

## What is ROS and why do we need it?

## Installation

ROS is native Linux, so you need to have one, to use it. Just for evaluation, you can use virtual machine with Linux (preferably from Ubuntu family). For now, there is no realiable Windows support.

### xBuntu systems (Linux hosts)

Sice ROS can be installed with _apt_ tool, it is pretty simple, to handle installation process. 
The process itself is described [here](http://wiki.ros.org/kinetic/Installation/Ubuntu), and consists of two steps:
1. Add ROS to sources lists.
2. Install packages.

For desktop installation, it is a good choice to install package desktop-full (_ros-kinetic-desktop-full_) and not to bother if any of major packages is installed or not.

### Virtual Machine

For sake of simplicity, we are using virtual machines during workshop: Ubuntu 16.04 LTS. This setup is absolutely fine for us.

## How to write my ROS application?

### Preface

From our point of view, the most important features, which are brought by ROS are:

1. Interprocess communication
2. Realiable logging 

### 1. Workspace
Workspace is a sandbox for ROS applications. More or less, might be seen as "Solution" in the meaning of Visual Studio concept, where projects are embedded inside solution.

[Read more...](workspace.md)

### 2. Package
[Read more...](package.md)
### 3. Nodes
[Read more...](nodes.md)
### 4. Topics
[Read more...](topics.md)
### 5. Running
[Read more...](running.md)
### 6. Debugging
[Read more...](debugging.md)
### 7. System tools
[Read more...](system_tools.md)
