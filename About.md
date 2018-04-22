This project is an attempt to make [Darknet](https://github.com/pjreddie/darknet) available to modern Windows OS (tested with 7, 8, and 10 as of 4/21/2018) while sticking as close as possible to the original project.

A secondary goal of this project is to isolate the necessary dependencies to run this port as a standalone executable, as well as to create a dynamically linked library (dll) to aid in development of projects that are powered by Darknet.

It attempts to achieve this by doing the following:
1. Building with MinGW-w64 tools
2. Using a modified, more Windows-friendly Makefile (Go is not supported yet)

(see [How to build](https://github.com/TerenceSperringerJr/darknet/wiki/How-to-build) and [How this project was built originally](https://github.com/TerenceSperringerJr/darknet/wiki/How-this-project-was-built-using-MinGW-w64) for more details)