Modders can now give PawnKindDefs random chances for genetics using JecsTools.PawnKindGeneExtension on PawnKindDefs under modExtensions

In the XML snippet below, TownsFolk are given a 15% chance to have a custom GeneDef (Innsmouth Look Jaws):

```xml<?xml version="1.0" encoding="utf-8"?>
<Defs>
  <PawnKindDef Name="TownsfolkBase" Abstract="True">
    ...
    <modExtensions>
      <li Class="JecsTools.PawnKindGeneExtension">
        <genes>
          <li>
            <defName>ROM_InnsmouthLook_Jaw</defName>
            <chance>15</chance>
          </li>
    ...
```