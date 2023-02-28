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
      "minecraft:bedrock",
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
      "minecraft:bedrock",
      "minecraft:end_portal",
      "minecraft:end_portal_frame"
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