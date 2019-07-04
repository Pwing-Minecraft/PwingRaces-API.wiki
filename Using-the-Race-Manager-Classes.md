The bulk of the Pwing Races API is broken down into 7 different managers.

## [RaceManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/RaceManager.java)
This manager contains most all the general methods you will need when using this API. Inside of it, you can access the other 6 managers, or just directly obtain them from the [`PwingRacesAPI`](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/PwingRacesAPI.java) class.

To get the RaceManager, you can use the method below:
```java
RaceManager raceManager = PwingRacesAPI.getRaceManager();
```

One object this class gives access to is the [`RacePlayer`](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/RacePlayer.java) object. This class primarily is used for saving/loading of a player and their race data. You can use it to obtain the [`RaceData`](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/RaceData.java) that stores data for each race.

## [RaceAbilityManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/ability/RaceAbilityManager.java)
This manager is the core class for the race abilities. You can use it to force-run an ability on a player, manage their cooldowns, or directly get an ability from a config. It can be quite powerful.

To get the RaceAbilityManager, you can use the method below:
```java
RaceAbilityManager abilityManager = PwingRacesAPI.getAbilityManager();
```
_Race Ability Creation Coming Soon_

## [RaceAttributeManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/attribute/RaceAttributeManager.java)
This manager is the core class for the race attributes. You can use it to apply attribute bonuses whenever you please, remove attribute bonuses, and get the attribute bonus for a custom attribute.

To get the RaceAttributeManager, you can use the method below:
```java
RaceAttributeManager attributeManager = PwingRacesAPI.getAttributeManager();
```

## [RaceLevelManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/level/RaceLevelManager.java)
This manager is used for race leveling. You can use it to add or remove a player's level and experience. This is somewhat different from just modifying the level or experience from the player's [RaceData](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/RaceData.java) directly because it respects the levelup or experience events.

To get the RaceLevelManager, you can use the method below:
```java
RaceLevelManager levelManager = PwingRacesAPI.getLevelManager();
```

## [RacePermissionManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/permission/RacePermissionManager.java)
This manager is used to assign/revoke permissions from a player's respective race.

To get the RacePermissionManager, you can use the method below:
```java
RacePermissionManager permissionManager = PwingRacesAPI.getPermissionManager();
```

## [RaceSkilltreeManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/skilltree/RaceSkilltreeManager.java)
This manager is used to build or modify skilltrees. If utilized properly, it can be extremely powerful for creating skilltrees from config files. You can also use it to modify existing skilltrees, and potentially in a way to where a player can have their own "custom" skilltree.

To get the RaceSkilltreeManager, you can use the method below:
```java
RaceSkilltreeManager skilltreeManager = PwingRacesAPI.getSkilltreeManager();
```

## [RaceTriggerManager](https://github.com/Pwing-Minecraft/PwingRaces-API/blob/master/src/main/java/net/pwing/races/api/race/trigger/RaceTriggerManager.java)
This manager is the core class for triggers. You can use it to force-run triggers, run task triggers and set the delay for certain trigger strings.

To get the RaceTriggerManager, you can use the method below:
```java
RaceTriggerManager triggerManager = PwingRacesAPI.getTriggerManager();
```

As for creating triggers or trigger passives themselves, this class is hardly utilised in that process. For more information, view the [Manipulating Triggers](https://github.com/Pwing-Minecraft/PwingRaces-API/wiki/Manipulating-Triggers) page.