# Spleen: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The spleen at life size, together with its surfaces, borders, hilum, lobar and segmental vessels, intrasplenic vascular tree, ligaments and an accessory spleen. When its anterior part is hidden, the capsule, the trabeculae, the red and white pulp and the openings of the cut vessels become visible. All parts are separate, named objects. The splenic artery and splenic vein continue the vessels in the [pancreas model](../pancreas/README.md) with the same centerline and the same diameter. The gastrosplenic ligament and the vessels inside it are shared with the [stomach model](../stomach/README.md); the ligament reaches the wall of the stomach. For measurements and limitations, see [SOURCES.md](SOURCES.md).

Status: completed; **awaiting physician review.** The model was produced with AI assistance; it is schematic and is not to be used for diagnosis or surgical planning.

| Section | Section, close-up | Splenic hilum |
| --- | --- | --- |
| ![Section](images/section.webp) | ![Section, close-up](images/section-closeup.webp) | ![Splenic hilum](images/hilum.webp) |

| Segments | Vessels | Diaphragmatic surface and notches |
| --- | --- | --- |
| ![Segments](images/segments.webp) | ![Vessels](images/vessels.webp) | ![Diaphragmatic surface](images/diaphragmatic-surface.webp) |

![Stomach, spleen and pancreas models in the same scene](images/stomach-spleen-pancreas.webp)

## Parts

An object whose name ends in `(kesit penceresi)` (section window) is the anterior portion of the same part, which is removed together with the section.

