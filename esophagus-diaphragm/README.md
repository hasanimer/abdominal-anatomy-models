# Esophagus and diaphragm: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The esophagus from the cricopharyngeus muscle to the esophagogastric junction, and the diaphragm with its central tendon, crura, arcuate ligaments and three openings, at life size. The skeleton to which the muscle attaches (spine from C6 to L3, 11th and 12th ribs, costal margin, xiphoid), the trachea and main bronchi, aorta, azygos system, thoracic duct, vagus and phrenic nerves and inferior phrenic vessels are included to show anatomical relations. Hiding the anterior window of the esophagus shows the wall layers step by step; hiding the anterior part of the diaphragm shows the hiatus and the crura. The model was prepared for scenes of esophagectomy, Nissen fundoplication and liver mobilization.

The model was produced with AI assistance and is **awaiting physician review**; it must not be treated as confirmed. For measurements and limitations see [SOURCES.md](SOURCES.md).

| Costal margin hidden: muscular slips and triangles | Anterior part hidden, seen slightly from below | Esophageal cutaway |
| --- | --- | --- |
| ![Costal edge of the diaphragm and sternocostal triangles](images/costal-margin-and-triangles.webp) | ![Anterior part of the diaphragm hidden](images/anterior-diaphragm-hidden.webp) | ![Esophageal cutaway](images/esophagus-section.webp) |

## Parts

Object names in the GLB are Turkish. An object whose name ends in `ön parça` (anterior part), `ön dallar` (anterior branches) or `ön dilim` (anterior slice) is the portion of the same structure that is removed together with a layer.

