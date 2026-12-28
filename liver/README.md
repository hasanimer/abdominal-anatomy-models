# Liver with Couinaud segments: 3D anatomy model

English | [Türkçe](README.tr.md)

![Anterior view](images/anterior.webp)

The natural surface of the liver, the eight Couinaud segments, the vascular and biliary trees inside it, its ligaments and the gallbladder. Hiding the front portion exposes a true cut surface. All parts are separate, named objects. For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

| Segments | Section | Vessels |
| --- | --- | --- |
| ![Segments](images/segments.webp) | ![Section](images/section.webp) | ![Vessels](images/vessels.webp) |

| Porta hepatis, from below | From behind | Section, close-up |
| --- | --- | --- |
| ![Porta hepatis](images/hilum.webp) | ![From behind](images/posterior.webp) | ![Section, close-up](images/section-closeup.webp) |

## Parts

An object whose name ends in `(kesit penceresi)` (cutaway window) is the front portion of the same part, removed when the section is opened. Pieces shorter than 25 mm that the section cuts off from the vessel tree are also assigned to this portion; no fragments are left floating when the section is open, and no branches are missing when it is closed.

| Object | Contents |
| --- | --- |
| `Karaciğer yüzeyi` (liver surface), `Karaciğer yüzeyi (kesit penceresi)` (liver surface, cutaway window) | Outer surface covered by the capsule: thin, sharp anterior border and rounded posterior border; right, left, quadrate and caudate lobes, caudate process, porta hepatis, umbilical fissure and fissure for the ligamentum venosum, gallbladder fossa, groove for the vena cava; renal, colic, gastric and duodenal impressions |
| `Çıplak alan` (bare area) | Matte area on the posterior surface of the right lobe, not covered by peritoneum; its anterior, superior and inferior boundary is the line where the coronary ligament and the left triangular ligament attach to the surface |
| `Segment 1`, `Segment 2`, `Segment 3`, `Segment 4a`, `Segment 4b`, `Segment 5`, `Segment 6`, `Segment 7`, `Segment 8` and the window parts for 4a, 4b, 5, 7 and 8 | Closed solids, each in one piece, obtained by dividing the same body. On the surface they are separated by a groove about 0.8 mm wide and 1.6 mm deep; inside, a gap of 0.1 mm remains between them, so the boundary appears as a thin line on the cut surface. They lie 0.45 mm beneath the natural surface |
| `Kesit yüzü` (cut surface), `Kesitte portal kılıf` (portal tract sheath on the section) | Matte cut surface with a lobular pattern, and pale connective tissue (Glissonian sheath) at most 2.5 mm thick around the cut portal triads |
| `Portal ven` (portal vein), `Hepatik arter` (hepatic artery), `Safra kanalları` (bile ducts) and their window parts | The portal triad, running from the porta hepatis into the segments; the portal vein branches over three to five generations, and the artery and bile duct accompany portal branches with a radius above about 1 mm |
| `Hepatik venler` (hepatic veins), `Hepatik venler (kesit penceresi)` (hepatic veins, cutaway window), `Alt ana toplardamar` (inferior vena cava) | Right, middle and left hepatic veins running between the segments, the common trunk of the middle and left veins, the inferior right hepatic vein (variable), tributaries; the retrohepatic part of the vena cava |
| `Damar boşlukları` (vessel lumens) | The inside of the cut vessels; darkens with depth |
| `Safra kesesi` (gallbladder) | Simplified gallbladder generated from the same axis as its fossa; serosal vessels branch over the surface from the neck towards the fundus |
| `Falsiform bağ` (falciform ligament), `Koroner bağ` (coronary ligament), `Sağ üçgen bağ` (right triangular ligament), `Sol üçgen bağ` (left triangular ligament), `Yuvarlak bağ` (round ligament, ligamentum teres hepatis), `Venöz bağ` (ligamentum venosum) | Peritoneal folds (their edges towards the diaphragm are cut) and two ligamentous cords. The upper layer of the coronary ligament and the left triangular ligament meet in a single line at the posterior edge of the falciform ligament; the lower layer ends at the right wall of the vena cava |

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Show segments | `Liver capsule material`, `Liver capsule window material`, `Bare area material`, `Liver cut surface material` |
| Hide liver parenchyma | the four materials above plus `Portal tract sheath material`, all `Segment ... material` and `Segment ... window material` materials, `Falciform ligament material`, `Coronary ligament material` |
| Show section | `Liver capsule window material`, `Segment 4a window material`, `Segment 4b window material`, `Segment 5 window material`, `Segment 7 window material`, `Segment 8 window material`, `Portal vein window material`, `Hepatic veins window material`, `Hepatic artery window material`, `Bile ducts window material` |
| Hide vessels and bile ducts | `Portal vein material`, `Hepatic veins material`, `Hepatic artery material`, `Bile ducts material` and their `window` counterparts, `Inferior vena cava material`, `Vessel lumen material`, `Gallbladder material` |
| Hide ligaments | `Falciform ligament material`, `Coronary ligament material`, `Round ligament material`, `Venous ligament material` |

"Show segments" and "Show section" can be used together: the cut surface then appears in the segment colors. The falciform and coronary ligaments are hidden together with the parenchyma, because they would otherwise be left floating. The triangular ligaments use the material of the coronary ligament.

`markers.json` gives the marker positions of 38 structures (glTF axes, meters). `view` is the direction from which the camera views the structure; `normal` defines the angles from which the marker appears prominent. The `durum` (state) field tells which layer option must be switched on for the structure to be visible: empty (none), `segments` (Show segments), `parenchyma` (Hide liver parenchyma), `cutaway` (Show section), `vessels` (Hide vessels and bile ducts). The `s8` marker sits on the part that is removed with the section; when the section is opened, it must be hidden too.

## Technical details

- About 324,000 vertices, 545,000 triangles, 4.9 MB; 34 materials, 36 objects
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Axes: +X patient's left, +Y up, +Z anterior; units in meters. Origin: midline, upper border of the L1 vertebra, center of the vertebral body (approximate)
