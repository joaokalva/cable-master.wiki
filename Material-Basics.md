<p align="center"> You can find the Material settings under <b>Material</b> when selecting your Cable.</p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Gifs/Material/07.png" /> </p>

<p align="center"> <h2 align="center"> 1. Material Preset </h2> </p>
<p align="center"> Select a material preset from the dropdown. </p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Gifs/Material/01.png" /> </p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/3e92a0f7f4a45d34efdccb06d51bd5c98395e45e/Gifs/Material/Presets.png" /> </p>
<p align="center"> Cable Master comes with 7 material presets. You can also <a href="https://github.com/joaokalva/cable-master/wiki/Material-Presets#-create-your-own-preset-">make your own Material Presets</a></p> <br>


<p align="center"> <h2 align="center"> 2. General Settings </h2> </p>
<p align="center"> General settings for experimenting with <a href="https://docs.unrealengine.com/4.27/en-US/RenderingAndGraphics/Materials/PhysicallyBased/">PBR values.</a> </p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Gifs/Material/02.png" /> </p>

<table align="center">
  <tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td>Tint</td>
    <td>Multiplies a color with the Base Color texture.</td>
    <td>White (1.0, 1.0, 1.0)</td>
  </tr>
  <tr>
    <td>Roughness Strength</td>
    <td>How rough the surface should look.</td>
    <td>1.0</td>
  </tr>
  <tr>
    <td>Normal Strength</td>
    <td>Normal Map Intensity. Negative values inverts the Green channel</td>
    <td>1.0</td>
  </tr>
  <tr>
    <td>Specular</td>
    <td>Amount of reflections for non-metal materials (0 - 1).</td>
    <td>0.5</td>
  </tr>
  <tr>
    <td>Metalness</td>
    <td>Multiplies the metallic texture.</td>
    <td>1.0</td>
  </tr>
</table>

<p align="center"> <h2 align="center"> 3. Textures </h2> </p>
<p align="center"> The textures for the Cable material. Make sure you have the right Texture Compression.</p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Gifs/Material/03.png" /> </p>
<table align="center">
  <tr>
    <th>Texture</th>
    <th>Description</th>
    <th>Compression</th>
    <th>sRGB</th>
  </tr>
  <tr>
    <td>Base Color</td>
    <td>Albedo / Base Color / Diffuse texture.</td>
    <td>Default</td>
    <td>On</td>
  </tr>
  <tr>
    <td>AO(R) / Roughness(G) / Metalness(B)</td>
    <td>How rough the surface should look.</td>
    <td>Masks</td>
    <td>Off</td>
  </tr>
  <tr>
    <td>Normal Map</td>
    <td>Normal Map Texture</td>
    <td>Normalmap</td>
    <td>Off</td>
  </tr>
  <tr>
    <td>Displacement Texture</td>
    <td>Height texture used for <a href="https://github.com/joaokalva/cable-master/wiki/Displacement">Displacement</a>.</td>
    <td>Masks</td>
    <td>Off</td>
  </tr>
</table>

<p align="center"> <h2 align="center"> 4. Material UVs </h2> </p>
<p align="center"> Changes the UV inside the material, but <a href="https://github.com/joaokalva/cable-master/wiki/UV#-mesh-uv-">Mesh UV</a> is kept intact. </p>
<p align="center"> <img src="https://raw.githubusercontent.com/joaokalva/cable-master/gh-pages/Gifs/Material/04.png" /> </p>

<table align="center">
  <tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td>Tiling U</td>
    <td>Tiles/Scales the texture in the X/U axis.</td>
    <td>1.0</td>
  </tr>
  <tr>
    <td>Tiling V</td>
   <td>Tiles/Scales the texture in the Y/V axis.</td>
    <td>1.0</td>
  </tr>
  <tr>
    <td>Offset U</td>
    <td>Offsets the texture in the X/U axis.</td>
    <td>0.0</td>
  </tr>
  <tr>
    <td>Offset V</td>
    <td>Offsets the texture in the Y/V axis.</td>
    <td>0.0</td>
  </tr>
</table>

<p align="center"> <h2 align="center"> 5. Other Features</h2> </p>
<p align="center"> Dive into more material features. </p>

<table align="center">
  <tr>
    <th>Feature</th>
    <th></th>
  </tr>
  <tr>
    <td><a href="https://github.com/joaokalva/cable-master/wiki/Material-Presets">Material Preset</a></td>
    <td>Loads a set of parameters. Cable Master ships with 7 and you can add your own</td>
  </tr>
  <tr>
    <td><a href="https://github.com/joaokalva/cable-master/wiki/Material-Wind">Wind</a></td>
    <td>Adds a Wind sway animation to the Cable.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/joaokalva/cable-master/wiki/Material-Displacement">Displacement</a></td>
    <td>Adds a Displacement to the material.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/joaokalva/cable-master/wiki/Custom-Material">Custom Material</a></td>
    <td>Use your own materials. Useful when you want to change parameters for multiple Cables at once.</td>
  </tr>
</table>


