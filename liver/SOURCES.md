# Measurements and sources of the liver model

English | [Türkçe](SOURCES.tr.md)

Last checked: December 28, 2026.

Outer dimensions, total volume, vessel diameters and intersections were calculated from the finished mesh; segment volumes from the closed segment solids before the cutaway window was separated; lengths and angles from the model axes; the lengths of the peritoneal ligaments and the width of the bare area from the attachment lines on the liver surface. The narrowest width of the falciform ligament was taken from the height given to the fold, and its widest from the length of the round ligament along its free edge. All 153 rules of the automated check on the model are met. The range rule is mean ± 2 standard deviations; where no deviation is given, the smallest and largest values in the source are used. Deliberate deviations outside these ranges are not counted in this number; they are not hidden and are listed below. (A): only the abstract of the source was read.

Where the source gives only a single value or a description without numbers, we set the limit ourselves (tolerance we set):

- volume / bounding box ratio: 0.31 ± 10%
- angle of the main portal vein from the vertical: 50 ± 10°
- distance of the opening of the inferior right hepatic vein from that of the right hepatic vein: 20–38 mm
- width of the bare area: 75 ± 10 mm
- thickness of the anterior inferior border 10 mm in from the edge: at most 18 mm in the right and quadrate lobes, at most 14 mm in the left lobe; interior angle at most 90°
- deviation of the anterior border from a local smooth curve: at most 0.1 mm (0.03 mm in the model)
- difference between the S6/S7 boundary and the level at which the right portal vein divides: at most 3 mm (0 in the model)
- first part of the S6 and S7 portal branches that lies in the neighboring segment: at most 8 mm (0 and 5.5 mm in the model)
- distance between the boundary of the bare area and the base of the ligament layer: at most 0.8 mm (0.4 mm in the model)
- projection of the fundus of the gallbladder beyond the anterior border: 5–20 mm

The thresholds of the mesh and adjacency checks (for example, that a segment is one piece or that vessels do not run into each other) are also ours.

