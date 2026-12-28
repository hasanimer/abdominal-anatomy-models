# Peritoneum and abdominal cavity: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The inside of the abdominal cavity at life size: the parietal peritoneum, the visceral peritoneum covering the organs, the lesser and greater omentum, the mesentery, the mesocolons, the ligaments of the liver and spleen, the lesser sac and the epiploic foramen. The ten spaces of the cavity are separate volumes that can be shown and hidden one by one. The sagittal section shows the continuous passage of the peritoneum from the wall onto the organs, as in the classic drawing; in the same section the aorta passes behind the crura of the diaphragm into the chest, and the esophagus passes through the diaphragm into the abdomen. The anatomy is male (rectovesical pouch). The organs are simplified; detailed organ models are available separately in this repository. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** completed; **awaiting physician review.** The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

| Sagittal section | Section, close-up | Spaces of the cavity |
| --- | --- | --- |
| ![Sagittal section](images/sagittal-section.webp) | ![Section, close-up](images/section-closeup.webp) | ![Spaces of the cavity](images/spaces.webp) |

| Greater omentum hidden | Liver and greater omentum hidden |
| --- | --- |
| ![Greater omentum hidden](images/omentum-hidden.webp) | ![Lesser omentum](images/lesser-omentum.webp) |

## First view

The file contains all parts and opens as a closed abdominal wall. Recommended first view: the **Anterior wall** and **Spaces** layers hidden.

## Parts

The sagittal section lies in the plane x = 8 mm (the axis of the aorta and the superior mesenteric artery). Every part that crosses the plane is divided in two: `Ad` (name) is the half that stays on the right, and `Ad (sol yarı)` (left half) is the half that is removed when the section is opened. `Ad, kesit yüzü` (cut surface), `Ad, kesit kapağı` (section cap) and `Ad iç yüzü` (inner surface) are the faces visible in the section.

| Object | Contents |
| --- | --- |
| `Karın ön duvarı` (anterior abdominal wall), `Diyafram` (diaphragm), `Karın arka duvarı ve retroperiton` (posterior abdominal wall and retroperitoneum), `Karın duvarının kesik kenarı` (cut edge of the abdominal wall) | The shell of the cavity. The posterior part contains the spine, the psoas muscle, the retroperitoneal fat and the vessels as one mass; these are painted separately only on the cut surface. The same part continues behind the diaphragm up to T10: the thoracic aorta and the anterior part of the T10–L1 bodies |
| `Aortun ve omurganın üst kesik yüzü` (upper cut surface of the aorta and spine), `Özofagusun kesik ucu` (cut end of the esophagus), `Rektumun kesik ucu` (cut end of the rectum) | The cut ends of structures that continue outside the model. The esophagus is cut above the diaphragm, the rectum where it passes through the pelvic floor |
| `Ön duvarın pariyetal peritonu` (parietal peritoneum of the anterior wall), `Sağ diyafram peritonu` and `Sol diyafram peritonu` (right and left diaphragmatic peritoneum), `Arka duvarın pariyetal peritonu` (parietal peritoneum of the posterior wall), `Pelvis peritonu` (pelvic peritoneum) | Parietal peritoneum. The five folds below the umbilicus (median, medial, lateral) can be seen on the anterior wall. There is no peritoneum on the bare area of the liver or in the beds of the ascending and descending colon |
| `Karaciğer` (liver), `Mide ve duodenum başı` (stomach and first part of the duodenum), `Dalak` (spleen), `Çekum ve çıkan kolon` (cecum and ascending colon), `Transvers kolon` (transverse colon), `İnen kolon` (descending colon), `İnce bağırsak` (small bowel), `Sigmoid kolon ve rektum` (sigmoid colon and rectum), `Mesane` (bladder) | Simplified organs |
| `Karaciğer peritonu`, `Mide ve duodenum başı peritonu` and the `... peritonu` (peritoneum) objects of the other organs | Visceral peritoneum: a transparent membrane that follows the surface of the organ. It covers the ascending and descending colon only in front and at the sides |
| `Falsiform bağ` (falciform ligament), `Yuvarlak bağ` (round ligament), `Koroner bağ ve çıplak alan` (coronary ligament and bare area), `Sol üçgen bağ` (left triangular ligament) | Ligaments of the liver. The layers of the coronary ligament form the edge of the bare area |
| `Küçük omentum (hepatogastrik bağ)` (lesser omentum, hepatogastric ligament), `Hepatoduodenal bağ` (hepatoduodenal ligament) | Lesser omentum. The opening behind the hepatoduodenal ligament is the epiploic foramen |
| `Büyük omentum, ön yaprak (gastrokolik bağ)` (greater omentum, anterior leaf, gastrocolic ligament), `Büyük omentum, arka yaprak` (greater omentum, posterior leaf) | Greater omentum. Each leaf is two layers of peritoneum; in the section, the fusion plane between them is a light blue line |
| `Transvers mezokolon` (transverse mesocolon), `Mezenter` (mesentery), `Sigmoid mezokolon` (sigmoid mesocolon) | The leaves that suspend the bowel; their roots are on the posterior wall. The middle colic artery and right colic vein of the pancreas model lie inside the transverse mesocolon; its jejunal arteries and first jejunal vein lie inside the mesentery |
| `Gastrosplenik bağ` (gastrosplenic ligament), `Splenokolik bağ` (splenocolic ligament), `Splenorenal bağ` (splenorenal ligament), `Gastrofrenik bağ` (gastrophrenic ligament), `Frenikokolik bağ` (phrenicocolic ligament) | Ligaments of the stomach, spleen and splenic flexure. The splenocolic ligament is the downward continuation of the gastrosplenic ligament; it runs from the left edge of the gastrocolic ligament and the splenic flexure to the lower end of the splenic hilum |
| `Sağ subfrenik alan` and `Sol subfrenik alan` (right and left subphrenic space), `Sağ subhepatik alan (Morison poşu)` (right subhepatic space, Morison pouch), `Sol subhepatik alan` (left subhepatic space), `Bursa omentalis` (lesser sac), `Sağ parakolik oluk` and `Sol parakolik oluk` (right and left paracolic gutter), `Sağ infrakolik alan` and `Sol infrakolik alan` (right and left infracolic space), `Rektovezikal poş` (rectovesical pouch) | The spaces of the cavity: each is a closed volume with its own color and its own material |

