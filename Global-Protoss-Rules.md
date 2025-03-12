# Global Rules for Protoss Faction
## 1. Basic units
Standard Tactics
```python
        item_names.ZEALOT,
        item_names.CENTURION,
        item_names.SENTINEL,
        item_names.STALKER,
        item_names.INSTIGATOR,
        item_names.SLAYER,
        item_names.DRAGOON,
        item_names.ADEPT,
```
Advanced Tactics
```python
        item_names.DARK_TEMPLAR,
        item_names.BLOOD_HUNTER,
        item_names.AVENGER,
        item_names.IMMORTAL,
        item_names.ANNIHILATOR,
        item_names.VANGUARD,
        item_names.STALWART,
```
## 2. Defense Rating
```python
pvx_defense_ratings = {
    item_names.PHOTON_CANNON: 2,
    item_names.KHAYDARIN_MONOLITH: 3,
    item_names.SHIELD_BATTERY: 1,
    item_names.NEXUS_OVERCHARGE: 2,
    item_names.CORSAIR: 1,
    item_names.MATRIX_OVERLOAD: 1,
    item_names.COLOSSUS: 1,
}
pvz_defense_ratings = {
    item_names.KHAYDARIN_MONOLITH: -2,
    item_names.COLOSSUS: 2,
    item_names.VANGUARD: 1,
    item_names.REAVER: 1,
    item_names.STALWART: 1,
}
```
## 3. Core Rules
### 3.1. Repair Odin
```python
    def protoss_repair_odin(self, state: CollectionState):
        return (
            state.has(item_names.SENTRY, self.player)
            or (self.advanced_tactics
                and state.has(item_names.SHIELD_BATTERY, self.player)
            )   
        )
```
Used in missions with Odin
### 3.2. Zealot Sentry Slayer Start
```python
    def zealot_sentry_slayer_start(self, state: CollectionState):
        """
        Created mainly for engine of destruction start, but works for other missions with no-build starts.
        """
        return (
            state.has_any({item_names.ZEALOT_WHIRLWIND, item_names.SENTRY_DOUBLE_SHIELD_RECHARGE, item_names.SLAYER_PHASE_BLINK}, self.player)
        )
```
Used in missions with early nobuild stage
### 3.3. W/A Level
```python
    def protoss_army_weapon_armor_upgrade_min_level(self, state: CollectionState) -> int:
        count: int = WEAPON_ARMOR_UPGRADE_MAX_LEVEL + 1 # +1 for Quatro
        if self.has_protoss_ground_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_PROTOSS_GROUND_WEAPON, state),
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_PROTOSS_GROUND_ARMOR, state)
            )
        if self.has_protoss_air_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_PROTOSS_AIR_WEAPON, state),
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_PROTOSS_AIR_ARMOR, state)
            )
        if self.has_protoss_ground_unit or self.has_protoss_air_unit:
            count = min(
                count,
                self.weapon_armor_upgrade_count(item_names.PROGRESSIVE_PROTOSS_SHIELDS, state),
            )
        return count
```
Checks if the player has enough W/A upgrades
### 3.4. W/A for Very Hards
```python
    def protoss_very_hard_mission_weapon_armor_level(self, state: CollectionState) -> bool:
        return self.protoss_army_weapon_armor_upgrade_min_level(state) >= self.get_very_hard_required_upgrade_level()
```
Checks if the player has L3 for Standard and L2 for Advanced tactics
### 3.5. Defense Rating
```python
    def protoss_defense_rating(self, state: CollectionState, zerg_enemy: bool) -> int:
        """
        Ability to handle defensive missions
        :param state:
        :param zerg_enemy: Whether the enemy is zerg
        """
        defense_score = sum((pvx_defense_ratings[item] for item in pvx_defense_ratings if state.has(item, self.player)))

        # No anti-air defense dict here, use an existing logic rule instead
        if zerg_enemy:
            defense_score += sum((pvz_defense_ratings[item] for item in pvz_defense_ratings if state.has(item, self.player)))
        # Advanced Tactics bumps defense rating requirements down by 2
        if self.advanced_tactics:
            defense_score += 2
        return defense_score
```
See Section 2.
### 3.6. Common Unit
```python
    def protoss_common_unit(self, state: CollectionState) -> bool:
        return state.has_any(self.basic_protoss_units, self.player)
```
See Section 1.
### 3.7. Anti Air or SoA
```python
    def protoss_any_anti_air_unit_or_soa_any_protoss(self, state: CollectionState) -> bool:
        return (
            self.protoss_any_anti_air_unit(state)
            or (
                self.spear_of_adun_presence in (SpearOfAdunPresence.option_everywhere, SpearOfAdunPresence.option_protoss)
                and self.protoss_any_anti_air_soa(state)
            )
        )
```
Very minimal AA, outside of LotV
### 3.8. Anti Air or SoA (LotV)
```python
    def protoss_any_anti_air_unit_or_soa(self, state: CollectionState) -> bool:
        return self.protoss_any_anti_air_unit(state) or self.protoss_any_anti_air_soa(state)
```
LotV version of 3.7.
### 3.9. SoA Anti Air
```python
    def protoss_any_anti_air_soa(self, state: CollectionState) -> bool:
        return (
            state.has_any((
                item_names.SOA_ORBITAL_STRIKE, item_names.SOA_SOLAR_LANCE,
                item_names.SOA_SOLAR_BOMBARDMENT, item_names.SOA_PURIFIER_BEAM,
                item_names.SOA_PYLON_OVERCHARGE,
            ), self.player)
            or state.has(item_names.SOA_PROGRESSIVE_PROXY_PYLON, self.player, 2)  # Warp-In Reinforcements
        )
```
SoA powers able to hit air units
### 3.10. Any Anti Air
```python
def protoss_any_anti_air_unit(self, state: CollectionState) -> bool:
        return (
            state.has_any((
                # Gateway
                item_names.STALKER, item_names.SLAYER, item_names.INSTIGATOR,
                item_names.DRAGOON, item_names.ADEPT,
                item_names.SENTRY, item_names.ENERGIZER,
                item_names.HIGH_TEMPLAR, item_names.SIGNIFIER, item_names.ASCENDANT, item_names.DARK_ARCHON,
                # Stargate
                item_names.PHOENIX, item_names.MIRAGE, item_names.CORSAIR,
                item_names.SCOUT, item_names.MISTWING, item_names.CALADRIUS, item_names.OPPRESSOR,
                item_names.ARBITER,
                item_names.VOID_RAY, item_names.DESTROYER, item_names.INTERCESSOR,
                item_names.CARRIER, item_names.SKYLORD, item_names.TEMPEST,
                item_names.MOTHERSHIP,
                # Buildings
                item_names.NEXUS_OVERCHARGE, item_names.PHOTON_CANNON, item_names.KHAYDARIN_MONOLITH,
            ), self.player)
            or state.has_all((item_names.SUPPLICANT, item_names.SUPPLICANT_ZENITH_PITCH), self.player)
            or state.has_all((item_names.WARP_PRISM, item_names.WARP_PRISM_PHASE_BLASTER), self.player)
            or state.has_all((item_names.WRATHWALKER, item_names.WRATHWALKER_AERIAL_TRACKING), self.player)
            or state.has_all((item_names.DISRUPTOR, item_names.DISRUPTOR_PERFECTED_POWER), self.player)
            or state.has_all((item_names.IMMORTAL, item_names.IMMORTAL_ANNIHILATOR_ADVANCED_TARGETING_MECHANICS), self.player)
            or (state.has(item_names.ANNIHILATOR, self.player)
                and state.has_any((
                    item_names.ANNIHILATOR_AERIAL_TRACKING,
                    item_names.IMMORTAL_ANNIHILATOR_ADVANCED_TARGETING_MECHANICS,
                ), self.player)
            )
            or state.has_all((item_names.SKIRMISHER, item_names.SKIRMISHER_PEER_CONTEMPT), self.player)
            or state.has_all((item_names.TRIREME, item_names.TRIREME_SOLAR_BEAM), self.player)
            or (
                state.has(item_names.DARK_TEMPLAR, self.player)
                and state.has_any((item_names.DARK_TEMPLAR_DARK_ARCHON_MELD, item_names.DARK_TEMPLAR_ARCHON_MERGE), self.player)
            )
        )
```
Anything that shoots up (or has a spell for)
### 3.11. Basic Anti Air
```python
    def protoss_basic_anti_air(self, state: CollectionState) -> bool:
        return (
            self.protoss_competent_anti_air(state)
            or state.has_any({
                item_names.PHOENIX, item_names.MIRAGE, item_names.CORSAIR, item_names.CARRIER, item_names.SKYLORD,
                item_names.SCOUT, item_names.DARK_ARCHON, item_names.MOTHERSHIP
            }, self.player)
            or state.has_all({item_names.TRIREME, item_names.TRIREME_SOLAR_BEAM}, self.player)
            or state.has_all({item_names.WRATHWALKER, item_names.WRATHWALKER_AERIAL_TRACKING}, self.player)
            or state.has_all({item_names.WARP_PRISM, item_names.WARP_PRISM_PHASE_BLASTER}, self.player)
            or self.advanced_tactics and state.has_any(
                {item_names.HIGH_TEMPLAR, item_names.SIGNIFIER,
                 item_names.SENTRY, item_names.ENERGIZER}, self.player)
            or self.protoss_can_merge_archon(state)
            or self.protoss_can_merge_dark_archon(state)
        )
```
Able to deal with few air units. See also Section 3.17.
### 3.12. Anti Armor Anti Air
```python
    def protoss_anti_armor_anti_air(self, state: CollectionState) -> bool:
        return (
            self.protoss_competent_anti_air(state)
            or state.has(item_names.SCOUT, self.player)
            or (state.has_any({item_names.IMMORTAL, item_names.ANNIHILATOR}, self.player)
                and state.has(item_names.IMMORTAL_ANNIHILATOR_ADVANCED_TARGETING_MECHANICS, self.player))
            or state.has_all({item_names.WRATHWALKER, item_names.WRATHWALKER_AERIAL_TRACKING}, self.player)
        )
```
Able to deal with beefy armored air units like Carriers or Battlecruisers. See also Section 3.17.
### 3.13. Anti Light Anti Air
```python
    def protoss_anti_light_anti_air(self, state: CollectionState) -> bool:
        return (
            self.protoss_competent_anti_air(state)
            or state.has_any({
                item_names.PHOENIX, item_names.MIRAGE, item_names.CORSAIR, item_names.CARRIER,
            }, self.player)
            or state.has_all((item_names.SKIRMISHER, item_names.SKIRMISHER_PEER_CONTEMPT), self.player)
        )
```
Able to deal with Mutas or Banshees. See also Section 3.17.
### 3.14. Common unit + Basic AA
```python
    def protoss_common_unit_basic_aa(self, state: CollectionState) -> bool:
        return self.protoss_common_unit(state) and self.protoss_basic_anti_air(state)
```
See Sections 3.6. and 3.11.
### 3.15. Common unit + Anti Light AA
```python
    def protoss_common_unit_anti_light_air(self, state: CollectionState) -> bool:
        return self.protoss_common_unit(state) and self.protoss_anti_light_anti_air(state)
```
See Sections 3.6. and 3.13.
### 3.16. Common unit + Anti Armor AA
```python
    def protoss_common_unit_anti_armor_air(self, state: CollectionState) -> bool:
        return self.protoss_common_unit(state) and self.protoss_anti_armor_anti_air(state)
```
See Sections 3.6. and 3.12.
### 3.17. Competent Anti Air
```python
    def protoss_competent_anti_air(self, state: CollectionState) -> bool:
        return (
            state.has_any({
                item_names.STALKER, item_names.SLAYER, item_names.INSTIGATOR, item_names.DRAGOON, item_names.ADEPT,
                item_names.VOID_RAY, item_names.DESTROYER, item_names.TEMPEST, item_names.SKYLORD,
            }, self.player)
            or ((
                    state.has_any({
                        item_names.PHOENIX, item_names.MIRAGE, item_names.CORSAIR, item_names.CARRIER,
                    }, self.player)
                    or state.has_all((item_names.SKIRMISHER, item_names.SKIRMISHER_PEER_CONTEMPT), self.player)
                )
                and (
                    state.has(item_names.SCOUT, self.player)
                    or state.has_all({item_names.WRATHWALKER, item_names.WRATHWALKER_AERIAL_TRACKING}, self.player)
                )
            )
            or (self.advanced_tactics
                and state.has_any({item_names.IMMORTAL, item_names.ANNIHILATOR}, self.player)
                and state.has(item_names.IMMORTAL_ANNIHILATOR_ADVANCED_TARGETING_MECHANICS, self.player)
            )
        )
```
Able to deal with almost any air
### 3.18. Blink
```python
    def protoss_has_blink(self, state: CollectionState) -> bool:
        return (
            state.has_any({item_names.STALKER, item_names.INSTIGATOR}, self.player)
            or state.has_all({item_names.SLAYER, item_names.SLAYER_PHASE_BLINK}, self.player)
            or (
                state.has(item_names.DARK_TEMPLAR_AVENGER_BLOOD_HUNTER_BLINK, self.player)
                and state.has_any({item_names.DARK_TEMPLAR, item_names.BLOOD_HUNTER, item_names.AVENGER}, self.player)
            )
        )
```
Access to Blink ability
### 3.19. Fleet
```python
    def protoss_fleet(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.CARRIER, item_names.SKYLORD, item_names.TRIREME, item_names.TEMPEST, item_names.VOID_RAY,
            item_names.DESTROYER, item_names.INTERCESSOR, item_names.DAWNBRINGER
        }, self.player)
```
Big beefy air units
### 3.20. Ground Hybrid counter
```python
    def protoss_hybrid_counter(self, state: CollectionState) -> bool:
        """
        Ground Hybrids
        """
        return (
            state.has_any({
                item_names.ANNIHILATOR, item_names.ASCENDANT, item_names.TEMPEST, item_names.CARRIER,
                item_names.SKYLORD, item_names.TRIREME, item_names.VOID_RAY,
                item_names.WRATHWALKER, item_names.VANGUARD
            }, self.player)
            or (state.has(item_names.IMMORTAL, self.player)
                or self.advanced_tactics
            ) and state.has_any({
                item_names.STALKER, item_names.DRAGOON, item_names.ADEPT, item_names.INSTIGATOR, item_names.SLAYER
            }, self.player)
        )
```
Able to deal with Hybrid, commonly present in LotV
### 3.21. Splash
```python
    def protoss_basic_splash(self, state: CollectionState) -> bool:
        return state.has_any({
            item_names.ZEALOT, item_names.COLOSSUS, item_names.VANGUARD, item_names.HIGH_TEMPLAR, item_names.SIGNIFIER,
            item_names.DARK_TEMPLAR, item_names.REAVER, item_names.ASCENDANT, item_names.DAWNBRINGER
        }, self.player)
```
Access to splash attack (deal with a lot of lings).
NOTE: Outdated, needs a revamp
### 3.22. Static defense
```python
    def protoss_static_defense(self, state: CollectionState) -> bool:
        return state.has_any({item_names.PHOTON_CANNON, item_names.KHAYDARIN_MONOLITH}, self.player)
``` 
### 3.23. Archon
```python
    def protoss_can_merge_archon(self, state: CollectionState) -> bool:
        return (state.has_any({item_names.HIGH_TEMPLAR, item_names.SIGNIFIER}, self.player)
                or state.has_all({item_names.ASCENDANT, item_names.ASCENDANT_ARCHON_MERGE}, self.player)
                or state.has_all({item_names.DARK_TEMPLAR, item_names.DARK_TEMPLAR_DARK_ARCHON_MELD}, self.player)
                )
```
Check if the player can make Archons
### 3.24. Dark Archon
```python
def protoss_can_merge_dark_archon(self, state: CollectionState) -> bool:
        return state.has(item_names.DARK_ARCHON, self.player) or state.has_all({item_names.DARK_TEMPLAR, item_names.DARK_TEMPLAR_DARK_ARCHON_MELD}, self.player)
```
Checks if the player can merge Dark Archons
### 3.25. Competent Comp
```python
    def protoss_competent_comp(self, state: CollectionState) -> bool:
        return (
                self.protoss_common_unit(state)
                and self.protoss_competent_anti_air(state)
                and self.protoss_hybrid_counter(state)
                and self.protoss_basic_splash(state)
                and self.protoss_army_weapon_armor_upgrade_min_level(state) >= 2
        )
```
See also Sections 3.3., 3.6., 3.17., 3.20., and 3.21.
### 3.26. Heal
```python
    def protoss_heal(self, state: CollectionState) -> bool:
        return (
                state.has_any((item_names.SENTRY, item_names.SHIELD_BATTERY, item_names.RECONSTRUCTION_BEAM), self.player)
                or state.has_all((item_names.CARRIER, item_names.CARRIER_REPAIR_DRONES), self.player)
        )
```
Able to heal own units

