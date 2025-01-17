# ``Build and Run the Project Locally

## 1  Navigate to the Root of the Project
First, make sure you're in the root directory of your project, where the CMakeLists.txt file is located.

## 2 Run CMake to Create the Build Directory and Configure the Project
To configure the project and create the build directory, run the following command: 
- `cmake -S . -B build`

## 3 Build the Project
Once the configuration is complete, you can proceed with building the project by running:
- `cmake --build build`

## 4 Run the Executable
After building, you can run the executable with any necessary command-line arguments:
./build/<executible-name> <argument-1> <argument-2> <argument...>

See the testing page for information how how to run our tests.