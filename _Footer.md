## ANEXO A

#This script installs rgbdslam_v2 and g2o in /Code #This script can be downloaded individually, as it #does not require rest of the rgbdslam repository. #It will download all required code in the process.

#If you have a fast machine with 4GB RAM or more, increase the #two occurences of -j2 below to parallelize the compilation more

#Prepare System if test ! -d /opt/ros/kinetic; then echo This script assumes ROS kinetic to be installed echo The directory /opt/ros/kinetic was not found exit 1 fi

SUBDIR= /Code 

echo "This script puts all code into ’$SUBDIR’. Edit this script to change the location."echo Press enter to continue, Ctrl-C to cancel read

mkdir -p $SUBDIR source /opt/ros/kinetic/setup.bash 

echo "Removing packages known to conflict (password required for apt-get)"echo sudo apt-get purge ros-kinetic-libg2o libqglviewer-dev

echo Updating ROS dependency database echo rosdep update

echo Install dependences for g2o sudo apt-get install libsuitesparse-dev libeigen3-dev

echo Downloading, building and installing g2o echo G2O_REPO_DIR=$SUBDIR/g2ofork

git clone -b c++03 https://github.com/felixendres/g2o.git $G2OREPODIRmkdir$G2O_REPO_DIR/buildcd DCMAKEINSTALLPREFIX = $G2O_REPO_DIR/install − DG2O_BU ILD_EX AMPLES = OFFnicemake − j2install

echo Preparing catkin workspace for rgbdslam_v2 echo WORKSPACE=$SUBDIR/rgbdslam_cat
p$W ORKSPACE/srccd$W ORKSPACE/srccatkin_init_workspacecatkinmake−C$W ORKSPACEsource$ echo

echo Downloading rgbdslam_v2 echo Get and build rgbdslamv2exportG2ODIR = $G2OREPODIR/installgitclone−bkinetichtt ps : //github.com/ f elixendres/rgbdslam_v2.git$W ORKSPA

#Install missing dependencies rosdep install rgbdslam echo echo Building rgbdslam_v2
echo
nice catkinmake −C$W ORKSPACE − j2


## Anexo B

\<launch> <node name="usbcam”pkg = ”usbcam”type = ”usbcamnode”out put = ”screen>

\<param name="videodevice”value = ”/dev/video0”/ >

\<param name="imagewidth”value = ”640”/ >

\<param name="imageheight”value = ”480”/ >

\<param name="pixel f ormat”value = ”yuyv”/ >

\<param name="camera f rameid”value = ”usbcam”/ >

\<param name="iomethod”value = ”mmap”/ >

\</node>

\<node name="webvideoserver”pkg = ”webvideoserver”type = ”webvideoserver”/ >

\</launch>


## Anexo C

\<launch>

\<node pkg="depthimage_to_laserkinect"name="depthimage_to_laserkinect"type="depthimage_t

\<remap from="image"to="camera/depth/image_raw"/>

\<remap from="scan"to="depth_scan"/>

\<param name="output_frame_id"value="camera_depth_frame"/>

\<param name="range_min"value="0.45"/>

\</node>

\</launch>


## Anexo D

Panels: - Class: rviz/Displays Help Height: 129

Name: Displays Property Tree Widget: Expanded:

/Global Options1

/Status1

/LaserScan1

/PointCloud21

/TF1

/TF1/Frames1 Splitter Ratio: 0.5

Tree Height: 664

Class: rviz/Selection Name: Selection

Class: rviz/Tool Properties Expanded:

/2D Pose Estimate1

/2D Nav Goal1

/Publish Point1 Name: Tool Properties

Splitter Ratio: 0.588679016

Class: rviz/Views Expanded:

/Current View1 Name: Views Splitter Ratio: 0.5

Class: rviz/Time Experimental: false Name: Time SyncMode: 0

SyncSource: PointCloud2 Visualization Manager: Class:

Displays:

Alpha: 0.5

Cell Size: 1 Class: rviz/Grid

Color: 160; 160; 164

Enabled: true Line Style:

Line Width: 0.0299999993 Value: Lines

Name: Grid

Normal Cell Count: 0 Offset:

X: 0

Y: 0

Z: 0

Plane: XY

Plane Cell Count: 10

Reference Frame: <Fixed Frame> Value: true

Alpha: 1

Autocompute Intensity Bounds: true Autocompute Value Bounds:

Max Value: 10

Min Value: -10 Value: true Axis: Z

Channel Name: intensity Class: rviz/LaserScan Color: 255; 255; 255

Color Transformer: Intensity

