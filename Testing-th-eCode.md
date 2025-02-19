# Running ROS 2 Nodes

In ROS 2, each node should be run in its own terminal. This allows for better management of the nodes and their communication.

## Step 1: Open a Terminal

Open a new terminal window for each ROS node you want to run.

## Step 2: Source the ROS 2 Installation

Before running any nodes, you need to source the setup file for the installed ROS 2 package. Replace `<your_workspace>` with the path to your workspace where the package is built.

```bash
source <your_workspace>/install/setup.bash
