You can use these commands for testing, debugging and modpack making.

## /hyxcateforce | /hyxforce | /nyxforce
This command forces a specific event to trigger on the next _applicable_ day or night (natural conditions still apply), you can also use the `/time` command to instantly skip to day or night and trigger the event much quicker.
- `EVENT` is the id of the event itself, you can see a list of the ids below.
```groovy
/hyxcateforce EVENT
/hyxforce EVENT
/nyxforce EVENT
```

This will undo the upcoming event instead in case you end up changing your mind.
```groovy
/hyxcateforce clear
/hyxforce clear
/nyxforce clear
```

| EVENT        | Description              |
|:------------:|:------------------------:|
| blood_moon   | Night Event: Blood Moon  |
| blue_moon    | Night Event: Blue Moon   |
| star_shower  | Night Event: Star Shower |
| grim_eclipse | Day Event: Grim Eclipse  |
| red_giant    | Day Event: Red Giant     |

## /hyxcatemeteor | /hyxmeteor | /nyxmeteor
This command forces a specific meteor to crash on your world. Be careful when using this command outside of Creative as the meteor explosions can easily kill you.
- `X` and `Z` are the coordinate values of where the meteor will land (int).
- `SIZE` will be the size of the meteor. The higher the number, the bigger it will be (int).
- `TYPE` is the meteor variant, you can see the list of what number corresponds to what variant below (int).
- `HOMING` controls the ability for the meteor to spawn right above you (true/false).
```groovy
/hyxcatemeteor X Z SIZE TYPE HOMING
/hyxmeteor X Z SIZE TYPE HOMING
/nyxmeteor X Z SIZE TYPE HOMING
```

| TYPE | Meteor Variant           |
|:----:|:------------------------:|
| 1    | Meteorite                |
| 2    | Frezarite                |
| 3    | Kreknorite               |
| 4    | Unknown (all materials)  |