
## PhysicsSystem
The physics system is a wrapper around box2d. It simulates entities with a physicsbody component using a box2d world.
When a physicsbody component is added to an entity the physics system is notified and it adds a physics body representing the component to the world.(unless it has a DisableComponent which means the entity is disabled).

Similiary when a physics body component is destroyed the physics body representing it in the box2d world is removed(if it exists).

Every frame The physics system is updated in the following steps:
1. Copy the transform of every enabled entity with a physicsbody component to their body in box2d world.
2. step the simulation by the delta time.
3. Copy updated position and rotation of every physics body to their respective transform component.

### ContactListener
The contact listener listen to all contact events emitted by the box2d world.
And notifies entities of Entering/Exiting sensors, and sends a global event through the eventbus notify any relevant systems of the contact.

`EventBus::EmitEvent<PhysicsEvent>(contact, begin);`

## TransformSystem
The transform system maintains the transform components validity and updates it when needed.
### Creation
When an transform component is added the tranfrom system calculates its transformation matrix with respect to it hierarchy.
### Changing position/Rotation/Scale
When the local rotation/position/scale is changed the global rotation/position/scale must be updated as well as the matrix and vice versa.
### Changing parents
When the parent of an entity is update, the matrix and local rotation/position/scale must be updated.
## ScriptSystem
The sciprting system use sol3 to run lua scripts.
When a scritp component is added to an entity, each attached script is loaded into a new sol state, then the state is injected with the following functions and class definitions:
- `entity` type: to identify entities
- `EntityEvent` type: holds event information:
	- `name`: event name.
	- `entity`: the entity which recieved the event.
	- `target`: the target of an event used for collision events.
	- `input_key`: key pressed or released, used for input events.
- `vec2`: 2d vector.
	- `x`: x component.
	- `y`: y component.
	- `+`: addition operator.
	- `-`: subtraction operator.
- `get_child(entity,name)`: Gets the direct child and entity with name.
- `move(entity,x,y)` `move(entity,vec2)`: moves an entity's position.
- `face(entity,direction)`: makes and entity face a direction using x scale.
- `disable(entity)`
	`enable(entity)`
	`get_name(entity)`: gets the name of an entity.
	`destroy(entity)`:
	`find(name)`: tries to find an entity with no parent by name.
	`get_position(entity)`: gets the position of an entity.
	`no_entity()`: defines an invalid of non existant entity.

Every Update the following is done:

 1. The setup function is called for each new script if it is found.
 2. The update function is called on each script if found.
 3. All the entities that were requested to be destroyed are destroyed.

## EntityEventSystem
Every frame the events queued for each entity are called (for example input, collision, animation).

If the entity has a script component the event is sent the the attached scripts, otherwise if it has a sendEventsToParent component it will send the event to the parents attached scripts.

## AnimationSystem
## RendererSystem
## InputSystem
## TimeSystem
The time system calculates the delta time between the current and the last frame, to be used in other systems. it limits the delta time to avoid any strange behaviour caused by having too long duration between 2 frames (for example by the physics engine).
## EventBus

## LevelTree
## DisableSystem
