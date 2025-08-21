# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FlappyBirdHorror is a Unity game project using Unity's Universal Render Pipeline (URP). The project appears to be based on a URP template and currently contains minimal custom game code.

## Development Commands

### Unity Editor
- Open project in Unity Editor by opening the root directory
- Build the project using File → Build Settings in Unity Editor
- Run tests through Window → General → Test Runner

### Platform Targets
The project is configured to support:
- Standalone (Windows/Mac/Linux) 
- Android (with Vulkan and OpenGL ES)
- iOS
- tvOS
- WebGL

## Project Structure

### Key Directories
- `Assets/` - Main Unity assets directory
  - `Assets/Scenes/` - Contains SampleScene.unity (main scene)
  - `Assets/Settings/` - URP render pipeline settings and volume profiles
  - `Assets/TutorialInfo/` - Unity template tutorial assets (can be removed)
- `Packages/` - Unity Package Manager dependencies
- `ProjectSettings/` - Unity project configuration
- `Library/` - Unity cache and build artifacts (ignored by version control)

### Architecture & Dependencies

The project uses Unity's Package Manager with these key packages:
- `com.unity.render-pipelines.universal` (17.0.3) - Universal Render Pipeline for graphics
- `com.unity.inputsystem` (1.12.0) - New Unity Input System for player input
- `com.unity.ai.navigation` (2.0.5) - NavMesh and pathfinding
- `com.unity.ugui` (2.0.0) - Unity UI system
- `com.unity.visualscripting` (1.9.5) - Visual scripting graphs
- `com.unity.timeline` (1.8.7) - Timeline and Cinemachine integration

### Current Code Structure
The project currently contains only tutorial/template scripts:
- `Assets/TutorialInfo/Scripts/Readme.cs` - ScriptableObject for tutorial readme
- `Assets/TutorialInfo/Scripts/Editor/ReadmeEditor.cs` - Custom editor for readme display

## Development Workflow

### Adding Game Code
- Create new C# scripts in `Assets/Scripts/` directory (needs to be created)
- Follow Unity's MonoBehaviour pattern for game objects
- Use Unity's new Input System for player controls
- Leverage URP features for rendering effects

### Scene Management
- Main gameplay should be implemented in SampleScene.unity or create new scenes
- Configure scenes in Build Settings for inclusion in builds

### Input System
The project includes Unity's new Input System. Input actions are defined in:
- `Assets/InputSystem_Actions.inputactions`

### Render Pipeline
The project uses URP with mobile and PC render assets:
- Mobile rendering: `Assets/Settings/Mobile_RPAsset.asset`
- PC rendering: `Assets/Settings/PC_RPAsset.asset`

## Platform-Specific Notes

### Android
- Targets Android API 23+ (Android 6.0+)
- Uses IL2CPP scripting backend for better performance
- Configured for both Vulkan and OpenGL ES 3.x graphics APIs

### WebGL
- 32MB initial memory, expandable to 2GB
- Uses Unity's default WebGL template
- Compression and threading settings optimized for web deployment