Decay Time: 0 Enabled: true

Invert Rainbow: false Max Color: 255; 255; 255

Max Intensity: 828

Min Color: 0; 0; 0

Min Intensity: 6 Name: LaserScan

Position Transformer: XYZ Queue Size: 10

Selectable: true Size (Pixels): 3

Size (m): 0.00999999978

Style: Flat Squares Topic: /depthscan Unreliable: false

Use Fixed Frame: true Use rainbow: true Value: true

Alpha: 1

Autocompute Intensity Bounds: true Autocompute Value Bounds:

Max Value: 10

Min Value: -10 Value: true Axis: Z

Channel Name: intensity Class: rviz/PointCloud2 Color: 255; 255; 255

Color Transformer: RGB8 Decay Time: 0

Enabled: true

Invert Rainbow: false

Max Color: 255; 255; 255

Max Intensity: 4096

Min Color: 0; 0; 0

Min Intensity: 0 Name: PointCloud2

Position Transformer: XYZ Queue Size: 10

Selectable: true Size (Pixels): 3

Size (m): 0.00200000009

Style: Flat Squares

Topic: /camera/depthregistered/points

Unreliable: false

Use Fixed Frame: true Use rainbow: true Value: true

Class: rviz/TF Enabled: true Frame Timeout: 15 Frames:

All Enabled: false cameradepth f rame :

Value: false

cameradeptho ptical f rame :

Value: false cameralink : Value: true camerargb f rame :

Value: false

camerargbo ptical f rame : Value: false

Marker Scale: 1 Name: TF

Show Arrows: true Show Axes: true Show Names: true Tree:

cameralink : cameradepth f rame :

cameradeptho ptical f rame : camerargb f rame :

camerargbo ptical f rame : Update Interval: 0 Value: true

Enabled: true Global Options:

Background Color: 48; 48; 48 Fixed Frame: cameralink Frame Rate: 30

Name: root Tools:

Class: rviz/Interact

Hide Inactive Objects: true

Class: rviz/MoveCamera

Class: rviz/Select

Class: rviz/FocusCamera

Class: rviz/Measure

Class: rviz/SetInitialPose Topic: /initialpose

Class: rviz/SetGoal

Topic: /movebasesimple/goal

Class: rviz/PublishPoint Single click: true

Topic: /clickedpoint

Value: true Views:

Current:

Class: rviz/Orbit Distance: 2.52014136 Enable Stereo Rendering:

Stereo Eye Separation: 0.0599999987 Stereo Focal Distance: 1

Swap Stereo Eyes: false Value: false

Focal Point:

X: 0.947542369

Y: -0.00438578241

Z: 0.0163184833

Focal Shape Fixed Size: true Focal Shape Size: 0.0500000007 Invert Z Axis: false

Name: Current View

Near Clip Distance: 0.00999999978 Pitch: 0.709797144

Target Frame: baselink Value: Orbit (rviz) Yaw: 3.15542126

Saved:

Window Geometry: Displays: collapsed: false Height: 1023

Hide Left Dock: false Hide Right Dock: true

QMainWindow State: 000000ff00000000fd00000004000000000000016a0000035afc020000000 00740069006f006e00000001e10000009b0000006700fffffffb0000001e0054006f006f006c002000
90065007302000001ed000001df00000185000000a3fb000000120056006900650077007300200
018500000122fb000000200054006f006f006c002000500072006f0070006500720074006900650
10000017afc000000430000035a000000e300fffffffa000000010100000002fb0000000a0049006d
0000000000000000fb000000100044006900730070006c00610079007301000000000000016a00
06c0065006300740069006f006e00200062007500660066006500720200000138000000aa00000
006500530074006500720065006f02000000e6000000d2000003ee0000030bfb0000000c004b006
1060000030c00000261fb0000000a0049006d00610067006501000001d90000019500000000000
6501000001f6000001a70000000000000000000000010000010f0000032bfc0200000003fb00000
06f00700065007200740069006500730100000041000000780000000000000000fb0000000a005
2b000000b300fffffffb0000001200530065006c0065006300740069006f006e010000025a000000b
490000000a9fc0100000001fb0000000a00560069006500770073030000004e00000080000002e1 fc0100000002fb0000000800540069006d00650100000000000005b90000022300fffffffb0000000 004500000000000000000000004490000035a00000004000000040000000800000008fc0000000
006f006c00730100000000ffffffff0000000000000000

Selection: collapsed: false Time: collapsed: false Tool Properties: collapsed: false Views: collapsed: true Width: 1465

X: 0

Y: 33