# Overview
This framework consists of a collection of components which can be combined to define flexible pattern logic for your LED project. The main components are:
* **Strip Segments** - Used to define a range of LEDS on a strip as a segment which a `LinearPattern `can be applied to. `SpatialStripSegment` and adds information about where that segment is positioned in 3D space (Used with `SpatialPattern`).
* **Patterns** - Defines logic of an animation pattern, in either one dimension (`LinearPattern`) or 3 dimensions (`SpatialPattern`). 
* **Pattern Mappings** - Maps a Pattern to Strip Segments. There are different types for handling mapping of the different Pattern types to the different Strip Segment types, as well as combining multiple mappings at once.
* **Controller** - Manages a collection of PatternMappings and handles animation execution and updating LEDs.


# Strip Segments

`StripSegment` instances define a range of consecutive LEDS on an LED strip, and handle mapping of the index of an LED on a segment to its absolute ID on the LED strip. Each instance needs to be initialized with parameters:
* `start_offset` - Segment start position on LED strip (0-indexed). 
* `segment_len` - Number of LEDs in segment
* `strip_len` - Total number of LEDs on strip
* `reverse` - Whether or not direction of segment is reversed (segment indexes increase with decreasing strip index) (default=false).

> Note: The total strip length is provided to each StripSegment to allow wrap-around of a segment from the end of the strip back to the start if desired. 

The subtract operator can be used to obtain a reversed version of a `StripSegment` (`start_offset` is set to end position of segment, and `reverse` valule is inverted).

StripSegments used in the same Pattern Mapping ideally should not overlap (each LED on the strip should only be involved in one of the StripSegments used in each Pattern Mapping).

# Spatial Strip Segment
`SpatialStripSegment` is used to provide 3D spatial positioning information to a `StripSegment`, for use with `SpatialPatternMapping` or `LinearToSpatialPatternMapping`. 
It can initialised with a StripSegment and either:
* An array of `Point`s (x,y,z coordinates) which define the positions of each LED in a coordinate system
* A pre-allocated `Point` array and start_pos and end_pos Points which will be used to automatically calculate the positions of all the LEDs in the segment (assuming the segment is straight and LEDs are evenly spaced)

`SpatialStripSegment` has a `getSpatialPosition()` method to return the Point position of a segment LED.

# Patterns
Patterns are implemented as classes which can be initialized with custom parameters to alter their behaviour. Their logic is implemented in the `frameAction()` method which is called at the start of every new frame, and should update the state of the pattern. How this state is stored depends on implementation of the pattern; it could be a simple as a single variable which stores a position, or a full array of CRGB colour values (`LinearStatePattern` helps with this). 

Pattern classes also need to implement the `getPixelValue()` method, which calculates and returns a CRGB value for the pixel at the given location based on the current pattern state. For `LinearStatePattern`, it simply returns the existing value in the CRGB array. 

`LinearPattern`s define logic in terms of position along a 1-dimensional axis (analogous to an LED strip). `SpatialPattern`s define logic in terms of position in a 2D or 3D coordinate system. 

Patterns can be defined without any knowledge of a project's LED strip configuration (how many segments and how many LEDs per segment). They operate in their own virtual pattern space with a configurable resolution, which for a `LinearPattern` is the length of the 1D axis, and for a `SpatialPattern` it is a maximum distance in each coordinate direction (forming a bounding box around the origin). This virtual space is then dynamically mapped to the actual project's LED strip configuration by an appropriate PatternMapper.

Using a `LinearPattern` resolution higher than the the number of LEDS on the segment it will be mapped to allows a smoother appearance for motion-based patterns. See [Mapping Concepts](https://github.com/Finndersen/LEDuino/wiki/Mapping-Concepts) for more details.

# Pattern Mappers
Pattern Mappers handle mapping a virtual pattern space to actual LED strip segments. See [Mapping Concepts](https://github.com/Finndersen/LEDuino/wiki/Mapping-Concepts) for more details.

A `LinearPatternMapper` is used to map a LinearPattern to a number of `StripSegments` (which can be different lengths). It is initialised with:
* A `LinearPattern` object
* An array of `StripSegment`s and the length of the array
* The desired delay between pattern frames (in ms)
* A name for the pattern mapping configuration (can be used to identify the configuration if you want to add some kind of control interface to your project)
* Duration

