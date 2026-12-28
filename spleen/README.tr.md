# Dalak: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

Dalak; yüzleri, kenarları, kapısı, lober ve segment damarları, dalak içi damar ağacı, bağları ve bir aksesuar dalak ile birlikte, gerçek boyutta. Ön parçası gizlenince kapsül, trabeküller, kırmızı ve beyaz pulpa ile kesilen damarların ağızları görünür. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Splenik arter ile splenik ven, [pankreas modelindeki](../pancreas/README.tr.md) damarların aynı eksen ve aynı çapla devamıdır. Gastrosplenik bağ ve içindeki damarlar [mide modeliyle](../stomach/README.tr.md) ortaktır; midenin duvarına kadar ulaşır. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

Durum: tamamlandı; **hekim incelemesi bekliyor.** Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

| Kesit | Kesit, yakından | Dalak kapısı |
| --- | --- | --- |
| ![Kesit](images/section.webp) | ![Kesit, yakından](images/section-closeup.webp) | ![Dalak kapısı](images/hilum.webp) |

| Segmentler | Damarlar | Diyafram yüzü ve çentikler |
| --- | --- | --- |
| ![Segmentler](images/segments.webp) | ![Damarlar](images/vessels.webp) | ![Diyafram yüzü](images/diaphragmatic-surface.webp) |

![Mide, dalak ve pankreas modelleri aynı sahnede](images/stomach-spleen-pancreas.webp)

## Parçalar

Adının sonunda `(kesit penceresi)` olan nesne, aynı parçanın kesitle birlikte kalkan ön bölümüdür.