| Object | Contents |
| --- | --- |
| `Özofagus, servikal / torasik / abdominal bölüm` (esophagus, cervical / thoracic / abdominal part), `Kardiya (midenin kesik başlangıcı)` (cardia, cut beginning of the stomach) | Outer surface (adventitia). A single axis from end to end: to the left in the neck, in the midline at T5, then to the left and forward. The constrictions are at the levels of the cricoid, aortic arch, left main bronchus and hiatus |
| `Özofagus penceresi` (esophageal window) | Cover facing anteriorly and to the patient's left; between z = 227 and 88 mm |
| `Longitudinal kas tabakası` (longitudinal muscle layer), `Sirküler kas tabakası` (circular muscle layer), `Submukoza` (submucosa), `Özofagus mukozası` (esophageal mucosa), `Mide mukozası` (gastric mucosa) | Layers under the window. In the upper part they are peeled back in sequence; below, the lumen is opened. The thickness of each layer is visible as a step along the lateral edge. The circular muscle thickens at the lower esophageal sphincter. The serrated border between the two mucosae is the Z line |
| `Krikofaringeal kas` (cricopharyngeus muscle), `Krikoid kıkırdak` (cricoid cartilage), `Trakea ve ana bronşlar` (trachea and main bronchi) | Muscle of the upper esophageal sphincter, with horizontal fibers; the trachea has 18 cartilage rings and a membranous posterior wall; the airway is cut at the origins of the lobar bronchi |
| `Merkezî tendon` (central tendon) | Trefoil-shaped: the right leaflet is the largest (168 cm²), the middle leaflet, facing the xiphoid, is second (78 cm²), and the left leaflet is the smallest (68 cm²). The entire margin of the caval opening lies in the tendon |
| `Diyafram, sternal bölüm` (diaphragm, sternal part), `Diyafram, sağ / sol kostal bölüm` (diaphragm, right / left costal part), `Diyafram, sağ / sol lumbal lifler` (diaphragm, right / left lumbar fibers) | Muscular parts. The sternal part arises by two slips from the back of the xiphoid, the costal part by six slips on each side from the inner surface of ribs 7 to 12, and the lumbar fibers from the arcuate ligaments |
| `Sternokostal üçgenler` (sternocostal triangles), `Lumbokostal üçgenler` (lumbocostal triangles) | Gaps where muscle fibers are absent, closed by a thin membrane of loose connective tissue. The former lie between the sternal and costal parts (Morgagni and Larrey), the latter between the lateral arcuate ligament and the slip arising from the 12th rib (Bochdalek region) |
| `Kostal kemer (7.-10. kaburga kıkırdakları, kesik)` (costal margin, cartilages of ribs 7 to 10, cut), `Ksifoid çıkıntı ve sternumun alt ucu` (xiphoid process and lower end of the sternum) | Skeleton to which the muscle attaches anteriorly and laterally. The 8th, 9th and 10th cartilages each attach to the one above; the rib shafts are cut just past the costochondral junction, where the bone has begun |
| `Sağ krus` (right crus), `Sol krus` (left crus) | The right crus descends to L3, the left crus to L2. The right crus forms the entire margin of the esophageal hiatus |
| `Median arkuat ligament` (median arcuate ligament), `Medial arkuat ligament, sağ / sol` (medial arcuate ligament, right / left), `Lateral arkuat ligament, sağ / sol` (lateral arcuate ligament, right / left) | Anterior border of the aortic hiatus; arches over the psoas and quadratus lumborum |
| `Frenoözofageal ligament, üst / alt yaprak` (phrenoesophageal ligament, upper / lower leaf) | Two leaves running from the margin of the hiatus to the esophageal wall |
| `Aort ve dalları` (aorta and its branches), `Özofageal arterler` (esophageal arteries) | Ascending aorta, aortic arch and its three branches, descending aorta, roots of the celiac trunk and superior mesenteric artery |
| `İnferior frenik arterler` (inferior phrenic arteries), `İnferior frenik venler` (inferior phrenic veins) | The arteries arise from the aorta on either side of the celiac trunk, pass forward beneath the lower edge of the median arcuate ligament and diverge upward and laterally on the anterior surface of that ligament and the crura; they then branch on the abdominal surface of the diaphragm. The left vein passes in front of the hiatus and opens into the vena cava; one branch descends to the left adrenal vein |
| `Alt ana toplardamar (kısa bölüm)` (inferior vena cava, short segment), `Azigos ven ve üst ana toplardamar` (azygos vein and superior vena cava), `Torasik duktus` (thoracic duct) | The azygos vein arches over the right main bronchus to open into the superior vena cava; the hemiazygos vein crosses behind the aorta at T8–T9 to join it. The cervical end of the duct (z 330 mm) is cut: the left venous angle, into which it opens, and the veins of the neck were not modeled |
| `Vagus sinirleri` (vagus nerves), `Rekürren laringeal sinirler` (recurrent laryngeal nerves), `Özofageal pleksus` (esophageal plexus), `Anterior vagal trunkus` (anterior vagal trunk), `Posterior vagal trunkus` (posterior vagal trunk) | The left vagus curves around to the front of the esophagus and continues without interruption into the anterior trunk; the right vagus descends behind the esophagus and continues, also without interruption, into the posterior trunk. The fine branches between them carry fibers to the opposite side. The hepatic and celiac branches are cut short |
| `Sağ frenik sinir` (right phrenic nerve), `Sol frenik sinir` (left phrenic nerve) | From the thoracic inlet to the diaphragm; each gives three branches on the superior surface. The right nerve pierces the tendon beside the caval opening; the left nerve pierces the costal muscle in front of the tendon |
| `Omurga (C6-L3), 11. ve 12. kaburgalar` (spine C6 to L3, 11th and 12th ribs), `Omurlar arası diskler` (intervertebral discs) | Plain, uninterrupted spine from C6, where the esophagus begins, to L3, where the right crus ends; the levels of the openings are read against it |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Esophageal cutaway | `Esophagus window material`, `Vagus nerve window material`, `Phrenoesophageal ligament window material` |
| Costal margin and xiphoid | `Costal margin material` |
| Anterior part of the diaphragm | `Costal margin material`, `Diaphragm muscle window material`, `Central tendon window material`, `Areolar tissue window material`, `Inferior phrenic arteries window material`, `Inferior phrenic veins window material`, `Phrenic nerve window material` |
| Diaphragm (whole) | the seven materials in the row above plus `Diaphragm muscle material`, `Central tendon material`, `Areolar tissue material`, `Right crus material`, `Left crus material`, `Arcuate ligaments material`, `Phrenoesophageal ligament material`, `Phrenoesophageal ligament window material`, `Inferior phrenic arteries material`, `Inferior phrenic veins material`, `Phrenic nerve material` |
| Airway | `Trachea material` |
| Aorta | `Aorta material` |
| Veins and thoracic duct | `Azygos system material`, `Inferior vena cava material`, `Thoracic duct material` |
| Nerves | `Vagus nerve material`, `Vagus nerve window material`, `Phrenic nerve material`, `Phrenic nerve window material` |
| Spine and lower ribs | `Vertebral column material` |