Every leaf and every ligament is one connected part. On the cut surface, the red line is the peritoneum of the greater sac and the dark blue line is that of the lesser sac. When the section is closed, the dividing plane leaves no trace: no cut surface extends beyond its own structure.

## Layers

In glTF, layers are switched on and off by material name. One material can belong to two layers. **If a layer contains `X material` together with `X window material` and `X cut surface material`, all three are hidden together;** below this is written in short as `X (+ window, cut surface)`.

| Layer | Materials to hide |
| --- | --- |
| Anterior wall | `Anterior abdominal wall material` (+ window, cut surface), `Anterior parietal peritoneum material` (+ window) |
| Spaces | `Right subphrenic space material`, `Right subhepatic space material`, `Right paracolic gutter material`, `Left paracolic gutter material`; `Left subphrenic space material`, `Left subhepatic space material`, `Lesser sac material`, `Right infracolic space material`, `Left infracolic space material`, `Rectovesical pouch material` (+ window). Each space can also be hidden on its own |
| Greater omentum | `Greater omentum anterior material`, `Greater omentum posterior material` (+ window) |
| Small bowel and mesentery | `Small bowel material` (+ window, cut surface), `Small bowel peritoneum material` (+ window), `Mesentery material` (+ window) |
| Liver | `Liver material` (+ window, cut surface), `Liver peritoneum material` (+ window) |
| Stomach | `Stomach material` (+ window, cut surface), `Stomach peritoneum material` (+ window) |
| Colon | `Right colon material`, `Right colon peritoneum material`, `Descending colon material`, `Descending colon peritoneum material`; `Transverse colon material`, `Sigmoid and rectum material` (+ window, cut surface), `Transverse colon peritoneum material`, `Sigmoid and rectum peritoneum material` (+ window) |
| Lesser omentum | `Lesser omentum material` (+ window), `Hepatoduodenal ligament material` |
| Visceral peritoneum | organ membranes whose name is `... peritoneum material` or `... peritoneum window material`: Liver, Stomach, Spleen, Right colon, Transverse colon, Descending colon, Small bowel, Sigmoid and rectum, Bladder |
| Parietal peritoneum | `Anterior parietal peritoneum material`, `Posterior parietal peritoneum material`, `Left diaphragmatic peritoneum material`, `Pelvic peritoneum material` (+ window), `Right diaphragmatic peritoneum material` |
| Abdominal wall | `Anterior abdominal wall material`, `Diaphragm material`, `Posterior wall and retroperitoneum material` (+ window, cut surface), `Abdominal wall cut edge material` (+ window) |

