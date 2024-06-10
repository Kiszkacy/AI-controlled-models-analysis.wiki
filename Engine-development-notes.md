This page contains essential information and guidelines tailored specifically for developers working on the engine part of our project. Find useful tips, best practices, and instructions on writing efficient and effective code to enhance the development process.

## Folder structure

```
engine/
│
├── src/                                               # source code directory
│   ├── scripts/                                       # directory with modules containing all scripts used by the engine
│   │   └── ...
|   ├── scenes/                                        # directory with all godot scenes
|   │   ├── main.tscn                                  # main project scene
│   │   └── ...
│   └── config.yaml                                    # configuration file with all parameters
│
├── assets/                                            # assets directory
│   └── sprites/                                       # directory containing all textures
│
├── AI-controlled-models-analysis.csproj               # C# project file
├── AI-controlled-models-analysis.sln                  # solution file
├── project.godot                                      # Godot project file
├── README.md                                          # engine setup information
└── ...                                                # other engine related files
```

## Writing tests

#### Creating test file

Tests must be written in a seperate file, preferably next to the file containg the code that is being tested. File must be named in this format: `<ClassName>.Test.cs` to be determined as a test file by the **TestRunner**. Class name must correspond to the name of the file and have _**"Test"**_ suffix e.g. `class <ClassName>Test`. Created class must extend `TestClass` e.g. `class MyClassTest : TestClass<MyClassTest>`.

#### Using Test attributes
Methods inside that class intended as test methods must have the `[Test]` attribute assigned to them. Only these methods will run during testing phase. Additionally, there are two more attributes available: `[TestSlow]` and `[TestUncertain]`. `[TestSlow]` should be used if the test takes a long time to compute, while `[TestUncertain]` is appropriate if the test has undetermined behavior or outcome, possibly resulting in occasional failures (which should be avoided whenever possible). These attributes can replace the `[Test]` attribute and can be used together in one method.

Moreover, there are `[TestAfter]` and `[TestBefore]` attributes, each taking a list of string arguments representing the name of another test classes (without the _**"Test"**_ suffix). These attributes specify that the current test class should run after or before tests from the specified classes are completed. Use these attributes to ensure tests run in a logical order, especially when certain actions should occur before or after others.

#### Additional tips
It's highly recommended to create mock classes within these test files, and if some methods must run in a specific order, they should be defined chronologically from top to bottom in the file. Alternatively, you can create a second test file and use `[TestAfter]` or `[TestBefore]` attributes. Tests should follow the naming convention `<MethodNameBeingTested>_<ExpectedBehavior>`, for example: `SetValue_ShouldReturnCorrectValue`, and they should also adhere to the _**"given, when, then"**_ convention for clear organization and readability.


## Godot editor formatting settings
To ensure file indentation will not be affected by opening project directly in Godot, you should update Godot settings. Find Editor -> Editor Settings -> Text Editor -> Behavior -> Indent and change Type to Spaces.