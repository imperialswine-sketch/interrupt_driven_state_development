# STM32 Interrupt-Driven State Machine - Setup Guide

## Prerequisites

### Required Tools
- **VS Code** with the following extensions:
  - C/C++ (ms-vscode.cpptools)
  - CMake Tools (ms-vscode.cmake-tools)
  - Cortex-Debug (marus25.cortex-debug)
  - STM32 Cube Extension

- **CMake** (3.20 or later)
- **Ninja** build system
- **GNU Tools for STM32** - ARM GCC toolchain
- **STM32CubeIDE** (for cube-cmake and clangd tools)
- **ST-Link tools** or **OpenOCD** (for debugging)

### Environment Variables
Set the following environment variable on your system:
```
CUBE_BUNDLE_PATH=<path-to-cube-bundle>
```

Example on Windows:
```
CUBE_BUNDLE_PATH=C:\Users\<YourUsername>\AppData\Local\STM32CubeIDE
```

Or if using OpenOCD:
```
OPENOCD_PATH=<path-to-openocd-bin>
```

## Project Configuration

### Device Settings
The project is configured for **STM32F446RE** (Cortex-M4). To port to another STM32:

1. **Update CMakePresets.json**:
   ```json
   "CMSIS_Dname": "STM32F446RET6",  // Change to your device
   "CMSIS_Dcore": "Cortex-M4",      // Change to your core
   "CMSIS_Dfpu": "SP_FPU",          // Adjust if no FPU
   ```

2. **Update launch.json debug configs**:
   - Change `"device": "STM32F446RE"` in both configurations
   - For OpenOCD: Update `"target/stm32f4x.cfg"` to appropriate target file (f1x, f3x, f7x, h7x, etc.)

3. **Update linker script** (if needed):
   - Replace `stm32f446xe_flash.ld` with your device's linker script

4. **Update CMakeLists.txt**:
   - Verify source files and include directories match your project structure

## Building the Project

### Using VS Code
1. Open the project folder in VS Code
2. Run the default build task: **Ctrl+Shift+B** (or select "CMake: Build (Debug)")
3. Build artifacts will appear in `build/Debug/`

### Using Command Line
```powershell
# Configure
.\configure.bat

# Build
.\build.bat

# Clean
cmake --build build/Debug --target clean
```

## Debugging

### VS Code with Cortex-Debug
1. Connect your STM32 board via ST-Link debugger
2. Select debug configuration: "Debug STM32 (ST-Link GDB Server)"
3. Press **F5** or click Debug → Start Debugging
4. **Register Viewing**:
   - Core registers appear in Debug sidebar → CORTEX REGISTERS
   - Peripheral registers appear in Debug sidebar → CORTEX PERIPHERALS (organized by peripheral type)
   - SVD file (STM32F446.svd) provides detailed register descriptions

### ST-Link Utility (Recommended Companion Tool)
For superior register and peripheral visualization alongside VS Code:

1. **Download ST-Link Utility**:
   - Go to: https://www.st.com/en/development-tools/stsw-link004.html
   - Download and install (Windows only)

2. **Use with VS Code**:
   - Start debugging in VS Code (**F5**)
   - Launch ST-Link Utility separately
   - ST-Link Utility connects to same debugger session
   - Provides professional register viewer with:
     - Organized peripheral groups (GPIO, UART, SPI, etc.)
     - Bit-level register inspection
     - Memory viewer
     - Real-time register value updates

3. **Tips**:
   - Open ST-Link Utility after debugging starts in VS Code
   - Both tools share the same ST-Link connection
   - Use VS Code for code stepping/breakpoints
   - Use ST-Link Utility for detailed register inspection

### OpenOCD (Alternative)
1. Ensure OpenOCD is installed and in system PATH
2. Select debug configuration: "Debug STM32 (OpenOCD)"
3. Press **F5** to start debugging

## Troubleshooting

### Build Fails with "cube-cmake not found"
- Install STM32CubeIDE or verify `cmake.cmakePath` in settings.json points to correct location
- Or install cmake via package manager

### Debug "Unable to find executable file"
- Ensure project built successfully: `.\build.bat`
- Verify executable path in launch.json matches build output location

### Clang-D not finding includes
- Set `CUBE_BUNDLE_PATH` environment variable
- Rebuild C++ IntelliSense: **Ctrl+Shift+P** → "C/C++: Rescan Solutions"

### ST-Link not detected
- Install ST-Link drivers from ST website
- Check USB cable connection and port in Windows Device Manager
- Try OpenOCD as alternative debugger

## Project Structure

```
.
├── CMakeLists.txt           # Main CMake build configuration
├── CMakePresets.json        # Build presets (Debug/Release)
├── configure.bat            # Configuration script
├── build.bat                # Build script
├── stm32f446xe_flash.ld     # Linker script
├── cmake/
│   ├── gnu-tools-for-stm32.cmake  # ARM GCC toolchain configuration
│   └── vscode_generated.cmake      # VS Code integration
├── Inc/                     # Header files
├── Src/                     # Source files
└── .vscode/
    ├── settings.json        # VS Code settings
    ├── launch.json          # Debug configurations
    ├── tasks.json           # Build tasks
    └── c_cpp_properties.json # C/C++ IntelliSense
```

## Notes

- All paths use workspace-relative references for portability
- The toolchain path is configurable via environment variables
- Build configuration uses CMake presets for consistency