When the **sagittal section** is opened, all materials with `window material` in their name are hidden, together with the following parts that lie entirely on the left: `Spleen material`, `Spleen peritoneum material`, `Descending colon material`, `Descending colon peritoneum material`, `Sigmoid mesocolon material`, `Gastrosplenic ligament material`, `Splenorenal ligament material`, `Gastrophrenic ligament material`, `Phrenicocolic ligament material`, `Splenocolic ligament material`, `Left paracolic gutter material`. The section is easiest to read with **Spaces** hidden.

The materials of the other ligaments can also be hidden one by one: `Falciform ligament material`, `Round ligament material`, `Coronary ligament material`, `Left triangular ligament material` (+ window), `Transverse mesocolon material` (+ window). `Bladder material` (+ window, cut surface) is not in any layer.

The membranes and the spaces are transparent (`alphaMode: BLEND`); the other materials are opaque.

`markers.json` gives the marker positions of 36 structures (glTF axes, meters). `view` is the direction from which the camera views the structure, and `normal` determines the angles at which the marker is prominent. `durum` (state) tells which layers are hidden when the structure is visible:

| `durum` | Hidden |
| --- | --- |
| `on` | anterior wall, spaces |
| `duvar` | the whole abdominal wall, spaces |
| `omentum` | `on` + greater omentum |
| `on-yaprak` | `on` + anterior leaf of the greater omentum |
| `ince` | `omentum` + small bowel (the mesentery is visible) |
| `bagirsak` | `omentum` + small bowel and mesentery |
| `karaciger` | `on` + liver |
| `mide` | `omentum` + liver, stomach, gastrosplenic ligament |
| `kesit` | sagittal section open, spaces hidden |
| `alan` | anterior wall only |
| `alan-derin` | anterior wall, organs, visceral peritoneum, ligaments and omenta |

## Use with the other models

The frame is the same as in the [pancreas](../pancreas/README.md) and [kidney](../kidneys/README.md) models: +X is the patient's left, +Y posterior, +Z up; the origin is in the midline, on the anterior surface of the L2 body at half its height (in glTF: +X the patient's left, +Y up, +Z anterior; meters). The positions of the retroperitoneal organs, the great vessels, the gastric outlet, the splenic hilum and the bladder are taken from the axes of these two models. Both GLB files were loaded together with this model and tested. The kidneys, the pancreas, the aorta and the inferior vena cava stay behind the posterior peritoneum; a few vessel branches and the anterior surface of the left kidney project 1–5 mm in front of it in places. The middle colic artery runs inside the transverse mesocolon and the jejunal arteries inside the mesentery. The jejunal arteries of the pancreas model and the vein branches of the kidney model touch a few loops of small bowel, and the branches of the aorta touch the sigmoid colon. The gastric outlet, the first part of the duodenum, the proximal jejunum and the splenic hilum of the pancreas model are also present here and overlap; so does the bladder base of the kidney model. Hide one of the two when showing them together.

The [bowel model](../bowel/README.md) has its own frame. The suggested shift into this frame is **x 0, y −24.5, z −88.3 mm** (in glTF x 0, y −0.0883, z +0.0245 m). It is the mean of two shifts calculated separately from the duodenum and from the superior mesenteric vessels: the duodenum gives y −35.8, z −91.3 mm (remaining distance 11.7 mm), the vessels y −13.3, z −85.3 mm (remaining 3.9 mm). The two models do not coincide exactly. The pelvis of the bowel model is also longer: after the shift its lowest point lies about 105 mm below the floor of this model, and its rectum does not line up with the bladder of this model.

## Technical details

- About 328,000 vertices, 540,000 triangles, 4.9 MB; 117 objects, 94 materials
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`, `KHR_texture_transform`
- Axes: +X is the patient's left, +Y up, +Z anterior; units in meters. Origin: midline, anterior surface of the L2 body at half its height
