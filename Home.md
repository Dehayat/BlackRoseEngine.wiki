# Rose Game Engine
A 2d Game Engine with the following features:
- 2d Sprites and Animation.
	- Animation editor.
- Physics
- Camera.
- Input.
- Logging/Asserts.
- Entities Component System.
	- Entity hierarchy.
	- Disable Entities.
- Levels.
	- Level editor.
- Asset Management.
	- project with levels and asset packages.
	- project asset/package manager.
- Scripting in lua.
- Event system.
	- Entity event.
	- System wide events.
- Combat system
	- hitbox, hurtbox, and factions.
- Reflection.
	- Editor.
	- Serialization.

## Getting Started
The project is setup with a default project and another extra project.
You will need **Visual studio** to run.
The projects in the solution all use vckpg in manifest mode.
So make sure you have vcpkg installed but it should be installed with Visual studio.
You can run any of the following 3 projects:
- [[GameEngine]]
- [[Animator]]
- [[AssetManager]]

## Libraries used:
- entt
- sdl
- ryml
- Dear ImGui
- box2d
- glm
- sol2