# Include in your project

Add this snippet to add the cmake pages into your CMake tree.

`if(NOT EXISTS "${CMAKE_BINARY_DIR}/cmakespark/${CMAKESPARK_VERSION}")`
    `message(STATUS "Downloading cmakespark...")`

    `file(DOWNLOAD https://github.com/cmakespark/cmake/releases/download/${CMAKESPARK_VERSION}/cmakespark.zip "${CMAKE_BINARY_DIR}/cmakespark.zip")`
    `file(MAKE_DIRECTORY ${CMAKE_BINARY_DIR}/cmakespark/${CMAKESPARK_VERSION})`
    `execute_process(COMMAND ${CMAKE_COMMAND} -E tar xzf ${CMAKE_BINARY_DIR}/cmakespark.zip`
                    `WORKING_DIRECTORY ${CMAKE_BINARY_DIR}/cmakespark/${CMAKESPARK_VERSION})`
`endif()`
`list(APPEND CMAKE_MODULE_PATH "${CMAKE_BINARY_DIR}/cmakespark/${CMAKESPARK_VERSION}")`

