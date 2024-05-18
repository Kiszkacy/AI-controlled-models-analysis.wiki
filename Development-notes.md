This page offers universally useful tips and information beneficial to all developers involved in our project. For specific guidance tailored to the engine development, refer to the [Engine development notes page](https://github.com/Kiszkacy/AI-controlled-models-analysis/wiki/Engine-development-notes). Likewise, the [Core development notes page](https://github.com/Kiszkacy/AI-controlled-models-analysis/wiki/Core-development-notes) provides targeted insights for core module development.

## IDE support
Feel free to use any text editor for the entire project. However, when working on engine-related tasks, it's recommended to use editors like Visual Studio Code or JetBrains Rider. They offer plugins that ensure seamless integration with Godot.

## Project structure

#### Naming conventions
It's important to follow consistent naming conventions within the project structure. In the **"core"** directory, files and directories should be named using the _**snake_case**_ convention. In the **"engine"** section, files containing code should adhere to the _**PascalCase**_ convention, while other files and directories should follow the _**camelCase**_ convention.

#### Folder structure
```
./
│
├── core/                                              # directory related to the core module
│   ├── src/                                           # source code for the core module
│   │   └── ...
│   ├── README.md                                      # core module setup information
│   ├── requirements.txt                               # list of all necessary libraries
│   └── ...                                            # other configuration files
│
├── engine/                                            # directory related to the engine
│   ├── src/                                           # source code for the engine
│   │   └── ...
│   ├── assets/                                        # textures, models etc
│   │   └── ...
│   ├── AI-controlled-models-analysis.csproj           # C# project file
│   ├── AI-controlled-models-analysis.sln              # solution file
│   ├── project.godot                                  # Godot project file
│   ├── README.md                                      # engine setup information
│   └── ...                                            # other engine related files
│
└── README.md                                          # project setup information
```

For more specific folder structure refer to the [Engine development notes page](https://github.com/Kiszkacy/AI-controlled-models-analysis/wiki/Engine-development-notes) and [Core development notes page](https://github.com/Kiszkacy/AI-controlled-models-analysis/wiki/Core-development-notes).