## External shape and segments

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Width / anteroposterior extent / height | 197 / 154 / 158 mm | in living subjects on MRI, 197 ± 23 / 158 ± 19 / 172 ± 20 mm (n = 886) | [PMC8786943](https://europepmc.org/article/PMC/PMC8786943) |
| Height at the midclavicular line | 132 mm | on ultrasound, 140 ± 17 mm (n = 2080) | [14620885 (A)](https://europepmc.org/article/MED/14620885) |
| Volume | 1487 mL | on CT, 1533 ± 375 mL (n = 3065) | [34698566 (A)](https://europepmc.org/article/MED/34698566) |
| Volume / bounding box ratio | 0.31 | 0.31 | [19520212 (A)](https://europepmc.org/article/MED/19520212) |
| Share of the right liver (relative to the plane of the middle hepatic vein) | 67% | 64.6 ± 3.6% | [PMC9721257](https://europepmc.org/article/PMC/PMC9721257) |
| Share of S1 / S4 / S2+S3 / S5+S8 / S6+S7 | 2.0 / 14.6 / 16.1 / 37.4 / 29.9% | 2 / 14 / 17 / 37 / 30% | [12089715 (A)](https://europepmc.org/article/MED/12089715) |
| Order of the segments by size | S8 > S7 > S4 > S5 > S3 > S6 > S2 > S1 | the same; median of S8 26.1% (11.1–38.0%), S2 and S3 below 10% | [24033584 (A)](https://europepmc.org/article/MED/24033584) |
| Share of S6 in the right posterior section (S6+S7) | 28% | 43.8 ± 12.6% (bifurcating type, CT) | [PMC13467143](https://europepmc.org/article/PMC/PMC13467143) |
| Volumes of the individual segments | S1 28, S2 91, S3 141, S4a 139, S4b 71, S5 177, S6 122, S7 309, S8 361 mL | no published medians for the individual segments were found; only the totals above, the order and the share of S6 are checked | – |
| Length of the caudate lobe | 48 mm | 54.4 ± 12.4 mm (cadaver) | [PMC5741786](https://europepmc.org/article/PMC/PMC5741786) |
| Right wall of the portal vein to the right border of the liver | 87 mm | 88.2 ± 10.9 mm (cadaver) | [PMC5741786](https://europepmc.org/article/PMC/PMC5741786) |
| Left wall of the gallbladder to the umbilical portion of the portal vein (width of S4) | 34 mm | 43 ± 8 mm (ultrasound) | [9423666 (A)](https://europepmc.org/article/MED/9423666) |
| Length of the groove for the vena cava | 90 mm | 70.1 ± 13.0 mm (cadaver; 33–92) | [19083145 (A)](https://europepmc.org/article/MED/19083145) |
| Anterior inferior border: thickness 10 mm in from the edge / interior angle | right and quadrate lobes 12–14 mm / 59–71°; left lobe 11–13 mm / 56–66° | "thin and sharp"; no number given (tolerance we set: at most 18 and 14 mm, acute angle) | [Gray 1918](https://www.theodora.com/anatomy/the_liver.html) |
| Length of the gallbladder / projection of its fundus beyond the anterior border | 73 / 11 mm | 7–10 cm / reaches the notch in the border; in surgical texts "slightly" or 1–2 cm (secondary sources seen only in search summaries) | [Gray 1918](https://www.theodora.com/anatomy/the_liver.html) |

## Vessels and bile ducts

Diameters in the model are outer diameters; contrast-enhanced CT values give the lumen. Because the wall is thin, the two are compared in the same row.

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Diameter of the main / right / left portal vein | 14.6 / 12.3 / 10.4 mm | 15.3 ± 1.7 / 12.2 ± 1.5 / 10.0 ± 1.3 mm | [PMC9721257](https://europepmc.org/article/PMC/PMC9721257) |
| Length of the main portal vein as drawn / its angle from the vertical | 61 mm / 50° | 58.0 ± 22.3 mm / about 50° | [14717068 (A)](https://europepmc.org/article/MED/14717068); [1754953 (A)](https://europepmc.org/article/MED/1754953) |
| Length of the right portal vein up to its division | 19 mm | 5–23 mm | [PMC4786552](https://europepmc.org/article/PMC/PMC4786552) |
| Diameter of the right anterior / right posterior portal branch | 7.9 / 6.9 mm | 7.6 ± 1.8 / 6.7 ± 2.1 mm | [PMC12995832](https://europepmc.org/article/PMC/PMC12995832) |
| Length of the right posterior branch up to its division into S6 and S7 | 28 mm | in the two main types, 8.9 ± 7.9 and 17.3 ± 8.4 mm | [PMC13467143](https://europepmc.org/article/PMC/PMC13467143) |
| Left portal vein, transverse / umbilical portion | 30 / 37 mm | 28.0 ± 6.7 / 34.9 ± 4.4 mm (cadaver) | [29082657 (A)](https://europepmc.org/article/MED/29082657) |
| Portal bifurcation to the wall of the vena cava | 16 mm | in living subjects 17.2 ± 3.7 mm; in cadavers 31.2 ± 7.9 mm | [PMC12995832](https://europepmc.org/article/PMC/PMC12995832); [19083145 (A)](https://europepmc.org/article/MED/19083145) |
| Diameter of the right / middle / left hepatic vein | 10.3 / 8.7 / 9.1 mm | 10.0 ± 2.4 / 8.0 ± 1.6 / 8.5 ± 1.9 mm | [PMC13349799](https://europepmc.org/article/PMC/PMC13349799) |
| Length of the right hepatic vein | 153 mm | 137.8 ± 27.6 mm (to the end of the longest tributary) | [PMC12995832](https://europepmc.org/article/PMC/PMC12995832) |
| Common trunk of the middle and left hepatic veins / angle between them | 7.5 mm / 105° | 8.9 and 11.2 ± 6.2 mm (3–17 in cadavers) / 91 ± 18.3° | [32958222 (A)](https://europepmc.org/article/MED/32958222), [22411712 (A)](https://europepmc.org/article/MED/22411712), [10370988 (A)](https://europepmc.org/article/MED/10370988); [14599942 (A)](https://europepmc.org/article/MED/14599942) |
| Inferior right hepatic vein: diameter / distance of its opening from that of the right hepatic vein | 4.0 / 34 mm | 4.15 ± 1.44 mm / mean 28.7 mm | [31235284 (A)](https://europepmc.org/article/MED/31235284); [14595144 (A)](https://europepmc.org/article/MED/14595144) |
| Diameter of the vena cava | 22 mm | median 22 mm (interquartile range 19–26) | [31843249 (A)](https://europepmc.org/article/MED/31843249) |
| Diameter of the proper / right / left hepatic artery | 4.8 / 4.1 / 3.2 mm | 4.8 ± 1.2 / 4.1 ± 1.2 / 3.2 ± 0.8 mm (cadaver) | [PMC10519692](https://europepmc.org/article/PMC/PMC10519692) |
| Length of the proper / right / left hepatic artery | 24 / 54 / 18 mm | 18.8 ± 9.1 / 43.5 ± 13.1 / 31.7 ± 10.8 mm | [PMC10519692](https://europepmc.org/article/PMC/PMC10519692) |
| Length of the right / left hepatic duct | 19 / 25 mm | 20.8 ± 4.8 / 22.4 ± 7.1 mm (to the surgical transection line) | [26296838 (A)](https://europepmc.org/article/MED/26296838) |

## Ligaments

| Measurement | In the model | Published value | Source |
| --- | --- | --- | --- |
| Falciform ligament: length / widest point / narrowest point | 114 / 46 / 11 mm | 83 ± 16 / 49 ± 8 / 11 ± 3 mm | [14586564 (A)](https://europepmc.org/article/MED/14586564) |
| Length of the left triangular ligament | 116 mm | in two series, mean 115 mm (women 107, men 123) and 132 mm | [3706914 (A)](https://europepmc.org/article/MED/3706914) |
| Length / thickness of the ligamentum venosum | 46 / 5.7 mm (length: **short**) | 52–70 / 5–8 mm | [19218785 (A)](https://europepmc.org/article/MED/19218785) |
| Width of the bare area | 76 mm | about 75 mm (classic cadaver description) | [Gray 1918](https://www.theodora.com/anatomy/the_liver.html) |

## Arrangement

The model follows the most common arrangement.

- **Segment boundaries** ([Radiology Assistant](https://radiologyassistant.nl/abdomen/liver/segmental-anatomy)): the plane of the middle hepatic vein separates S4 from S5 and S8, and the plane of the right hepatic vein separates S5 and S8 from S6 and S7. The boundary between S4 and S2/S3 is not a hepatic vein but the umbilical fissure and the falciform ligament. The boundary between S2 and S3 passes through the left hepatic vein. The portal plane that separates the upper and lower segments lies higher on the left. Two planes are used on the right: the boundary between S6 and S7 is at the level where the right portal vein divides; the boundary between S5 and S8 is 5.5 mm lower so that the measured shares are met (see known deviations). S6 and S7 are not visible from the front.
- **The caudate lobe (S1)** fills the space between the portal vein and the vena cava ([Gray 1918](https://www.theodora.com/anatomy/the_liver.html)); its paracaval portion lies in front of the vena cava ([12557417 (A)](https://europepmc.org/article/MED/12557417), [38162430 (A)](https://europepmc.org/article/MED/38162430)). Its right boundary is level with the right wall of the vena cava; the tissue behind and to the right of the vena cava is S6 and S7. In about one third of people this boundary lies farther to the right ([34.6% (A)](https://europepmc.org/article/MED/10982992)).
- **Vessels:** the hepatic veins run between the segments and the portal branches run inside them. The hepatic veins open in the upper third of the groove; the portal bifurcation is 46 mm below these openings.
- **The order from front to back at the porta hepatis** is bile duct, artery, portal vein ([PMC6106153](https://europepmc.org/article/PMC/PMC6106153)). In front of the main portal vein, the main bile duct is on the right (21–55°) and the proper hepatic artery on the left (29–34°; [Gray 1918](https://www.theodora.com/anatomy/the_liver.html)). The right hepatic artery passes behind the common hepatic duct ([71.6%](https://europepmc.org/article/PMC/PMC4695647)). The right posterior bile duct curves over the top of the right portal vein ([84.1% (A)](https://europepmc.org/article/MED/19247031)). The left hepatic artery passes below the corner between the two portions of the left portal vein ([48% (A)](https://europepmc.org/article/MED/25209709)).
- **The bare area** is bounded by the lines where the upper and lower layers of the coronary ligament reflect onto the liver surface ([Gray 1918](https://www.theodora.com/anatomy/the_liver.html)); in front of the vena cava its tip extends to the point where the upper layer and the left triangular ligament meet at the falciform ligament. In the model, the distance between the boundary and the base of the layer is at most 0.4 mm (tolerance we set: 0.8 mm).
- **The portal bifurcation** lies outside the liver, and the right branch enters the parenchyma after a short course (in cadavers, [outside in 47% (A)](https://europepmc.org/article/MED/14562975)).
- **The inferior right hepatic vein** is a variable vessel: on CT it is present in [56% of people (A)](https://europepmc.org/article/MED/31235284). It is shown in the model.

## Known deviations

- **The share of S6 is below the mean**: 28% of the right posterior section (published 43.8 ± 12.6%; within two standard deviations). Raising S6 to the mean would break the order S3 > S6 found in the series of 107 livers.
- **The portal branch of S5 lies inside S8 for its first 23 mm**; it then enters its own segment. If the boundary between S5 and S8 were raised to the point where the right anterior branch divides, S5 would be larger than S4. The branch of S7 also lies in S6 for its first 5.5 mm.
- **There is a step in the plane of the right hepatic vein**: because the S5/S8 and S6/S7 boundaries are at different heights, the two lines do not meet at the same point; the difference reaches about 15 mm on the right lateral surface.
- **The ligamentum venosum is short** (46 mm; published 52–70 mm). The difference in height between the corner of the portal vein and the openings of the hepatic veins did not allow this length.
- **The extrahepatic part of the right hepatic vein is short** (about 2 mm; published [8.6 ± 1.8 mm (A)](https://europepmc.org/article/MED/17061030)). The groove for the vena cava fits tightly around the vessel.
- **The plane of the right hepatic vein** shifts posteriorly as it runs laterally. The rough direction derived from the sources (±12°) pointed slightly anteriorly; the plane was moved posteriorly so that the measured volume shares are met.
- **Within two standard deviations but far from the mean:** length of the falciform ligament (114 mm; mean 83 mm), groove for the vena cava (90 mm; mean 70 mm), width of S4 (34 mm; mean 43 mm), length of the left hepatic artery (18 mm; mean 32 mm). The share of the right liver (67%) is larger than the mean of the first source (64.6%) and equal to the total of the second source (S5+S8 plus S6+S7, 67%).
- **The shortest distance from the portal bifurcation to the middle hepatic vein** is 23 mm. The 46.6 ± 8.2 mm measured in cadavers ([19083145 (A)](https://europepmc.org/article/MED/19083145)) is the length of a needle path; because the definition is not the same, it was not included in the automated check.
- **The gallbladder is simplified**: its length is 73 mm and its largest diameter about 28 mm. The detailed gallbladder is a separate model ([gallbladder](../gallbladder/README.md)); its layers and inner surface are not present here.
- **Not shown:** diaphragm, stomach, duodenum, right kidney and adrenal gland, lesser omentum, cystic artery, umbilical fissure vein, lymph nodes, nerves. The main portal vein, the arteries and the common bile duct are cut short.

## Based on estimates

- **Absolute positions.** The origin and the positions of the structures relative to each other rest on a proposed layout derived from the sources (±15–25 mm); they must not be read as vertebral levels.
- **Fine branching.** The main trunks and the segmental branches were placed by hand. The branches beyond them are generated by computer; their number (about 145 ends in the portal tree, about 160 in the hepatic venous tree; at most five generations), courses and diameters were not taken from a real liver. The fine vessel pattern on the surface of the gallbladder is also generated.
- **Details of shape.** The depth of the impressions of neighboring organs, of the fissures and of the gallbladder fossa; the angle of the anterior border (the source says only "thin and sharp" and gives no number); the short boundary of the bare area to the left of the vena cava; the height (cut edge) and waviness of the ligament layers; the thickness of the vessel walls and the portal tract sheath; the gap between the segments.
- **Colors.** No measured color of the living liver was found. The dark red-brown surface and the 1–2.5 mm lobular pattern were chosen from classic descriptions. The segment colors, and red for the artery, blue for the hepatic veins, purple for the portal vein and green for the bile ducts, are for teaching. No photograph or third-party texture went into the model.

## Awaiting physician review

- Position of the left hepatic duct relative to the left portal vein (the sources conflict; in the model it lies in front of and slightly above it)
- How much of the caudate process should be counted as S1, and the variable boundary of S1 to the right of the vena cava
- Height of the boundaries between S5 and S8 and between S6 and S7
- How far the fundus of the gallbladder should project beyond the anterior border
- Showing the inferior right hepatic vein in the model
