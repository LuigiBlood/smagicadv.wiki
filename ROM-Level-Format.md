## Level Header
    AA AA BB BB CD EE FG HH IJ KL NN
    
    A : Next Area Level ID
    B : Next Area Enemy ID
    C : Starting Y Position
    D : Level Length
    E : Starting X Position & Background Color
    F : Scroll Type (if this < 8, enter any pipe to end level)
    G : Next Area Object Set
    H : GFX
    I : Time Limit
    J : Music
    K : "Extra" Color
    L : "Extra" Type
    N : Background
    
    
    C: Y Position                           D: the higher the number, 
    Default from 1-1 is E, vertical 19      the longer the level.  Each number
    0 = vertical position 18                adds another 0F to the level.
    1 = vertical position 18
    2 = vertical position 5                 E: X position
    3 = vertical position 5                 00 - 1F, 80 - 9F starting x = 01
    4 = vertical position 0                 20 - 3F, A0 - BF starting x = 07
    5 = vertical position 0                 40 - 5F, C0 - DF starting x = 0D
    6 = vertical position 16                60 - 7F, E0 - FF starting x = 08
    7 = vertical position 16
    8 = vertical position 4                 Background Color
    9 = vertical position 4                 00-03 Black
    A = vertical position 8                 04-07 Sky blue
    B = vertical position 8                 08-0B Blue
    C = vertical position 12                0C-0F Orange(Desert Level)
    D = vertical position 12                10-13 Ice Level
    E = vertical position 19                14-17 Dark blue 1
    F = vertical position 19                18-1B Light blue
                                            1C-1F Dark blue 2
    
    F: Scroll type
    0 = up for flying                       G: Next Area Object Set
    1 = Vertical wrap 2?                    0 = Nothing
    2 = Freemode                            1 = Plains
    3 = Vertical Wrap                       2 = Fortress
    4 = Horizontal only                     3 = Hills
    5 = Vertical Wrap 3                     4 = Sky
    6 = No downscroll                       5 = Pirahna
    7 = Vertical wrap 4                     6 = Water
    8 = up for flying (enter pipe)          7 = Toadhouse
    9 = Vertical wrap 2? (enter pipe)       8 = Pipe
    A = Freemode (enter pipe)               9 = Desert
    B = Vertical Wrap (enter pipe)          A = Ship
    C = Horizontal only (enter pipe)        B = Giant
    D = Vertical Wrap 3 (enter pipe)        C = Ice
    E = No downscroll (enter pipe)          D = Clouds
    F = Vertical wrap 4                     E = Cave
                                            F = Card Suit Bonus
    
    H:Graphics
    00 = Mario
    01 = Plains                     I: Time Limit
    02 = Fortress                   0 = 300
    03 = Cave A                     4 = 400
    04 = Sky                        8 = 200
    05 = Pipe/water A (Pirahna)     C = 000 (Unlimited)
    06 = Pipe/water B (Water)
    07 = Toadhouse
    08 = Pipe/water C (Pipe)
    09 = Desert
    0A = Ship                       J: Music
    0B = Giant                      0 = Plains
    0C = Ice                        1 = Underground/Bonus
    0D = Clouds                     2 = Underwater
    0E = Cave B                     3 = Fortress
    0F = Spade Bonus Room           4 = Boss Battle
    10 = Spade Bonus                5 = Airship
    11 = Toadhouse B                6 = Hammer bros
    12 = Pipe/ater D                7 = P-Switch/Mushroom House
    13 = Hills                      8 = Hills/Athletic
    14 = Plains 2                   9 = Castle room
    15 = Tank                       A = Clouds/Sky
    16 = Castle                     B = Underground
    17 = Mario 2                    C = Classic Overworld
    18 = Animated A                 D = Classic Underground
    19 = Animated B                 E = Classic Underwater
    1A = Animated C                 F = Classic Castle              
    1B = Animated D                 *If BG(NN)=13,bonus song will play
    1C = Animated P-switch
    1D = Animated E
    1E = Font
    1F = Animated F
    
    K:"Extra" Color                 L:"Extra" Type
    0 = Black                       0 = Nothing
    1 = Blue                        1 = Very High Water(doesn't act like it)
    2 = White 1                     2 = Clouds (like 1-1)
    3 = Dark Blue                   3 = Ship Fog(only on ship level)
    4 = Dark Green                  4 = Ship Fog(only on ship level)
    5 = Dark Brown                  5 = Low Water(doesn't act like it)
    6 = Dark Gray and Dark Green    6 = Weird water
    7 = Blue                        7 = Very High Water(Bg moves high)
    8 = Black                       8 = Fog 
    9 = Dark gray                   9 = Sub Background of Fortress
    A = White 2                     A = Sub Background of 1-5
    B = *Use isn't recommend        B = 3-7 Clouds
    C = *Use isn't recommend        C = Nothing?
    D = *Use isn't recommend        D = Ship water (8-Ship) 
    E = *Use isn't recommend        E = Nothing?
    F = *Use isn't recommend        F = Sub Background of Bowser's Castle
    
    N: Background
    00 = Nothing
    01 = Underwater 1
    02 = *Weird (with lightning. Airship?)
    03 = Ship boss room (with lightning)
    04 = Cave entry (1-5)
    05 = Plains
    06 = Dungeon
    07 = Anchors Away
    08 = Snow
    09 = Pipe
    0A = Hills
    0B = Cave
    0C = Big Land
    0D = Desert 1
    0E = Desert 2
    0F = High Hills
    10 = Prison 1
    11 = Volcano
    12 = Clouds(Won't scroll )
    13 = Bonus Area
    14 = Ice Cave
    15 = Cave
    16 = WaterFall 1
    17 = Mushroom House
    18 = Snow Hills
    19 = Sub area of 7-2
    1A = Plains (different one)
    1B = Bowser's Castle 1
    1C = Leaves(8-1)
    1D = Night Hills(8-2)
    1E = WaterFall 2
    1F = Prison 2
    20 = 5-1 Bonus Area
    21 = Underwater 2
    22 = Bowser's Castle 2
    23 = *Weird (Coin ship?)
    24 = Ship boss room (without lightning)
    25 = Underwater 3
    26 = Underwater 4
    27 = Orange clouds
    28 = Orange bricks
    29 = Bowser's Castle 3
    2A = Night Sky
    2B = Prison 3
    2C = Ghost House 1
    2D = Ghost House 2
    2E = Bowser's Castle 3
    2F = *Weird
    30 = Minigames 1
    31 = Minigames 2
    32 = Minigames 3
    33 = Colored Blocks
    34 = Cave entry (without sky)
    35 = Pipe
    36 = Hills (high position)
    37 = Cave
    38 = Snow Hills (high position)
    39 = Blue Hills
    3A = Prison 4
    3B = WaterFall (different position)
    3C = Prison 5
    3D = Leaves (without night sky)
    3E = WaterFall (different position)
    3F = WaterFall (different position)
    40-FF *Crash*

## Object Data
    BBLLLLLL YY XX OO SS
    (1st byte is broken into 8 bits.)
    BB = Bank 0-3
    LLLLLL = Length (Horizontal)
    OO = Object Number
    SS = Second Length (only for 5 bytes Objects)

##Sprite Data
    [HEADER]
    0x00 - 1 - Always "00". (I don't get it, but well)
    
    BB SS XX YY (p1 p2)
    BB = Bank (0 or 1)
    SS = Sprite Number
    p1 = Parameter 1 (Only for 5/6 bytes Sprites)
    p2 = Parameter 2 (Only for 6 bytes Sprites)
