# Pancreas, duodenum and surrounding vessels: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The pancreas at life size, together with the duodenum, the common bile duct, the portal system, the branches of the celiac trunk and superior mesenteric artery, the aorta and the inferior vena cava. When the anterior half of the pancreas and the anterior window of the duodenum are removed, the ducts, the cut surface, the circular folds and the two papillae become visible. All parts are separate, named objects. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

## Parts

| Object | Contents |
| --- | --- |
| `Pankreas, ön yarı` (pancreas, anterior half), `Pankreas, arka yarı` (pancreas, posterior half), `Pankreas, kesit yüzü` (pancreas, cut surface) | A single, continuous gland (head, uncinate process, neck, body, tail), divided into two by a curved surface that passes through the ducts. The tip of the tail, the lower pole of the head and the uncinate process are not cut |
| `Ana pankreas kanalı (Wirsung)` (main pancreatic duct), `Aksesuar pankreas kanalı (Santorini)` (accessory pancreatic duct), `Pankreas kanalının yan dalları` (side branches of the pancreatic duct) | The duct tree; 26 primary branches open into the main duct; the accessory duct passes through the duodenal wall and ends at the base of the minor papilla; the main duct ends in the ampulla |
| `Ana safra kanalı (koledok)` (common bile duct), `Hepatopankreatik ampulla` (hepatopancreatic ampulla) | Runs behind the superior part of the duodenum to the posterior surface of the pancreatic head, and from there to the major papilla |
| `Mide çıkışı (antrum ve pilor)` (gastric outlet: antrum and pylorus), `Duodenum, üst / inen / yatay / çıkan kısım` (duodenum, superior / descending / horizontal / ascending part), `Jejunum başı` (proximal jejunum) | A single tube in six segments |
| `Duodenum penceresi` (duodenal window), `Duodenum mukozası` (duodenal mucosa), `Duodenum duvar kesiti` (cut wall of the duodenum) | The anterior surface, which exposes the lumen when hidden; circular folds, major and minor papillae; wall layers |
| `Superior mezenterik ven` (superior mesenteric vein), `Splenik ven` (splenic vein), `Portal ven` (portal vein), `İnferior mezenterik ven` (inferior mesenteric vein), `Gastrokolik gövde (Henle)` (gastrocolic trunk of Henle), `Birinci jejunal ven` (first jejunal vein), `Gastrokolik gövdenin kolları` (tributaries of the gastrocolic trunk) | Portal system |
| `Çölyak trunkus` (celiac trunk), `Sol gastrik arter` (left gastric artery), `Ana hepatik arter` (common hepatic artery), `Hepatik arter (propria)` (proper hepatic artery), `Gastroduodenal arter` (gastroduodenal artery), `Splenik arter` (splenic artery), `Superior mezenterik arter` (superior mesenteric artery), `Orta kolik arter` (middle colic artery), `Jejunal arterler` (jejunal arteries) | Large arteries; their ends are cut short |
| `Ön pankreatikoduodenal kemer ve sağ gastroepiploik arter` (anterior pancreaticoduodenal arcade and right gastroepiploic artery), `Arka pankreatikoduodenal kemer ve alt pankreatikoduodenal arter` (posterior pancreaticoduodenal arcade and inferior pancreaticoduodenal artery), `Dorsal, transvers ve büyük pankreatik arterler` (dorsal, transverse and great pancreatic arteries), `Ön kemerin ince dalları` (small branches of the anterior arcade), `Arka kemerin ince dalları` (small branches of the posterior arcade) | Small arteries of the pancreas |
| `Aort` (aorta), `Sağ / Sol renal arter` (right / left renal artery), `İnferior vena kava` (inferior vena cava), `Sağ / Sol renal ven` (right / left renal vein) | Main vessels |
| `Dalak kapısı` (splenic hilum), `Dalak kesit yüzü` (cut surface of the spleen) | A small piece of spleen that shows where the tail points |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Section | `Pancreas front material`, `Duodenum window material`, `Front arteries material`, `Front veins material`, `Front vessel lumen material` |
| Pancreas | `Pancreas material`, `Pancreas front material`, `Pancreas cut surface material` |
| Duodenum (with the gastric outlet) | `Duodenum material`, `Duodenum window material`, `Duodenal mucosa material`, `Duodenal cut wall material`, `Stomach outlet material` |
| Arteries and portal veins (with the piece of spleen) | `Pancreatic arteries material`, `Front arteries material`, `Portal system veins material`, `Front veins material`, `Vessel lumen material`, `Front vessel lumen material`, `Spleen material`, `Spleen cut surface material` |
| Aorta and vena cava | `Aorta material`, `Vena cava material`, `Great vessel lumen material` |

The small vessels that run on the anterior surface of the pancreas (`Front ...`) are removed together with the anterior half; otherwise they would be left floating when the section is open. These vessels continue from the point where their parent trunks (gastroduodenal artery, gastrocolic trunk, the part of the anterior arcade that turns posteriorly) are cut, along the same axis and with the same diameter: when the section is closed the joint is not visible, and when it is open the end of every trunk has a wall and a lumen. The small vessels that stay in place when the section is open rest against the posterior half of the gland: the transverse pancreatic artery follows the inferior border of the body, passing anterior to the inferior mesenteric vein. The materials of the pancreatic and bile ducts (`Pancreatic ducts material`, `Bile duct material`, `Bile duct lumen material`) are not hidden by any layer. `... lumen material` is the matte, dark interior of the cut vessels; it must be hidden together with its own vessel. The aorta and vena cava can be hidden separately: the roots of the celiac trunk and superior mesenteric artery, and their origins on the aorta, are closed. The piece of spleen is hidden together with the vessels, because it shows where they lead.

`markers.json` gives the marker positions of 33 structures (glTF axes, meters). `view` is the direction from which the camera views the structure; `normal` defines the angles from which the marker appears prominent. For the body and neck of the pancreas and the descending part of the duodenum, `normal` is set by hand: `body` is `-0.100 0.300 0.949` and `neck` is `0.000 0.300 0.954` (from the front and slightly above), `descending` is `-0.500 0.100 0.860` (from the front and the patient's right). These three markers sit on an edge of the structure that is not hidden, so that they are not left floating when the front parts are removed, but the structure itself is visible from the front. The `durum` (state) field tells which layer must be hidden for the structure to be visible (`kesit` = section, `pankreas` = pancreas, `duodenum`, `ana` = aorta and vena cava).

## Technical details

- About 305,000 vertices, 552,000 triangles, 4.8 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Axes: +X patient's left, +Y up, +Z anterior; units in meters. Origin: midline, anterior surface of the L2 vertebral body at half its height

![Section open](images/section.webp)

![Pancreas hidden: the ducts and the vessels behind it](images/ducts-and-vessels.webp)

Other images: [papilla and circular folds](images/papilla.webp), [posterior view, aorta and vena cava hidden](images/posterior.webp), [superior view](images/superior.webp).
