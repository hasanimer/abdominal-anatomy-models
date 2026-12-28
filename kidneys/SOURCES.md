# Measurements and sources of the kidney model

English | [Türkçe](SOURCES.tr.md)

Last checked: December 28, 2026.

The measurements are computed by an automated check from the finished mesh and from the model axes (the center lines of the vessels, ureters and adrenal glands); the volumes of the cortex, medulla, sinus and adrenal glands are taken from the three-dimensional grid from which the meshes are generated. The direction of the hilum, the number of pyramids and calyces, and the diameters of the ureter, of the intrarenal arteries and of the lower end of the left adrenal vein are not measured on the mesh but read from the design values of the model. All 242 rules pass; the sinus volume and the diameters of the arcuate and interlobar arteries, recorded as known deviations, are not counted among them. Besides the measurements, the rules also test the relations between neighboring structures, intersections, the curvature of the vessels and their connection to the parent vessel, the separation of arteries and veins, the cut vessel openings, the cut surfaces, the tissue detail and the position of the markers. The range rule is mean ± 2 standard deviations; if no deviation is given, the minimum and maximum in the source are used. For sources that give only a single mean, no rule was set and a comparison is given. (A): only the abstract of the source was read. "Derived": our calculation from the figures in the source.

## Kidneys

| Measurement | In the model (right / left) | Published value | Source |
| --- | --- | --- | --- |
| Pole-to-pole length | 109 / 112 mm | 108.5 ± 12.2 / 111.3 ± 12.6 mm (1040 adults, CT) | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Width, upper half / lower half | 56 and 53 / 58 and 54 mm | 52.4 ± 9.6 mm; in another series upper 64, lower 54–56 mm | [42998385 (A)](https://europepmc.org/article/MED/42998385), [2659677 (A)](https://europepmc.org/article/MED/2659677) |
| Thickness | 40 / 41 mm | 39.9 ± 11.2 mm; 32–34 mm in another series | same two sources |
| Cortical volume | 98 / 104 mL | 107.9 ± 22.5 mL | [PMC10561778](https://europepmc.org/article/PMC/PMC10561778) |
| Medullary volume | 25 / 27 mL (**below the mean**) | 41.2 ± 10.4 mL | [PMC10561778](https://europepmc.org/article/PMC/PMC10561778) |
| Cortical thickness | 6.3 / 6.1 mm | 6.6 ± 2.0 mm | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Parenchymal thickness (capsule to sinus) | 17.6 / 19.5 mm | 15.4 ± 2.8 / 15.8 ± 2.7 mm | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Posterior tilt of the upper pole | 25 / 25° | 25.8 ± 11.1° / 24.3 ± 11.0° (in the table of the source, the median and the standard deviation for the left side appear to be swapped) | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Direction of the hilum relative to the median plane | 61 / 56° | 60.3 ± 18.1° / 53.5 ± 22.5° | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Lateral divergence of the long axis | 13 / 13° | 12–18°, derived (Gray's distances from the midline) | [Gray 1918](https://theodora.com/anatomy/surface_markings_of_the_abdomen.html) |
| Lower position of the right kidney | 8 mm | 4–10 mm | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848), [Gray 1918](https://theodora.com/anatomy/surface_markings_of_the_abdomen.html) |
| Number of pyramids | 12 / 13 | 8–18; CT segmentation, which counts sub-pyramids separately, finds 21.3 ± 4.6 | [Gray 1918](https://theodora.com/anatomy/the_ureters.html), [PMC10561778](https://europepmc.org/article/PMC/PMC10561778) |
| Number of minor / major calyces | 7 and 3 / 8 and 2 | 4–11 (most often 7) / 2–4 (most often 2) | [PMC6595142](https://europepmc.org/article/PMC/PMC6595142) |
| Length of the renal pelvis in the axial plane (medial to lateral) | 26 / 26 mm | 18.5 ± 6.2 / 19.9 ± 6.3 mm ("width"; the direction of measurement is not detailed in the source) | [PMC2813848](https://europepmc.org/article/PMC/PMC2813848) |
| Inner diameter of the minor / major calyces | 4.2 and 5.9 / 4.3 and 5.9 mm | 5.0 ± 1.0 / 6.4 ± 1.8 mm (lower pole) | [PMC9060160](https://europepmc.org/article/PMC/PMC9060160) |

## Vessels

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Renal artery, origin to first division (right / left) | 45 / 24 mm | 45.9 ± 15 / 34.0 ± 11.4 mm | [PMC4716171](https://europepmc.org/article/PMC/PMC4716171) |
| Inner diameter of the renal artery (outer diameter minus 1 mm) | 4.7 / 5.1 mm | 4.9 ± 1.2 / 5.2 ± 1.4 mm | [PMC4716171](https://europepmc.org/article/PMC/PMC4716171) |
| Angle of origin, from the anterior midline | 91 / 116° | 65.1 ± 13.8° / 91.5 ± 17.6° | [PMC4716171](https://europepmc.org/article/PMC/PMC4716171) |
| Level of origin of the renal arteries | lower third of L1 | lower third of L1; the celiac, superior mesenteric and renal arteries arise within 45 mm | [16177834 (A)](https://europepmc.org/article/MED/16177834) |
| Inner diameter of the aorta, T12 / L3 (outer diameter minus 2 mm) | 18.5 / 14.8 mm | 17–19 ± 2.3 / 12–14 ± 1.9 mm; 15–19 mm at the L3 level in other series | [24625941 (A)](https://europepmc.org/article/MED/24625941), [PMC9624102](https://europepmc.org/article/PMC/PMC9624102) |
| Diameter of the common iliac artery | 9.8 / 9.8 mm | 9.1 ± 1.2 / 9.1 ± 1.2 mm | [PMC12427873](https://europepmc.org/article/PMC/PMC12427873) |
| Angle / distance between the aorta and the superior mesenteric artery | 45° / 18 mm | 54.1 ± 8.5° / 16.3 ± 3.4 mm; in another series 67.3 ± 25.5° / 15.2 ± 7.8 mm | [PMC11060225](https://europepmc.org/article/PMC/PMC11060225), [PMC9163471](https://europepmc.org/article/PMC/PMC9163471) |
| Inferior vena cava, at the level of the renal veins | 25.4 × 16.5 mm | 25.8 ± 3.5 × 16.3 ± 2.9 mm | [PMC9789330 (A)](https://europepmc.org/article/PMC/PMC9789330) |
| Length of the renal vein (right / left) | 16 / 59 mm | 24 ± 7 / 59 ± 15 mm | [7710142 (A)](https://europepmc.org/article/MED/7710142) |
| Diameter of the renal vein (right / left) | 10.0 / 9.8 mm | 10.1 ± 1.2 / 9.5 ± 1.1 mm | [PMC12012370](https://europepmc.org/article/PMC/PMC12012370) |
| Angle between the renal vein and the vena cava (right / left) | 70 / 80° | 60 ± 17° / 55 ± 16° | [10486518 (A)](https://europepmc.org/article/MED/10486518) |
| Left adrenal vein, length / diameter at the lower end | 26 / 4.9 mm | 21 / 5 mm | [35362770 (A)](https://europepmc.org/article/MED/35362770) |
| Length of the right adrenal vein | 7.8 mm | 3.8–9 mm | [38429406 (A)](https://europepmc.org/article/MED/38429406), [18647909 (A)](https://europepmc.org/article/MED/18647909) |
| Diameter of the left gonadal vein | 3.2 mm | 4.9 ± 1.3 mm (asymptomatic women) | [15505313 (A)](https://europepmc.org/article/MED/15505313) |

## Ureters, glands, fat

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Length of the ureter (right / left) | 236 / 243 mm | median 247 mm (quartiles 232–262); 215 mm in cadavers, 269 mm in fresh specimens | [39522131 (A)](https://europepmc.org/article/MED/39522131), [42998385 (A)](https://europepmc.org/article/MED/42998385), [42870153 (A)](https://europepmc.org/article/MED/42870153) |
| Outer diameter of the ureter, mean | 3.9 / 3.9 mm | 1.8 ± 0.9 mm on CT; 3–4 mm in descriptions | [15039184 (A)](https://europepmc.org/article/MED/15039184), [30422575 (A)](https://europepmc.org/article/MED/30422575) |
| Distance of the iliac crossing from the aortic bifurcation (right / left) | 72 / 62 mm | 59.6 ± 12.8 / 60.1 ± 11.4 mm | [PMC12427873](https://europepmc.org/article/PMC/PMC12427873) |
| Distance between the ureter and the great vessel, L2-L3 / L3-L4 / L4-L5 | right 11.2 / 10.9 / 10.1; left 18.6 / 21.1 / 11.6 mm | right 12.3 / 7.4 / 5.4; left 28.8 / 22.0 / 15.5 mm | [PMC10009245](https://europepmc.org/article/PMC/PMC10009245) |
| Volume of the adrenal gland (right / left) | 3.8 / 3.3 mL | 4.26 ± 0.86 / 4.23 ± 0.74 mL | [23294587 (A)](https://europepmc.org/article/MED/23294587) |
| Length of the adrenal gland (right / left) | 33 / 31 mm | 34.0 ± 2.1 / 28.3 ± 2.5 mm | [18246295 (A)](https://europepmc.org/article/MED/18246295) |
| Perirenal fat, posterior / lateral | 6.2 / 10.5 mm | 5.7 ± 5.9 / 10.3 ± 7.8 mm | [PMC12994023](https://europepmc.org/article/PMC/PMC12994023) |

## Arrangement

The most common arrangement is followed and is tested by the automated check: the upper poles lie farther back and closer to the midline; the hilum faces anteriorly and medially; at the hilum the order from front to back is vein, artery, renal pelvis, and one branch of the artery passes behind the renal pelvis. In cadaver series this classic order was found in only some of the kidneys ([45.8% (A)](https://europepmc.org/article/MED/24086834), [9.3%](https://europepmc.org/article/PMC/PMC10439307)). The right renal artery arises from the right lateral surface of the aorta and passes behind the inferior vena cava without a sharp turn; the posterior branch leaves the trunk at an acute angle. The left renal vein passes in front of the aorta and below the origin of the superior mesenteric artery. The left gonadal vein and the left adrenal vein drain into the left renal vein; those on the right drain directly into the vena cava. The ureter passes in front of the iliac arteries and behind the gonadal vessels. Every papilla lies within a calyceal cup; the arteries do not pass through the pyramids. The arcuate arteries, by construction, do not connect with each other: a single path leads to each end. Within the kidney the vein accompanies the artery: in the columns and at the base of the pyramids, along 80% (right) and 92% (left) of the length of the arteries there is a vein closer than 5 mm; nowhere does an artery pass through a vein or a vein through an artery.

The perirenal fat and fascia surround the right adrenal gland, together with the right kidney, posteriorly and superiorly; the anterior and posterior layers of the fascia join above the gland ([Gray 1918](https://theodora.com/anatomy/the_urinary_organs.html)). The anterior half of the fat has been opened so that the anterior surface of the gland and the kidney can be seen.

The three constrictions of the ureter (ureteropelvic junction, iliac crossing, bladder wall) follow the classic description. CT-based stone studies do not find a separate cluster at the iliac crossing ([PMC8096766](https://europepmc.org/article/PMC/PMC8096766)).

## Known deviations

- **Small vessels are enlarged.** The diameter of the arcuate artery is about 0.8 mm in the model and 0.16 ± 0.09 mm in the source; the interlobar artery is 1.1 mm, and 0.83 ± 0.49 mm in the source; the interlobular artery is about 0.5 mm, and 0.11 ± 0.05 mm in the source (inner diameter, a single nonperfused cadaver kidney, [PMC12408821](https://europepmc.org/article/PMC/PMC12408821)). There are also far fewer of them than in reality.
- **The renal sinus is wide** (22 and 23 mL; 11.8 mL in a single kidney, [PMC12408821](https://europepmc.org/article/PMC/PMC12408821)). The space was kept large so that the calyces, vessels and fat can be told apart; for the same reason the medullary volume is below the mean, but within two standard deviations.
- **The capsule, calyx wall and fascia are drawn thick.** In reality the fascia is about 0.5 mm ([39439078 (A)](https://europepmc.org/article/MED/39439078)). In the model it is not a separate membrane: it is shown by color on the outer surface of the fat and by a light-colored line of about 1 mm on its cut edge. No measured capsule thickness was found for the human kidney.
- **The vessels on the section** are laid onto the surface of the plane; in a real section most of them would appear as small, transversely cut dots. When the section is open, the part of the vessels in the anterior half is also removed; for this reason the left renal vein ends at the hilum with a cut end, and the branches in the posterior half begin with a cut end at the plane. In this state some of the branches in the posterior half do not appear connected to the main vessel; when the section is closed, all of them are connected.
- **The gap between artery and vein** was created by calculation and is not based on a measurement. At the tightest point about 0.05 mm remains between the two walls; at a few points where the enlarged vessels do not fit, the vessel is locally thinned by up to 22%. Branches of the same kind (artery with artery, vein with vein) may touch near the point where they divide.
- **The downward slope of the right renal artery** is smaller than in the source (27° over the first 15 mm; source 42.4°). The angles of origin are also above the mean, within two standard deviations (right 91°, limit 92.7°; left 116°, limit 126.7°).
- **The ureters are wider than the resting diameter on CT** (mean 3.9 mm; 1.8 ± 0.9 mm on CT). The 3–4 mm in descriptive sources was followed; a thin tube would be hard to see in the model.
- **The distances between ureter and vessels** deviate from the means in the source by at most 5 mm, except on the left at L2-L3, where the difference is about 10 mm (table above).
- **Not shown:** the spine, psoas muscle, diaphragmatic crura, adrenal and gonadal arteries, lumbar vessels, lymph nodes and nerves, nephrons, and the upper part of the bladder. The bed of fat is shown only on the right side (around the kidney and the adrenal gland) and with its anterior half opened. The great vessels and gonadal veins end in clean cuts.

## Based on estimates

The anteroposterior position of the kidneys relative to the spine, the distance of the aorta and vena cava from the midline, the size and depth of the hilar opening, the size of the papillae, the position of each pyramid and calyx, the branching of the intrarenal vessels (computed), the diameters of the ureter between the constrictions, the filling and level of section of the bladder, the distribution of the subcapsular veins, all colors. No accessible source of measurements was found for these values.

**Colors.** The colors are estimates chosen from textbook descriptions; no photographs or third-party textures were used in the model. Red arteries and blue veins are teaching colors.
