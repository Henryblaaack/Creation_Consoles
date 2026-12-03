cmake_minimum_required(VERSION 3.19)
project(Creation_Consoler LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets LinguistTools)

qt_standard_project_setup()

qt_add_executable(Creation_Consoler
    WIN32 MACOSX_BUNDLE
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
    main.cpp
    background.png
)

set_target_properties(Creation_Consoler PROPERTIES AUTORCC ON)

target_sources(Creation_Consoler
    PRIVATE
        main_ui.qrc
)

qt_add_translations(
    TARGETS Creation_Consoler
    TS_FILES Creation_Consoler_zh_CN.ts
)

target_link_libraries(Creation_Consoler
    PRIVATE
        Qt::Core
        Qt::Widgets
)

install(TARGETS Creation_Consoler
    BUNDLE DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET Creation_Consoler
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
