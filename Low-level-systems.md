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
## EntityEventSystem
## AnimationSystem
## RendererSystem
## InputSystem
## TimeSystem
## EventBus
## LevelTree
## DisableSystem
