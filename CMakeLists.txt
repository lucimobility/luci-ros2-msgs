# Copyright 2026 LUCI Mobility, Inc.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#    https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# Set min CMAKE version
cmake_minimum_required(VERSION 3.16)
# Project name must match package name in package.xml
project(luci_messages)

# Get ROS2 cmake macros
find_package(ament_cmake REQUIRED)
find_package(std_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

# Set msg files to be converted to .h
set(msg_files
"msg/LuciJoystick.msg"
"msg/LuciZoneScaling.msg"
"msg/LuciJoystickScaling.msg"
"msg/LuciImu.msg"
"msg/LuciEncoders.msg"
"msg/LuciCameraInfo.msg"
)

# Generate the message types
rosidl_generate_interfaces(${PROJECT_NAME}
  ${msg_files}
  DEPENDENCIES std_msgs
)

# Inform packages importing this "library" that the runtime library is needed
ament_export_dependencies(rosidl_default_runtime)
ament_package()
