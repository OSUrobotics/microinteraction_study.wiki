# Installation

You need two computers for this study. Perform the installation on both.

1. Create and initialize a catkin workspace

        mkdir -p study_ws/src
        wstool init study_ws/src
        cd study_ws
        catkin_make
        
1. Pull in the rosinstall file

        wstool merge https://raw.githubusercontent.com/OSUrobotics/orst-ros-pkg/master/rosinstalls/microinteraction_study.rosinstall -t src
        
1. Download the packages

        wstool update -t src

1. Install dependencies

        rosdep install --from-paths src -i -y
        sudo apt-get install devilspie2

1. Compile

        catkin_make

# Hardware Setup

1. **Download** [this AR tag](https://raw.githubusercontent.com/OSUrobotics/microinteraction_study/master/MarkerData_0.png). Print it out centered at 100% scale. The black square in the printed tag should measure 12cm per side.

1. **Arrange the two displays** (one TV _tv_ and one projector _proj_, or two projectors), such that _tv_ is at a comfortable viewing position for participants, and _proj_ is projecting to the right of _tv_. Affix the AR tag to the wall so its center is approximately cm to the right of the right edge of _tv_.

1. **Place a webcam** on top of, or near _proj_ so it can see the AR tag, and the entire projectable area of _proj_. 

1. **Gather two computers**. One will run the displays. The other will be used by participants to control a web-based interface for video playback, and to take surveys after each condition.

1. **Plug in** both displays, and the webcam to the display computer. 

1. **Setup the interface computer** somewhere where participants can comfortable sit in front of it while also being able to see both displays. Plug in an external mouse to the interface computer. Also plug in Google Glass to the interface computer in a way that participants can wear Glass while it is plugged in.

