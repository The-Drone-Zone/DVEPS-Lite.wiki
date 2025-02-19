# Building the Code

## Navigating to the Processor Directory
Before building the code, navigate to the appropriate directory:
```bash
cd <path-to-repository>/processor/
```

## Sourcing ROS 2 Humble
Ensure that you have sourced the ROS 2 Humble installation:
```bash
source /opt/ros/humble/setup.bash
```

## Sourcing the Local Installation
You also need to source the local installation:
```bash
. install/setup.bash
```

## Building the Packages
To build all ROS 2 packages in the workspace, run:
```bash
colcon build
```

To build a specific package, use:
```bash
colcon build --packages-select <package-name>
```
Replace `<package-name>` with the actual name of the package you want to build.

## Notes
- Ensure that all dependencies are installed before building. 
```bash
rosdep install -i --from-path src --rosdistro humble -y
```
- If the build needs to be cleaned in the /processor directoy run
```bash
rm -rf /build /log /install
```

## Running the code
To run the code please see [Running ROS Nodes](https://github.com/The-Drone-Zone/DVEPS-Lite/wiki/Running-Nodes-for-Testing-on--Jetson)

Happy coding!
