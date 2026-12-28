# Stomach, abdominal esophagus and omenta: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

A moderately filled stomach at life size, together with the abdominal esophagus, the first part of the duodenum, the vessels of both curvatures, the gastric branches of the vagus nerve and the parts of the omenta that attach to the stomach. When the anterior wall is removed, the gastric folds, the Z line, the pyloric sphincter and the layers of the wall become visible. All parts are separate, named objects. The fundus, body and antrum, as well as the greater curvature, lesser curvature and short gastric vessels, can be hidden individually. The model is suitable for scenes of total, distal and proximal gastrectomy and of fundoplication and, together with the spleen and pancreas models, for scenes of splenectomy and distal pancreatectomy. **The division of the stomach along the staple line for sleeve gastrectomy and gastric bypass is not available in this model:** the region boundaries run transversely. Only the vascular and ligament steps of these operations (short gastric and gastroepiploic vessels, gastrosplenic ligament, greater omentum) can be shown. For measurements and limitations, see [SOURCES.md](SOURCES.md).

The model was generated in code from published measurements, with AI assistance. It is **awaiting physician review** and is not to be used for diagnosis or surgical planning.

| Section | Vessels and nerves |
| --- | --- |
| ![Anterior wall removed](images/section.webp) | ![Omenta hidden](images/vessels-and-nerves.webp) |

| Stomach, spleen and pancreas together | Gastrosplenic ligament and short gastric vessels |
| --- | --- |
| ![Stomach, spleen and pancreas models in the same scene](images/stomach-spleen-pancreas.webp) | ![Gastrosplenic ligament](images/gastrosplenic-ligament.webp) |

| Cardia and Z line | Section of the pylorus |
| --- | --- |
| ![Cardia, cardiac notch (angle of His) and Z line](images/cardia-and-z-line.webp) | ![Pyloric sphincter](images/pylorus-section.webp) |

## Parts

Each of the seven regions (`Özofagus` esophagus, `Kardiya` cardia, `Fundus` fundus, `Korpus` body, `Antrum` antrum, `Pilor` pylorus, `Duodenum` duodenum) consists of five parts arranged in the same way. An object whose name ends in `(ön duvar)` (anterior wall) is removed together with the section. In the table, `<Bölge>` stands for the name of the region.

