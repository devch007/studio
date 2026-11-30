# Edubull Studio

Static studio for edubull.com. `index.html` is the entry: pick a class, then a subject, then open a simulation.

## Folder layout
```
index.html                      studio home (class -> subject -> simulation)
assets/logo.png
class3/ct/ct-ai-quest.html
class6/science/ecosystem-3d-lab.html
class6/science/holo-solar-system.html
class6/science/science-activities.html
class7/science/acid-base-solutions.html
class7/science/electric-circuit-lab.html
class7/science/human-body-explorer-360.html
class7/science/models/*.glb        realistic organ models used by Human Body Explorer (from devch007/anatomy)
class7/science/science-activities.html
class8/science/cell-explorer-360.html
class8/science/science-activities.html
```
Add a new simulation by dropping its HTML into `class<N>/<subject>/` and adding one entry to the `GAMES` array near the top of the script in `index.html`.

Human Body Explorer 360 loads `class7/science/models/*.glb` over HTTP at runtime. If the folder is missing or the page is opened from `file://`, it falls back to built-in stylised organs, so serve the studio from a web server for the realistic models.
