# Abdominal anatomy 3D models

English | [Türkçe](README.tr.md)

Eleven detailed 3D models of human abdominal anatomy for surgeons, medical students, teachers, illustrators and developers: **liver, gallbladder and bile ducts, pancreas, spleen, stomach, esophagus and diaphragm, small and large bowel, pelvic floor, peritoneum, kidneys, and the abdominal wall**.

The models are GLB (glTF) files that work in three.js and other WebGL viewers. They are built from published measurements and free for non-commercial use with attribution ([CC BY-NC 4.0](#license)).

| | | |
| :---: | :---: | :---: |
| [![Gallbladder and bile ducts](gallbladder/images/anterior.webp)](gallbladder/README.md)<br>Gallbladder and bile ducts | [![Liver](liver/images/anterior.webp)](liver/README.md)<br>Liver | [![Pancreas and duodenum](pancreas/images/anterior.webp)](pancreas/README.md)<br>Pancreas and duodenum |
| [![Spleen](spleen/images/anterior.webp)](spleen/README.md)<br>Spleen | [![Stomach, abdominal esophagus and omenta](stomach/images/anterior.webp)](stomach/README.md)<br>Stomach, abdominal esophagus and omenta | [![Esophagus and diaphragm](esophagus-diaphragm/images/anterior.webp)](esophagus-diaphragm/README.md)<br>Esophagus and diaphragm |
| [![Small and large bowel](bowel/images/anterior.webp)](bowel/README.md)<br>Small and large bowel | [![Pelvic floor and anal sphincters](pelvic-floor/images/anterior.webp)](pelvic-floor/README.md)<br>Pelvic floor and anal sphincters | [![Peritoneum and abdominal cavity](peritoneum/images/anterior.webp)](peritoneum/README.md)<br>Peritoneum and abdominal cavity |
| [![Kidneys and ureters](kidneys/images/anterior.webp)](kidneys/README.md)<br>Kidneys and ureters | [![Skin and anterior abdominal wall](skin/images/anterior.webp)](skin/README.md)<br>Skin and anterior abdominal wall |  |

> **Status:** all models are **awaiting physician review**. They are schematic, show the most common arrangement, and must not be used for diagnosis or surgical planning.

## Models

| Model | Shows | File |
| --- | --- | --- |
| [Gallbladder and bile ducts](gallbladder/README.md) | gallbladder, cystic duct, extrahepatic bile ducts | [`gallbladder-detailed.glb`](gallbladder/gallbladder-detailed.glb) |
| [Liver](liver/README.md) | Couinaud segments, vascular and biliary trees, ligaments | [`liver-detailed.glb`](liver/liver-detailed.glb) |
| [Pancreas and duodenum](pancreas/README.md) | ducts, portal system, branches of the celiac trunk and superior mesenteric artery | [`pancreas-detailed.glb`](pancreas/pancreas-detailed.glb) |
| [Spleen](spleen/README.md) | segments, hilar and intrasplenic vessels, ligaments, an accessory spleen | [`spleen-detailed.glb`](spleen/spleen-detailed.glb) |
| [Stomach, abdominal esophagus and omenta](stomach/README.md) | wall layers, rugae, vessels of both curvatures, vagal branches | [`stomach-detailed.glb`](stomach/stomach-detailed.glb) |
| [Esophagus and diaphragm](esophagus-diaphragm/README.md) | three openings, crura, arcuate ligaments, vagus and phrenic nerves | [`esophagus-diaphragm-detailed.glb`](esophagus-diaphragm/esophagus-diaphragm-detailed.glb) |
| [Small and large bowel](bowel/README.md) | mesentery, vessels, five cutaway windows | [`intestine-detailed.glb`](bowel/intestine-detailed.glb) |
| [Pelvic floor and anal sphincters](pelvic-floor/README.md) | male; levator ani, sphincter complex, mesorectum, rectal vessels, pudendal nerve | [`pelvic-floor-detailed.glb`](pelvic-floor/pelvic-floor-detailed.glb) |
| [Peritoneum and abdominal cavity](peritoneum/README.md) | omenta, mesenteries, lesser sac, ten peritoneal spaces, sagittal section | [`peritoneum-detailed.glb`](peritoneum/peritoneum-detailed.glb) |
| [Kidneys and ureters](kidneys/README.md) | collecting system, bladder base, adrenal glands, great vessels | [`kidneys-detailed.glb`](kidneys/kidneys-detailed.glb) |
| [Skin and anterior abdominal wall](skin/README.md) | layered block from the skin surface to the peritoneum; not uniformly scaled | [`skin-detailed.glb`](skin/skin-detailed.glb) |

Each model page lists the parts, the layers that can be hidden and the known limitations. Each `SOURCES.md` gives the measurements, the papers they come from, and what is estimated.

## Using a model

- **Format:** one GLB per model, at most 6 MB and roughly 260,000 to 340,000 vertices. The files use `EXT_meshopt_compression`, `KHR_mesh_quantization` and `EXT_texture_webp`, so the loader needs a meshopt decoder.
- **Layers:** parts are shown and hidden **by material name**. Material names are in English (`Liver capsule material`). Object names are in Turkish, except in the gallbladder model; each model page explains them in English.
- **Sections:** hiding the front parts opens the section; most of them have `window` in their material name. The exact list for each section is on the model page. The internal structures and wall thickness behind it are real geometry. The skin block shows its cut faces from the start.
- **Markers:** `markers.json` gives the position and normal of each label marker. All models except the gallbladder also give the layer state in which the structure is visible.
- **Colors:** red arteries, blue veins and green-yellow bile are teaching colors.

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { MeshoptDecoder } from "three/addons/libs/meshopt_decoder.module.js";

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene } = await loader.loadAsync("liver/liver-detailed.glb");

// Open the section of the liver
scene.traverse((o) => {
  if (o.isMesh && o.material.name.includes("window")) o.visible = false;
});
```

### Showing several models together

Units are meters. Except for the skin block, +X is the patient's left, +Y is up and +Z is anterior.

| Models | Origin |
| --- | --- |
| Pancreas, kidneys, stomach, spleen, esophagus and diaphragm, peritoneum | midline, anterior surface of the L2 body at half its height; these load into one scene without any transform |
| Small and large bowel, pelvic floor | midline, L4-L5 level, in front of the spine |
| Liver | midline, upper edge of L1; add about (0, +0.046, −0.016) m to move it into the L2 frame |
| Gallbladder, skin block | own origin, described on the model page |

Some structures, such as the splenic vessels or the abdominal esophagus, are present in more than one model. The model pages say which copy to hide. The peritoneum model contains its own simplified organs, so it is best shown alone or with those organs hidden.

## How the models were made

The models were generated by code in Blender, with the assistance of AI, from measurements in published papers and textbooks. No third-party meshes, textures or photographs were used. Automated checks compared the finished meshes with the published ranges and looked for unwanted intersections. These checks do not replace review by a physician. The production code is not part of this repository.

## Corrections

If you find an anatomical error, please open an issue. Name the model and the structure and, if you can, cite a source.

## License

© 2026 [hasanimer](https://github.com/hasanimer). The models, images, data and documents in this repository are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/); see [LICENSE](LICENSE). The publications cited as sources belong to their respective owners.

You may use, share and adapt the material for non-commercial purposes if you give credit, link to the license and say what you changed. Suggested credit:

> Abdominal anatomy 3D models by hasanimer, CC BY-NC 4.0, https://github.com/hasanimer/abdominal-anatomy-models

Commercial use needs separate written permission from the copyright holder.
