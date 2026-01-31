# STM32 Build & Debug Workflow

## Quick Start Guide

### 1. Build the Project
In the terminal (already in the correct directory):
```powershell
.\build.bat
```

### 2. Debug the Project
1. Make sure your ST-Link is connected to your STM32F446 board
2. Press `Ctrl+Shift+D` to open Run and Debug
3. Choose one of:
   - **Debug STM32 (OpenOCD)** - Recommended if OpenOCD is installed
   - **Debug STM32 (ST-Link GDB Server)** - Uses ST-Link utilities directly
4. Press `F5` or click the green play button

### 3. Common Commands

#### First Time Setup (already done):
```powershell
cmake --preset Debug
```

#### Daily Development:
```powershell
.\build.bat              # Build the project
```

#### Clean Build:
```powershell
cmake --build build/Debug --target clean
.\build.bat
```

## Files Generated
- `build/Debug/*.elf` - Main executable for debugging
- `build/Debug/*.bin` - Binary file for flashing
- `build/Debug/*.map` - Memory map

## Troubleshooting

### Build fails
- Make sure you're in the project directory
- Try running: `cmake --preset Debug` then `.\build.bat`

### Debug doesn't start
- Check ST-Link connection
- Verify OpenOCD or ST-Link GDB Server is running
- Make sure you built first (`.\build.bat`)

### Can't find cmake
- Verify ARM toolchain is in PATH
- Run: `arm-none-eabi-gcc --version` to check

## Workflow Summary
1. **Configure once**: `cmake --preset Debug` (already done)
2. **Build often**: `.\build.bat`
3. **Debug**: Press `F5` in VS Code

That's it!
