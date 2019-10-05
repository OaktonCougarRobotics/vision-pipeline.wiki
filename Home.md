Welcome to the vision-pipeline wiki!

This is general documentation on how this was developed.

## Step 1: Compiling OpenCV

Note: Internal C++ Compiler errors means that the BB ran out of memory :(

helpful links:
- https://community.arm.com/developer/tools-software/tools/b/tools-software-ides-blog/posts/arm-cortex-a-processors-and-gcc-command-lines
- http://meseec.ce.rit.edu/551-projects/fall2014/2-2.pdf
- https://www.pyimagesearch.com/2017/10/09/optimizing-opencv-on-the-raspberry-pi/

CMAKE command run:
```
cmake -D CMAKE_BUILD_TYPE=RELEASE -D ENABLE_NEON=ON -D ENABLE_VFPV3=ON -D BUILD_TESTS=OFF -D INSTALL_PYTHON_TESTS=OFF -D OPENCV_ENABLE_NONFREE=ON -D CMAKE_SHARED_LINKER_FLAGS="-latomic" ..
```
## Step 2: Getting camera data
This is the easy step. Copy-pasted from https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html#details and printed out a pixel value for testing

## Step 3: Setting camera settings
Some things need root. Some things don't work in opencv, and need to be run using the command line
Some need to just be CLI, some need to be in both.

I wrote this fancy debug header though
```
#define SET_NO_CAP(STATEMENT) std::cout << "Preforming " << #STATEMENT << std::endl; \
    if(!STATEMENT){ \
      std::cerr << #STATEMENT << " is not supported by the video backend" << std::endl; \
    } \
    std::cout << "Done with " << #STATEMENT << std::endl;  
```

you can test fps by running
```
$ make run | pv -r --line-mode > /dev/null
```
There's a couple things that need to be configured outside of opencv for some reason.

Running on a fresh camera config, with opencv settings applied: (commit 2e65768)
```
Preforming cap.set(cv::CAP_PROP_FRAME_WIDTH,544)
cap.set(cv::CAP_PROP_FRAME_WIDTH,544) is not supported by the video backend
Done with cap.set(cv::CAP_PROP_FRAME_WIDTH,544)
Preforming cap.set(cv::CAP_PROP_FRAME_HEIGHT,960)
Done with cap.set(cv::CAP_PROP_FRAME_HEIGHT,960)
Preforming cap.set(cv::CAP_PROP_FPS,20)
Done with cap.set(cv::CAP_PROP_FPS,20)
Preforming cap.set(cv::VIDEOWRITER_PROP_QUALITY,10)
VIDEOIO ERROR: V4L2: setting property #1 is not supported
Done with cap.set(cv::VIDEOWRITER_PROP_QUALITY,10)
Preforming cap.set(cv::CAP_PROP_CONTRAST,5)
Done with cap.set(cv::CAP_PROP_CONTRAST,5)
Preforming cap.set(cv::CAP_PROP_SHARPNESS,50)
VIDEOIO ERROR: V4L2: setting property #20 is not supported
Done with cap.set(cv::CAP_PROP_SHARPNESS,50)
Preforming cap.set(cv::CAP_PROP_AUTO_EXPOSURE,1)
Done with cap.set(cv::CAP_PROP_AUTO_EXPOSURE,1)
Preforming cap.set(cv::CAP_PROP_EXPOSURE,5)
VIDIOC_S_CTRL: Input/output error
cap.set(cv::CAP_PROP_EXPOSURE,5) is not supported by the video backend
Done with cap.set(cv::CAP_PROP_EXPOSURE,5)
```
After running `./setup_camera.sh`
```
Preforming cap.set(cv::CAP_PROP_FRAME_WIDTH,544)
cap.set(cv::CAP_PROP_FRAME_WIDTH,544) is not supported by the video backend
Done with cap.set(cv::CAP_PROP_FRAME_WIDTH,544)
Preforming cap.set(cv::CAP_PROP_FRAME_HEIGHT,960)
Done with cap.set(cv::CAP_PROP_FRAME_HEIGHT,960)
Preforming cap.set(cv::CAP_PROP_FPS,20)
Done with cap.set(cv::CAP_PROP_FPS,20)
Preforming cap.set(cv::VIDEOWRITER_PROP_QUALITY,10)
VIDEOIO ERROR: V4L2: setting property #1 is not supported
Done with cap.set(cv::VIDEOWRITER_PROP_QUALITY,10)
Preforming cap.set(cv::CAP_PROP_CONTRAST,5)
Done with cap.set(cv::CAP_PROP_CONTRAST,5)
Preforming cap.set(cv::CAP_PROP_SHARPNESS,50)
VIDEOIO ERROR: V4L2: setting property #20 is not supported
Done with cap.set(cv::CAP_PROP_SHARPNESS,50)
Preforming cap.set(cv::CAP_PROP_AUTO_EXPOSURE,1)
Done with cap.set(cv::CAP_PROP_AUTO_EXPOSURE,1)
Preforming cap.set(cv::CAP_PROP_EXPOSURE,5)
Done with cap.set(cv::CAP_PROP_EXPOSURE,5)
```
That fixed the exposure issue and also fixed the framerate issue, even if there's no apparent framerate error.