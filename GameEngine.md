
![image](https://github.com/Dehayat/BlackRoseEngine/assets/13918671/2f410075-8b9b-4c01-899b-c7ba9ce8252a)

If you are running the game in release or debug mode then ``Game`` class is the entry point of the game engine.

Otherwise it is the ``Editor`` class.

When an instance is created it sets up the [[Base Systems]] and [[Low Level Systems]].

The ``Run`` function is called to start the game it loads the project and asset packages of the project and the default level of the project, then the game loop starts where the systems are updated and then the game is renderer using the [[Render System]].

## Systems

Systems can be created: ``ROSE_CREATESYSTEM(TimeSystem)``

if the system constructor takes parameters: ``ROSE_CREATESYSTEM(PhysicsSystem, 0, -10)``

Systems can be destroyed: ``ROSE_DESTROYSYSTEM(TimeSystem)``

Systems can be accessed: ``ROSE_GETSYSTEM(AssetStore)``