| Nesne | İçerik |
| --- | --- |
| `Dalak, diyafram yüzü`, `Dalak, mide yüzü`, `Dalak, böbrek yüzü`, `Dalak, kolon yüzü` ve pencere parçaları | Kapsülle örtülü doğal yüzey. İnce ve üç çentikli üst kenar (çentiklerin derinliği, aralığı ve biçimi birbirinden farklı, dudakları yuvarlaktır), küt alt kenar; mide ile böbrek yüzünü ayıran ara kenar; mide yüzünde kapı yarığı ve kapının alt ucunda pankreas kuyruğunun sığ izi |
| `Üst uç segmenti`, `Üst orta segment`, `Alt orta segment`, `Alt uç segmenti` ve pencere parçaları | Dört arter segmenti; her biri tek parça kapalı katı. Doğal yüzeyin 0,36 mm altında dururlar; kapsül gizlenince görünürler |
| `Kırmızı pulpa, kesit yüzü`, `Beyaz pulpa`, `Trabeküller`, `Kapsül, kesit kenarı` | Kesit yüzü. Beyaz pulpa düğümleri ve trabeküller kabartmadır; düğümlerin içindeki kırmızı nokta merkezî arterdir. Damarların çevresindeki soluk halka, kapıdan damarlarla giren trabeküler kılıftır |
| `Splenik arter (gövde)`, `Splenik ven (gövde)` | Pankreas modelindeki eğrilerin dalağa yakın bölümü (x = 50 mm'den 99 mm'ye); pankreasla birlikte yüklenince gizlenir |
| `Üst lober arter ve dalları`, `Alt lober arter ve dalları`, `Üst lober ven ve dalları`, `Alt lober ven ve dalları` | Kapıdaki dallar: iki lober damar, dört segment damarı |
| `Dalak içi arterler`, `Dalak içi venler` ve pencere parçaları | Segmentlerin içini dolduran ağaç: 202 arter, 139 ven ucu. Kesitte 8 arter ve 8 ven ağzı duvarı ve lümeniyle görünür |
| `Kısa gastrik arterler` (5), `Kısa gastrik venler` (4) | Kapı dallarından çıkar, gastrosplenik bağın iki yaprağı arasında seyreder, midenin duvarında biter. Ağları mide modelindekilerle aynıdır |
| `Sol gastroepiploik arter`, `Sol gastroepiploik ven` | Bağın alt bölümünde büyük kurvatura iner; kurvatur kemerinin başladığı yerde kesiktir, sonrası mide modelindedir |
| `Kapsül, ek yeri astarı (kesit penceresi)` | Pencerenin kesik kenarından geriye giren dar şerit; model kapalıyken ek yerini örter |
| `Gastrosplenik bağ`, `Splenorenal bağ`, `Splenokolik bağ` | Yarı saydam periton yaprakları. Gastrosplenik bağ kapının ön dudağından midenin büyük kurvaturuna gider. Splenorenal bağ splenik damarları, kapı dallarını ve pankreas kuyruğunun ucunu saran bir kılıftır; ön yaprağı kapıda gastrosplenik bağın köküyle buluşur, onu kesmez; iç ucu böbreğin önünde kesiktir, böbreğe ulaşmaz |
| `Aksesuar dalak (varyasyon)`, `Aksesuar dalağın damarları` | Kapının alt bölümünde, gastrosplenik bağın iç yaprağına yaslanan 10 mm'lik düğüm. **Normal anatominin parçası değildir**; insanların yaklaşık %15'inde bulunur |
| `Pankreas kuyruğu (yön için)` | Pankreas modelindeki kuyruğun sadeleştirilmiş dış hattı |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesit | `Spleen capsule window material`, `Segment 1 window material`, `Segment 2 window material`, `Segment 3 window material`, `Segment 4 window material`, `Intrasplenic arteries window material`, `Intrasplenic veins window material` |
| Kapsül (altında segmentler görünür) | `Spleen capsule material`, `Spleen capsule window material`, `Spleen capsule section material` |
| Segmentler | `Segment 1 material` - `Segment 4 material` ve pencere eşleri |
| Pulpa | `Splenic pulp section material`, `White pulp material`, `Splenic trabeculae material` |
| Arterler | `Splenic artery trunk material`, `Splenic artery branches material`, `Splenic artery lumen material`, `Intrasplenic arteries material`, `Intrasplenic arteries window material` |
| Venler | `Splenic vein trunk material`, `Splenic vein branches material`, `Splenic vein lumen material`, `Intrasplenic veins material`, `Intrasplenic veins window material` |
| Mideyle ortak damarlar | `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Bağlar | `Gastrosplenic ligament spleen copy material`, `Splenorenal ligament material`, `Splenocolic ligament material` |
| Aksesuar dalak | `Accessory spleen material`, `Accessory spleen vessels material` |
| Pankreas kuyruğu | `Pancreatic tail outline material` |

Yalnız damar ağacını göstermek için kapsül, segmentler ve pulpa birlikte gizlenir. Beyaz pulpa ile trabeküller kendi malzemeleriyle tek tek de kapatılabilir. `... lumen material` kesik damarların mat ve koyu içidir; kendi damarıyla birlikte gizlenmelidir. Bağlar glTF'de `alphaMode: BLEND` taşır ve arkalarındakini örtmez.

**Beyaz pulpanın ölçeği.** Kesit yüzündeki düğümler okunabilsin diye yaklaşık **3 kat**, kapsül çizgisi yaklaşık **5 kat** büyütülmüştür; trabeküller de büyütülmüştür. Beyaz pulpanın yüzeydeki payı (%11,6) gerçeğe uygundur. Sayfada bu ölçek yazılmalıdır. Organın kendisi, damarlar ve bağlar gerçek boyuttadır.

`markers.json` 28 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya hangi yönden bakacağı (yapıdan kameraya doğru vektör), `normal` işaretin hangi açılardan belirgin görüneceğidir. `durum` alanı yapının hangi katman gizliyken göründüğünü söyler: `kesit`, `bag` (üç bağ), `kapsul` (kapsül ve bağlar). `pencerede: true` olan işaret (üst kenardaki çentik) pencereyle kalkan yüzeydedir; kesit açıkken gösterilmemelidir.

## Öbür modellerle birlikte

Koordinat çerçevesi mide, pankreas ve böbrek modelleriyle ortaktır: köken orta hatta, L2 gövdesinin ön yüzünde ve yarı yüksekliğindedir. GLB'ler aynı sahneye dönüştürme yapılmadan yüklenir.

- **Mide:** gastrosplenik bağ, kısa gastrik damarlar ve sol gastroepiploik damarların bağdaki bölümü bir kez kuruldu; iki model de aynı ağları kullanır. Nesne adları ve köşeler aynıdır (en büyük fark 0,01 mm'nin altında), malzeme adları ayrıdır. **İkisi birlikte yüklenince bu modeldeki beş `... spleen copy material` ile `Splenic artery trunk material` ve `Splenic vein trunk material` gizlenir**, mide modelindekiler görünür kalır: damarların mide yüzündeki dalları oradadır. Mide modelinde `Splenic hilar arteries material` ve `Splenic hilar veins material` gizlenir. İki organ arasında 22 mm vardır.
- **Pankreas:** bu modelde `Splenic artery trunk material`, `Splenic vein trunk material`, `Pancreatic tail outline material`; pankreas modelinde `Spleen material`, `Spleen cut surface material` gizlenir. Kapıdaki dallar, pankreas modelindeki üç uç arteri ve üç uç veni aynı yolda, 0,06 mm daha kalın çizer. Pankreas ağının dışarıda kalan hiçbir köşesi bu dalların 0,1 mm'den çok dışına taşmaz; pankreas damarlarının kesik uçları bu damarların ve dalağın içindedir, görünmez.
- **Sol böbrek:** kesişme yoktur; en yakın yerde aralarında 25 mm kalır ([SOURCES.tr.md](SOURCES.tr.md), bilinen sapmalar).
- **Özofagus ve diyafram:** dalağın dış yüzü diyaframın sol kostal bölümüne değmeden yaslanır (en yakın yer 0,2 mm); gizlenecek ortak parça yoktur.

Üç model (mide, dalak, pankreas) birlikteyken gizlenecek malzemelerin tam listesi şudur:

| Model | Üçü birlikteyken gizlenecek malzemeler |
| --- | --- |
| Mide | `Coeliac branches material`, `Portal system veins material`, `Splenic hilar arteries material`, `Splenic hilar veins material`, `Duodenal bulb material`, `Duodenal bulb mucosa material`, `Duodenal bulb cut wall material`, `Duodenal bulb cut end material`, `Duodenal bulb window material`, `Duodenal bulb mucosa window material`, `Duodenal bulb cut end window material`, `Gastric wall section at duodenum material`, `Gastric wall section at duodenum window material` |
| Dalak | `Splenic artery trunk material`, `Splenic vein trunk material`, `Pancreatic tail outline material`, `Gastrosplenic ligament spleen copy material`, `Short gastric arteries spleen copy material`, `Short gastric veins spleen copy material`, `Left gastroepiploic artery spleen copy material`, `Left gastroepiploic vein spleen copy material` |
| Pankreas | `Spleen material`, `Spleen cut surface material`, `Stomach outlet material`, `Front veins material` |

Gizlenen damarların kesik uçlarındaki koyu lümen yüzeyleri (`... lumen material`), malzemelerini görünür kalan damarlarla paylaşır. Onları da kaldırmak için nesnelerin tamamı gizlenir: bu modelde `Splenik arter (gövde)` ve `Splenik ven (gövde)`, pankreas modelinde `Gastrokolik gövdenin kolları`.

`images/stomach-spleen-pancreas.webp` bu listeyle çizildi. O görüntüde omentumlar, splenorenal bağ ve kapalı dalağın iç parçaları da gizlidir.

Kullanım örnekleri: splenektomide önce gastrosplenik bağ ve kısa gastrik damarlar, sonra splenorenal bağ ve lober dallar sırayla gizlenebilir. Distal ve total pankreatektomide dalak, pankreas modelindeki küçük dalak parçasının yerini alır. Warshaw tekniğinde kısa gastrik ve sol gastroepiploik damarlar yerinde kalır, splenik gövdeler gizlenir. Tüp gastrektomide kısa gastrik ve sol gastroepiploik damarlar mideden ayrılır; dalak yerinde kalır.

## Teknik

- Yaklaşık 260 bin köşe, 465 bin üçgen, 3,8 MB; 40 nesne, 34 malzeme
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L2 gövdesinin ön yüzü ve yarı yüksekliği
