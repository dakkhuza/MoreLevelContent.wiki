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

Map Features are unique points of interest that are spawned on certain campaign levels.

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Map/MapFeatures.xml) for an example.

- Create a new missions xml file
- Tag it with `mlc, mapfeatureset`
- Create a new GoTo mission
- Tag it with `mlc, mapfeatureset`
- Add a sub element named `MapFeature`
Break down of the `MapFeature` element and properties
```
<MapFeature path="%ModDir%/path/to/sub/file.sub"
    identifier="unique_identifier_for_feature" spawnPosition="PathWall or AbyssIsland"
    placement="Top or Bottom" commonnessperzone="1: 0.25, 2: 0.5, 3: 0.45, 4: 0.3, 5: 0.2"
    chance="0.2f" allowstealing="false">
    <Display icon="IconDefinedInAStyleXML" tooltip="text_identifier_of_map_tooltip" hideuntilrevealed="true" />
</MapFeature>
```

`path` - The path to the submarine file you want this feature to use
`identifier` - A unique string to identify this feature by
`spawnPosition` - Where this feature will spawn on a level, values are either `PathWall` for wreck like spawning or `abyssIsland` to spawn it on an island in the abyss
`placement` - Either `Top` or `Bottom`, if you want to feature to spawn on the top or bottom of the placement type you've selected
`commonnessperzone` - The likelihood this feature gets picked for consideration for spawning in a given zone, this uses weighted probability against all other options
`chance` - The chance for this map feature to be place if it's chosen for a given connection
`allowstealing` - If items spawned on this feature are allowed to be stolen or not

`Display` - This element handles how the map visually appears on the campaign map screen
`icon` - The name of the icon this feature will display as on the map screen, see [here](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Style/map.xml) for an example of how to define an icon.
`tooltip` - A text identifier that will be displayed when the player hovers over the icon on the campaign map
`hideuntilrevealed` - If this feature is visible to the user by default or if they have to either find the feature in a level or have an event reveal it.

***

### Map Feature Events

This is a pool of events that can happen at a given map feature. One event from the pool will be chosen at the start of the round. Event sets from multiple mods will be added to the pool a given map feature can choose from.

See [this file](https://github.com/dakkhuza/MoreLevelContent/blob/main/Mod%20Files/Map/MapFeatureEventSet.xml) for an example.

- Create a new missions xml file
- Tag it with `MLC, mapfeatureeventset`
- Create a new GoTo mission
- Tag it with `mlc, mapfeatureeventset`
- Add a sub element named `Events`
Break down of the `Events` element and properties

```
<Events features="comma_separated_list_of_map_features_to_target, you_can_have_multiple">
    <ScriptedEvent identifier="identifier_of_scripted_event_to_trigger" commonness="3" probability="1" />
</Events>
```

`features` - A comma separated list of the identifiers of map features this set of events can appear on
`<ScriptedEvent />` - This element defines the event that can be triggered, you can have multiple.
`identifier` - The identifier of the scripted event you want to happen here.
`commonness` - How likely this event is to be chosen
`probability` - The probability this event will activate if it is chosen, 0.5 = 50% of the time, 1 = 100% of the time.

*** 

## Custom scripted event actions

More Level Content adds in some custom event actions for interacting with map features

### Reveal Map Feature
```
<RevealMapFeatureAction mapfeatureidentifier="feature_identifier" />
```

This action reveals a nearby map feature that matches the `mapfeatureidentifier` given and then displays a popup notifying the players that the feature was revealed.

### Teleport Character

```
<TeleportCharacterAction TargetTag="tag" />
```

This action will teleport the targeted character to: A random point inside a ruin, if there is no ruin it will choose a random point in a wreck, if there is no wreck it will choose a random point in an abyss cave, if all else fails it will choose a random point on the main or side path.

(If there is interest, I can add the option to choose one of these as the primary target)

### Alter Map Feature 

(DO NOT USE, WILL CAUSE DE-SYNC IN MULTIPLAYER)
```
<AlterMapFeatureAction mapfeatureidentifier="identifier_to_chance_to"/>
```

This action will change the current map feature to the feature specified by `mapfeatureidentifier`.

This is NOT synced in multiplayer and WILL cause de-sync and kicks. I didn't finish the syncing on this action because I ended up not needing it but if there is interest in this feature by other modders I'll finish it up.