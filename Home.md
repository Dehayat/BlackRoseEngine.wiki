# Game Engine
 The engine uses the `enTT` library for ECS and this is the core of the engine. The execution of systems is controller by the `BaseGame` class which is inherited by `Game` or `Editor` depending in which mode the game is run. Mostly the game engine is just running the systems in order every frame.

The main reason why I decided to use this design is to standardize the proccesses of the game, so it will be easier to read and debug.

Every system is responsible for creating functionality by reading data data from components, as well getting data from other sources, giving feedback to the player or updating component data.

 The systems are divided into 3 categories:
 - [[Base systems]]: which handle mostly delaing with the operating system.
 - [[Low level systems]]: which are systems for creating features in the game.
 - Gameplay systems: which are systems that directly related to gameplay.
```mermaid
flowchart LR
	subgraph Gameplay Systems
	CombatSystem
	end
	subgraph Low Level Systems
	DisableSystem
	LevelTree
	TimeSystem
	EventBus
	InputSystem
	RendererSystem
	end
	subgraph Low Level Systems
	AnimationSystem
	EntityEventSystem
	ScriptSystem
	TransformSystem
	PhysicsSystem
	end
	subgraph Base Systems
	SdlContainer
	FileDialog
	ReflectionSystem
	EntitySystem
	LevelLoader
	AssetStore
	ProjectLoader
	end
```