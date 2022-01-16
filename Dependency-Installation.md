## 1. Unix Installation

For OpenFace binaries to work, a few dependencies needs to be installed system-wide. You'll probably need admin priviledge for this.

### 1.1 OpenBLAS

```bash
$ sudo apt-get install libopenblas-dev
```

### 1.2 OpenCV 4.1.0

- Install opencv dependencies

  ```bash
  $ sudo apt-get install git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
  $ sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev
  ```

- Download OpenCV 4.1.0 from https://github.com/opencv/opencv/archive/4.1.0.zip
  
  ```bash
  $ wget https://github.com/opencv/opencv/archive/4.1.0.zip
  ```

- Unzip and create build folder

  ```bash
  $ unzip 4.1.0.zip
  $ cd opencv-4.1.0
  $ mkdir build
  $ cd build
  ```

- Build opencv

  ```bash
  $ sudo cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_TIFF=ON -D WITH_TBB=ON ..
  $ sudo make -j4
  $ sudo make install
  ```

### 1.3 Dlib 19.13

- Download and compile dlib

  ```bash
  $ wget http://dlib.net/files/dlib-19.13.tar.bz2
  $ tar xf dlib-19.13.tar.bz2
  $ cd dlib-19.13
  $ mkdir build
  $ cd build
  $ cmake ..
  $ cmake --build . --config Release
  $ sudo make install
  $ sudo ldconfig;
  ```

### 1.4 Models

Due to the package size limitation on PyPi, large files cannot be shipped with the package. Users need to manually download the files and copy to designated directories. 

- Download the four `.dat` files from [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Model-download#manual-download) or [BaiduYun Drive]()
- Copy the files to this specific folder under MMSA-FET installation directory: `$prefix/lib/pythonX.Y/site-packages/MSA_FET/exts/OpenFace/model/patch_experts`. `$prefix` should be something like `~/anaconda3/envs/env_name` if you're virtual environments, or something like `/usr/local` if you're using the system python environment. 

## 2. Windows Installation (Needs Testing)

Due to the package size limitation on PyPi, large files cannot be shipped with the package. Users need to manually download the files and copy to designated directories. 

For OpenFace to work properly on Windows, four `.dll` files are needed: `openblas.dll`, `opencv_ffmpeg410.dll`, `opencv_ffmpeg410_64.dll` and `opencv_world410.dll`. 

- Download the four `.dll` files from OpenFace [release](https://github.com/TadasBaltrusaitis/OpenFace/releases/tag/OpenFace_2.2.0)(need to locate and extract the four dlls) or [BaiduYun Drive]()
- Copy the files to `$prefix/Lib/site-packages/MSA_FET/exts/OpenFace/model/patch_experts`. The `$prefix` should be something like `~/anaconda3/envs/env_name` if you're virtual environments, or something like `C:/PythonXY` if you're using the system python environment. 

## 3. Python Dependencies

Normally the `pip install` command will handle the python dependency packages. The required packages are listed below for clarity:

- python >= 3.8
- torch >= 1.9.1
- mediapipe >= 0.8.8.1
- opencv-contrib-python >= 4.5.4.58
- transformers >= 4.4.0
- opensmile >= 2.2.0
- librosa >= 0.8.1
- ffmpeg-python >= 0.2.0
- numpy >= 1.20.3
- pandas >= 1.2.5
- tqdm >= 4.62.2