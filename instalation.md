# Installation Guide

Welcome to the **PFF Installation Guide**! This guide will walk you through the setup process for **Windows** and **Linux** systems. Please ensure you meet the prerequisites listed below before starting.

## Required Resources
Before proceeding, ensure the following are installed on your system:
- **Git**: For cloning the repository and managing submodules.
- **Python 3.3+**: For running the setup scripts.
- **Premake 5** (Windows and Linux): Installed via the setup script if not already present.
- **Vulkan SDK**: Required for Vulkan support (specific versions mentioned below).

### Additional Requirements for Linux
- **X11 Libraries**: Install using your distribution's package manager. For example:
  ```bash
  sudo apt-get install libx11-dev libxrandr-dev libxi-dev libxxf86vm-dev libgl1-mesa-dev
  ```

## Installation Steps

### 1. Clone the Repository
Use the following command to clone the repository along with its submodules:
```bash
git clone --branch dev --recursive git@github.com:Mich-Dich/PFF.git
```

### 2. Run the Setup Script

#### Windows/Linux
Run the provided setup script to configure the environment:
```bash
python setup.py
```

This script performs the following tasks:
- **Updates Repository & Submodules**: Ensures the latest code and dependencies are fetched.
- **Validates Dependencies**:
  - Checks Python version and required packages (e.g., `requests`).
  - Verifies Vulkan SDK installation.
  - Installs and validates Premake 5.
- **Sets Up Workspace**:
  - **Windows**: Generates a Visual Studio 2022 solution.
  - **Linux**: (In development).

## Platform-Specific Instructions

### Windows Setup
1. **Python**:
   - Ensure Python 3.3+ is installed.
   - Run `python --version` to confirm.
   - The script will install missing Python packages automatically.
2. **Vulkan SDK**:
   - The setup script will validate Vulkan installation.
   - If required, it will download and guide you through the installation process.
   - Don't forget to add Vulkan to your system's PATH environment variable.
3. **Premake**:
   - Premake 5 will be downloaded and extracted to `vendor/premake` if not found.
4. **Generate Solution**:
   - The script will generate a Visual Studio 2022 solution using Premake.

### Linux Setup
1. **Install Required Libraries**:
   - X11 and OpenGL libraries are mandatory. Install using:
     ```bash
     sudo apt-get install libx11-dev libxrandr-dev libxi-dev libxxf86vm-dev libgl1-mesa-dev
     ```
2. **Python and Vulkan**:
   - Ensure Python 3.3+ and Vulkan SDK are installed.
   - The script will guide you if Vulkan SDK is missing or incompatible.
3. **Premake**:
   - Premake 5 will be installed and configured automatically.
4. **Build Workspace**:
   - The script generates Makefiles using Premake.
   - Compile the engine using:
     ```bash
     make
     ```

## Troubleshooting
- **Dependency Errors**: If the setup script reports missing dependencies:
  - Install the required software manually.
  - Re-run the script after installation.
- **Linux Vulkan Issues**:
  - Check if the Vulkan SDK is installed and added to the PATH.
  - Verify the Vulkan debug libraries exist in the SDK directory.
- **Premake Issues**:
  - Ensure the Premake executable is present in `vendor/premake`.

For more information and advanced usage, please refer to the [[GitHub Wiki](https://github.com/Mich-Dich/PFF/wiki)](https://github.com/Mich-Dich/PFF/wiki).
