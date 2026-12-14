cmake_minimum_required(VERSION 3.5)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)

# Update the below line to match the path to the ttn-esp32 library,
# e.g. list(APPEND EXTRA_COMPONENT_DIRS "/Users/me/Documents/ttn-esp32")
# La libreria ttn-esp32 esta en components/, no hace falta EXTRA_COMPONENT_DIRS
#list(APPEND EXTRA_COMPONENT_DIRS "../..")

#add_definitions(-DLMIC_ENABLE_event_logging=1)

project(hello_world)
