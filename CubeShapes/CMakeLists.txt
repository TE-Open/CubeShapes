cmake_minimum_required(VERSION 4.0)
project(CubeShapes LANGUAGES C)

add_library(CubeShapes SHARED)

target_compile_features(CubeShapes PRIVATE c_std_17)

target_sources(CubeShapes
	PRIVATE
		src/cubeShapes.c

	PUBLIC
		FILE_SET HEADERS
		FILES
			src/main.h
)

set_target_properties(CubeShapes PROPERTIES PREFIX "")

if(TARGET_WIN)
	target_compile_definitions(CubeShapes PRIVATE BUILD_DLL)
endif()

install(
	TARGETS CubeShapes
	FILE_SET HEADERS
)