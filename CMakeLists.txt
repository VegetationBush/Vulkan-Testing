cmake_minimum_required(VERSION 3.24)
project(VulkanLearning)

find_package(SDL3 REQUIRED)
find_package(Vulkan REQUIRED COMPONENTS volk)
find_package(glm REQUIRED)

add_executable(vulkanapp
	"src/main.cpp"
	"src/application.h"
	"src/application.cpp"
	 "src/utils.h"
	 "src/utils.cpp")

target_include_directories(vulkanapp PRIVATE
    C:/Libraries/volk
    C:/Libraries/VulkanMemoryAllocator/include
)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# For MSVC, you often need the 'latest' flag specifically
if(MSVC)
    target_compile_options(vulkanapp PRIVATE /std:c++latest)
endif()

target_link_libraries(vulkanapp PRIVATE
    Vulkan::Vulkan
    Vulkan::volk
    C:/msys64/ucrt64/lib/libshaderc_combined.a
    C:/msys64/ucrt64/lib/libSPIRV-Tools-opt.a
    C:/msys64/ucrt64/lib/libSPIRV-Tools.a
    C:/msys64/ucrt64/lib/libSPIRV.a
    C:/msys64/ucrt64/lib/libglslang.a
    C:/msys64/ucrt64/lib/libglslang-default-resource-limits.a
    SDL3::SDL3
    glm::glm
)