# Vulkan Triangle
[![Build Status](https://github.com/hchia93/vulkan-tutorial-triangle/actions/workflows/build.yml/badge.svg)](https://github.com/hchia93/vulkan-tutorial-triangle/actions/workflows/build.yml)
![WIP](https://img.shields.io/badge/Work_in_Progress-ongoing-orange?logo=github&logoColor=white)

This is  **Vulkan** learning project. 

The primary goal is to complete the tutorial [vulkan-tutorial.com](https://vulkan-tutorial.com/Drawing_a_triangle), understand the concepts, and able to render a legendary triangle at the end of the tutorial.

Project setup from tutorial requires `glm`, `glfw` and `VulkanSDK` dependencies and these dependencies are  managed by `vcpkg`.

> **⚠️ Windows-Only Project**
> This project is configured for a **Windows-only** environment.

## Project Structure
```
vulkan-tutorial-triangle/
├── CMakeLists.txt         # CMake build configuration
├── vcpkg.json             # Dependency manifest
├── generate.bat           # Install dependencies and generate solution
├── README.md              # This file
├── src/                   # Source code
│   ├── main.cpp
│   ├── HelloTriangleApplication.cpp
│   ├── HelloTriangleApplication.h
│   └── HTAConfig.h
└── shaders/               # Shader files (if any)
    ├── triangle.vert
    └── triangle.frag
```

## Prerequisites

To build and run this project, external dependencies are required. The `DependencyInstaller.bat` script will install them accordingly.

| Dependency             | Version/Details                                     |
| ---------------------- | --------------------------------------------------- |
| **GLFW3**              | Version 3.4 or higher                               |
| **GLM**                | Version 1.0.1#3 (OpenGL Mathematics)                |
| **Vulkan**             | Latest version available in vcpkg                   |


## Running the Project

### Step 1: Generate Solution

Execute the generator script. This will install dependencies and generate the Visual Studio solution:

```cmd
/generate.bat
```

The solution will be generated in 
```cmd
/generated-vs/
```

### Step 2: Build and Run

Open the generated solution located at:
```cmd
/generated-vs/vulkan-tutorial-triangle.sln
```

> **⚠️ Note:** Ensure the start-up project is `vulkan-tutorial-triangle`


## Learning Resources

- [Vulkan Tutorial](https://vulkan-tutorial.com/)
- [Vulkan Specification](https://www.khronos.org/registry/vulkan/)
- [GLFW Documentation](https://www.glfw.org/documentation.html)
- [GLM Documentation](https://github.com/g-truc/glm)
