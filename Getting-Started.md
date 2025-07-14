# Getting Started

Welcome to Omniforce Engine! This guide will help you get up and running with your first project.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Windows 10/11** - Omniforce currently supports Windows only
- **Vulkan SDK 1.3.280+** - Download from [LunarG](https://www.lunarg.com/vulkan-sdk/)
- **CMake 3.23+** - Download from [cmake.org](https://cmake.org/download/)
- **Python 3.13.1+** - Required for build scripts
- **Git** - For cloning the repository
- **GPU with Mesh Shader Support** - NVIDIA Turing+ or AMD RDNA2+

## Installation

### Option 1: Download Release (Recommended for Beginners)

1. Go to the [Releases](https://github.com/daniilvinn/omniforce-engine/releases) page
2. Download the latest release for Windows
3. Extract the archive to your desired location
4. Run the engine executable

### Option 2: Build from Source

1. **Clone the repository:**
   ```bash
   git clone --recursive https://github.com/daniilvinn/omniforce-engine.git
   cd omniforce-engine
   ```

2. **Run the setup script:**
   ```bash
   cd Scripts
   Setup.bat
   ```

3. **Generate project files:**
   ```bash
   GenerateProjects.bat
   ```

4. **Build the engine:**
   ```bash
   BuildAndInstall.bat
   ```

## Your First Project

### Creating a New Scene

1. Launch the Omniforce Engine
2. In the editor, go to **File → New Scene**
3. Save your scene with a `.omni` extension

### Adding Basic Objects

1. **Create an Entity:**
   - Right-click in the scene hierarchy
   - Select **Create Empty Entity**

2. **Add Components:**
   - Select your entity
   - In the Inspector panel, click **Add Component**
   - Choose from available components (Transform, MeshRenderer, etc.)

3. **Add a Mesh:**
   - Select an entity with a MeshRenderer component
   - Drag and drop a 3D model file (`.fbx`, `.obj`, `.gltf`) into the scene
   - The mesh will be automatically assigned to the entity

### Basic Scripting

1. **Create a Script:**
   - In the Project panel, right-click and select **Create → C# Script**
   - Name your script (e.g., `PlayerController.cs`)

2. **Write Basic Code:**
   ```csharp
   using Omniforce;

   public class PlayerController : Component
   {
       public float speed = 5.0f;
       
       void Update()
       {
           if (Input.IsKeyPressed(Key.W))
           {
               transform.position += Vector3.forward * speed * Time.deltaTime;
           }
       }
   }
   ```

3. **Attach to Entity:**
   - Select an entity in the scene
   - Drag your script from the Project panel to the Inspector
   - The script will be automatically compiled and attached

## Project Structure

```
YourProject/
├── Assets/           # Your game assets
│   ├── Models/       # 3D models
│   ├── Textures/     # Image files
│   ├── Materials/    # Material definitions
│   └── Scripts/      # C# scripts
├── Scenes/           # Scene files (.omni)
├── Settings/         # Project settings
└── Build/           # Compiled output
```

## Next Steps

- **[Tutorials](Tutorials)** - Follow step-by-step tutorials
- **[Core Systems](Core-Systems)** - Learn about engine fundamentals
- **[Scripting System](Scripting-System)** - Dive deeper into C# scripting
- **[Asset Management](Asset-Management)** - Learn to import and manage assets

## Troubleshooting

### Common Issues

**Engine won't start:**
- Ensure Vulkan SDK is properly installed and in PATH
- Check that your GPU supports mesh shaders
- Verify all dependencies are installed

**Build errors:**
- Run `Setup.bat` to ensure all dependencies are installed
- Check that CMake and Python versions meet requirements
- Ensure you have sufficient disk space for the build

**Performance issues:**
- Update your graphics drivers
- Check that your GPU meets minimum requirements
- Reduce scene complexity for testing

For more help, visit the **[Troubleshooting](Troubleshooting)** page or **[Community](Community)** resources. 