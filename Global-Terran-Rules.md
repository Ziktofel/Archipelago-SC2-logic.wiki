# Global Rules for Terran Faction

## 1. Basic Units
Standard  Tactics:
```python
        item_names.MARINE,
        item_names.MARAUDER,
        item_names.GOLIATH,
        item_names.HELLION,
        item_names.VULTURE,
        item_names.WARHOUND,
```
Advanced Tactics adds the following:
```python
        item_names.REAPER,
        item_names.DIAMONDBACK,
        item_names.VIKING,
        item_names.SIEGE_TANK,
        item_names.BANSHEE,
        item_names.THOR,
        item_names.BATTLECRUISER,
        item_names.CYCLONE
```
## 2. Defense Table
```python
tvx_defense_ratings = {
    item_names.SIEGE_TANK: 5,
    # "Graduating Range": 1,
    item_names.PLANETARY_FORTRESS: 3,
    # Bunker w/ Marine/Marauder: 3,
    item_names.PERDITION_TURRET: 2,
    item_names.DEVASTATOR_TURRET: 2,
    item_names.VULTURE: 1,
    item_names.BANSHEE: 1,
    item_names.BATTLECRUISER: 1,
    item_names.LIBERATOR: 4,
    item_names.WIDOW_MINE: 1,
    # "Concealment (Widow Mine)": 1
}
tvz_defense_ratings = {
    item_names.PERDITION_TURRET: 2,
    # Bunker w/ Firebat: 2,
    item_names.LIBERATOR: -2,
    item_names.HIVE_MIND_EMULATOR: 3,
    item_names.PSI_DISRUPTER: 3,
}
tvx_air_defense_ratings = {
    item_names.MISSILE_TURRET: 2,
}
```

