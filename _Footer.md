```
.          .           .            .                      .
      .             .                 .                .            .
             _______                           __________________
          .-'       '-.                       |  SNAK App Logic  |
         /   ORBITER   \                      |__________________|
        |    (Relay)    |                             |
         \   [go235]   /           (((  235.1  )))    v
          '-_______--'             PROXIMITY-1    [go235]
             /   \              < - - - - - - - > [Session]
            /_____\                HAIL / ACK         ^
              / \                                     |
             /   \                            ________v________
            '     '                          | Lossy UDP Service|
      .            .                         |__________________|
            .               .                         .
    __________________________________________________________________________
             / \                   .                       / \
            /   \         .                     .         /   \
           /LANDER\                  .                   /LANDER\
    ______/ (Node) \____________________________________/ (Node) \____________
    
    "Proximity-1 Space Link Protocol - CCSDS 211.0-B. 
     Designed for short-range space communication."
```