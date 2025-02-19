# Running ROS 2 Nodes

In ROS 2, each node should be run in its own terminal. This allows for better management of the nodes and their communication.

## Step 1: Open a new terminal window for each ROS node you want to run.
Before running the code, navigate to the appropriate directory:
```bash
cd /ssd/repos/seniorDesign/DVEPS-Lite/processor/
```

## Step 2: Source the ROS 2 Installation

Before running any nodes, you need to source the setup file for the installed ROS 2 package. Replace `<your_workspace>` with the path to your workspace where the package is built.

```bash
source <your_workspace>/install/setup.bash
```

## Step 3: Run a ROS node

To run a specific node from your package, use the following command. Replace <package_name> with the name of your package and <node_name> with the name of the node you want to run.
```bash
ros2 run <package_name> <node_name>
```
An example for running this project's camera publish node would be
```bash
ros2 run camera_scan_pkg img_pub_node
```

