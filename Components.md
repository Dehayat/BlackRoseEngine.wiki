
## Disable Component
Marks that an entity is disabled.

   	bool selfDisabled; //true if entity is marked as disabled
	bool parentDisabled; // true if parent is disabled (if this is true enabling and disabling an entity are ignore)

## Animation Component
Adds animaiton to an entity with a sprite component

   	std::string animation; //The animation asset name
   	
   	//Not serialized
	float currentAnimationTime;
	int currentFrame;
	float currentFrameTime;
	bool justFinished;
	bool isOver;
	int nextEventIndex;
	std::queue<std::string> eventQueue;

## Sprite Component
Renders an image on screen
- color tints the image.
- layer controls the order entities are renderered in

## Input Component
send input events to an entity.
## Transform Component
holds entity position rotation and scale information.
## Guid Component
holds unique id of an entity and id of parent.
## PhysicsBody Component
Adds entity to physics simulation.
## Camera Component
Defines viewport for game.
- marking as startCamera makes the game start with this camera.
## Script Component
- add custom lua script to the entity.
## SendEventsToParent Component
- sends all events directed at the entity to it's direct parent.
## HitBox Component
- defines that an entity can interact with hitboxes.
## HurtBox Component
- defines that an entity can interact with hurtboxes.