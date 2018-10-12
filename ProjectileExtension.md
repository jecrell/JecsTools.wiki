## Gist
Allows for ranged weapons to be able to ignore walls or roofs when firing projectiles with this extension.

## In Action
![](https://cdn.discordapp.com/attachments/422799545290981386/500314795686232075/Demo-ProjectileExtension.gif)
> Modified gun on the left can shoot through walls.

## Example Component (Use this!)
Here is an XML example (parts have been removed with <...>s) of the Bats I use in the Rim of Madness - Vampire mod.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <ThingDef ParentName="BaseBullet">
    <defName>Test_Bullet</defName>
    <label>magic bullet</label>
    <graphicData>
      <texPath>Things/Projectile/Bullet_Big</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <projectile>
      <damageDef>Bullet</damageDef>
      <damageAmountBase>25</damageAmountBase>
      <stoppingPower>1.5</stoppingPower>
      <speed>100</speed>
    </projectile>
	<modExtensions>
	  <li Class="JecsTools.ProjectileExtension">
	    <passesWalls>true</passesWalls>
	  </li>
	</modExtensions>
  </ThingDef>
</Defs>
```