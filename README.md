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
class7/science/science-activities.html
class8/science/cell-explorer-360.html
class8/science/science-activities.html
```
Add a new simulation by dropping its HTML into `class<N>/<subject>/` and adding one entry to the `GAMES` array near the top of the script in `index.html`.

Human Body Explorer 360 is fully standalone (about 9.5 MB): Three.js, three-mesh-bvh and a full anatomical body with baked ambient occlusion are embedded in the HTML, so it works offline and from `file://`. It opens in light mode with a dark-mode toggle. The anatomy is BodyParts3D, © The Database Center for Life Science, licensed CC BY-SA 2.1 Japan; it was simplified, lit and grouped into eight body systems. Reproductive organs are left out and the full-body figure wears fitted shorts. Limb vessels, peripheral nerves, the spinal cord and the thyroid are generated in the browser from the real bone positions.
