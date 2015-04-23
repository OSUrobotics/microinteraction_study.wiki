# Installation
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

1. Compile

        catkin_make