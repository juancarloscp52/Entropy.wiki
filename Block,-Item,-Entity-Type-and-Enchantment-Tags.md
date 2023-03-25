# Available Block Tags
The following block tags allows entropy to decide which blocks are affected by events.
These tags are located at `data/entropy/tags/blocks`
Click to expand:
<details>
<summary><b><h3><code>entropy:ignored_by_midas_touch</code></h3></b></summary>
Contains blocks that will not be converted by the midas touch event.

  ```json
  {
    "replace": false,
    "values": [
      "#entropy:not_replaced_by_events",
      "minecraft:air",
      "minecraft:gold_block",
      "minecraft:gold_ore",
      "minecraft:raw_gold_block",
      "minecraft:nether_gold_ore"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:not_replaced_by_events</code></h3></b></summary>
Contains blocks that events which place structures in the world will not replace (bedrock for example).

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:bedrock",
      "minecraft:end_portal",
      "minecraft:end_portal_frame"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:not_replaced_by_zeus_ult</code></h3></b></summary>
Similar to <code>entropy:not_replaced_by_events</code> but without bedrock and only for the Zeus Ult event.

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:end_portal",
      "minecraft:end_portal_frame"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:shown_during_xray</code></h3></b></summary>
Contains blocks that are visible when the XRay event is active.

  ```json
{
  "replace": false,
  "values": [
    {
      "id": "#c:ores",
      "required": false
    },
    "minecraft:coal_block",
    "minecraft:iron_ore",
    "minecraft:raw_iron_block",
    "minecraft:iron_block",
    "minecraft:raw_copper_block",
    "minecraft:copper_block",
    "minecraft:raw_gold_block",
    "minecraft:gold_block",
    "minecraft:diamond_block",
    "minecraft:ancient_debris",
    "minecraft:netherite_block",
    "minecraft:lapis_block",
    "minecraft:emerald_block",
    "minecraft:redstone_block",
    "minecraft:bedrock",
    "minecraft:obsidian"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:void_sight_breaks</code></h3></b></summary>
Contains blocks that the Void Sight event will break instead of replace with air (containers, such as chests).

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:bedrock",
      "minecraft:end_portal",
      "minecraft:end_portal_frame"
    ]
  }
  ```
</details>

***
# Available Enchantment Tags
The following Enchantment tags allows entropy to decide which enchantings are affected by events.These tags are located at `data/entropy/tags/enchantment`
<details>
<summary><b><h3><code>entropy:do_not_enchant_with</code></h3></b></summary>
Contains enchantments that the Randomize Armor event will not use to enchant armor with.

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:binding_curse",
      "minecraft:vanishing_curse"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:do_not_enchant_with</code></h3></b></summary>
Contains enchantments that are not removed from items by the Remove Enchantments event.
This tag group is empty by default.
</details>

***
# Available Entity Type Tags
The following entity type tags allows entropy to decide which entities are affected by events. These tags are located at `data/entropy/tags/entity_types`
<details>
<summary><b><h3><code>entropy:do_not_damage</code></h3></b></summary>
Contains entities that won't be affected by Death Sight.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:do_not_explode</code></h3></b></summary>
Contains entities that will not get killed by the Explode Nearby Entities event. An explosion is still created at the position of entities in this tag.

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:ender_dragon",
      "minecraft:player"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:do_not_fling</code></h3></b></summary>
Contains entities that will not get flung by the Fling Entities event.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:do_not_highlight</code></h3></b></summary>
Contains entities that will not get highlighted by the events that highlight entities. 
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:do_not_ignite</code></h3></b></summary>
Contains entities that will not get ignited by the Ignite Nearby Entities event.

  ```json
  {
    "replace": false,
    "values": [
      "minecraft:player"
    ]
  }
  ```
</details>
<details>
<summary><b><h3><code>entropy:do_not_levitate</code></h3></b></summary>
Contains entities that will not levitate when the levitation event is active.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:ignored_by_forcefield_and_entity_magnet</code></h3></b></summary>
Contains entities that will not be affected by the forcefield and entity magnet events.

  ```json
{
  "replace": false,
  "values": [
    "minecraft:area_effect_cloud",
    "minecraft:end_crystal",
    "minecraft:glow_item_frame",
    "minecraft:item_frame",
    "minecraft:leash_knot",
    "minecraft:lightning_bolt",
    "minecraft:marker",
    "minecraft:painting",
    "minecraft:player"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:ignored_by_midas_touch</code></h3></b></summary>
Contains entities that will not be converted by midas touch.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:not_invisible</code></h3></b></summary>
Contains entities that will stay visible during the Invisible Everyone event.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:no_rainbow_trail</code></h3></b></summary>
Contains entities that will not have a rainbow trail when Rainbow Trail event is enabled. This tag group is empty by default.
</details>

***
# Available Item Tags
The following item tags allows entropy to decide which items are affected and/or spawned by events. These tags are located at `data/entropy/tags/items`
<details>
<summary><b><h3><code>c:spawn_eggs</code></h3></b></summary>
A common tag containing all spawn eggs. Fabric's conventional tags api doesn't have this.

  ```json
{
  "replace": false,
  "values": [
    "minecraft:allay_spawn_egg",
    "minecraft:axolotl_spawn_egg",
    "minecraft:bat_spawn_egg",
    "minecraft:bee_spawn_egg",
    "minecraft:blaze_spawn_egg",
    "minecraft:cat_spawn_egg",
    "minecraft:camel_spawn_egg",
    "minecraft:cave_spider_spawn_egg",
    "minecraft:chicken_spawn_egg",
    "minecraft:cod_spawn_egg",
    "minecraft:cow_spawn_egg",
    "minecraft:creeper_spawn_egg",
    "minecraft:dolphin_spawn_egg",
    "minecraft:donkey_spawn_egg",
    "minecraft:drowned_spawn_egg",
    "minecraft:elder_guardian_spawn_egg",
    "minecraft:ender_dragon_spawn_egg",
    "minecraft:enderman_spawn_egg",
    "minecraft:endermite_spawn_egg",
    "minecraft:evoker_spawn_egg",
    "minecraft:fox_spawn_egg",
    "minecraft:frog_spawn_egg",
    "minecraft:ghast_spawn_egg",
    "minecraft:glow_squid_spawn_egg",
    "minecraft:goat_spawn_egg",
    "minecraft:guardian_spawn_egg",
    "minecraft:hoglin_spawn_egg",
    "minecraft:horse_spawn_egg",
    "minecraft:husk_spawn_egg",
    "minecraft:iron_golem_spawn_egg",
    "minecraft:llama_spawn_egg",
    "minecraft:magma_cube_spawn_egg",
    "minecraft:mooshroom_spawn_egg",
    "minecraft:mule_spawn_egg",
    "minecraft:ocelot_spawn_egg",
    "minecraft:panda_spawn_egg",
    "minecraft:parrot_spawn_egg",
    "minecraft:phantom_spawn_egg",
    "minecraft:pig_spawn_egg",
    "minecraft:piglin_spawn_egg",
    "minecraft:piglin_brute_spawn_egg",
    "minecraft:pillager_spawn_egg",
    "minecraft:polar_bear_spawn_egg",
    "minecraft:pufferfish_spawn_egg",
    "minecraft:rabbit_spawn_egg",
    "minecraft:ravager_spawn_egg",
    "minecraft:salmon_spawn_egg",
    "minecraft:sheep_spawn_egg",
    "minecraft:shulker_spawn_egg",
    "minecraft:silverfish_spawn_egg",
    "minecraft:skeleton_spawn_egg",
    "minecraft:skeleton_horse_spawn_egg",
    "minecraft:slime_spawn_egg",
    "minecraft:snow_golem_spawn_egg",
    "minecraft:spider_spawn_egg",
    "minecraft:squid_spawn_egg",
    "minecraft:stray_spawn_egg",
    "minecraft:strider_spawn_egg",
    "minecraft:tadpole_spawn_egg",
    "minecraft:trader_llama_spawn_egg",
    "minecraft:tropical_fish_spawn_egg",
    "minecraft:turtle_spawn_egg",
    "minecraft:vex_spawn_egg",
    "minecraft:villager_spawn_egg",
    "minecraft:vindicator_spawn_egg",
    "minecraft:wandering_trader_spawn_egg",
    "minecraft:warden_spawn_egg",
    "minecraft:witch_spawn_egg",
    "minecraft:wither_spawn_egg",
    "minecraft:wither_skeleton_spawn_egg",
    "minecraft:wolf_spawn_egg",
    "minecraft:zoglin_spawn_egg",
    "minecraft:zombie_spawn_egg",
    "minecraft:zombie_horse_spawn_egg",
    "minecraft:zombie_villager_spawn_egg",
    "minecraft:zombified_piglin_spawn_egg"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:banned</code></h3></b></summary>
A tag meant for unifying the contents of <code>entropy:does_not_drop_randomly</code> and <code>entropy:does_not_rain</code>

  ```json
{
  "replace": false,
  "values": [
    "#c:spawn_eggs",
    "minecraft:debug_stick",
    "minecraft:command_block",
    "minecraft:chain_command_block",
    "minecraft:repeating_command_block",
    "minecraft:barrier",
    "minecraft:structure_block",
    "minecraft:structure_void"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:does_not_drop_randomly</code></h3></b></summary>
Contains items that are will not drop when random drops are active. By default, this contains the <code>entropy:banned</code> tag.

  ```json
{
  "replace": false,
  "values": [
    "#entropy:banned"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:does_not_rain</code></h3></b></summary>
Contains items that will not rain during the Item Rain event. By default, this contains the <code>entropy:banned</code> tag.

  ```json
{
  "replace": false,
  "values": [
    "#entropy:banned"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:do_not_curse</code></h3></b></summary>
Contains items that will not get cursed by the Curse Random Gear event.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:do_not_damage</code></h3></b></summary>
Contains items that will not get damaged by the Damage Items event.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:ignored_by_midas_touch</code></h3></b></summary>
Contains items that will not get converted by midas touch.

  ```json
{
  "replace": false,
  "values": [
    "minecraft:air"
  ]
}
  ```
</details>
<details>
<summary><b><h3><code>entropy:unfixable</code></h3></b></summary>
Contains items that won't be fixed by the Fix Items event.
This tag group is empty by default.
</details>
<details>
<summary><b><h3><code>entropy:midas_touch_golden_items</code></h3></b></summary>
Contains gold items that midas touch event will not attempt to swap.

  ```json
{
    "replace": false,
    "values": [
      {
        "id": "#minecraft:piglin_loved",
        "required": false
      },
      "minecraft:gold_nugget"
    ]
}
  ```
</details>