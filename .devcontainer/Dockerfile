FROM ubuntu:22.04

SHELL ["/bin/bash", "-c"]

ENV RCUTILS_COLORIZED_OUTPUT=1
ENV DEBIAN_FRONTEND=noninteractive
ENV ROS_DISTRO=humble

RUN apt update && apt install -y \
    build-essential \
    cmake \
    git \
    curl \
    lsb-release \
    gnupg \
    wget \
    libbullet-dev \
    python3-flake8 \
    python3-pip \
    python3-setuptools

# Install ROS 2 Humble
RUN apt update && \
    apt install -y --no-install-recommends tzdata && \
    ln -fs /usr/share/zoneinfo/Europe/Warsaw /etc/localtime && \
    dpkg-reconfigure -f noninteractive tzdata

RUN curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | apt-key add - && \
    sh -c 'echo "deb http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros2-latest.list' && \
    apt update && apt install -y ros-${ROS_DISTRO}-desktop

RUN apt update && apt install -y \
    python3-colcon-common-extensions \
    python3-rosdep \
    python3-colcon-clean \
    python3-vcstool \
    ros-${ROS_DISTRO}-ament-cmake \
    ros-${ROS_DISTRO}-ament-cmake-auto \
    ros-${ROS_DISTRO}-ament-lint-auto \
    ros-${ROS_DISTRO}-ament-lint-cmake \
    ros-${ROS_DISTRO}-ros-base \
    ros-dev-tools

# Install Gazebo Harmonic - Default Gazebo version in ROS2 Humble is Fortress
RUN curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

RUN apt-get update && apt-get install -y \
    ros-humble-ros-gzharmonic

RUN apt install -y \
    ros-${ROS_DISTRO}-turtle-tf2-py \
    ros-${ROS_DISTRO}-tf2-tools \
    ros-dev-tools \
    libgz-msgs10-dev \
    libgz-transport13-dev

RUN apt-get update && apt-get upgrade -y

# Create developer user with root-like privileges
RUN useradd -m -d /home/developer -s /bin/bash -u 1001 -G sudo developer && \
    echo 'developer:developer' | chpasswd && \
    echo "developer ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/developer && \
    chmod 0440 /etc/sudoers.d/developer
USER developer

# Setup ROS2 workspace
RUN mkdir -p /home/developer/ros2_ws/src 

WORKDIR /home/developer/ros2_ws

