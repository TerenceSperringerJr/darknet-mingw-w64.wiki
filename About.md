This project is an attempt to make darknet available to modern Windows OS while sticking as close as possible to the original project.

A secondary goal of this project is to isolate the necessary dependencies to run this project as a standalone executable, as well as to create a dynamically linked library (dll) to aid in development of projects that are powered by darknet.

It attempts to achieve this by doing the following:
1. Building with MinGW-w64 tools
2. Using a modified, more Windows-friendly Makefile (Go is not supported yet)

(see [How this project was built](https://github.com/TerenceSperringerJr/darknet/wiki/How-this-project-was-built-using-MinGW-w64) for more details)