# Karaciğer ve Couinaud segmentleri: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

Karaciğerin doğal yüzeyi, sekiz Couinaud segmenti, içindeki damar ve safra yolu ağaçları, bağları ve safra kesesi. Ön parçası gizlenince gerçek kesit yüzü açılır. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

| Segmentler | Kesit | Damarlar |
| --- | --- | --- |
| ![Segmentler](images/segments.webp) | ![Kesit](images/section.webp) | ![Damarlar](images/vessels.webp) |

| Karaciğer kapısı, alttan | Arkadan | Kesit, yakından |
| --- | --- | --- |
| ![Karaciğer kapısı](images/hilum.webp) | ![Arkadan](images/posterior.webp) | ![Kesit, yakından](images/section-closeup.webp) |

## Parçalar

Adının sonunda `(kesit penceresi)` olan nesne, aynı parçanın kesitle birlikte kalkan ön bölümüdür. Kesitin damar ağacından kopardığı, 25 mm'den kısa parçalar da bu bölüme katılır; kesit açıkken boşlukta parça kalmaz, kapalıyken dal eksilmez.

| Nesne | İçerik |
| --- | --- |
| `Karaciğer yüzeyi`, `Karaciğer yüzeyi (kesit penceresi)` | Kapsülle örtülü dış yüz: ince ve keskin ön kenar, yuvarlak arka kenar; sağ, sol, kuadrat ve kaudat lob, kaudat çıkıntı, porta hepatis, umbilikal ve venöz bağ yarıkları, safra kesesi yatağı, vena cava oluğu; böbrek, kolon, mide ve duodenum izleri |
| `Çıplak alan` | Sağ lobun arkasında, peritonla örtülü olmayan mat yüz; önden, üstten ve alttan sınırı koroner bağ ile sol üçgen bağın yüzeye oturduğu çizgidir |
| `Segment 1`, `Segment 2`, `Segment 3`, `Segment 4a`, `Segment 4b`, `Segment 5`, `Segment 6`, `Segment 7`, `Segment 8` ve 4a, 4b, 5, 7, 8 için pencere parçaları | Aynı gövdenin bölünmesiyle elde edilen, her biri tek parça kapalı katılar. Yüzeyde yaklaşık 0,8 mm eninde ve 1,6 mm derinliğinde bir olukla ayrılırlar; içeride aralarında 0,1 mm kalır, bu yüzden kesit yüzünde sınır ince bir çizgidir. Doğal yüzeyin 0,45 mm altında dururlar |
| `Kesit yüzü`, `Kesitte portal kılıf` | Lobüllü, mat kesit yüzü ve kesilen portal üçlülerin çevresinde en çok 2,5 mm kalınlığında soluk bağ dokusu (Glisson kılıfı) |
| `Portal ven`, `Hepatik arter`, `Safra kanalları` ve pencere parçaları | Karaciğer kapısından segmentlerin içine giden üçlü; portal ven üç ile beş kuşak dallanır, arter ve safra kanalı yarıçapı yaklaşık 1 mm'nin üstündeki portal dallara eşlik eder |
| `Hepatik venler`, `Hepatik venler (kesit penceresi)`, `Alt ana toplardamar` | Segmentlerin arasından geçen sağ, orta ve sol hepatik ven, orta ve sol venin ortak kökü, alt sağ hepatik ven (değişken), yan dallar; vena cavanın karaciğer arkasındaki bölümü |
| `Damar boşlukları` | Kesik damarların içi; içeri doğru kararır |
| `Safra kesesi` | Yatağıyla aynı eksenden üretilmiş yalın kese; seroza damarları yüzeyde boyundan dibe doğru dallanır |
| `Falsiform bağ`, `Koroner bağ`, `Sağ üçgen bağ`, `Sol üçgen bağ`, `Yuvarlak bağ`, `Venöz bağ` | Periton yaprakları (diyaframa giden kenarları kesik) ve iki bağ kordonu. Koroner bağın üst yaprağı ile sol üçgen bağ, falsiform bağın arka kenarında tek çizgide buluşur; alt yaprak vena cavanın sağ duvarında biter |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Segmentleri göster | `Liver capsule material`, `Liver capsule window material`, `Bare area material`, `Liver cut surface material` |
| Karaciğer dokusunu gizle | yukarıdaki dört malzeme ile `Portal tract sheath material`, bütün `Segment ... material` ve `Segment ... window material` malzemeleri, `Falciform ligament material`, `Coronary ligament material` |
| Kesiti göster | `Liver capsule window material`, `Segment 4a window material`, `Segment 4b window material`, `Segment 5 window material`, `Segment 7 window material`, `Segment 8 window material`, `Portal vein window material`, `Hepatic veins window material`, `Hepatic artery window material`, `Bile ducts window material` |
| Damarları ve safra yollarını gizle | `Portal vein material`, `Hepatic veins material`, `Hepatic artery material`, `Bile ducts material` ile bunların `window` eşleri, `Inferior vena cava material`, `Vessel lumen material`, `Gallbladder material` |
| Bağları gizle | `Falciform ligament material`, `Coronary ligament material`, `Round ligament material`, `Venous ligament material` |

"Segmentleri göster" ile "Kesiti göster" birlikte kullanılabilir: kesit yüzü o zaman segment renkleriyle görünür. Falsiform ve koroner bağlar doku gizlenince boşta kalacağı için onunla birlikte gizlenir. Üçgen bağlar koroner bağın malzemesini taşır.

`markers.json` 38 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya baktığı taraf (yapıdan kameraya doğru), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum` alanı, yapının hangi katman açıkken göründüğünü söyler: boş (katman gerekmez), `segments` (Segmentleri göster), `parenchyma` (Karaciğer dokusunu gizle), `cutaway` (Kesiti göster), `vessels` (Damarları ve safra yollarını gizle). `s8` işareti kesitle kalkan parçanın üstündedir; kesit açılınca o da gizlenmelidir.

## Teknik

- Yaklaşık 324 bin köşe, 545 bin üçgen, 4,9 MB; 34 malzeme, 36 nesne
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L1 omurunun üst kenarı, omur cisminin merkezi (yaklaşık)
