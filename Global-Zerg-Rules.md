# Global Rules for Zerg Faction
## 1. Basic units
Standard Tactics:
```python
        item_names.ZERGLING,
        item_names.SWARM_QUEEN,
        item_names.ROACH,
        item_names.HYDRALISK,
```
Advanced tactics:
```python
        item_names.PYGALISK,
        item_names.INFESTOR,
        item_names.ABERRATION,
```
There was proposal of removing Zerglings and Pygalisks from those lists as they don't work in most early missions than they do
### 2. Defense Score
```python
zvx_defense_ratings = {
    # Note that this doesn't include Kerrigan because this is just for race swaps, which doesn't involve her (for now)
    item_names.SPINE_CRAWLER: 2,
    # w/ Twin Drones: 1
    item_names.SWARM_QUEEN: 1,
    item_names.SWARM_HOST: 1,
    # impaler: 3
    #  "Hardened Tentacle Spines (Impaler)": 2
    # lurker: 1
    #  "Seismic Spines (Lurker)": 2
    #  "Adapted Spines (Lurker)": 1
    # brood lord : 2
    # corpser roach: 1
    # creep tumors (swarm queen or overseer): 1
    # w/ malignant creep: 1
    item_names.INFESTED_SIEGE_BREAKERS: 5,
    # "Graduating Range": 1,
    item_names.INFESTED_BUNKER: 3,
}
# zvz_defense_ratings = {
    # corpser roach: 1
    # primal igniter: 2
    # lurker: 1
    # w/ adapted spines: -1
    # impaler: -1
# }
zvx_air_defense_ratings = {
    item_names.SPORE_CRAWLER: 2,
    # w/ Twin Drones: 1
    item_names.INFESTED_MISSILE_TURRET: 2,
}
```
Note: Infested Siege Breakers are mercs and should be replaced by Infested Tanks with ammo supply
## 3. Core Rules
### 3.1. Repair Odin
```python
    def zerg_repair_odin(self, state: CollectionState):
        return (
            state.has_all({item_names.SWARM_QUEEN_BIO_MECHANICAL_TRANSFUSION, item_names.SWARM_QUEEN}, self.player)
            or (self.advanced_tactics
                and state.has(item_names.SWARM_QUEEN, self.player)
            )   
        )
```
Used on missions with Odin as Zerg
### 3.2. Zergling Hydra Roach Start
```python
    def zergling_hydra_roach_start(self, state: CollectionState):
        """
        Created mainly for engine of destruction start, but works for other missions with no-build starts.
        """
        return (
            state.has_any({item_names.ZERGLING_ADRENAL_OVERLOAD, item_names.HYDRALISK_FRENZY, item_names.ROACH_HYDRIODIC_BILE}, self.player)
        )
```
### 3.3. Defense Score
```python
    def zerg_defense_rating(self, state: CollectionState, zerg_enemy: bool, air_enemy: bool = True) -> int:
        """
        Ability to handle defensive missions
        :param state:
        :param zerg_enemy: Whether the enemy is zerg
        :param air_enemy: Whether the enemy attacks with air
        """
        defense_score = sum((zvx_defense_ratings[item] for item in zvx_defense_ratings if state.has(item, self.player)))
        # Twin Drones
        if state.has(item_names.TWIN_DRONES, self.player):
            if state.has(item_names.SPINE_CRAWLER, self.player):
                defense_score += 1
            if state.has(item_names.SPORE_CRAWLER, self.player) and air_enemy:
                defense_score += 1
        # Impaler
        if self.morph_impaler(state):
            defense_score += 3
            if state.has(item_names.IMPALER_HARDENED_TENTACLE_SPINES, self.player):
                defense_score += 1
            if zerg_enemy:
                defense_score += -1
        # Lurker
        if self.morph_lurker(state):
            defense_score += 1
            if state.has(item_names.LURKER_SEISMIC_SPINES, self.player):
                defense_score += 2
            if state.has(item_names.LURKER_ADAPTED_SPINES, self.player) and not zerg_enemy:
                defense_score += 1
            if zerg_enemy:
                defense_score += 1
        # Brood Lord
        if self.morph_brood_lord(state):
            defense_score += 2
        # Corpser Roach
        if state.has_all({item_names.ROACH, item_names.ROACH_CORPSER_STRAIN}, self.player):
            defense_score += 1
            if zerg_enemy:
                defense_score += 1
        # Igniter
        if self.morph_igniter(state) and zerg_enemy:
            defense_score += 2
        # Creep Tumors
        if state.has_any({item_names.SWARM_QUEEN, item_names.OVERLORD_OVERSEER_ASPECT}, self.player):
            if not zerg_enemy:
                defense_score += 1
            if state.has(item_names.MALIGNANT_CREEP, self.player):
                defense_score += 1
        # Infested Siege Breakers
        if state.has_all({item_names.INFESTED_SIEGE_BREAKERS, item_names.SIEGE_TANK_GRADUATING_RANGE}, self.player):
            defense_score += 1

        # General enemy-based rules
        if air_enemy:
            defense_score += sum((zvx_air_defense_ratings[item] for item in zvx_air_defense_ratings if state.has(item, self.player)))
            # spore and missile turret should not stack for defense rating
            if state.has_all({item_names.SPORE_CRAWLER, item_names.INFESTED_MISSILE_TURRET}, self.player):
                defense_score -= 2
        # Advanced Tactics bumps defense rating requirements down by 2
        if self.advanced_tactics:
            defense_score += 2
        return defense_score
```
Defense score. See also Section 2.
### 3.4. W/A Upgrade Level
```python
    def zerg_army_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        count: int = WEAPON_ARMOR_UPGRADE_MAX_LEVEL
        if self.has_zerg_melee_unit:
            count = min(count, self.zerg_melee_weapon_armor_upgrade_min_level(state))
        if self.has_zerg_ranged_unit:
            count = min(count, self.zerg_ranged_weapon_armor_upgrade_min_level(state))
        if self.has_zerg_air_unit:
            count = min(count, self.zerg_flyer_weapon_armor_upgrade_min_level(state))
        return count
```
W/A upgrade level for available unit types in the world. See Sections 3.5., 3.6., and 3.7.
### 3.5. Melee Units W/A
```python
    def zerg_melee_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        return min(
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_MELEE_ATTACK, state),
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_GROUND_CARAPACE, state),
        )
```
W/A upgrades for Zerg melee units
### 3.6. Ranged Units W/A
```python
    def zerg_ranged_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        return min(
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_MISSILE_ATTACK, state),
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_GROUND_CARAPACE, state),
        )
```
W/A ugrades for Zerg ground ranged units
### 3.7. Zerg Air W/A
```python
    def zerg_flyer_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        return min(
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_FLYER_ATTACK, state),
            self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_ZERG_FLYER_CARAPACE, state),
        )
```
W/A upgrades for Zerg air units
### 3.8. Zerg Very Hard W/A
```python
    def zerg_very_hard_mission_weapon_armor_level(self, state: CollectionState) -> bool:
        return self.zerg_army_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
```
Level 3 for Standard tactics, Level 2 for Advanced
### 3.9. Common unit
```python
    def zerg_common_unit(self, state: CollectionState) -> bool:
        return state.has_any(self.basic_zerg_units, self.player)
```
Any Basic unit, see Section 1.
### 3.10. Anti Air
```python
    def zerg_competent_anti_air(self, state: CollectionState) -> bool:
        return (
            state.has_any({item_names.HYDRALISK, item_names.MUTALISK, item_names.CORRUPTOR, item_names.BROOD_QUEEN}, self.player)
            or state.has_all({item_names.SWARM_HOST, item_names.SWARM_HOST_PRESSURIZED_GLANDS}, self.player)
            or state.has_all({item_names.SCOURGE, item_names.SCOURGE_RESOURCE_EFFICIENCY}, self.player)
            or (self.advanced_tactics and state.has(item_names.INFESTOR, self.player))
        )
```
Able to deal with more then few air units
### 3.11. Kerrigan or any AA
```python
    def zerg_kerrigan_or_any_anti_air(self, state: CollectionState) -> bool:
        return self.kerrigan_unit_available or self.zerg_any_anti_air(state)
```
See Section 3.12.
### 3.12. Any anti air
```python
    def zerg_any_anti_air(self, state: CollectionState) -> bool:
        return (
            state.has_any((
                item_names.HYDRALISK, item_names.SWARM_QUEEN,
                item_names.BROOD_QUEEN, item_names.MUTALISK, item_names.CORRUPTOR, item_names.SCOURGE,
                item_names.INFESTOR,
                item_names.INFESTED_MARINE, item_names.INFESTED_LIBERATOR,
                item_names.SPORE_CRAWLER, item_names.INFESTED_MISSILE_TURRET,
                item_names.INFESTED_BUNKER,
                item_names.HUNTER_KILLERS, item_names.THORNSHELL,
            ), self.player)
            or state.has_all((item_names.SWARM_HOST, item_names.SWARM_HOST_PRESSURIZED_GLANDS), self.player)
            or state.has_all((item_names.ABERRATION, item_names.ABERRATION_PROGRESSIVE_BANELING_LAUNCH), self.player)
            or state.has_all((item_names.INFESTED_DIAMONDBACK, item_names.INFESTED_DIAMONDBACK_PROGRESSIVE_FUNGAL_SNARE), self.player)
            or self.morph_ravager(state)
            or self.morph_viper(state)
            or self.morph_devourer(state)
            or (self.morph_guardian(state) and state.has(item_names.GUARDIAN_PRIMAL_ADAPTATION, self.player))
        )
```
### 3.13. Basic Anti Air
```python
    def zerg_basic_anti_air(self, state: CollectionState) -> bool:
        return self.zerg_basic_kerriganless_anti_air(state) or self.kerrigan_unit_available
```
See also Section 3.14.
### 3.14. Basic Anti Air without counting Kerrigan
```python
    def zerg_basic_kerriganless_anti_air(self, state: CollectionState) -> bool:
        return (
            self.zerg_competent_anti_air(state) or state.has_any({item_names.SWARM_QUEEN, item_names.SCOURGE}, self.player)
            or (self.advanced_tactics and state.has_any({item_names.SPORE_CRAWLER, item_names.INFESTED_MISSILE_TURRET}, self.player))
        )
```
Able to deal with few air units
### 3.15. Air to Air
``` python
    def zerg_basic_air_to_air(self, state: CollectionState) -> bool:
        return (
            state.has_any({
                item_names.MUTALISK, item_names.CORRUPTOR, item_names.BROOD_QUEEN, item_names.SCOURGE,
                item_names.INFESTED_LIBERATOR
            }, self.player)
            or self.morph_devourer(state)
            or self.morph_viper(state)
            or (
                self.morph_guardian(state) and state.has(item_names.GUARDIAN_PRIMAL_ADAPTATION, self.player)
            )
        )
```
Any air unit that shoots up
### 3.16. Air to Ground
```python
    def zerg_basic_air_to_ground(self, state: CollectionState) -> bool:
        return (
            state.has_any({
                item_names.MUTALISK, item_names.INFESTED_BANSHEE
            }, self.player)
            or self.morph_guardian(state)
            or self.morph_brood_lord(state)
            or (
                self.morph_devourer(state) and state.has(item_names.DEVOURER_PRESCIENT_SPORES, self.player)
            )
        )
```
### 3.17. Versatile Air
```python
    def zerg_versatile_air(self, state: CollectionState) -> bool:
        return self.zerg_basic_air_to_air(state) and self.zerg_basic_air_to_ground(state)
```
See Sections 3.15. and 3.16.
### 3.18. Tank With Ammo
```python
    def zerg_infested_tank_with_ammo(self, state: CollectionState) -> bool:
        return (
                state.has(item_names.INFESTED_SIEGE_TANK, self.player)
                and (
                        state.has_all({item_names.INFESTOR, item_names.INFESTOR_INFESTED_TERRAN}, self.player)
                        or state.has(item_names.INFESTED_BUNKER, self.player)
                        or state.count(item_names.INFESTED_SIEGE_TANK_PROGRESSIVE_AUTOMATED_MITOSIS, self.player) >= (1 if self.advanced_tactics else 2)
                )
        )
```
Checks if the player can use the infested tank long range attack
### 3.19. Morph Baneling
```python
    def morph_baneling(self, state: CollectionState) -> bool:
        return (
            (state.has(item_names.ZERGLING, self.player) or self.morphling_enabled)
            and state.has(item_names.ZERGLING_BANELING_ASPECT, self.player)
        )
```
Checks if Banelings are available
### 3.20. Morph Ravager
```python
    def morph_ravager(self, state: CollectionState) -> bool:
        return (
            (state.has(item_names.ROACH, self.player) or self.morphling_enabled)
            and state.has(item_names.ROACH_RAVAGER_ASPECT, self.player)
        )
```
Checks if Ravagers are available
### 3.21. Morph Brood Lord
```python
    def morph_brood_lord(self, state: CollectionState) -> bool:
        return (
            (state.has_any({item_names.MUTALISK, item_names.CORRUPTOR}, self.player) or self.morphling_enabled)
            and state.has(item_names.MUTALISK_CORRUPTOR_BROOD_LORD_ASPECT, self.player)
        )
```
Checks if Brood Lords are available
### 3.22. Morph Guardian
```python
    def morph_guardian(self, state: CollectionState) -> bool:
        return (
            (state.has_any({item_names.MUTALISK, item_names.CORRUPTOR}, self.player) or self.morphling_enabled)
            and state.has(item_names.MUTALISK_CORRUPTOR_GUARDIAN_ASPECT, self.player)
        )
```
Checks if Guardians are available
### 3.23. Morph Viper
```python
    def morph_viper(self, state: CollectionState) -> bool:
        return (
            (state.has_any({item_names.MUTALISK, item_names.CORRUPTOR}, self.player) or self.morphling_enabled)
            and state.has(item_names.MUTALISK_CORRUPTOR_VIPER_ASPECT, self.player)
        )
```
Checks if Vipers are available
### 3.24. Morph Devourer
```python
    def morph_devourer(self, state: CollectionState) -> bool:
        return (
            (state.has_any({item_names.MUTALISK, item_names.CORRUPTOR}, self.player) or self.morphling_enabled)
            and state.has(item_names.MUTALISK_CORRUPTOR_DEVOURER_ASPECT, self.player)
        )
```
Checks if Devourers are available
### 3.25. Morph Impaler
```python
    def morph_impaler(self, state: CollectionState) -> bool:
        return (
            (state.has(item_names.HYDRALISK, self.player) or self.morphling_enabled)
            and state.has(item_names.HYDRALISK_IMPALER_ASPECT, self.player)
        )
```
Checks if Impalers are available
### 3.26. Morph Lurker
```python
    def morph_lurker(self, state: CollectionState) -> bool:
        return (
            (state.has(item_names.HYDRALISK, self.player) or self.morphling_enabled)
            and state.has(item_names.HYDRALISK_LURKER_ASPECT, self.player)
        )
```
Checks if Lurkers are available
### 3.27. Morph Lurker or Impaler
```python
    def morph_impaler_or_lurker(self, state: CollectionState) -> bool:
        return self.morph_impaler(state) or self.morph_lurker(state)
```
See Sections 3.25. and 3.26.
### 3.28. Morph Primal Igniter
```python
    def morph_igniter(self, state: CollectionState) -> bool:
        return (
            (state.has(item_names.ROACH, self.player) or self.morphling_enabled)
            and state.has(item_names.ROACH_PRIMAL_IGNITER_ASPECT, self.player)
        )
```
Checks if Primal Igniters are available
### 3.29. Morph Tyrranozor
```python
    def morph_tyrannozor(self, state: CollectionState) -> bool:
        return (
            state.has(item_names.ULTRALISK_TYRANNOZOR_ASPECT, self.player)
            and (state.has(item_names.ULTRALISK, self.player) or self.morphling_enabled)
        )
```
Checks if Tyrranozors are available
### 3.30. Competent Composition
```python
    def zerg_competent_comp(self, state: CollectionState) -> bool:
        if self.zerg_army_weapon_armor_upgrade_min_level(state) < 2:
            return False
        advanced = self.advanced_tactics
        core_unit = state.has_any({item_names.ROACH, item_names.ABERRATION, item_names.ZERGLING}, self.player)
        support_unit = (
            state.has_any({item_names.SWARM_QUEEN, item_names.HYDRALISK}, self.player)
            or self.morph_brood_lord(state)
            or advanced and (
                state.has_any({item_names.INFESTOR, item_names.DEFILER}, self.player)
                or self.morph_viper(state)
            )
        )
        if core_unit and support_unit:
            return True
        vespene_unit = (
            state.has_any({item_names.ULTRALISK, item_names.ABERRATION}, self.player)
            or advanced and self.morph_viper(state)
        )
        return vespene_unit and state.has_any({item_names.ZERGLING, item_names.SWARM_QUEEN}, self.player)
```
Checks if the player is able to deal with harder missions, ignoring anti air requirements
### 3.31. Comon unit + Basic AA
```python
    def zerg_common_unit_basic_aa(self, state: CollectionState) -> bool:
        return self.zerg_common_unit(state) and self.zerg_basic_anti_air(state)
```
See Sections 3.9. and 3.13.
### 3.32. Common Unit + Competent AA
```python
    def zerg_common_unit_competent_aa(self, state: CollectionState) -> bool:
        return self.zerg_common_unit(state) and self.zerg_competent_anti_air(state)
```
See Sections 3.9. and 3.10.
### 3.33. Competent Comp + Basic AA
```python
    def zerg_competent_comp_basic_aa(self, state: CollectionState) -> bool:
        return self.zerg_competent_comp(state) and self.zerg_basic_anti_air(state)
```
See Sections 3.13. and 3.30.
### 3.34. Competent Comp + Competent AA
```python
    def zerg_competent_comp_competent_aa(self, state: CollectionState) -> bool:
        return self.zerg_competent_comp(state) and self.zerg_competent_anti_air(state)
```
See Sections 3.10. and 3.30.
### 3.35. Spread Creep
```python
def spread_creep(self, state: CollectionState) -> bool:
        return self.advanced_tactics or state.has_any({item_names.SWARM_QUEEN, item_names.OVERLORD_OVERSEER_ASPECT}, self.player)
```
Required to be able to reach an objective
### 3.36. Mineral Dump
```python
    def zerg_mineral_dump(self, state: CollectionState) -> bool:
        return (
                state.has_any({item_names.ZERGLING, item_names.PYGALISK, item_names.INFESTED_BUNKER}, self.player)
                or state.has_all({item_names.SWARM_QUEEN, item_names.SWARM_QUEEN_RESOURCE_EFFICIENCY}, self.player)
                or (
                        self.advanced_tactics
                        and self.spread_creep(state)
                        and state.has(item_names.SPINE_CRAWLER, self.player)
                )
        )
```
Able to make units spending only Minerals. See also Section 3.35.
### 3.37. Big Monsters
```python
    def zerg_big_monsters(self, state: CollectionState) -> bool:
        """
        Durable units with some capacity for damage
        """
        return (
            self.morph_tyrannozor(state)
            or state.has_any((item_names.ABERRATION, item_names.ULTRALISK), self.player)
            or (self.spread_creep(state) and state.has(item_names.INFESTED_BUNKER, self.player))
        )
```
### 3.38. Base Trasher
```python
    def zerg_base_buster(self, state: CollectionState) -> bool:
        """Powerful and sustainable zerg anti-ground for busting big bases; anti-air not included"""
        return (
            (
                self.zerg_melee_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
                and (
                    self.morph_tyrannozor(state)
                    or (
                        state.has(item_names.ULTRALISK, self.player)
                        and state.has_any((item_names.ULTRALISK_TORRASQUE_STRAIN, item_names.ULTRALISK_CHITINOUS_PLATING), self.player)
                    )
                )
                and state.has(item_names.SWARM_QUEEN, self.player)  # Healing to sustain the frontline
            ) or (
                self.zerg_ranged_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
                and (
                    self.morph_impaler(state)
                    or self.morph_lurker(state) and state.has_any((item_names.LURKER_SEISMIC_SPINES, item_names.LURKER_ADAPTED_SPINES), self.player)
                    or state.has_all((
                        item_names.ROACH, item_names.ROACH_CORPSER_STRAIN, item_names.ROACH_ADAPTIVE_PLATING, item_names.ROACH_GLIAL_RECONSTITUTION,
                    ), self.player)
                    or self.morph_igniter(state) and state.has(item_names.PRIMAL_IGNITER_PRIMAL_TENACITY, self.player)
                    or state.has_all((item_names.INFESTOR, item_names.INFESTOR_INFESTED_TERRAN), self.player)
                    or state.has_any((
                        item_names.INFESTED_BANSHEE, item_names.INFESTED_DIAMONDBACK, item_names.INFESTED_MARINE,
                    ), self.player)
                    or self.spread_creep(state) and state.has(item_names.INFESTED_BUNKER, self.player)
                    or self.zerg_infested_tank_with_ammo(state)
                    # Highly-upgraded swarm hosts may also work, but that would require promoting many upgrades to progression
                )
            ) or (
                self.zerg_flyer_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
                and (
                    self.morph_brood_lord(state)
                    or self.morph_guardian(state) and state.has_all((item_names.GUARDIAN_PROPELLANT_SACS, item_names.GUARDIAN_SORONAN_ACID), self.player)
                    # Highly-upgraded anti-ground devourers would also be good
                )
            )
        )
```
Note Banshees in the Ranged W/A requirements look like a bug (Should be in air group)
### 3.39. Competent Defense
```python
    def zerg_competent_defense(self, state: CollectionState) -> bool:
        return (
            self.zerg_common_unit(state)
            and (
                (
                    state.has(item_names.SWARM_HOST, self.player)
                    or self.morph_brood_lord(state)
                    or self.morph_impaler_or_lurker(state)
                    or state.has_all({item_names.INFESTED_LIBERATOR, item_names.INFESTED_LIBERATOR_DEFENDER_MODE}, self.player)
                ) or (
                    self.advanced_tactics
                    and (self.morph_viper(state)
                         or state.has(item_names.SPINE_CRAWLER, self.player))
                )
            )
        )
```
### 3.40. Kerrigan
#### 3.40.1. Basic Kerrigan
```python
    def basic_kerrigan(self, state: CollectionState) -> bool:
        # One active ability that can be used to defeat enemies directly on Standard
        if (not self.advanced_tactics
            and not state.has_any({
                item_names.KERRIGAN_KINETIC_BLAST, item_names.KERRIGAN_LEAPING_STRIKE,
                item_names.KERRIGAN_CRUSHING_GRIP, item_names.KERRIGAN_PSIONIC_SHIFT,
                item_names.KERRIGAN_SPAWN_BANELINGS
            }, self.player)
        ):
            return False
        # Two non-ultimate abilities
        count = 0
        for item in (
                item_names.KERRIGAN_KINETIC_BLAST, item_names.KERRIGAN_LEAPING_STRIKE, item_names.KERRIGAN_HEROIC_FORTITUDE,
                item_names.KERRIGAN_CHAIN_REACTION, item_names.KERRIGAN_CRUSHING_GRIP, item_names.KERRIGAN_PSIONIC_SHIFT,
                item_names.KERRIGAN_SPAWN_BANELINGS, item_names.KERRIGAN_INFEST_BROODLINGS, item_names.KERRIGAN_FURY
        ):
            if state.has(item, self.player):
                count += 1
            if count >= 2:
                return True
        return False
```
#### 3.40.2. Two Kerrigan Actives
```python
    def two_kerrigan_actives(self, state: CollectionState) -> bool:
        count = 0
        for i in range(7):
            if state.has_any(kerrigan_actives[i], self.player):
                count += 1
        return count >= 2
```
#### 3.40.3. Kerrigan levels
```python
    def kerrigan_levels(self, state: CollectionState, target: int) -> bool:
        if self.story_levels_granted or not self.kerrigan_unit_available:
            return True  # Levels are granted
        if (self.kerrigan_levels_per_mission_completed > 0
            and self.kerrigan_levels_per_mission_completed_cap > 0
            and not self.is_item_placement(state)
        ):
            # Levels can be granted from mission completion.
            # Item pool filtering isn't aware of missions beaten. Assume that missions beaten will fulfill this rule.
            return True
        # Levels from missions beaten
        levels = self.kerrigan_levels_per_mission_completed * state.count_group("Missions", self.player)
        if self.kerrigan_levels_per_mission_completed_cap != -1:
            levels = min(levels, self.kerrigan_levels_per_mission_completed_cap)
        # Levels from items
        for kerrigan_level_item in kerrigan_levels:
            level_amount = get_full_item_list()[kerrigan_level_item].number
            item_count = state.count(kerrigan_level_item, self.player)
            levels += item_count * level_amount
        # Total level cap
        if self.kerrigan_total_level_cap != -1:
            levels = min(levels, self.kerrigan_total_level_cap)

        return levels >= target
```
Calculated Kerrigan level
