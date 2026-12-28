# Skin and abdominal wall: 3D anatomy model

English | [Türkçe](README.tr.md)

![Front view](images/anterior.webp)

A block cut from the anterior abdominal wall: all layers from the skin surface to the peritoneum, the skin appendages, blood vessels, lymphatic vessels and nerves. All parts are separate, named objects; they are not only drawn as an image on the cut face but are also present in three dimensions inside the block. **The scale is not uniform** (see below). For measurements and limitations see [SOURCES.md](SOURCES.md).

**Status:** awaiting physician review. The model was produced with AI assistance; it is schematic and is not for diagnosis or surgical planning.

The block is taken to lie below the umbilicus and above the arcuate line, a few centimeters to the left of the midline: the posterior layer of the rectus sheath is present here. The skin faces up. The front cut face is a transverse section viewed from the feet (as in CT, the patient's left is on the right); the muscle fibers are cut transversely on the front and back faces and longitudinally on the sides.

## Scale

Drawn at true proportions, the epidermis would not be visible. The magnification changes from layer to layer; the order, and the relative depths within the dermis, are preserved.

| Region | Magnification | Real thickness | In the model |
| --- | --- | --- | --- |
| Epidermis and dermal papillae | 84× | stratum corneum 0.012 mm, viable epidermis 0.068 mm, rete ridges 0.083 mm | 14 mm |
| Dermis and skin appendages | 28× | total skin thickness 2.5 mm | 79 mm (including the epidermis) |
| Superficial / deep subcutaneous fat | 2.7× / 2.3× | 11 / 7 mm | 30 / 16 mm |
| Scarpa fascia | 4.4× | 0.5 mm | 2.2 mm |
| Anterior / posterior layer of the rectus sheath | 4.7× / 4.8× | 0.6 / 0.5 mm | 2.8 / 2.4 mm |
| Rectus abdominis muscle | 2.5× | 9.5 mm | 24 mm |
| Transversalis fascia | 7.3× | 0.15 mm | 1.1 mm |
| Preperitoneal fat | 2.7× | 3 mm | 8 mm |
| Peritoneum | 14× | 0.08 mm | 1.1 mm |

## Parts

| Object | Contents |
| --- | --- |
| `Boynuzsu tabaka` (stratum corneum), `Boynuzsu tabaka kesiti` (section of the stratum corneum) | The skin surface (primary and secondary lines, follicular openings, sweat pores) and its section with 13 cell layers; peeled away at the back right corner |
| `Epidermis` (epidermis), `Bazal tabaka` (basal layer), `Merkel hücreleri` (Merkel cells) | Granular and spinous layers; pigmented basal cells and sparse melanocytes; three Merkel cells beside the hair |
| `Dermis` (dermis), `Dermis papillaları` (dermal papillae) | Cut faces on which the collagen bundles are visible; papillae on top |
| `Kıl folikülleri` (hair follicles), `Folikül epiteli kesiti` (section of the follicular epithelium), `Kıl gövdeleri` (hair shafts) | One terminal hair and two vellus hairs; the terminal hair is cut lengthwise on the front face and one vellus hair on the back face: connective tissue sheath, outer and inner root sheaths, matrix, papilla |
| `Yağ bezleri` (sebaceous glands), `Kıl dikleştirici kaslar` (arrector pili muscles) | On each follicle, a sebaceous gland with acini, and smooth muscle on the obtuse-angle side |
| `Ter bezleri` (sweat glands), `Ter kanalları` (sweat ducts) | Four eccrine glands, each with a coil at the dermis-fat boundary (one is cut on the right face), a straight duct and a spiral in the epidermis |
| `Atardamarlar` (arteries), `Toplardamarlar` (veins) | Deep inferior epigastric vessels, musculocutaneous perforator, superficial epigastric vessels, deep and superficial plexuses, ascending arterioles and descending venules, papillary loops, vessels of the sweat glands and hair papillae |
| `Lenf damarları` (lymphatic vessels), `Sinirler` (nerves) | Blind-ended lymphatic capillaries and a collector, one lymphatic vessel on Scarpa fascia; anterior cutaneous nerve, deep and superficial nerve plexuses, free endings, perifollicular nerve network connected to the superficial plexus |
| `Yüzeyel yağ` (superficial fat), `Scarpa fasyası` (Scarpa fascia), `Derin yağ` (deep fat) | Subcutaneous tissue |
| `Rektus kılıfı ön yaprağı` (anterior layer of the rectus sheath), `Düz karın kası` (rectus abdominis muscle), `Düz karın kası (enine kesit)` (rectus abdominis muscle, transverse section), `Rektus kılıfı arka yaprağı` (posterior layer of the rectus sheath), `Transversalis fasyası` (transversalis fascia) | Muscular and aponeurotic layers of the abdominal wall |
| `Periton öncesi yağ` (preperitoneal fat), `Karın zarı` (peritoneum) | The two deepest layers |

Meissner and Pacinian corpuscles and apocrine glands are deliberately left out: they are not usual structures of abdominal skin.

## Layers

In glTF, layers are switched on and off by material name:

| Layer | Materials to hide |
| --- | --- |
| Epidermis | `Stratum corneum material`, `Stratum corneum edge material`, `Epidermis material`, `Basal layer material`, `Merkel cells material` |
| Dermis | `Dermis material`, `Dermal papillae material` |
| Fat | `Superficial fat material`, `Deep fat material`, `Preperitoneal fat material` |
| Muscle | `Rectus muscle material`, `Rectus muscle cut material` |
| Blood vessels, lymphatic vessels, nerves | `Arteries material`, `Veins material`, `Lymphatics material`, `Nerves material` |

The other materials are always visible: `Hair shaft`, `Hair follicle`, `Hair follicle epithelium`, `Sebaceous gland`, `Arrector pili`, `Sweat gland`, `Sweat duct`, `Scarpa fascia`, `Anterior rectus sheath`, `Posterior rectus sheath`, `Transversalis fascia`, `Peritoneum` (all named `... material`).

`markers.json` gives the marker positions of 31 structures (glTF axes, meters). `view` is the direction from which the camera views the structure (a vector from the structure toward the camera); `normal` defines the angles from which the marker appears prominent. `durum` (state) tells which layer must be hidden for the structure to be visible (`dermis`, `yag` = fat).

![With the dermis hidden](images/dermis-hidden.webp)

Other views: [epidermis removed](images/epidermis-removed.webp), [follicle section](images/follicle-section.webp), [fat hidden](images/fat-hidden.webp), [from behind](images/posterior.webp).

## Technical details

- About 314,000 vertices, 591,000 triangles, 5.7 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- glTF axes: +Y points out of the body (skin surface on top); units in meters. The block is rotated 24° about the vertical axis so that two of its faces are visible in the initial view: the patient's left points 24° to the front of +X, and the head points 24° to the right of −Z. Origin: at the level of the skin surface, close to the center of the block
