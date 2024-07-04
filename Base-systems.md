## SdlContainer
Contains Boilerplate code to setup and sdl window.
## FileDialog
Used for Open/Save file dialog.
## ReflectionSystem
The Reflection doesn't need to be updated every frame.
 It's used to get type information and is mostly used for component serialization and in the editor.
 ### Exposing variables
 To use the reflection system first you need to insert the following macro in the desired class:
 `ROSE_EXPOSE_VARS(TName,...)`
The macro creates a type definition class which holds information about  exposed variable.

    #define ROSE_EXPOSE_VARS(TName,...)	public:					   \
							class TName ## Info : public InfoBase{ \
							public:								   \
								TName ## Info(){				   \
									TName data;					   \
									ROSE_REFLECT_LOOP(__VA_ARGS__) \
								}								   \
							};
The information held about each variable is:
- The offset in bytes.
- The type.
- Wether it should be serialized and exposed in the editor.

In this example  name `name` and `id` will be serialized if the default serializer is used, however parentId will not be because it's property is set to `EDITOR`. `name` and `parentId` will show up in the editor if the default component editor is used, while id will not appear.

`ROSE_EXPOSE_VARS(GUIDComponent, (name)(id, InfoProps::SER)(parentId, InfoProps::EDITOR))`

### Accessing type data
To access type data of a type `T` `ROSE_INIT_VARS(T)` must be called before hand.
ROSE_INIT_VARS(T)
`ReflectionSystem::GetInfo<T>();` will return a pointer to `InfoBase` which containes type data about `T`.

- `GetVarNames` will return a vector of exposed variable names.
- `GetProps` will return info about the variable (ie. if it's used in editor or serialization)
- `GetType` will return the Type of the variable
- `GetVar` will return a void pointer to the variable of the supplied object.

### Serialization
It can be useful to have a default serializer because most components are serialized in a similar way and writing manual serilization can be tedious and error prone, so by exposing variables as serializable allows for default serialization.

To use default serializaiton place the macro `ROSE_SER(TYPE)` into the component serialization funciton like so:
    
	void Serialize(ryml::NodeRef node) override
	{
		ROSE_SER(GUIDComponent);
	}
And to use default serilization is similar by placing the macro `ROSE_DESER(TYPE)` after setting the defaults:

   	GUIDComponent(ryml::NodeRef& node)
	{
		this->id = GuidGenerator::New();
		parentId = -1;
		name = "New Entity";
		parent = NoEntity();
		ROSE_DESER(GUIDComponent);
	}
## EntitySystem
The Entity System holds is the point of contact when you want to access or modify and entity. It also owns the Level tree which is a hericichal representation of the entities in a level.

You can do the following:
- `CreateEntity`
- `GetEntity` to get an entity by it's `Guid`
- `GetEntityGuid` to get an entitie's `Guid`
- `EntityExists` to check if an entity is valid
- `DestroyEntity`
- `DestroyAllEntities`
- `EnableEntity`/`DisableEntity`
- `CopyEntity` copies the entity with it's components and complete hierarchy
- `GetComponent`
- `RemoveComponent`
## LevelLoader
- Loads/Unloads level files.
- Uses Yaml to serialize/deserialize the level.
- Level is saved as a list of entities.
- The entities are serialized by hierarchy level to guarantee that child entities are all always loaded after their parent entites.
## AssetStore
The Asset store loads assets through asset packages. It loads 3 different types of assets:
- Textures: Loaded using SDL_IMG into memory.
- Animations: Loads plain text animation file created using the Animator tool and turns it into `Animation` object.
- Scripts: Loads script as plain text to be executed when needed.

`GetAsset` returns an `AssetHandle`. The asset handle holds the asset type and a pointer to the asset. This means that if for example a new package is loaded and an asset is replaced the existing asset handles will not be invalidated but replaced with the new asset.

## ProjectLoader
- Create new project files.
- Loads/Unloads project files.
- Uses Yaml to serialize/deserialize the project.
- When loaded loads all connected package files, and then loads the default level using the Level loader.