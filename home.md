# Welcome to the PFF Wiki!

## Introduction

PFF (Procedurally Focused Framework) is a 3D game engine crafted in C/C++, designed with a primary focus on harnessing the potential of procedural generation. This wiki serves as a central hub for documentation, tutorials, and resources to help you make the most out of PFF.

## Table of Contents

- [Getting Started](#getting-started)
- [Dependencies](#dependencies)
- [Usage](#usage)
- [Procedural Generation Unleashed](#procedural-generation-unleashed)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Getting Started
To get started with PFF, follow these simple steps (You need to have the following software preinstalled: ```Git, Python```):

1. Clone the repository using:
   ```
   git clone --branch dev --recursive git@github.com:Mich-Dich/PFF.git
   ```

2. On Windows/Linux execute the setup script (Apple currently not supported)
   ```
   python setup.py
   ```
   This will:
      - Update repo & submoduls.
      - Check Envirement setup.
      - Setup workspace
        - Windows: create a VS 2022 solution.
        - Linux: (still in dev)

For more detailed instructions please visit our [Instalation wiki](https://github.com/Mich-Dich/PFF/wiki/Instalation)

## Usage

The engine always need a project to work with. As the ``` launcher ``` is still under development, it is recomended to start with our [PFF test project](https://github.com/Mich-Dich/PFF_test_project).

You can direcktly start the Project, this will open the editor and then load the project.

Or you can start the engine, but this will ask you everytime witch project to open. Please select the [.pffproj] file of the project you want to use

For detailed instructions and setup guides, refer to the [Getting Started](link-to-getting-started-page) page.

## Dependencies

PFF relies on the following dependencies:

- [premake5](https://premake.github.io/)
- [glfw](https://www.glfw.org/)
- [ImGui](https://github.com/ocornut/imgui)
- [glm](https://github.com/icaven/glm)
- [Vulkan](https://www.lunarg.com/vulkan-sdk/)

Make sure you install Vulkan SDK and update the path in [premake5.lua].

For more information on dependencies and setup, visit the [Dependencies](link-to-dependencies-page) page.

## Procedural Generation Unleashed

Discover the power of procedural generation with PFF. Explore endless possibilities for generating dynamic game worlds, assets, and experiences.

Learn more about procedural generation techniques and systems on the [Procedural Generation Unleashed](link-to-procedural-gen-page) page.

## Roadmap

Stay up-to-date with PFF's development roadmap. Explore upcoming features, enhancements, and focus areas.

Visit the [Roadmap](link-to-roadmap-page) page for more details.

## Contributing

Join our community of contributors and help shape the future of PFF. Whether you're fixing bugs, adding features, or improving documentation, your contributions are welcome.

Learn how to contribute on the [Contributing](link-to-contributing-page) page.

## Acknowledgments

We extend our gratitude to the individuals and projects that have contributed to PFF's development and inspiration.

Check out the [Acknowledgments](link-to-acknowledgments-page) page for acknowledgments and credits.

## License

PFF is open-source under the [Apache License 2.0](LICENSE). Feel free to explore, contribute, and build upon this framework.

Happy coding with PFF! 🚀

---

This layout provides a clear and organized structure for users to navigate through the wiki and access relevant information about the game engine. Each section is linked to its respective page for detailed documentation and resources.