# Docker Container
Our system is meant to be run on a Nvidia Jetson Orin Nano.

It is possible to develop code on the Jetson Orin Nano (JON) itself.
However this poses a problem, because there are two main developers on this project we cant both work on the JON at the same time.

One of the main libraries we are using for this project is openCV. 
OpenCV provides CUDA acceleration for NVIDIA Jetson architecture. So naturally, as we are using a Jetson architecture device, we are going to compile OpenCV with this feature enabled.

This is a problem because in order to write and compile OpenCV code with CUDA enabled we need to be working on the JON which has the capability to compile the code. Which brings us back to problem above where we cannot both be working on the JON at the same time.

Our solution to this is to create a Docker container which has a very similar environment to the JON. 
The Docker container currently has the same version of CUDA, cuDNN, the run time development library, and openCV with CUDA enabled as the JON.
This allows us to write code on our laptops and compile it on the container. When enough code updates have been made, we can collectively test together. testing cannot be done in the container because there is no actual GPU hardware to utilize.

The process then follows for development as such:
1. Make code updates and changes
2. Run the docker container and mount the code base to the container
3. Compile the code (ensures that when code is pulled onto the JON it will compile first try) 
4. Update more code and compile as needed.
5. stop container when finished.
***
## Relevant Commands (this image name is specific to our project)
* Building the Docker Image
```bash
docker build -t dshay22/opencv_cuda_for_laptops:v3 -f Dockerfile.jetson .
```
* Run the container with file path mounted (this image/container is specific to our project)
```bash
docker run --rm -it -v /<path to code>/:/workspace dshay22/opencv_cuda_for_laptops:v3 bash
```
* Pull the image (this image is specific to our project)
```bash
docker pull dshay22/opencv_cuda_for_laptops:v3
```

### To see more about building the code visit
[Building the code](https://github.com/The-Drone-Zone/DVEPS-Lite/wiki/Building-The-Code)
