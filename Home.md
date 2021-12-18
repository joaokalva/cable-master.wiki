<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Brand/Logo_Horizontal.png" />
<p align="center"><a href="https://www.youtube.com/watch?v=G5ptLuFhAHQ&list=PLK2t6oqCpfN0BKdieNRhUfmiWsWY2FvY3&index=1&ab_channel=Jo%C3%A3oKalva">🎬 Trailer</a> | <a href="https://www.youtube.com/playlist?list=PLK2t6oqCpfN0BKdieNRhUfmiWsWY2FvY3">⏯️ Video Tutorials</a> | <a href="#">🏛️ UE4 Marketplace</a></p> <br>
<p align="center">Cable Master is a drag and drop tool to quickly make procedural cables, wires and ropes using real-life physics<br>
<b>without having to leave Unreal Engine.</b></p>

<p align="center"><img src="https://github.com/joaokalva/cable-master/blob/gh-pages/Gifs/Homepage/Timelapse.gif"></p>

<p align="center"><a href="https://github.com/joaokalva/cable-master/wiki#-showcase-">🏆 Showcase</a> | <a href="https://github.com/joaokalva/cable-master/wiki#-features-">⭐ Features</a> | <a href="https://github.com/joaokalva/cable-master/wiki#-contents">📦 Contents</a> | <a href="https://github.com/joaokalva/cable-master/wiki#-technical-details">🔍 Technical Details</a></p>

<p align="center">Nearly everything can be customized and was designed to be quick and user-friendly. You can load up one of 7 material presets with one click, create your own, or use your own material. There's also Wind animation support for your own materials.</p>

<h3 align="center">What makes Cable Master different from other tools?</h3>

<p align="center">Cable Master is not only about placing actors, it also covers the full workflow from modeling to UV, material and wind animation all done inside UE4 with few amount of steps. </p>

<p align="center"> <h2>🏆 Showcase </h2> </p>



<p align="center"><img src="https://github.com/joaokalva/cable-master/blob/gh-pages/Gifs/Homepage/02.gif"></p>
<p align="center">Environment made by Andrew Svanberg Hamilton. <a href='https://www.artstation.com/andrewhamilton'>Check out his work</a> </p>

<p align="center"><img src="https://github.com/joaokalva/cable-master/blob/gh-pages/Gifs/Homepage/05.gif"></p>
<p align="center">Environment made by Acky Akharadet Ekchanok. <a href='https://www.artstation.com/ackye'>Check out his work</a> </p>

<p align="center"><img src="https://github.com/joaokalva/cable-master/blob/gh-pages/Gifs/Homepage/06.gif"></p>
<p align="center">Environment made by Clara Cox. <a href='https://www.artstation.com/claracox'>Check out her work</a> </p>

<p align="center"><img src="https://github.com/joaokalva/cable-master/blob/gh-pages/Gifs/Homepage/04.gif"></p>
<p align="center">Environment made by Eric Richardson. <a href='https://www.artstation.com/fikapausr'>Check out his work</a> </p>

<p align="center"> <h2>⭐ Features </h2> </p>

* Drag and Drop
* Fully procedural cable generation using real-life physics (Catenary)
* Parameters for geometry resolution
* Highly performant, calculations happen only once in the Editor
* 7 one-click PBR Material presets 
* Materials can be customized from the Details panel
* Customizable material and mesh UV
* Auto increment UV to preserve texture aspect ratio
* Wind animation out of the box
* Easy wind animation in your own materials
* Stats and warning system
* Generate Collisions
* Convert to Static Mesh
* Snap Cable to Ground (Experimental)
* Fully commented and organized blueprint and materials.

> [⬆️ Back to top](https://github.com/joaokalva/cable-master/wiki#wiki-wrapper)

<p align="center"> <h2>📦 Contents</h2> </p>

* **Blueprints:** 02
* **Textures:** 28
* **Master Materials:** 02
* **Material Instances:** 07
* **Material Functions:** 01
* **Icons** (used by Blueprint): 05
* **Structures** (used by Blueprint): 01
* **Enums** (used by Blueprint): 01
* **Data Tables** (used by Blueprint): 01

> [⬆️ Back to top](https://github.com/joaokalva/cable-master/wiki#wiki-wrapper)

<p align="center"> <h2>🔍 Technical Details</h2> </p>

* **Collision**: Complex collision when using the Blueprint, but can use simple or custom collisions when [converted to Static Mesh](https://github.com/joaokalva/cable-master/wiki/Convert-to-Static-Mesh)
* **Triangles**: Dynamic tris count according to [Cable parameters](https://github.com/joaokalva/cable-master/wiki/Cable-Basics)
* **Vertex Colors**: Linear gradient from end points to middle point on Red channel
* **Texture Size**: 2048 x 2048 <br>
* **Texture Format**: .png <br>
* **Texture Packing**: 
    * **RGB:** Diffuse / Base Color<br>
    * **R:** Ambient Occlusion, G: Roughness, B: Metallic<br>
    * **RGB:** Normal Map<br>
    * **R:** Displacement/Height
* **Performance**: 
    * Calculations to generate curve and procedural mesh run only once in the Editor. After that it has practically the same cost as a Static Mesh
    * [Wind animations](https://github.com/joaokalva/cable-master/wiki/Material-Wind) occurs in the materials' World Position Offset which is very cheap
    * Cables can be [converted to Static Mesh](https://github.com/joaokalva/cable-master/wiki/Convert-to-Static-Mesh)
* **Size on Disk**: 150 MB (146 MB from textures)

> [⬆️ Back to top](https://github.com/joaokalva/cable-master/wiki#wiki-wrapper)
<br>
Enormous thanks for my classmates and friends for their feedback, playtesting and letting me showcase their work ♥<br><br>

* <b>Rural Australia</b> by <a href="https://www.artstation.com/andrewhamilton">Andrew Svanberg Hamilton</a><br>
* <b>City Environment</b> by <a href="https://www.artstation.com/ackye">Acky Akharadet Ekchanok</a><br>
* <b>Mountain Environment</b> by <a href="https://www.artstation.com/claracox">Clara Cox</a><br>
* <b>Fishing Camp</b> by <a href="https://www.artstation.com/fikapausr">Eric Richardson</a><br>