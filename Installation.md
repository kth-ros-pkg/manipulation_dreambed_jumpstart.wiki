# Dependencies

## List

In order to run all the manipulation dreambed ROS packages, you'll need to have installed:

* ROS Indigo
* OpenRAVE 0.8.2 (with Python bindings)
* scikit-learn (0.14.1) (Python)
* numpy (1.8.2) (Python)
* numpy-stl (2.2.0) (Python)
* PyYaml (Python)
* tf (Python)
* scipy (Python)
* python-igraph (0.6.5) (Python)
* matplotlib (Python)
* libspatialindex-dev (C library)
* Rtree (Python)


## Binary install from Ubuntu/pip repos

### Basic dependencies
```
sudo apt-get install python-pip \
                     cmake \
                     g++ \
                     git \
                     ipython \
                     python-h5py \
                     qt4-dev-tools
```


### ROS dependencies:
```
sudo apt-get install ros-indigo-socketcan-interface \
                     ros-indigo-libccd \
                     ros-indigo-soem
```


### Libraries:
Through apt-get:
```
sudo apt-get install libassimp-dev \
                     libavcodec-dev \
                     libavformat-dev \
                     libavformat-dev \
                     libboost-all-dev \
                     libboost-date-time-dev \
                     libbullet-dev \
                     libcairo2-dev \
                     libfaac-dev \
                     libglew-dev \
                     libgsm1-dev \
                     libjasper-dev \
                     liblapack-dev \
                     libmpfr-dev \
                     libode-dev \
                     libogg-dev \
                     libpcre3-dev \
                     libpoppler-glib-dev \
                     libqhull-dev \
                     libqt4-dev \
                     libsdl2-dev \
                     libsoqt-dev-common \
                     libsoqt4-dev \
                     libspatialindex-dev \
                     libswscale-dev \
                     libswscale-dev \
                     libtiff5-dev \
                     libvorbis-dev \
                     libx264-dev \
                     libxml2-dev \
                     libxrandr-dev \
                     libxvidcore-dev

sudo apt-get remove python-sympy
```

Via pip:
```
sudo pip install --upgrade pip
sudo pip install sympy==0.7.1       # Motivation: https://github.com/rdiankov/openrave/issues/369

sudo pip install pyyaml \
                 Rtree \
                 numpy \
                 numpy-stl \
                 scipy \
                 python-igraph \
                 matplotlib \
                 tf \
                 scikit-learn
```

You may get the following warning after installing the above packages using pip:

```
/usr/local/lib/python2.7/dist-packages/pip/_vendor/requests/packages/urllib3/util/ssl_.py:318: SNIMissingWarning: An HTTPS request has been made, but the SNI (Subject Name Indication) extension to TLS is not available on this platform. This may cause the server to present an incorrect TLS certificate, which can cause validation failures. You can upgrade to a newer version of Python to solve this. For more information, see https://urllib3.readthedocs.io/en/latest/security.html#snimissingwarning.
  SNIMissingWarning
/usr/local/lib/python2.7/dist-packages/pip/_vendor/requests/packages/urllib3/util/ssl_.py:122: InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from configuring SSL appropriately and may cause certain SSL connections to fail. You can upgrade to a newer version of Python to solve this. For more information, see https://urllib3.readthedocs.io/en/latest/security.html#insecureplatformwarning.
  InsecurePlatformWarning
```

To fix that, upgrade your Python HTTPS client by running:

```
sudo pip install --upgrade ndg-httpsclient 
```

## Depends to be compiled from source

### Create folder for Dreambed depends

```
mkdir dreambed_depends && cd dreambed_depends
echo "export DREAMBED_DEPENDS='$(pwd)'" >> ~/.bashrc
bash
```

### COLLADA Document Object Model (DOM)

```
cd $DREAMBED_DEPENDS
git clone https://github.com/rdiankov/collada-dom.git
cd collada-dom && mkdir build && cd build
cmake ..
make -j4
sudo make install
```

### OpenSceneGraph

```
cd $DREAMBED_DEPENDS
git clone https://github.com/openscenegraph/OpenSceneGraph.git
cd OpenSceneGraph
git checkout OpenSceneGraph-3.4
mkdir build && cd build
cmake .. -DDESIRED_QT_VERSION=4
make -j4
sudo make install
```


### Flexible Collision Library

```
cd $DREAMBED_DEPENDS
git clone https://github.com/flexible-collision-library/fcl.git
cd fcl
git checkout 0.5.0  # use FCL 0.5.0
mkdir build && cd build
cmake ..
make -j4
sudo make install
```


### OpenRave

```
cd $DREAMBED_DEPENDS
git clone https://github.com/rdiankov/openrave.git
cd openrave
git checkout latest_stable
mkdir build && cd build
cmake .. -DOSG_DIR=/usr/local/lib64/
make -j4
sudo make install
echo "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(openrave-config --python-dir)/openravepy/_openravepy_" >> ~/.bashrc
echo "export PYTHONPATH=$PYTHONPATH:$(openrave-config --python-dir)" >> ~/.bashrc
```

If you want to test your installation of OpenRave, run the following commands in a terminal:

```
bash
openrave.py --example graspplanning
```

You should visualize a scene [like this](https://scaron.info/images/openrave/graspplanning.png).


# ROS workspace setup

## Create the Dreambed ROS Workspace
```
mkdir -p dreambed_ws/src
cd dreambed_ws/src/
catkin_init_workspace
cd ..
catkin_make
echo "export DREAMBED_WS='$(pwd)'" >> ~/.bashrc
echo "source $(pwd)/devel/setup.bash" >> ~/.bashrc
bash
```


## Clone the Dreambed ROS packages
```
cd $DREAMBED_WS/src
git clone https://github.com/kth-ros-pkg/hfts_grasp_planner
git clone https://github.com/kth-ros-pkg/manipulation_dreambed.git
git clone https://github.com/kth-ros-pkg/kmr_dream_portfolio.git
# Also copy the kmr_ros_sim package here
```


## Robot model set up

Open the file ```hfts_grasp_planner/models/kwr_robotiq/kwr_robotiq.xml``` and modify the value of the first ```<robot>``` tag so that it points to the robot model you want to use with the dreambed.


## Build everything
```
cd $DREAMBED_WS/
catkin_make -DCMAKE_BUILD_TYPE=Release
```


# Credits

The first part of this guide is greatly inspired by what's presented in Stéphane Caron tutorial [Installing OpenRave on Ubuntu 16.04](https://scaron.info/teaching/installing-openrave-on-ubuntu-16.04.html)