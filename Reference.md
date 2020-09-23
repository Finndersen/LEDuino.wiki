# Overview
This framework consists of a collection of components which help define flexible pattern logic for your LED project. The main components are:
* Strip Segments- Used to define a range of LEDS on a strip as a segment which a `LinearPattern `can be applied to. `SpatialStripSegment` and adds information about where that segment is positioned in 3D space (Used with `SpatialPattern`).
* Patterns - Defines logic of an animation pattern, in either one dimension (`LinearPattern`) or 3 dimensions (`SpatialPattern`). 
* Pattern Mappings - Maps a Pattern to a range of LEDs. There are 1-dimensional (`LinearPattern `to `StripSegments`) and 3-dimensional (`SpatialPattern `to `SpatialAxis`) variants.
* Controller - Manages a collection of PatternMappings and handles animation execution and updating LEDs.



# Strip Segments

`StripSegment` instances define a range of consecutive LEDS on an LED strip, and handle mapping of the index of an LED on a segment to its absolute index on the LED strip. Each instance needs to be initialized with parameters:
* `start_offset` - Segment start position on LED strip (0-indexed). 
* `segment_len` - Number of LEDs in segment
* `strip_len` - Total number of LEDs on strip
* `reverse` - Whether or not direction of segment is reversed (segment indexes increase with decreasing strip index) (default=false).

> Note: The total strip length is provided to each StripSegment to allow wrap-around of a segment from the end of the strip back to the start if desired. There is also an optional 4th boolean parameter 'reverse' which indicates whether the segment should progress in the opposite direction to the LED numbering on the strip. 

The subtract operator can be used to obtain a reversed version of a `StripSegment` (`start_offset` is set to end position of segment, and `reverse` valule is inverted).

StripSegments used in the same Pattern Mapping ideally should not overlap (each LED on the strip should only be involved in one of the StripSegments used in each Pattern Mapping).

# Spatial Strip Segment
`SpatialStripSegment` instances are used to provide 3D spatial positioning information to a `StripSegment`, for use with `SpatialPatterns`. 

# Patterns
Each pattern instance needs to be initialized with a 'resolution', which for a `LinearPattern` is the number of distinct positions along the linear axis. This value does not need to be the same as the number of LEDS on each `StripSegment`, but think 