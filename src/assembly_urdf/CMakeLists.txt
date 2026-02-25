cmake_minimum_required(VERSION 3.8)
project(assembly_urdf)

find_package(ament_cmake REQUIRED)

# Install resource folders (URDF, meshes, launch, config)
install(
  DIRECTORY config launch meshes urdf
  DESTINATION share/${PROJECT_NAME}
)
# This line ensures ROS 2 can find your package in the environment
ament_export_dependencies(ament_cmake)

ament_package()
