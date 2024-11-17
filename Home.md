This is the wiki for ``DoubleSidedDoors``!

# Formatting
Defaults for each door.
```
{
  "MainLevelLayout": 12345, // Make sure you specify the correct id! This covers the entire level: main, secondary, overload, dimensions.
  "Doors": [
    {
      "DimensionIndex": 0,
      "Layer": 0,
      "LocalIndex": 0, // Source secdoor for config to apply to
      "Type": "Flipped", // Accepted enums: Flipped, DoubleHandleOnly, OverrideOnly, DoubleSided, FlippedDoubleSided
      "BindToPlayer": [],
      "FrontHandleText": "", // Can use string or Text ID!
      "RearHandleText": "<color=red>BI-DIRECTIONAL ACCESS DISABLED</color>",
      "TriggerOverride": {
        "Layer": 0,
        "DimensionIndex": 0,
        "LocalIndex": 0,
        "LinkTriggerTo": "None", // Accepted enums: None, Source, Target, Both
        "OpenOnTarget": false
      }
      "GraphicStateOverride": "None"
      /*
        None
        Closed
        Closed_BrokenCantOpen
        Closed_LockedWithKeyItem
        Closed_LockedWithChainedPuzzle_Alarm
        Closed_LockedWithChainedPuzzle
        Closed_LockedWithPowerGenerator
        Closed_LockedWithNoKey
        ChainedPuzzleActivated
        Unlocked
        Open
        Destroyed
        Closed_LockedWithBulkheadDC
        Opening
      */
    }
  ]
}
```

# Definition

## Important!
Note that DSD only works for normal security doors. There is no planned support for custom doors, apex doors, both bulkhead doors (main, pill), and SecDoorTerminals.
\
Other types of ProgressionPuzzlesToEnter, such as keycard and cell, blood doors and scream doors (EventsOnEnter), and doors with an operable rear handle are not yet implemented. 

## Type
Door is flipped 180°: ``Flipped, FlippedDoubleSided``.
\
Door has a rear handle: ``DoubleHandleOnly, DoubleSided, FlippedDoubleSided``.
\
Override the interaction text or door display graphic: ``OverrideOnly``.
 - Note that the rear handle is currently unfinished and inoperable! You can still change the rear handle's interaction text, if desired.

## BindToPlayer
What should happen if all players on one side of the map are downed? 
\
If player(s) in the specified lobby slot go down before the source door is opened (assumed reunited with team), insta-fail the level to prevent a softlock.
```
"BindToPlayer": [
  [0],
  [1, 3]
]
```
 - In the exmaple above, if player 0 <b>or</b> players 1 & 3 go down, fail level.

## FrontHandleText
Override the interaction text on the door handle.
\
To get the serial number (used by terminals) of another door in the level, you can use the regex tag ``[DOOR_(DimensionIndex)_(LayerType)_(LocalIndex)]``.
 - For example, ``[DOOR_0_0_1]`` might appear as ``SEC_DOOR_123`` in game.

## TriggerOverride
Link the chained puzzle activations of the source door or target door. Pulling the handle on one door with pull the handle of the other, and will block the handle interaction until the chained puzzle is completed. 
 \
You can also link opening doors. 
 - Alternatively, you can activate both chained puzzles at the same time and allow each door to be opened independently of one another.  
 - If you want to use a concurrent scan from ExtraChainPuzzleCustomization, set ``LinkTriggerTo`` to either Source or Target.
 - You may need to add a dummy chained puzzle to the door opposite of ``LinkTriggerTo``!
 - <b>DO NOT chain-link multiple doors together with ``TriggerOverride`` (for example: source linked to target, and target linked to source), this can CTD!</b>

## GraphicStateOverride
Change the graphic used on the security door handle's display. 
\
<s>Obviously, don't use any c-foam related graphic states because they don't work on security doors. They're excluded from the wiki.</s>
