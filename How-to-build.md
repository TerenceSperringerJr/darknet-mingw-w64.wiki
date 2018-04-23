1. get [MinGW-w64](https://sourceforge.net/projects/mingw-w64/)

2. run the installer for the latest working version:

    ![image](https://user-images.githubusercontent.com/5481209/39086609-292a72d0-4562-11e8-9cb2-32af71cda29f.png)

3. open up `Run terminal` under `MinGW - W64 project` from the start menu

4. `cd` to the darknet project

    b. :point_right: overwrite the preinstalled version of `libwinpthread-1.dll` in the darknet\mingw_w64_dlls directory by copying from the MinGW-w64 install (should be somewhere like `mingw-w64\x86_64-version-posix-seh-whatever\mingw64\bin`)

5. *enter [`mingw32-make`](https://github.com/TerenceSperringerJr/darknet-mingw-w64/wiki/How-to-build#optional)

    b. :door: when it finishes building you can close the terminal window as you won't need it after the next steps

6. [shift+right click] in darknet\executables directory to `Open command window here`

    b. :arrow_down: You might also want to grab a pretrained weight file and stick it in the darknet\executables directory: https://pjreddie.com/media/files/yolov3.weights

11. run `darknet detect cfg/yolov3.cfg yolov3.weights data/dog.jpg`

12. :tada:

    ![image](https://user-images.githubusercontent.com/5481209/39087315-1ec9c150-456d-11e8-8ea0-65791e1c0882.png)
(also check for `predictions.png`)


***
### Optional ###
:scroll: If you get sick of typing out `mingw32-make` instead of just `make`, try doing this [sidequest](https://github.com/TerenceSperringerJr/darknet-mingw-w64/wiki/How-to-invoke-'mingw32-make'-with-just-'make')