Other materials of the esophagus: `Esophagus material`, `Esophagus longitudinal muscle material`, `Esophagus circular muscle material`, `Esophagus submucosa material`, `Esophagus mucosa material`, `Gastric mucosa material`, `Cricopharyngeus material`. The cutaway and the anterior part can be hidden separately or together. The plexus branches and the slice of the phrenoesophageal ligament that pass in front of the window are removed with the cutaway; the vessel and nerve branches attached to the anterior part of the diaphragm are removed with the anterior part, so no fragment is left floating. The costal margin can also be hidden on its own; if it is not hidden together with the anterior part, it stays suspended in front of the opened dome.

`markers.json` gives the marker positions of 40 structures (glTF axes, meters). `view` is the direction from which the camera looks at the structure; `normal` determines the angles from which the marker appears prominent. The `durum` (state) field tells which layer must be hidden for the structure to be visible (`kesit` = esophageal cutaway, `on` = anterior part of the diaphragm, `kenar` = costal margin, `omurga` = spine; `on+kesit` = both the anterior part and the esophageal cutaway; empty = nothing needs to be hidden). The markers `sternal_part`, `sternocostal_triangle`, `costal_arch` and `xiphoid` have a `birlikte_gizlenir` (hidden together with) field: when the anterior part is hidden, the marker must be hidden too.

## Use with the other models

![Together with the liver, stomach, spleen and pancreas models; anterior part of the diaphragm hidden, costal margin in place](images/with-neighboring-organs.webp)

The coordinate frame is the same as in the pancreas, kidney, stomach and spleen models: the origin is in the midline, on the anterior surface of the L2 vertebral body at half its height. The five models can be loaded together without any shift. The stomach model has its own abdominal esophagus and vagal branches; one of the two sets must be hidden. For the vessels shared with the pancreas and kidney models, the aorta and the roots of the celiac trunk and superior mesenteric artery in this model can be hidden and those of the other models used, or the reverse.

The origin of the liver model is at the upper border of L1, at the center of the vertebral body. To bring it into the common frame, it is shifted by **(0, +16, +46) mm** in the model axes (x to the patient's left, y backward, z up), which is **(0, +0.046, −0.016) m** in glTF: the upper border of L1 is at z = 46 mm in the pancreas model; 16 mm is half the depth of the L1 body (estimate). With this shift the dome of the liver does not penetrate the diaphragm anywhere; the median gap between them is 3.5 mm, and the inferior venae cavae of the two models overlap with a mean difference of 1.5 mm.

The costal margin and the xiphoid do not touch any part of the stomach (including the greater omentum and the gastroepiploic vessels), spleen, kidney and pancreas models; an automated check on the finished mesh tests this against the published GLB files of the neighboring models. The only exception is in the liver model: the cut anterior edge of the falciform ligament, which runs to the abdominal wall, emerges through the right 7th costal cartilage (236 triangles). When the models are shown together, either that ligament (`Falciform ligament material`) or the costal margin can be hidden. To make room for the omentum, the anterolateral part of the left chest wall, together with the muscular slips and cartilages, was moved outward by at most 9 mm; the left costal margin therefore flares slightly more than the right.

The peritoneum model carries its own diaphragm and anterior abdominal wall; the costal margin lies within the thickness of that wall. If the two models are loaded together, the wall of one of them must be hidden.

Known mismatches (details in [SOURCES.md](SOURCES.md)): the abdominal esophagus enters the left lobe of the liver model from behind by at most 12 mm, and the caudate region of the liver enters the right crus by at most 9 mm; the upper end of the aorta in the pancreas model (z 60–80 mm) enters the crura by at most 5 mm; the adrenal glands enter the crura by 4 mm and the left kidney enters the muscle by 2 mm (the stomach and spleen do not); the inferior phrenic vessels overlap the gastric fundus and the vena cava by less than 1 mm; the renal arteries overlap the right crus by about 2–3 mm; the fat bed in the kidney model extends into the space left for the psoas. The cut edges of the falciform and triangular ligaments of the liver, which run to the diaphragm, emerge through the diaphragm.

## Technical details

- About 316,000 vertices, 528,000 triangles, 4.9 MB; 34 materials, 58 objects
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- Axes: +X patient's left, +Y up, +Z anterior; unit meter. Origin: midline, anterior surface of the L2 body at half its height. The z values in the text are heights above the origin in millimeters (+Y in the GLB)

![Posterior view, spine hidden](images/posterior.webp)
