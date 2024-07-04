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


## EntitySystem
## LevelLoader
## AssetStore
## ProjectLoader