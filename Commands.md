You can use these commands for testing, debugging or modpack making.

## /nyxforce
This forces the event to trigger on the next day or night, you can also use the `/time` command to instantly skip to day or night and trigger the event much quicker. `EVENT` is the id of the event itself, you can see a list of the ids below.
```groovy
/nyxforce EVENT
```
This will undo the upcoming event instead in case you end up changing your mind.
```groovy
/nyxforce clear
```

| EVENT        | Description              |
|:------------:|:-------------------------|
| blood_moon   | Night Event: Blood Moon  |
| blue_moon    | Night Event: Blue Moon   |
| star_shower  | Night Event: Star Shower |
| grim_eclipse | Day Event: Grim Eclipse  |
| red_giant    | Day Event: Red Giant     |