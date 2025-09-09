# ProjectTemplate

A modern **C++23** starter template with a **Core + App** architecture.  
It supports both **console applications** and an optional **Qt-based GUI**, with seamless integration for **vcpkg** dependencies.

---

## 📂 Folder Structure

```
ProjectTemplate/
├── CMakeLists.txt        # Top-level build configuration
├── Core/                 # Core library (reusable logic)
│   ├── CMakeLists.txt
│   ├── Include/
│   │   └── core.h
│   └── Source/
│       └── core.cpp
├── App/                  # Application (console or Qt)
│   ├── CMakeLists.txt
│   └── Source/
│       └── main.cpp
├── vcpkg.json            # (Optional) vcpkg dependencies
└── ReadMe.md             # Project documentation
```

---

## ⚙️ Prerequisites

- **CMake 3.24+**  
- **C++23 compatible compiler** (MSVC, GCC, or Clang)  
- Optional: **vcpkg** ([microsoft/vcpkg](https://github.com/microsoft/vcpkg))  
- Optional: **Qt 6** (if building with GUI support)  

---

## 🚀 Build Instructions

### 1. Clone or copy this template
```bash
git clone https://github.com/yourusername/ProjectTemplate.git
cd ProjectTemplate
```

### 2. (Optional) Install dependencies with vcpkg
Edit `vcpkg.json` to declare your dependencies, for example:
```json
{
  "name": "myproject",
  "version-string": "1.0.0",
  "dependencies": [ "fmt" ]
}
```
Then run:
```bash
vcpkg install
```

### 3. Configure the project
```bash
# Default (with Qt enabled if available)
cmake -S . -B build

# Explicitly disable Qt
cmake -S . -B build -DUSE_QT=OFF
```

### 4. Build
```bash
cmake --build build
```

### 5. Run
- On Windows:
  ```
  build\App\App.exe
  ```
- On Linux/macOS:
  ```
  ./build/App/App
  ```

---

## 🛠 Adding Dependencies

1. Add libraries to `vcpkg.json`:
```json
"dependencies": ["fmt", "spdlog"]
```

2. Install them:
```bash
vcpkg install
```

3. Link in `CMakeLists.txt`:
```cmake
find_package(spdlog CONFIG REQUIRED)
target_link_libraries(${APP_NAME} PRIVATE spdlog::spdlog ${CORE_NAME})
```

---

## 🧩 CMake Notes

- `set(PROJECT_NAME MyProject)` → project name  
- `set(CORE_NAME Core)` → reusable library  
- `set(APP_NAME App)` → application target  
- `set(USE_QT ON|OFF)` → toggle Qt GUI support  

Other useful flags:
- `CMAKE_CXX_STANDARD=23` → enforce modern C++  
- `CMAKE_TOOLCHAIN_FILE` → auto-set by `VCPKG_ROOT` if using vcpkg  

---

## 👋 Example Code

### Core (`Core/include/core.h`)
```cpp
#pragma once

namespace core {
    void Hello_World();
}
```

### Core (`Core/source/core.cpp`)
```cpp
#include "core.h"
#include <print>

namespace core {
    void Hello_World() {
        std::println("Hello World!");
    }
}
```

### App (`App/source/main.cpp`)
```cpp
#include "core.h"

int main() {
    Core::Hello_World();
    return 0;
}
```

---

## 📌 Notes

- **Core** → reusable library (independent of GUI)  
- **App** → console or Qt-based front-end  
- Toggle Qt usage via `USE_QT` in the top-level `CMakeLists.txt`  
- Keep source and build files separate for a clean workflow  

---

This template is designed as a **solid starting point** for modern C++ projects, with flexibility for both small console apps and larger GUI-based applications.
