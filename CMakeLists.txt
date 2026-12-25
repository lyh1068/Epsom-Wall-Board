cmake_minimum_required(VERSION 3.16)

# "Trim" the build to main and whatever it depends on. main has no explicit
# REQUIRES, so it sees every component in the build; json (cJSON) is listed
# because nothing else pulls it in, and espcoredump for the crash summary.
set(COMPONENTS main json espcoredump)
# Do not look online for newer component versions on every build. It only prints a
# notice, but a newer release that uses a Kconfig option our pinned versions lack
# makes it fail the build ("Missing required kconfig option after retry").
# dependencies.lock decides the versions; `idf.py update-dependencies` moves them.
set(ENV{IDF_COMPONENT_CHECK_NEW_VERSION} 0)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(epsom_wallboard)
