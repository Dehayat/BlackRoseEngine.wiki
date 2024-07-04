The Animator is used to create and modify animations for use in the Engine.

![image](https://github.com/Dehayat/BlackRoseEngine/assets/13918671/7cb9164e-1a81-49f2-b300-4b7cfe3edf94)

To create a new animtion:
1. Press the **Create new Animation File** button.
2. Load a package containing the image you want to use for the animation using the **Load Asset Package** Button.
3. Select an image from the textures list.
4. Double click the selected image in the list, or click the **Set Texture as Sprite Atlas** Button.
5. Set the desired size for each frame of your animation and set it loop to true if you want the animation to loop.
6. Set the duration of each frame and press the **Generate** Button. This should generate frames depending on the size of the selected image.
7. Now you can press the save button and use it in the game after adding it to a package.

### Modifying Frames
You will find a list of frames on the right side of the window here you can modify each frame.
- To remove a frame by pressing the red minus button next to it.
- To change the frame to use another sprite, you can change the first number on the left which represents the offset of the sprite in the atlas.
- To change the duration of a frame change the number on the right which represents the duration of the frame in seconds.

Selecting frames in the timeline will highlight in the frames list.
 
### Events
Animation Events will be sent to the entity that owns the animation component the animation is playing on.
the event **AnimationFinished** will after the animation reaches its end, and if the animation is looping it will repeat every time the animation finishes.
- To Add custom events press the **Add Event** Button. This will add an event to the animation.
- The string on the left of the event is the name of the event that will be called when the animation reaches the event.
- To change the time of the event you can use the slider to adjust when in the animtion the event will be called.
- Pressing the **Align** button will align the event the timeline of the animation preview. 

### More
- The **toggleBackground** button changes the background between dark and light, in case your animation is difficult to see.