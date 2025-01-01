# Installation Guide

Welcome to the **PFF Installation Guide**! This guide will walk you through the setup process for **Windows** and **Linux** systems. Please ensure you meet the prerequisites listed below before starting.

## Required Resources
  The following software is required for PFF:
  - **Git**: For cloning the repository and managing submodules.
  - **Python 3.3+**: For running the setup scripts.

  Installed via the setup script if not already present:
  - **Premake 5**
  - **Vulkan SDK**: (specific versions mentioned below)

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

    1. **Install Python**:
      - Ensure Python 3.3+ is installed and added to your system's PATH environment variable. Verify the installation by running:
        ```bash
  python --version
        ```
      - The setup script will automatically install any missing Python packages required by the engine.

    2. **Install Vulkan SDK**:
      - The setup script validates your Vulkan SDK installation. If the required Vulkan SDK version is missing or incorrect:
        1. The script will prompt you to download and install Vulkan SDK version `1.3.296.0` or newer.
        2. When prompted during installation, ensure the following packages are included:
            - **Vulkan Memory Allocator header**
            - **Volk header, source, and library**
            - **Shader Toolchain Debug Symbols - 64-Bit**

    3. **Install Premake**:
      - The setup script validates the presence of Premake 5.
      - If Premake is not found:
        1. The script will download the correct version (`5.0.0-beta4`) and extract it to the `vendor/premake` directory.
        2. To install manually, download Premake from [Premake Releases](https://github.com/premake/premake-core/releases).
        3. Extract [premake5.exe] to the [`vendor/premake] directory.

    4. **Generate Solution**:
      - Use the setup script to generate a Visual Studio 2022 solution:
      ```bash
  python setup.py
      ```
      - This step uses Premake to create the `.sln` file.

    5. **Register File Associations (Optional)**:
      - During the setup you will be prompted to grant administrator privileges to register a custom icon for the fileformat `.pffproj`       This is entierly optional and can be skipped.

  ### Linux Setup
    1. **Install Required Libraries**:
      - Install X11 libraries, which are mandatory. Use the following command:
      ```bash
  sudo apt install libx11-dev libxrandr-dev libxi-dev libxxf86vm-dev libgl1-mesa-dev
      ```

    2. **Python and Vulkan**:
      - Ensure Python 3.3+ is installed. Check with:
      ```bash
  python3 --version
      ```
      - Verify Vulkan SDK installation:
        - The setup script will attempt to locate Vulkan. If not found or incorrect, follow the script's prompts to download and install Vulkan SDK.

    3. **Add Vulkan SDK to PATH**:
      - If Vulkan SDK is installed but not detected, you must manually add it to your environment. Follow these steps:
        1. Identify the Vulkan SDK directory. For example, it might be something like:
        ```bash
  cd /home/username/VulkanSDK/1.3.296.0
        ```
        2. Open your shell configuration file to add the Vulkan SDK to your PATH. Depending on your shell:
          - For **bash**:
          ```bash
  nano ~/.bashrc
          ```
          - For **zsh**:
          ```bash
  nano ~/.zshrc
          ```
        3. Add the following lines to the end of the file:
        ```bash
  source setup-env.sh
        ```
        4. Apply the changes:
          ```bash
  source ~/.bashrc
          ```
          Or for `zsh`:
          ```bash
  source ~/.zshrc
          ```

        5. Verify the configuration:
        ```bash
  echo $VULKAN_SDK
        ```
      This should output the Vulkan SDK path.

    4. **Premake**:
      - Premake-5 will be installed and configured automatically by the script. If the automatic instlation fails, try manualy downloading & extrakting it to the engine root directory.

    5. **Build Workspace**:
      - The setup script generates Makefiles using Premake.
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