## 3. Core Rules:
### 3.1 W/A count
```python
    def terran_army_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        """
        Minimum W/A upgrade level for unit classes present in the world
        """
        count: int = WEAPON_ARMOR_UPGRADE_MAX_LEVEL
        if self.has_barracks_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_INFANTRY_WEAPON, state),
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_INFANTRY_ARMOR, state)
            )
        if self.has_factory_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_VEHICLE_WEAPON, state),
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_VEHICLE_ARMOR, state)
            )
        if self.has_starport_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_SHIP_WEAPON, state),
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_SHIP_ARMOR, state)
            )
        return count
```
This rule checks army-wide W/A upgrades for unit types available in the world
### 3.2. Very Hard W/A count
```python
    def terran_very_hard_mission_weapon_armor_level(self, state: CollectionState) -> bool:
        return self.terran_army_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
```
Checks if the player has enough W/A for completing Very Hard missions, which is L3 for Standard and L2 for Advanced tactics. See Section [3.1.](https://github.com/Ziktofel/Archipelago-SC2-logic/wiki/Global-Terran-Rules#31-wa-count)
### 3.2. Basic unit
```python
    def terran_common_unit(self, state: CollectionState) -> bool:
        return state.has_any(self.basic_terran_units, self.player)
```
Checks if the player has any unit capable enough with dealing with enemy ground units and structures. See Section [1.](https://github.com/Ziktofel/Archipelago-SC2-logic/wiki/Global-Terran-Rules#1-basic-units)
### 3.3. Low tech
```python
    def terran_early_tech(self, state: CollectionState):
        """
        Basic combat unit that can be deployed quickly from mission start
        :param state
        :return:
        """
        return (
                state.has_any({
                    item_names.MARINE, item_names.DOMINION_TROOPER, item_names.FIREBAT, item_names.MARAUDER,
                    item_names.REAPER, item_names.HELLION
                }, self.player)
                or (self.advanced_tactics and state.has_any({item_names.GOLIATH, item_names.DIAMONDBACK, item_names.VIKING, item_names.BANSHEE}, self.player))
        )
```
Checks if the player can deploy a unit soon after mission start
### 3.4. Air
```python
    def terran_air(self, state: CollectionState) -> bool:
        """
        Air units or drops on advanced tactics
        """
        return (
                state.has_any({
                    item_names.VIKING, item_names.WRAITH, item_names.BANSHEE, item_names.BATTLECRUISER
                }, self.player)
                or (
                        self.advanced_tactics
                        and state.has_any({item_names.HERCULES, item_names.MEDIVAC}, self.player)
                        and self.terran_common_unit(state)
                )
        )
```
Air or drops on advanced tactics
### 3.5. Air to Air
```python
    def terran_air_anti_air(self, state: CollectionState) -> bool:
        """
        Air-to-air
        """
        return (
            state.has(item_names.VIKING, self.player)
            or state.has_all({item_names.WRAITH, item_names.WRAITH_ADVANCED_LASER_TECHNOLOGY}, self.player)
            or state.has_all({item_names.BATTLECRUISER, item_names.BATTLECRUISER_ATX_LASER_BATTERY}, self.player)
            or (
                    self.advanced_tactics
                    and state.has_any({item_names.WRAITH, item_names.VALKYRIE, item_names.BATTLECRUISER}, self.player)
                    and self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_SHIP_WEAPON, state) >= 2
            )
        )
```
A competent air to air unit
### 3.6. Any air unit
```python
    def terran_any_air_unit(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.VIKING, item_names.MEDIVAC, item_names.RAVEN, item_names.BANSHEE, item_names.SCIENCE_VESSEL,
            item_names.BATTLECRUISER, item_names.WRAITH, item_names.HERCULES, item_names.LIBERATOR, item_names.VALKYRIE,
            item_names.SKY_FURY, item_names.NIGHT_HAWK, item_names.EMPERORS_GUARDIAN, item_names.NIGHT_WOLF,
            item_names.PRIDE_OF_AUGUSTRGRAD
        }, self.player)
```
Anything that flies, needed to reach objectives triggerable by air units
### 3.7. Ground to Air
```python
    def terran_competent_ground_to_air(self, state: CollectionState) -> bool:
        """
        Ground-to-air
        """
        return (
            state.has(item_names.GOLIATH, self.player)
            or (
                    state.has_any({item_names.MARINE, item_names.DOMINION_TROOPER}, self.player)
                    and self.terran_bio_heal(state)
                    and self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_INFANTRY_WEAPON, state) >= 2
            )
            or self.advanced_tactics and state.has(item_names.CYCLONE, self.player)
        )
```
Competent ground to air
### 3.8. Anti Air
```python
    def terran_competent_anti_air(self, state: CollectionState) -> bool:
        """
        Good AA unit
        """
        return (
            self.terran_competent_ground_to_air(state)
            or self.terran_air_anti_air(state)
        )
```
Any good anti air unit. See [3.5.](https://github.com/Ziktofel/Archipelago-SC2-logic/wiki/Global-Terran-Rules#35-air-to-air) and [3.7.](https://github.com/Ziktofel/Archipelago-SC2-logic/wiki/Global-Terran-Rules#37-ground-to-air)
### 3.9. Any anti air
```python
    def terran_any_anti_air(self, state: CollectionState) -> bool:
        return (
            state.has_any((
                # Barracks
                item_names.MARINE, item_names.WAR_PIGS, item_names.SON_OF_KORHAL,
                item_names.DOMINION_TROOPER,
                item_names.GHOST, item_names.SPECTRE, item_names.EMPERORS_SHADOW,
                # Factory
                item_names.GOLIATH, item_names.SPARTAN_COMPANY, item_names.BULWARK_COMPANY,
                item_names.CYCLONE, item_names.WIDOW_MINE,
                item_names.THOR, item_names.JOTUN, item_names.BLACKHAMMER,
                # Ships
                item_names.WRAITH, item_names.WINGED_NIGHTMARES, item_names.NIGHT_HAWK,
                item_names.VIKING, item_names.HELS_ANGELS, item_names.SKY_FURY,
                item_names.LIBERATOR, item_names.MIDNIGHT_RIDERS, item_names.EMPERORS_GUARDIAN,
                item_names.VALKYRIE, item_names.BRYNHILDS,
                item_names.BATTLECRUISER, item_names.JACKSONS_REVENGE, item_names.PRIDE_OF_AUGUSTRGRAD,
                item_names.RAVEN,
                # Buildings
                item_names.MISSILE_TURRET,
            ), self.player)
            or state.has_all((item_names.REAPER, item_names.REAPER_JET_PACK_OVERDRIVE), self.player)
            or state.has_all((item_names.PLANETARY_FORTRESS, item_names.PLANETARY_FORTRESS_ADVANCED_TARGETING), self.player)
            or (
                state.has(item_names.MEDIVAC, self.player)
                and state.has_any((item_names.SIEGE_TANK, item_names.SIEGE_BREAKERS, item_names.SHOCK_DIVISION), self.player)
                and state.count(item_names.SIEGE_TANK_PROGRESSIVE_TRANSPORT_HOOK, self.player) >= 2
            )
        )
```
Literally anything that shoots up
### 3.10. Basic Anti Air
```python
    def terran_basic_anti_air(self, state: CollectionState) -> bool:
        """
        Basic AA to deal with few air units
        """
        return (
            state.has_any((
                item_names.MISSILE_TURRET, item_names.THOR, item_names.WAR_PIGS, item_names.SPARTAN_COMPANY,
                item_names.HELS_ANGELS, item_names.BATTLECRUISER, item_names.MARINE, item_names.WRAITH,
                item_names.VALKYRIE, item_names.CYCLONE, item_names.WINGED_NIGHTMARES, item_names.BRYNHILDS,
                item_names.SKY_FURY, item_names.DOMINION_TROOPER, item_names.SON_OF_KORHAL, item_names.BULWARK_COMPANY
            ), self.player)
            or self.terran_competent_anti_air(state)
            or self.advanced_tactics and (
                state.has_any((
                    item_names.GHOST, item_names.SPECTRE, item_names.WIDOW_MINE, item_names.LIBERATOR,
                    item_names.PRIDE_OF_AUGUSTRGRAD, item_names.BLACKHAMMER, item_names.EMPERORS_SHADOW,
                    item_names.EMPERORS_GUARDIAN, item_names.NIGHT_HAWK,
                ), self.player)
                or (
                        state.has(item_names.MEDIVAC, self.player)
                        and state.has_any((item_names.SIEGE_TANK, item_names.SHOCK_DIVISION), self.player)
                        and state.count(item_names.SIEGE_TANK_PROGRESSIVE_TRANSPORT_HOOK, self.player) >= 2
                )
            )
        )
```
Enough for maps with few air enemies
### 3.11. Defense Rating
```python
    def terran_defense_rating(self, state: CollectionState, zerg_enemy: bool, air_enemy: bool = True) -> int:
        """
        Ability to handle defensive missions
        :param state:
        :param zerg_enemy: Whether the enemy is zerg
        :param air_enemy: Whether the enemy attacks with air
        :return:
        """
        defense_score = sum((tvx_defense_ratings[item] for item in tvx_defense_ratings if state.has(item, self.player)))
        # Manned Bunker
        if state.has_any({item_names.MARINE, item_names.DOMINION_TROOPER, item_names.MARAUDER}, self.player) and state.has(
                item_names.BUNKER, self.player):
            defense_score += 3
        elif zerg_enemy and state.has(item_names.FIREBAT, self.player) and state.has(item_names.BUNKER, self.player):
            defense_score += 2
        # Siege Tank upgrades
        if state.has_all({item_names.SIEGE_TANK, item_names.SIEGE_TANK_MAELSTROM_ROUNDS}, self.player):
            defense_score += 2
        if state.has_all({item_names.SIEGE_TANK, item_names.SIEGE_TANK_GRADUATING_RANGE}, self.player):
            defense_score += 1
        # Widow Mine upgrade
        if state.has_all({item_names.WIDOW_MINE, item_names.WIDOW_MINE_CONCEALMENT}, self.player):
            defense_score += 1
        # Viking with splash
        if state.has_all({item_names.VIKING, item_names.VIKING_SHREDDER_ROUNDS}, self.player):
            defense_score += 2

        # General enemy-based rules
        if zerg_enemy:
            defense_score += sum((tvz_defense_ratings[item] for item in tvz_defense_ratings if state.has(item, self.player)))
        if air_enemy:
            defense_score += sum((tvx_air_defense_ratings[item] for item in tvx_air_defense_ratings if state.has(item, self.player)))
        if air_enemy and zerg_enemy and state.has(item_names.VALKYRIE, self.player):
            # Valkyries shred mass Mutas, most common air enemy that's massed in these cases
            defense_score += 2
        # Advanced Tactics bumps defense rating requirements down by 2
        if self.advanced_tactics:
            defense_score += 2
        return defense_score
```
Defense score for defense missions, See Defense Table (Section [2.](https://github.com/Ziktofel/Archipelago-SC2-logic/wiki/Global-Terran-Rules#2-defense-table))
### 3.12. Competent Composition
```python
def terran_competent_comp(self, state: CollectionState) -> bool:
        """
        Ability to deal with most of hard missions
        """
        return (
            (
                (
                        state.has_any({item_names.MARINE, item_names.DOMINION_TROOPER, item_names.MARAUDER}, self.player)
                        and self.terran_bio_heal(state)
                        and self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_INFANTRY_WEAPON, state) >= 2
                )
                or state.has_any({item_names.THOR, item_names.BANSHEE, item_names.SIEGE_TANK}, self.player)
                or state.has_all({item_names.LIBERATOR, item_names.LIBERATOR_RAID_ARTILLERY}, self.player)
            )
            and self.terran_competent_anti_air(state)
        ) or (
            state.has(item_names.BATTLECRUISER, self.player)
            and self.terran_common_unit(state)
            and (
                    self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_TERRAN_SHIP_WEAPON, state) >= 2
                    or state.has(item_names.BATTLECRUISER_ATX_LASER_BATTERY, self.player)
            )
        )
```
Core army for most of hard missions
### 3.13. Mineral Dump
```python
    def terran_mineral_dump(self, state: CollectionState) -> bool:
        """
        Can build something using only minerals
        """
        return (
                state.has_any({item_names.MARINE, item_names.VULTURE, item_names.HELLION, item_names.SON_OF_KORHAL},
                              self.player)
                or state.has_all({item_names.REAPER, item_names.REAPER_RESOURCE_EFFICIENCY}, self.player)
                or (
                        self.advanced_tactics
                        and state.has_any({item_names.PERDITION_TURRET, item_names.DEVASTATOR_TURRET}, self.player)
                )
        )
```
Used mostly on maps with limited gas income
### 3.14. Beats Protoss Deathball
```python
    def terran_beats_protoss_deathball(self, state: CollectionState) -> bool:
        """
        Ability to deal with Immortals, Colossi with some air support
        """
        return (
            (
                state.has_any({item_names.BANSHEE, item_names.BATTLECRUISER}, self.player)
                or state.has_all({item_names.LIBERATOR, item_names.LIBERATOR_RAID_ARTILLERY}, self.player)
            ) and self.terran_competent_anti_air(state)
            or self.terran_competent_comp(state) and self.terran_air_anti_air(state)
        ) and self.terran_army_weapon_armor_upgrade_min_level(state) >= 2
```
Mostly TvP missions and some TvT
### 3.15. Marine/Medic upgrade
```python
    def marine_medic_upgrade(self, state: CollectionState) -> bool:
        """
        Infantry upgrade to infantry-only no-build segments
        """
        return (
            state.has_any({
                item_names.MARINE_COMBAT_SHIELD, item_names.MARINE_MAGRAIL_MUNITIONS, item_names.MEDIC_STABILIZER_MEDPACKS
            }, self.player)
            or (state.count(item_names.MARINE_PROGRESSIVE_STIMPACK, self.player) >= 2
                and state.has_group("Missions", self.player, 1)
                )
        )
```
Mostly nobuilds and nobuild segments where your unit availability is limited to those units
### 3.16. Sustainable Mech Heal
```python
    def terran_sustainable_mech_heal(self, state: CollectionState) -> bool:
        """
        Can heal mech units without spending resources
        """
        return (
            state.has(item_names.SCIENCE_VESSEL, self.player)
            or (
                state.has_any({item_names.MEDIC, item_names.FIELD_RESPONSE_THETA}, self.player)
                and state.has(item_names.MEDIC_ADAPTIVE_MEDPACKS, self.player)
            )
            or state.count(item_names.PROGRESSIVE_REGENERATIVE_BIO_STEEL, self.player) >= 3
            or (self.advanced_tactics
                and (
                    state.has_all({item_names.RAVEN, item_names.RAVEN_BIO_MECHANICAL_REPAIR_DRONE}, self.player)
                    or state.count(item_names.PROGRESSIVE_REGENERATIVE_BIO_STEEL, self.player) >= 2
                )
            )
        )
```
Can heal mech units without spending resources
### 3.17. Bio Heal
```python
    def terran_bio_heal(self, state: CollectionState) -> bool:
        """
        Ability to heal bio units
        """
        return (
            state.has_any({item_names.MEDIC, item_names.MEDIVAC, item_names.FIELD_RESPONSE_THETA}, self.player)
            or (self.advanced_tactics
                and state.has_all({item_names.RAVEN, item_names.RAVEN_BIO_MECHANICAL_REPAIR_DRONE}, self.player)
            )
        )
```
Able to heal bilogical units
### 3.18. Base Trasher
```python
    def terran_base_trasher(self, state: CollectionState) -> bool:
        """
        Can attack heavily defended bases
        """
        return (
            state.has(item_names.SIEGE_TANK, self.player)
            or state.has_all({item_names.BATTLECRUISER, item_names.BATTLECRUISER_ATX_LASER_BATTERY}, self.player)
            or state.has_all({item_names.LIBERATOR, item_names.LIBERATOR_RAID_ARTILLERY}, self.player)
            or (self.advanced_tactics
                and (
                    state.has_all({item_names.RAVEN, item_names.RAVEN_HUNTER_SEEKER_WEAPON}, self.player)
                    or self.can_nuke(state)
                )
                and (
                    state.has_all({item_names.VIKING, item_names.VIKING_SHREDDER_ROUNDS}, self.player)
                    or state.has_all({item_names.BANSHEE, item_names.BANSHEE_SHOCKWAVE_MISSILE_BATTERY}, self.player)
                )
            )
        ) and self.terran_very_hard_mission_weapon_armor_level(state)
```
Able to deal with fortified bases
### 3.19. Detector
```python
def terran_mobile_detector(self, state: CollectionState) -> bool:
        return state.has_any({item_names.RAVEN, item_names.SCIENCE_VESSEL, item_names.COMMAND_CENTER_SCANNER_SWEEP}, self.player)
```
Mostly needed for NCO
### 3.20. Nuke
```python
    def can_nuke(self, state: CollectionState) -> bool:
        """
        Ability to launch nukes
        """
        return (self.advanced_tactics
                and (state.has_any({item_names.GHOST, item_names.SPECTRE}, self.player)
                     or state.has_all({item_names.THOR, item_names.THOR_BUTTON_WITH_A_SKULL_ON_IT}, self.player)))
```
Can launch Nukes
### 3.21. Nova
#### 3.21.1. Any damage source
```python
    def nova_any_nobuild_damage(self, state: CollectionState) -> bool:
        return state.has_any((
            item_names.NOVA_C20A_CANISTER_RIFLE, item_names.NOVA_HELLFIRE_SHOTGUN, item_names.NOVA_PLASMA_RIFLE,
            item_names.NOVA_MONOMOLECULAR_BLADE, item_names.NOVA_BLAZEFIRE_GUNBLADE,
            item_names.NOVA_PULSE_GRENADES, item_names.NOVA_DOMINATION,
        ), self.player)
```
Anything that can deal damage
#### 3.21.2. Any Weapon
```python
    def nova_any_weapon(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.NOVA_C20A_CANISTER_RIFLE, item_names.NOVA_HELLFIRE_SHOTGUN, item_names.NOVA_PLASMA_RIFLE,
            item_names.NOVA_MONOMOLECULAR_BLADE, item_names.NOVA_BLAZEFIRE_GUNBLADE
        }, self.player)
```
Any Nova weapon

#### 3.21.3. Ranged Weapon
```python
    def nova_ranged_weapon(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.NOVA_C20A_CANISTER_RIFLE, item_names.NOVA_HELLFIRE_SHOTGUN, item_names.NOVA_PLASMA_RIFLE
        }, self.player)
```
#### 3.21.4. Anti Air Weapon
```python
    def nova_anti_air_weapon(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.NOVA_C20A_CANISTER_RIFLE, item_names.NOVA_PLASMA_RIFLE, item_names.NOVA_BLAZEFIRE_GUNBLADE
        }, self.player)
```
#### 3.21.5. Nova Splash
```python
    def nova_splash(self, state: CollectionState) -> bool:
        return (
            state.has_any({
                item_names.NOVA_HELLFIRE_SHOTGUN, item_names.NOVA_BLAZEFIRE_GUNBLADE, item_names.NOVA_PULSE_GRENADES
            }, self.player)
            or (self.advanced_tactics
                and state.has_any({item_names.NOVA_PLASMA_RIFLE, item_names.NOVA_MONOMOLECULAR_BLADE}, self.player)
            )
```
Attack that can deal with clusters of units
#### 3.21.6. Nova Dash
```python
    def nova_dash(self, state: CollectionState) -> bool:
        return state.has_any({item_names.NOVA_MONOMOLECULAR_BLADE, item_names.NOVA_BLINK}, self.player)
```
Able to past by some obstacles
#### 3.21.7. Full Stealth
```python
    def nova_full_stealth(self, state: CollectionState) -> bool:
        return state.count(item_names.NOVA_PROGRESSIVE_STEALTH_SUIT_MODULE, self.player) >= 2
```
#### 3.21.8. Heal
```python
    def nova_heal(self, state: CollectionState) -> bool:
        return state.has_any({item_names.NOVA_ARMORED_SUIT_MODULE, item_names.NOVA_STIM_INFUSION}, self.player)
```
#### 3.21.9. Escape assist
```python
def nova_escape_assist(self, state: CollectionState) -> bool:
        return state.has_any({item_names.NOVA_BLINK, item_names.NOVA_HOLO_DECOY, item_names.NOVA_IONIC_FORCE_FIELD}, self.player)
```
An ability to move out of danger