cmake_minimum_required(VERSION 3.31)
project(Timestamp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6
    6.9.3
    EXACT
    REQUIRED
    COMPONENTS
        Gui
        Qml
        Quick
)

qt_standard_project_setup(REQUIRES 6.9.3)

qt_add_executable(Timestamp
    WIN32
    main.cpp
)

qt_add_qml_module(Timestamp
    URI Timestamp
    QML_FILES
        Main.qml
)

target_link_libraries(Timestamp
    PRIVATE
        Qt6::Gui
        Qt6::Qml
        Qt6::Quick
)
