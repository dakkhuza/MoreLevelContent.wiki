All content added by More Level Content is fully extendable by other xml mods. 

This guide is currently WIP but you should be able to get most of the way there with it and by reading the files. If you have any questions feel free to ping me (_dak) on either the official barotrauma server or the MLC server.

### Pirate Bases

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Pirate/PirateOutposts.xml) for an example.

- Create the pirate base in a sub editor
- Save it as a `OutpostModule`
- Set the `Location Type` of the module to `ilo_pirateoutpost`
- Create a new mission xml file
```
<Missions tags="MLC, pirateoutposts">
    <PirateOutposts
        identifier="youridentifierhere"
        tags="mlc, pirateoutpostset"
        type="GoTo">
    </PirateOutposts>
</Missions>
```
Take note of the tags, these are important as without them the mod will not pick up your pirate base
- Add your pirate base as a sub element of `PirateOutposts` using the following format
```
<PirateOutpost path="%ModDir%/Path/To/Sub.sub" mindiff="0" maxdiff="10" placement="Bottom"/>

```
`Path` - The path to the pirate base

`mindiff` - The minimum difficulty the level has to be for this base to spawn

`maxdiff` - The maximum difficulty the level can be for this base to spawn

`placement` - If the base will be placed on the top of bottom of the passage, `Bottom` or `Top` are the valid inputs

Do note that min and max are not hard limits, high diff bases can still spawn at low difficulties but are VERY rare

And that's it, you've added your new pirate base!

***

### Pirate NPC sets

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Pirate/pirate_missions.xml)

***

### Construction Sites

- Create a new submarine
- Ensure there is some container capable of holding crates tagged with `dropoff`
- Save it as an outpost module with the location set to `mlc_BeaconConstruction`

***

### Distress Missions

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Missions/DistressMissions.xml) for an example.

***
 
### Map Features

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Map/MapFeatures.xml) for an example.

***

### Map Feature Events

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Map/MapFeatureEventSet.xml) for an example.