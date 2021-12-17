# Welcome to the CKM-mirror wiki!

This repository is based on a mirror of published archetypes and templates from the international openEHR Clinical Knowledge Manager (CKM)

## Bakgrund 

GIT är ett versionshanteringssystem som används för t.ex. mjukvaruutveckling, Github erbjuder ett webgränssnitt, APIer och klientprogram för att interagera med sin GIT-server. Regionen har ett avtal med Github och ett eget utrymme där. 

## Flödet via CKM till olika delar av Github 

* Centralt innehåll från webbapplikationen CKM https://ckm.openehr.org/ckm/  -->   
* --> ...speglas automatiskt regelbundet till https://github.com/openEHR/CKM-mirror 
* --> ...de internationella ändringarna där kan (idag manuellt – i framtiden automatiskt) uppdatera regionens egna “fork” https://github.com/kardapp/CKM-mirror 
* --> ...och vi jobbar sedan i “branches” från regionens github, t.ex. https://github.com/kardapp/CKM-mirror/tree/project/MBA (branch “project/MBA”) 

Archetypes of international value and Swedish translations of international archetypes should be uploaded to the CKM tool (not here) and will then be semi-automatically be copied here upon next update/sync.

## Arbetssätt och namngivning av “branches” 

… 

## Koppla Archetype designer till en “branch” i regionens/sjukhusets egna Github 


En bugg upptäckt, se felrapport https://discourse.openehr.org/t/bug-when-saving-to-github-branches-with-archetype-designer/1980 För närvarande går det bara att jobba i “master” inte i branches. Tester med privata "forks" som alternativ pågår i väntan på buggfix. Vi uppdaterar dokumentet när detta är löst (alternativt beskriver vi ett flöde med personliga forks och pull requests). Nedanstående funkar alltså inte bra ännu om man väljer annan branch än master: 

TODO: infoga bilder här



… 

Nedan följer valda delar från readme-filen i https://github.com/modellbibliotek/CKM-mirror

Directory names and content
---------------------------
Warning: the directory names are a bit confusing due to conventions and tools used "upstream"

