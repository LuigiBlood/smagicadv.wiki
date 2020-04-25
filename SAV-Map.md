    Replace ? by :
    J = Japan
    E = USA
    P = Europe
    
    Sections :
    SMA4MW?0 = World-e Master Index
    M3?0 = Save Slot
    S4R? = eCoin Data
    S4C? = eLevels (2 per slot)
    S4K? = Replay Data (2 per slot)

Checksum :
Sum up every Bytes that are in each sections (even Section Name) and those two bytes after the Section name is the total sums in 16 bits Little Endian (Obviously, these do not count in the sums).

---
    Main World-e Data:
    0x0000: "SMA4MW?0"
    0x0008: Checksum-16 of entire block

    0x000C: Mario Bros. Score
    0x0010: Mario Bros. P=??
    0x0014: Super Mario Advance 4 Score / 10

    0x001A: e-Reader Enable Flag (Europe) [00 = Disabled, FF = Enabled]

    0x0020: Total number of coins collected

    0x0029: Current unfinished Level Card ID
    0x002A: Number of lives
    0x002E: Mario's Current Powerup
    0x002F: Luigi's Current Powerup
    
    0x0030: Advance Coin data (1 byte per level)
    Binary:
    XXX54321
    XXX = Amount of A-Coins in level
    12345 = Collected A-Coins
    
    0x0080: e-Level Names (0x15 bytes per level)
    Each byte = 1 character. 0xFF = name end, but it's not required.
    If an e-Level's name is empty (first byte is 0xFF), it's not shown in the list.
    
    0x0668: e-Coin Data (1 byte per e-Coin, 0x18 bytes)
    Binary:
    XYYYYYYY
    X = e-Coin Collected
    YYYYYYY = Level number it appears in (not zero-based)
    
    0x06B0: Playable Level Flags (1 bit per flag, 72 flags) (also used to count Level Cards on file select screen)
    0x06B9: Mario Clear Flags
    0x06C3: Luigi Clear Flags

    0x06FC: Item Reserve (36 items max)

    0x0720: Panels (1 byte each)
    0x0724: Score / 10 (16-bit Big Endian)
    0x0726: Coins collected?
    0x0727: Current Character
    0x0728: World-e Map - Mario X position
    0x072A: World-e Map - Luigi X position
    0x072C: World-e Map - Mario Y position
    0x072E: World-e Map - Luigi Y position
    
    0x0740: e-Level Number/Icon/Category Data (16 bits per level)
    XXXXXYYYYYZZZZZZ
    XXXXX = Category (Star, Shroom, Etc.)
    YYYYY = Level Icon (Castle, Sand Tile, Water, Etc.)
    ZZZZZZ = Level Number (Star-01, Star-02, Etc.)

---
    Save File block (Prof. 9):
    (total size 0x1000, consists of two 0x800 parts that are identical except only one has a checksum)
    0x0000: "M3?0"
    0x0004: Checksum-16 of entire save block (0x1000 bytes) with checksum nulled
    0x0006: Save counter
    0x0008: File number
    0x0009: Current World

(If two save blocks have the same file number, the one with the highest save counter is loaded; if they have the same save counter too, the one with the lowest offset is loaded)