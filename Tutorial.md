The best way to explain how to use the library is probably with a simple example, in this case a rectangular arrangement of an LED strip which could be used for an infinity mirror or illuminated picture frame. 

![Example LED strip diagram](https://i.imgur.com/1QFJoiz.png)
It consists of a single LED strip (44 LEDs total), divided into 4 segments (of length 8 and 14, one for each edge of the rectangle). The LED strip is controlled by an Arduino (the single wire shown represents the data line, the two power wires are omitted).

You might want to define a collection of animation patterns which are each mapped and repeated to each LED segment for a nice consistent, symmetric effect, instead of just a single pattern applied to the entire strip. That's what this library helps you do.

### 1. Define Segments
The first step is to define each segment (corresponding to each edge of the rectangle) in terms of their position on the LED strip. This is done by creating instances of `StripSegment` and specifying the segment start position, length and total number of LEDs (see [StripSegment reference](https://github.com/Finndersen/LEDController/wiki/Reference#strip-segments) for more details). The segments are numbered 1 to 4, starting with the vertical one on the right and going counter-clockwise. 

    #include <FastLED.h>
    #include <LEDController.h>
    
    #define VERTICAL_SEGMENT_LEN 8      // Number of LEDS on vertical segments
    #define HORIZONTAL_SEGMENT_LEN 14   // Number of LEDS on horizontal segments
    #define TOTAL_LEDS VERTICAL_SEGMENT_LEN*2 + HORIZONTAL_SEGMENT_LEN*2
    
    StripSegment segment_1(0, VERTICAL_SEGMENT_LEN, TOTAL_LEDS);
    StripSegment segment_2(VERTICAL_SEGMENT_LEN, HORIZONTAL_SEGMENT_LEN, TOTAL_LEDS);
    StripSegment segment_3(VERTICAL_SEGMENT_LEN + HORIZONTAL_SEGMENT_LEN, VERTICAL_SEGMENT_LEN, TOTAL_LEDS);
    StripSegment segment_4(2*VERTICAL_SEGMENT_LEN + HORIZONTAL_SEGMENT_LEN, HORIZONTAL_SEGMENT_LEN, TOTAL_LEDS);

