# **Individual notes**

Here are displayed notes from each developer. Notes contains strict information about particular work progress.

**NOTES:**
* **Jana Čokinová**: Vytvorila som XSL Tarnsformator  na transforácia vstupného xml na SVG pomocou xsl. 
Na základe SVG súboru reprezentujúceho dosku som vytvorila stylesheety (BeagleBoneBlack, CubieBoard, Raspberry Pi) ktoré podľa vstupného xml vytvoria výslednú vizualizáciu v SVG. Problémom bolo zoradenie "route blokov" ktoré som nakoniec vyriešila pomocou foreach cyklu a templatu pre párne a nepárne riadky (sprava doľava a zľava doprava). Značnú časť som tiež strávila pri automatickom nastavovaní šípok a nastavení pinu, no nakoniec sa mi to úspešne podarilo vyriešiť pomocou templatov pre každú dosku. 
* **Viktor Bako**:
* **Matej Vaško**: Vizualizácia dosiek pomocou SVG (Scalable Vector Graphic) prebiehala bez vážnejších komplikácií. V podstate sa stačilo oboznámiť iba so syntaxou. Samotné tvorenie obrázkov bolo intuitívne. Využívali sa základné počty, pri ktorých som sa dopúšťal chýb z nepozornosti. 