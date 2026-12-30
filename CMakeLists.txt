cmake_minimum_required(VERSION 3.22)

project(AetherTune VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG        8.0.4
    GIT_SHALLOW    TRUE
)

FetchContent_MakeAvailable(JUCE)

juce_add_plugin(AetherTune
    COMPANY_NAME                "Aether Audio"
    IS_SYNTH                    FALSE
    NEEDS_MIDI_INPUT            FALSE
    NEEDS_MIDI_OUTPUT           FALSE
    IS_MIDI_EFFECT              FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD     FALSE
    PLUGIN_MANUFACTURER_CODE    Aeth
    PLUGIN_CODE                 Atun
    FORMATS                     VST3
    PRODUCT_NAME                "AetherTune"
    DESCRIPTION                 "Pastel cyber-sigilism automatic vocal pitch corrector"
    VST3_CATEGORIES             "Fx" "Pitch Shift"
)

juce_generate_juce_header(AetherTune)

# Locate Source/ automatically (also works if files were uploaded flat or inside a subfolder)
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Source/PluginProcessor.cpp")
    set(AETHER_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/Source")
elseif(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/PluginProcessor.cpp")
    set(AETHER_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}")
else()
    file(GLOB_RECURSE AETHER_FOUND_PROC "${CMAKE_CURRENT_SOURCE_DIR}/*/PluginProcessor.cpp")
    list(FILTER AETHER_FOUND_PROC EXCLUDE REGEX "/build/")
    list(LENGTH AETHER_FOUND_PROC AETHER_FOUND_COUNT)
    if(AETHER_FOUND_COUNT GREATER 0)
        list(GET AETHER_FOUND_PROC 0 AETHER_PROC_PATH)
        get_filename_component(AETHER_SRC_DIR "${AETHER_PROC_PATH}" DIRECTORY)
    else()
        message(FATAL_ERROR "PluginProcessor.cpp not found. Upload the complete Source/ folder from the ZIP into your GitHub repository.")
    endif()
endif()

message(STATUS "AetherTune source directory: ${AETHER_SRC_DIR}")

target_sources(AetherTune
    PRIVATE
        "${AETHER_SRC_DIR}/PluginProcessor.cpp"
        "${AETHER_SRC_DIR}/PluginEditor.cpp"
)

target_include_directories(AetherTune
    PRIVATE
        "${AETHER_SRC_DIR}"
)

target_compile_definitions(AetherTune
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(AetherTune
    PRIVATE
        juce::juce_audio_utils
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_warning_flags
)