| Object | Contents |
| --- | --- |
| `Dalak, diyafram yüzü` (spleen, diaphragmatic surface), `Dalak, mide yüzü` (spleen, gastric surface), `Dalak, böbrek yüzü` (spleen, renal surface), `Dalak, kolon yüzü` (spleen, colic surface) and their window parts | Natural surface covered by the capsule. Thin superior border with three notches (the notches differ in depth, spacing and shape, and their lips are rounded), blunt inferior border; intermediate margin that separates the gastric and renal surfaces; on the gastric surface, the hilar fissure and, at the lower end of the hilum, the shallow impression of the tail of the pancreas |
| `Üst uç segmenti` (superior polar segment), `Üst orta segment` (superior middle segment), `Alt orta segment` (inferior middle segment), `Alt uç segmenti` (inferior polar segment) and their window parts | Four arterial segments; each is a closed solid in one piece. They lie 0.36 mm below the natural surface and become visible when the capsule is hidden |
| `Kırmızı pulpa, kesit yüzü` (red pulp, cut surface), `Beyaz pulpa` (white pulp), `Trabeküller` (trabeculae), `Kapsül, kesit kenarı` (capsule, cut edge) | Cut surface. The white pulp nodules and the trabeculae are in relief; the red dot inside the nodules is the central artery. The pale ring around the vessels is the trabecular sheath that enters with the vessels at the hilum |
| `Splenik arter (gövde)` (splenic artery, trunk), `Splenik ven (gövde)` (splenic vein, trunk) | The part of the curves in the pancreas model that is close to the spleen (from x = 50 mm to 99 mm); hidden when loaded together with the pancreas |
| `Üst lober arter ve dalları` (superior lobar artery and its branches), `Alt lober arter ve dalları` (inferior lobar artery and its branches), `Üst lober ven ve dalları` (superior lobar vein and its branches), `Alt lober ven ve dalları` (inferior lobar vein and its branches) | Branches at the hilum: two lobar vessels, four segmental vessels |
| `Dalak içi arterler` (intrasplenic arteries), `Dalak içi venler` (intrasplenic veins) and their window parts | The tree that fills the segments: 202 arterial and 139 venous endpoints. On the section, 8 arterial and 8 venous openings are visible with their wall and lumen |
| `Kısa gastrik arterler` (short gastric arteries, 5), `Kısa gastrik venler` (short gastric veins, 4) | Arise from the hilar branches, run between the two layers of the gastrosplenic ligament and end at the wall of the stomach. Their meshes are the same as those in the stomach model |
| `Sol gastroepiploik arter` (left gastroepiploic artery), `Sol gastroepiploik ven` (left gastroepiploic vein) | Descend to the greater curvature in the lower part of the ligament; cut where the curvature arcade begins; the continuation is in the stomach model |
| `Kapsül, ek yeri astarı (kesit penceresi)` (capsule, seam lining, section window) | Narrow strip that extends backward from the cut edge of the window; it covers the seam when the model is closed |
| `Gastrosplenik bağ` (gastrosplenic ligament), `Splenorenal bağ` (splenorenal ligament), `Splenokolik bağ` (splenocolic ligament) | Semi-transparent peritoneal sheets. The gastrosplenic ligament runs from the anterior lip of the hilum to the greater curvature of the stomach. The splenorenal ligament is a sheath that encloses the splenic vessels, the hilar branches and the tip of the tail of the pancreas; its anterior layer meets the root of the gastrosplenic ligament at the hilum without intersecting it; its medial end is cut in front of the kidney and does not reach the kidney |
| `Aksesuar dalak (varyasyon)` (accessory spleen, variant), `Aksesuar dalağın damarları` (vessels of the accessory spleen) | A 10 mm nodule in the lower part of the hilum, resting against the inner (posterior) layer of the gastrosplenic ligament. **It is not part of normal anatomy**; it is found in about 15% of people |
| `Pankreas kuyruğu (yön için)` (tail of the pancreas, for orientation) | Simplified outline of the tail in the pancreas model |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Section | `Spleen capsule window material`, `Segment 1 window material`, `Segment 2 window material`, `Segment 3 window material`, `Segment 4 window material`, `Intrasplenic arteries window material`, `Intrasplenic veins window material` |
| Capsule (the segments become visible beneath it) | `Spleen capsule material`, `Spleen capsule window material`, `Spleen capsule section material` |
| Segments | `Segment 1 material` - `Segment 4 material` and their window counterparts |
| Pulp | `Splenic pulp section material`, `White pulp material`, `Splenic trabeculae material` |
| Arteries | `Splenic artery trunk material`, `Splenic artery branches material`, `Splenic artery lumen material`, `Intrasplenic arteries material`, `Intrasplenic arteries window material` |
| Veins | `Splenic vein trunk material`, `Splenic vein branches material`, `Splenic vein lumen material`, `Intrasplenic veins material`, `Intrasplenic veins window material` |
| Vessels shared with the stomach | `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Ligaments | `Gastrosplenic ligament spleen copy material`, `Splenorenal ligament material`, `Splenocolic ligament material` |
| Accessory spleen | `Accessory spleen material`, `Accessory spleen vessels material` |
| Tail of the pancreas | `Pancreatic tail outline material` |

To show only the vascular tree, the capsule, segments and pulp are hidden together. The white pulp and the trabeculae can also be switched off individually through their own materials. `... lumen material` is the matte, dark interior of the cut vessels; it must be hidden together with its own vessel. The ligaments carry `alphaMode: BLEND` in glTF and do not occlude what is behind them.

**Scale of the white pulp.** To make them readable, the nodules on the cut surface are enlarged about **3 times** and the capsule line about **5 times**; the trabeculae are enlarged as well. The share of the white pulp on the surface (11.6%) is realistic. This scale must be stated on the page where the model is shown. The organ itself, the vessels and the ligaments are at life size.

`markers.json` gives the marker positions of 28 structures (glTF axes, meters). `view` is the direction from which the camera should view the structure (a vector from the structure toward the camera); `normal` determines the angles from which the marker appears prominent. The `durum` (state) field tells which layer must be hidden for the structure to be visible: `kesit` (section), `bag` (the three ligaments), `kapsul` (capsule and ligaments). The marker with `pencerede: true` (in the window; the notch on the superior border) lies on the surface that is removed with the window; it must not be shown while the section is open.

## Use with the other models

The coordinate frame is shared with the stomach, pancreas and kidney models: the origin is at the midline, on the anterior surface of the L2 vertebral body at half its height. The GLB files are loaded into the same scene without any transformation.

- **Stomach:** the gastrosplenic ligament, the short gastric vessels and the segment of the left gastroepiploic vessels in the ligament were built once, and both models use the same meshes. The object names and vertices are the same (largest difference below 0.01 mm); the material names are different. **When the two are loaded together, the five `... spleen copy material` materials, `Splenic artery trunk material` and `Splenic vein trunk material` in this model are hidden**, and the matching vessels in the stomach model stay visible: the branches of the vessels on the surface of the stomach are there. In the stomach model, `Splenic hilar arteries material` and `Splenic hilar veins material` are hidden. The gap between the two organs is 22 mm.
- **Pancreas:** `Splenic artery trunk material`, `Splenic vein trunk material` and `Pancreatic tail outline material` are hidden in this model; `Spleen material` and `Spleen cut surface material` are hidden in the pancreas model. The hilar branches redraw the three terminal arteries and three terminal veins of the pancreas model along the same path, 0.06 mm thicker. No vertex of the pancreas mesh that remains outside extends more than 0.1 mm beyond these branches; the cut ends of the vessels of the pancreas model lie inside these branches and the spleen and are not visible.
- **Left kidney:** there is no intersection; at the closest point the gap between them is 25 mm ([SOURCES.md](SOURCES.md), known deviations).
- **Esophagus and diaphragm:** the outer surface of the spleen lies close against the left costal part of the diaphragm without touching it (closest point 0.2 mm); there is no shared part to hide.

The full list of materials to hide when the three models (stomach, spleen, pancreas) are loaded together is:

| Model | Materials to hide when all three are shown |
| --- | --- |
| Stomach | `Coeliac branches material`, `Portal system veins material`, `Splenic hilar arteries material`, `Splenic hilar veins material`, `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material`, `Duodenal bulb window material`, `Duodenal bulb mucosa window material`, `Duodenal bulb cut end window material`, `Gastric wall section at duodenum material`, `Gastric wall section at duodenum window material` |
| Spleen | `Splenic artery trunk material`, `Splenic vein trunk material`, `Pancreatic tail outline material`, `Gastrosplenic ligament spleen copy material`, `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Pancreas | `Spleen material`, `Spleen cut surface material`, `Stomach outlet material`, `Front veins material` |

The dark lumen surfaces (`... lumen material`) at the cut ends of the hidden vessels share their material with vessels that stay visible. To remove them as well, hide the whole objects: `Splenik arter (gövde)` and `Splenik ven (gövde)` in this model, and `Gastrokolik gövdenin kolları` (tributaries of the gastrocolic trunk) in the pancreas model.

`images/stomach-spleen-pancreas.webp` was rendered with this list. The omenta, the splenorenal ligament and the internal parts of the closed spleen are also hidden in that image.

Examples of use: for splenectomy, the gastrosplenic ligament and the short gastric vessels can be hidden first, followed by the splenorenal ligament and the lobar branches. For distal and total pancreatectomy, the spleen takes the place of the small piece of spleen in the pancreas model. For the Warshaw technique, the short gastric and left gastroepiploic vessels stay in place and the splenic trunks are hidden. For sleeve gastrectomy, the short gastric and left gastroepiploic vessels are detached from the stomach; the spleen stays in place.

## Technical details

- About 260,000 vertices, 465,000 triangles, 3.8 MB; 40 objects, 34 materials
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Axes: +X patient's left, +Y up, +Z anterior; units are meters. Origin: midline, anterior surface of the L2 vertebral body at half its height
