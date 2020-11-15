This section is for some more in-depth explanation of the concepts of linear pattern interpolation, and spatial pattern coordinate system mapping.

# Linear Pattern Mapping
A `LinearPattern` is defined with a `resolution` parameter which corresponds to the length of the 1-dimensional axis that the pattern logic applies to, and can be different to the length of the `StripSegments` the pattern is to be mapped to. Think of the `resolution` as the number of 'virtual pixels' that the pattern involves, and then the pattern will be mapped to the 'real pixels' on the LED strip segment using interpolation.

Using a `resolution` higher than the number of LEDs in a strip segment allows for smoother pattern animations. For example, consider a simple pattern of a pulse of light moving along a 1-dimensional axis. The pattern logic will need to keep track of the position of the light pulse, and increment it on every new frame. If the resolution of the pulse position was limited to the number of LEDs on a segment, then the animation won't look like a smooth movement but a jerky jumping from one LED to the next with nothing in-between. Additionally, if the segment was only 20 LEDs long, and you wanted your pattern to run at 50FPS, the pulse would travel the entire length of the segment in 0.4 seconds, which is probably much faster than you would like.

For this same 20-length segment, for a pattern with `resolution` of 60, the interpolation/downsampling process will mean that the first LED of the segment will display the average value of the first 3 'virtual pixels' of the pattern, the second LED will display the average of the next 3, and so on. This means that the LEDs will fade in and out in a smoother fashion as the pulse moves along, instead of instantly flashing on and off. The below diagram attempts to illustrate this situation.

![](https://i.imgur.com/lhgBXrV.png)

 The interpolation process can also handle `resolution` values that are not integer multiples of strip segment lengths. There is a tradeoff between animation smoothness obtained from higher `resolution` values, and increased CPU and memory utilization. For 'discrete' style patterns or those that do not involve movement, you may want to keep `resolution` to a minimum (equal to the length of largest `StripSegment` in use).

# Spatial Pattern Mapping
Spatial Pattern Mappings follow a similar analogy as Linear Patterns, in that there is a 'virtual' 3D space in which a `SpatialPattern` is defined, and a different 'real' 3D coordinate system in which the physical project's LED strip segments exists.


## Project Coordinate System
If you want to use SpatialPatterns, it's up to you to define a coordinate system (origin position and scale) for your project. Say we wanted to add one to the LED arrangement from the tutorial, by putting the origin in the middle and coming up with some appropriate scale so that ends of strip segments will have integer coordinates (just for convenience).

![](https://i.imgur.com/Ve64Nai.png)

Note this project is 2-dimensional so only X and Y coordinates need to be considered. The below coordinates are not exact but a rough approximation.
* Segment 1 (LEDs 0-7) goes from [10,-5] to [10, 5]
* Segment 2 (LEDs 8-21) goes from [8, 7] to [-8, 7]
* Segment 3 (LEDs 22-29) goes from [-10, 5] to [-10, -5]
* Segment 4 (LEDs 30-43) goes from [-8, -7] to [8, -7]

Using `StripSegments` defined in the tutorial, the `SpatialStripSegments` would be defined like:

```
SpatialStripSegment spatial_segment1(segment_1, Point(10, -5), Point(10, 5));
SpatialStripSegment spatial_segment2(segment_2, Point(8, 7), Point(-8, 7));
SpatialStripSegment spatial_segment3(segment_3, Point(-10, 5), Point(-10, -5));
SpatialStripSegment spatial_segment4(segment_4, Point(-8, -7), Point(8, -7));
```

## Mapping and Scaling

As described in [Reference](https://github.com/Finndersen/LEDController/wiki/Reference), `SpatialPattern` has a `resolution` parameter which specifies the scale of the 3D cube the pattern operates in (defaults to 100 which means a 200x200x200 cube centered around the origin). The `SpatialPatternMapping` handles the mapping of this pattern space to the project coordinate system defined above. This is done using two parameters:
- offset: Translation vector to move a project coordinate before scaling. If not specified, is automatically calculated to move the project coordinate system to be centered around the origin
- scale_factors: Scaling vector to apply to a project coordinate after scaling, to map to a corresponding point in pattern space. If not specified, is automatically calculated to scale the project bounds to match the pattern bounds.

