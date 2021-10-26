# Welcome to the CKM-mirror wiki!

This repository is based on a mirror of published archetypes and templates from the international openEHR Clinical Knowledge Manager (CKM)

## Bakgrund 

GIT är ett versionshanteringssystem som används för t.ex. mjukvaruutveckling, Github erbjuder ett webgränssnitt, APIer och klientprogram för att interagera med sin GIT-server. Regionen har ett avtal med Github och ett eget utrymme där. 

## Flödet via CKM till olika delar av Github 

* Centralt innehåll från webbapplikationen CKM https://ckm.openehr.org/ckm/  -->   
* --> ...speglas automatiskt regelbundet till https://github.com/openEHR/CKM-mirror 
* --> ...de internationella ändringarna där kan (idag manuellt – i framtiden automatiskt) uppdatera regionens egna “fork” https://github.com/kardapp/CKM-mirror 
* --> ...och vi jobbar sedan i “branches” från regionens github, t.ex. https://github.com/kardapp/CKM-mirror/tree/project/MBA (branch “project/MBA”) 

## Arbetssätt och namngivning av “branches” 

… 

## Koppla Archetype designer till en “branch” i regionens/sjukhusets egna Github 


En bugg upptäckt, se felrapport https://discourse.openehr.org/t/bug-when-saving-to-github-branches-with-archetype-designer/1980 För närvarande går det bara att jobba i “master” inte i branches. Tester med privata "forks" som alternativ pågår i väntan på buggfix. Vi uppdaterar dokumentet när detta är löst (alternativt beskriver vi ett flöde med personliga forks och pull requests). Nedanstående funkar alltså inte bra ännu om man väljer annan branch än master: 

TODO: infoga bilder här

… 

 