| Object | Contents |
| --- | --- |
| `<Bölge>` (region), `<Bölge> (ön duvar)` (region, anterior wall) | Outer surface. The two halves are separated by a curved surface that passes through the axis of the esophagus, the stomach and the pylorus; the seam is not visible when the model is closed |
| `<Bölge> mukozası` (mucosa of the region), `<Bölge> mukozası (ön duvar)` (mucosa of the region, anterior wall) | True inner surface: folds that are net-like in the fundus, tortuous and longitudinal in the body, and straight along the lesser curvature (gastric canal); areae gastricae; serrated Z line; duodenal bulb without folds |
| `<Bölge> duvar kesiti` (wall section of the region) | Layers on the cut surface: serosa, longitudinal, circular and (in the cardia, fundus and body) oblique muscle, submucosa, muscularis mucosae, mucosa. The submucosa fills the inside of the folds; at the pylorus the circular muscle forms the sphincter |
| `Özofagusun kesik ucu` (cut end of the esophagus), `Duodenumun kesik ucu` (cut end of the duodenum) | Wall rings of the open ends |
| `Sınır kesiti, ...` (boundary section; four boundaries), `Antrum duvar kesiti, pilor sınırı` (antral wall section, pyloric boundary) | Rings that sit inside the wall at the region boundaries; they show the wall thickness when the neighboring region is hidden. Each boundary has its own material |
| `Çölyak trunkus` (celiac trunk), `Ana hepatik arter` (common hepatic artery), `Hepatik arter (propria)` (proper hepatic artery), `Gastroduodenal arter` (gastroduodenal artery), `Splenik arter` (splenic artery) | Trunks from which the gastric arteries arise; their centerlines are read from the pancreas model. The celiac trunk is cut where it leaves the aorta. The other terminal branch of the gastroduodenal artery, `Ön üst pankreatikoduodenal arter (kesik)` (anterior superior pancreaticoduodenal artery, cut), is a short stump |
| `Splenik arterin kapı dalları` (hilar branches of the splenic artery), `Splenik venin kapı dalları` (hilar tributaries of the splenic vein) | Branches at the splenic hilum; their centerlines are shared with the spleen model. The short gastric and left gastroepiploic vessels arise from these |
| `Sol gastrik arter` (left gastric artery), `Sağ gastrik arter` (right gastric artery), `Küçük kurvatur arter dalları, ön / arka` (lesser curvature arterial branches, anterior / posterior) | Slightly tortuous arcade that follows the lesser curvature; esophageal branch; branches given off alternately to the two surfaces. The arcade rounds the incisura angularis in a wide arc |
| `Sağ gastroepiploik arter` (right gastroepiploic artery), `Sol gastroepiploik arter, kurvatur kemeri` (left gastroepiploic artery, curvature arcade), `Büyük kurvatur arter dalları, ön / arka` (greater curvature arterial branches, anterior / posterior) | Greater curvature arcade and its gastric branches |
| `Sol gastroepiploik arter` (left gastroepiploic artery), `Sol gastroepiploik ven` (left gastroepiploic vein) | The segment of the vessels in the lower part of the gastrosplenic ligament; the arcade segment continues from its end. Shared with the spleen model |
| `Kısa gastrik arterler` (short gastric arteries), `Kısa gastrik venler` (short gastric veins), `... dalları, ön / arka` (their branches, anterior / posterior) | Five arteries and four veins that run from the hilar branches of the splenic vessels to the fundus and the upper part of the body (shared with the spleen model), and their branches on the surface of the stomach (only in this model) |
| `Sol gastrik ven` (left gastric vein), `Sağ gastrik ven` (right gastric vein), `Sağ gastroepiploik ven` (right gastroepiploic vein), `Sol gastroepiploik ven, kurvatur kemeri` (left gastroepiploic vein, curvature arcade), `Küçük / Büyük kurvatur ven dalları, ön / arka` (lesser / greater curvature venous branches, anterior / posterior) | Veins that accompany the arteries. The left gastric (coronary) vein drains into the portal vein, the right gastroepiploic vein into the gastrocolic trunk |
| `Portal ven` (portal vein), `Superior mezenterik ven` (superior mesenteric vein), `Splenik ven` (splenic vein), `Gastrokolik gövde (Henle)` (gastrocolic trunk of Henle) | Trunks into which the veins drain; their centerlines are read from the pancreas model, and their ends are cut |
| `Ön / Arka vagal trunkus` (anterior / posterior vagal trunk), `Ön / Arka Latarjet siniri` (anterior / posterior nerve of Latarjet), `Latarjet sinirinin mide dalları, ön / arka` (gastric branches of the nerve of Latarjet, anterior / posterior), `Vagusun hepatik dalı` (hepatic branch of the vagus), `Vagusun çölyak dalı` (celiac branch of the vagus) | Vagal trunks, and the nerves of Latarjet, which end in the crow's foot at the antrum |
| `Küçük omentum, hepatogastrik bölüm` (lesser omentum, hepatogastric part), `Küçük omentum, hepatoduodenal bölüm` (lesser omentum, hepatoduodenal part) | Semi-transparent sheet; the edge that attaches to the liver is cut. The hepatoduodenal part encloses the hepatic artery, the portal vein and the common bile duct of the pancreas model; its right edge is free |
| `Büyük omentum (kesik)` (greater omentum, cut), `Omental arterler` (omental arteries), `Omental venler` (omental veins) | The first 4-5 centimeters of the part that descends from the greater curvature (gastrocolic ligament) |
| `Gastrosplenik bağ` (gastrosplenic ligament) | Two-layered membrane between the splenic hilum and the fundus and upper part of the body, carrying the short gastric and left gastroepiploic vessels; shared with the spleen model |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Section (anterior wall) | all materials with `window` in their name |
| Fundus | `Gastric fundus material`, `Gastric fundus mucosa material`, `Gastric fundus cut wall material` and the `... window material` counterparts of the first two |
| Body (with the cardia) | `Gastric body material`, `Gastric body mucosa material`, `Gastric body cut wall material` and their `window` counterparts |
| Antrum (with the pylorus) | `Gastric antrum material`, `Gastric antrum mucosa material`, `Gastric antrum cut wall material` and their `window` counterparts |
| Abdominal esophagus | `Oesophagus material`, `Oesophagus mucosa material`, `Oesophagus cut wall material`, `Oesophagus cut end material` and their `window` counterparts |
| Duodenum | `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material` and their `window` counterparts |
| Boundary rings | `Gastric wall section at cardia material`, `... at fundus material`, `... at antrum material`, `... at duodenum material` and their `window` counterparts |
| Entire stomach | all of the above |
| Lesser curvature vessels | `Lesser curvature arteries material`, `Lesser curvature veins material` and their `window` counterparts |
| Greater curvature vessels | `Greater curvature arteries material`, `Greater curvature veins material` and their `window` counterparts |
| Short gastric vessels | `Short gastric arteries material`, `Short gastric veins material` and their `window` counterparts |
| Segment of the left gastroepiploic vessels in the ligament | `Left gastroepiploic artery material`, `Left gastroepiploic vein material` |
| Parent trunks | `Coeliac branches material`, `Portal system veins material` |
| Branches at the splenic hilum | `Splenic hilar arteries material`, `Splenic hilar veins material` |
| Vagus | `Vagus nerve material`, `Anterior vagus nerve window material` |
| Lesser omentum | `Lesser omentum material` |
| Greater omentum | `Greater omentum material`, `Omental arteries material`, `Omental veins material` |
| Gastrosplenic ligament | `Gastrosplenic ligament material` |

