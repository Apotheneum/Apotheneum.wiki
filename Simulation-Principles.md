There are a few crucial principles to bear in mind when developing large-scale LED animation content via computer simulation.

***

### Intensity

The brightness of physical LED is dramatically more intense than modern computer displays. If a computer display ran at similar intensity, it would be blinding and unusable. Consequently, the levels of contrast experienced when visualizing animation effects on a computer monitor are a fraction of what will be experienced in reality. You can turn your entire computer monitor full-white and comfortably look at it from a short distance, and this will be a fraction of the light you will experience in-person taking in the LED sculpture.

Subtle gradations of intensity that are legible on a computer monitor may not read the same in reality.

***

### Scale

As a consequence of the above, the UI simulation renders LED points *much larger* than they are in reality. If rendered at actual proportional size, the LEDs would only end up using a small number of pixels on screen, and would seem to be very dim. The UI simulation therefore renders points larger than their physical size so that the effects are actually legible on a not-so-bright computer monitor.

Bear this in mind, for shapes and motion to be legible on the real physical sculpture, they generally need to be *larger* than what you can parse from the screen simulation. Detailed images sampled onto the mesh will be very difficult to comprehend in reality, as the gaps between nodes are much bigger than the nodes themselves.

***

### Speed

In physical reality, Apotheneum is 40 feet tall. Your computer monitor is about 1 foot tall. An animation that takes 1 second to move across the sculpture is moving 1ft/sec on your screen. That's less than 1 mile per hour. On the physical sculpture the light will be moving 40ft/sec, which is nearly *30 miles per hour*!

Imagine thousands of vehicle headlights blinking/moving past you at 30 miles per hour from a short viewing distance. This can be stimulating and interesting, but it is rapidly overwhelming. Animated shapes moving at this speed are often impossible to visually parse. Broad shapes will only generally be comprehensible when viewed from a more significant distance with the animation running.

General rule of thumb: animate significantly more slowly than you think you need to. Consider observing the physical playa speed limit of ~5mph! This means an animation should generally take at least 5 seconds or more to develop across the full sculpture.