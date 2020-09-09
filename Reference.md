# Strip Segments
`StripSegment` instances define a range of consecutive LEDS on an LED strip, and handle mapping of the index of an LED on a segment to its absolute index on the LED strip. 

> Note: The total strip length is provided to each StripSegment to allow wrap-around of a segment from the end of the strip back to the start if desired. There is also an optional 4th boolean parameter 'reverse' which indicates whether the segment should progress in the opposite direction to the LED numbering on the strip. 

# Patterns