- The vessel branches that run on the anterior surface of the stomach and the anterior vagal trunk are removed together with the anterior wall; otherwise they would be left floating in the section view. The main arcades of the curvatures stay in place.
- When a region is hidden, the surface branches on it are not hidden automatically. In a scene that removes the region, the vessel layer of that curvature must also be switched off.
- When the regions on both sides of a boundary are hidden together, the ring between them is also hidden through its own material (if the fundus and body are hidden, `... at fundus material` and its `window` counterpart).
- The omenta and the gastrosplenic ligament are semi-transparent (glTF `BLEND`).

`markers.json` gives the marker positions of 28 structures (glTF axes, meters). `view` is the direction from which the camera should view the structure (a vector from the structure toward the camera); `normal` determines the angles from which the marker appears prominent. If the `durum` (state) field is `kesit` (section), the marker is visible only when the anterior wall is removed. The two markers that have a `kesitte_gizle` (hide in section) field (`anterior_vagus`, `latarjet`) must be hidden when the section is opened. The markers were placed without counting the semi-transparent omenta as occluders; when the omentum is shown, some of them lie behind it.

## Use with the other models

The coordinate frame is shared with the pancreas, spleen and kidney models: the origin is at the midline, on the anterior surface of the L2 vertebral body at half its height. The GLB files are loaded into the same scene without any transformation.

**Spleen.** The structures between the stomach and the spleen were built once and used in both models: `Gastrosplenik bağ` (gastrosplenic ligament), `Kısa gastrik arterler` (short gastric arteries), `Kısa gastrik venler` (short gastric veins), `Sol gastroepiploik arter` (left gastroepiploic artery) and `Sol gastroepiploik ven` (left gastroepiploic vein) have the same names and the same vertices in both GLB files (largest difference below 0.01 mm). Their materials have different names: `... material` in this model, `... spleen copy material` in the spleen model. **When the two are loaded together, the `spleen copy` materials of the spleen model are hidden**, because the branches of the vessels on the surface of the stomach exist only in this model. In this model, `Splenic hilar arteries material` and `Splenic hilar veins material` are hidden as well; the branches of the spleen model on the same centerlines continue into the spleen. The gap between the two organs is 22 mm, and the ligament bridges it.

**Pancreas.** The centerlines of the celiac trunk and its branches, the splenic vessels, the portal system, the pylorus and the duodenum are taken from the pancreas model.

| Loaded together with | Hidden in this model | Hidden in the other model |
| --- | --- | --- |
| Spleen | `Splenic hilar arteries / veins material` | the five `... spleen copy material` materials; `Splenic artery trunk material`, `Splenic vein trunk material`; if the pancreas is also loaded, `Pancreatic tail outline material` |
| Pancreas | `Coeliac branches material`, `Portal system veins material`, the duodenum layer and `Gastric wall section at duodenum material` | `Stomach outlet material`, `Front veins material` (its short segment of the right gastroepiploic vein takes a different course in the stomach model); if the spleen is also loaded, `Spleen material`, `Spleen cut surface material` |
| Esophagus and diaphragm | the abdominal esophagus layer, `Vagus nerve material`, `Anterior vagus nerve window material` | when the anterior wall is removed, `Esophagus ... material` and `Gastric mucosa material`: the cut cardia remains inside the stomach |

When the stomach, spleen and pancreas are loaded together, the spleen and pancreas rows are applied together. The full list is:

| Model | Materials to hide when all three are shown |
| --- | --- |
| Stomach | `Coeliac branches material`, `Portal system veins material`, `Splenic hilar arteries material`, `Splenic hilar veins material`, `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material`, `Duodenal bulb window material`, `Duodenal bulb mucosa window material`, `Duodenal bulb cut end window material`, `Gastric wall section at duodenum material`, `Gastric wall section at duodenum window material` |
| Spleen | `Splenic artery trunk material`, `Splenic vein trunk material`, `Pancreatic tail outline material`, `Gastrosplenic ligament spleen copy material`, `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Pancreas | `Spleen material`, `Spleen cut surface material`, `Stomach outlet material`, `Front veins material` |

For the lumen surfaces of the hidden vessels, see the [spleen page](../spleen/README.md#use-with-the-other-models).

The axis of the abdominal esophagus is 4-7 mm away from the one in the esophagus and diaphragm model; the two are not shown at the same time. Apart from the hiatus, through which the esophagus passes, the stomach does not touch the diaphragm of that model (closest point 1 mm). The liver and bowel models have their own coordinate frames.

An automated check on the finished meshes covers this fit: intersection with the pancreas, spleen, left kidney, adrenal gland, aorta, beginning of the jejunum and diaphragm; equality of the shared meshes; and whether the common bile duct stays inside the hepatoduodenal ligament.

## Technical details

- About 297,000 vertices, 511,000 triangles, 5.3 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Axes: +X patient's left, +Y up, +Z anterior; units are meters. Origin: midline, anterior surface of the L2 vertebral body at half its height

Additional image: [posterior view, greater omentum hidden](images/posterior.webp).
