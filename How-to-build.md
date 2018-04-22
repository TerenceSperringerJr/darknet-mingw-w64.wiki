(Original instructions from https://github.com/pjreddie/darknet/issues/721)

1. get [MinGW-w64](https://sourceforge.net/projects/mingw-w64/)

2. run the installer for the latest working version:

    ![image](https://user-images.githubusercontent.com/5481209/39086609-292a72d0-4562-11e8-9cb2-32af71cda29f.png)

3. in `Makefile` remove `go.o` from build:

    :fire: `#EXECOBJA=captcha.o lsd.o super.o art.o tag.o cifar.o` ~go.o~ `rnn.o segmenter.o regressor.o classifier.o coco.o yolo.o detector.o nightmare.o darknet.o`

    :seedling: `EXECOBJA=captcha.o lsd.o super.o art.o tag.o cifar.o rnn.o segmenter.o regressor.o classifier.o coco.o yolo.o detector.o nightmare.o darknet.o`

4. in `examples/darknet.c` comment out `run_go` references:

    :fire: `/*extern void run_go(int argc, char **argv);*/`

    :fire: `else if (0 == strcmp(argv[1], "go")){
        /*run_go(argc, argv);*/
    }`

5. in `include/darknet.h` add the following header:

    :seedling: `#include <time.h>`

6. open up `Run terminal` under `MinGW - W64 project` from the start menu

7. `cd` to the darknet project directory you just modded

8. enter `mingw32-make`

    b. when it finishes building you can close the terminal window as you won't need it after the next steps

9. copy `libwinpthread-1.dll` to the darknet project root directory from the mingw64 install (should be something like `mingw-w64\x86_64-version-posix-seh-whatever\mingw64\bin`)

10. [shift+right click] in darknet directory to `Open command window here`

    b. You might also want to grab a pretrained weight file and stick it in darknet root directory: https://pjreddie.com/media/files/yolov3.weights

11. run `darknet detect cfg/yolov3.cfg yolov3.weights data/dog.jpg`

12. :tada:

    ![image](https://user-images.githubusercontent.com/5481209/39087315-1ec9c150-456d-11e8-8ea0-65791e1c0882.png)
(see also `predictions.png`)
