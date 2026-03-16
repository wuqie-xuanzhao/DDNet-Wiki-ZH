# World

> **来源**: DDNet Wiki (English)
> **原始标题**: World

---

{{stub}}
<translate>
<!--T:1-->
The ***game world*** is a rectangular, two-dimensional grid of tiles. Tees can interact with each other and the world through collisions, weapons, switches, and more. 

== Border Tiles == <!--T:2-->

<!--T:3-->
If [tiles](Special:MyLanguage/tiles) are placed on the border of a [map](Special:MyLanguage/map), they will repeat infinitely in the game world. Example: A tile placed at `X: 0, Y: 4` results in tiles repeating infinitely to the left.

== Killbox == <!--T:4-->

<!--T:5-->
The game world is contained within a killbox, which starts 200 tiles past the border in each cardinal direction. The killbox is made up of [kill](Special:MyLanguage/Death) tiles, but are unique in the sense that they share the standard DDRace tile [hitbox](Special:MyLanguage/Collision) rather than a kill tile hitbox. Any projectiles (grenades, bullets) will have their lifetimes ended upon impact with the killbox. This allows one to {{Grenade}} jump using the killbox as a "wall". 

<!--T:6-->
Border tiles take precedence but will not overwrite killbox tiles.

<!--T:7-->
Although it may seem possible to skip past the killbox with a [laser](tele)(Special:MyLanguage/Telegun), any tees past the killbox border will automatically be killed, even if they are positioned past the visual killbox. 
</translate>

[Category:Game-Mechanic{{#translation:}}](Category:Game-Mechanic{{#translation:}})
[Category:World{{#translation:}}](Category:World{{#translation:}})