* `/local`  currently may often contain many locally created archetypes and templates, all in the same directory, no matter what openEHR class they are based on. (This seems to be the default directory for saving new files created in Marand's ADL-designer). Needs regular manual cleanup by moving to suitable subdirectories.
* `/local/archetypes`, `/local/templates` and `/local/templates` contain directories copied straight from openEHR's international online CKM tool http://ckm.openehr.org via https://github.com/openEHR/CKM-mirror
* Example project : `/local/example/` a manually created subdirectory intended for (semi-regularly) manually organizing files from the "example" project. Note that the tools do not save here by default but all the subdirectories under `/local` seem to be read by several tools.
* `/remote/` contains subdirectories like `no.nasjonalikt/archetypes` that have been copied from "national/regional" CKMs like http://arketyper.no/ckm/ into openEHR's international online CKM tool http://ckm.openehr.org they are thus "remote" with respect to the international CKM as opposed to the `/local/archetypes` considered local with respect to the international CKM. 
* `/` The root directory, containing a readme file and som other files cloned from the ckm-mirror. (It also seems to be where the ADL-designer tool stores archetypes that you "import" (rather than create) using the Archetype Designer tool's GUI. Needs regular manual cleanup by moving imported things to suitable subdirectories.

Thus, part of the content under `/local` and it's subdirectories is truly local to specific projects/organisations and other content (e.g. `/local/archetypes`) comes from the international space...

Tools, tool settings and behavoiurs
-------------
List of available modelling tools: https://www.openehr.org/downloads/modellingtools

### The online Archetype-designer
Please note the somewhat odd directory choices used for saving new and imported assets described above. Template files created in the tool are by default saved with a ".t.json"-file ending. They can also be exported to several formats, including .OPT (Operational Template) used by form building tools, CDRs etc.

If you are using openEHRs online Archetype-designer https://tools.openehr.org/designer/#/ and login with a personal Github-account (or a group/organization-account) that is new in the tool, then this setting should work to add this repo:

Repositories (top menu bar) --> New repository (button) --> Repository type: GitHub
```
  Repository name: ...whatever you want to call it in your personal list of repositories in the tool...
  Owner: kardapp
  Repository: CKM-mirror
  Branch: master <--- instruktion ska uppdateras
```

Important: If you want to save files (and avoid some GitHub rate-limiting-related related "403" errors) you need to be logged in to github with a user account that has write permission to your repository, ideally before opening the ADL designer.

### Local-file-based tools
If you are using Ocean's Template designer or other local-file-based tools it should be possible to either 
* download and unpack the zip-file of this repository, found under the green "Clone or download" button on the https://github.com/kardapp/CKM-mirror page or
* set up GIT client to keep in sync (this has a bit of learning curve...)

Update policy & instructions
----------------------------
We do occasional one-way updates from https://github.com/openEHR/CKM-mirror to the `main` branch. The update direction is always _from_ the international CKM tool (automatically) to https://github.com/openEHR/CKM-mirror and from there to this fork https://github.com/kardapp/CKM-mirror.

If we find an error or want to contribute new content to the international repository, then the web-based tools at http://ckm.openehr.org should be used for submitting such content. Files in this fork will _not_ be synced back automatically to the international repository.

Howto-instructions for repo admins to update this repository to get the latest content from the international one: 
* With command-line tools https://help.github.com/articles/syncing-a-fork/ or
* Using the web: https://www.sitepoint.com/quick-tip-sync-your-fork-with-the-original-without-the-cli/

Howto-instructions for repo admins regarding how to move a file uding GitHub's web tools: https://help.github.com/articles/moving-a-file-to-a-new-location/

Local/regional setup?
----------------------
If there is interest, then the chain can be: openEHR --> "modellbibliotek" (maybe later run by SFMI?) --> Your local region (e.g. Region Östergötland) 

If you want a stable local (regional?) repository where you can control when updates should happen, then make a fork of this repository and use that fork in your tools instead of using this shared Swedish repository in your tools. 

Using or forking this repository will give you access to both international assets and a copy of some Swedish local/regional/project-directories, possibly including work in progress (because you want to see what others are working on...).

--------------



### Marand's online ADL-designer
Please note the somewhat odd directory choices used for saving new and imported assets described above. Template files created in the tool are by default saved with a ".t.json"-file ending. They can also be exported to several formats.

If you are using Marand's online ADL-designer https://ehrscape.marand.si/designerv2 and nobody in your organization has yet added this repo, then this setting should work:

Repositories (top menu bar) --> New repository (button) --> Repository type: GitHub
```
  Repository name: Regione Nnnns fork of CKM-mirror (or whatever you want to call it)  
  Owner: modellbibliotek
  Repository: CKM-mirror
  Branch: master
```

If you want to save files (and avoid some GitHub rate-limiting-related related "403" errors) you need to be logged in to github with a user account that has write permission to this repository, ideally before opening the ADL designer.

### Local-file-based tools
If you are using Ocean's Template designer or other local-file-based tools it should be possible to either 
* download and unpack the zip-file of this repository, found under the green "Clone or download" button on the https://github.com/modellbibliotek/CKM-mirror page or
* set up GIT client to keep in sync (this has a bit of learning curve...)

Update policy & instructions
----------------------------
Without warning, we may do manual one-way updates from https://github.com/openEHR/CKM-mirror (that most often update the content of the '/local/archetypes' subdirectory tree). The direction is always _from_ the international CKM tool (automatically) to https://github.com/openEHR/CKM-mirror and from there (manually) to this fork https://github.com/modellbibliotek/CKM-mirror.

If we find an error or want to contribute new content to the international repository, then the web-based tools at http://ckm.openehr.org should be used for submitting such content. Files in this fork will _not_ be synced back automatically to the international repository.

Howto-instructions for repository admins to update this repository to get the latest content from the international one: 
* With command-line tools https://help.github.com/articles/syncing-a-fork/ or
* Using the web: https://www.sitepoint.com/quick-tip-sync-your-fork-with-the-original-without-the-cli/

Howto-instructions for admins regarding how to move a file using GitHub's web tools: https://help.github.com/articles/moving-a-file-to-a-new-location/
