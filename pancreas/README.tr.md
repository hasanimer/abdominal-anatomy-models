# Pankreas, duodenum ve çevre damarlar: 3B anatomi modeli

[English](README.md) | Türkçe

![Önden görünüm](images/anterior.webp)

Pankreas; duodenum, ana safra kanalı, portal sistem, çölyak trunkus ile superior mezenterik arterin dalları, aort ve vena kava ile birlikte, gerçek boyutta. Ön yarı ve duodenumun ön penceresi kaldırılınca kanallar, kesit yüzü, halkasal kıvrımlar ve iki papilla görünür. Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için kullanılmaz.

## Parçalar

| Nesne | İçerik |
| --- | --- |
| `Pankreas, ön yarı`, `Pankreas, arka yarı`, `Pankreas, kesit yüzü` | Tek ve kesintisiz bez (baş, unsinat çıkıntı, boyun, gövde, kuyruk), kanalların içinden geçen eğri bir yüzeyle ikiye ayrılmıştır. Kuyruğun ucu, başın alt kutbu ve unsinat çıkıntı kesilmez |
| `Ana pankreas kanalı (Wirsung)`, `Aksesuar pankreas kanalı (Santorini)`, `Pankreas kanalının yan dalları` | Kanal ağacı; ana kanala 26 birincil dal açılır; aksesuar kanal duodenum duvarından geçip küçük papillanın tabanında, ana kanal ampullada biter |
| `Ana safra kanalı (koledok)`, `Hepatopankreatik ampulla` | Duodenumun üst kısmının arkasından başın arka yüzüne, oradan büyük papillaya |
| `Mide çıkışı (antrum ve pilor)`, `Duodenum, üst / inen / yatay / çıkan kısım`, `Jejunum başı` | Tek boru, altı bölüm |
| `Duodenum penceresi`, `Duodenum mukozası`, `Duodenum duvar kesiti` | Gizlenince açılan ön yüz; halkasal kıvrımlar, büyük ve küçük papilla; duvar katmanları |
| `Superior mezenterik ven`, `Splenik ven`, `Portal ven`, `İnferior mezenterik ven`, `Gastrokolik gövde (Henle)`, `Birinci jejunal ven`, `Gastrokolik gövdenin kolları` | Portal sistem |
| `Çölyak trunkus`, `Sol gastrik arter`, `Ana hepatik arter`, `Hepatik arter (propria)`, `Gastroduodenal arter`, `Splenik arter`, `Superior mezenterik arter`, `Orta kolik arter`, `Jejunal arterler` | Büyük atardamarlar; uçları kısa kesilmiştir |
| `Ön pankreatikoduodenal kemer ve sağ gastroepiploik arter`, `Arka pankreatikoduodenal kemer ve alt pankreatikoduodenal arter`, `Dorsal, transvers ve büyük pankreatik arterler`, `Ön kemerin ince dalları`, `Arka kemerin ince dalları` | Pankreasın ince atardamarları |
| `Aort`, `Sağ / Sol renal arter`, `İnferior vena kava`, `Sağ / Sol renal ven` | Ana damarlar |
| `Dalak kapısı`, `Dalak kesit yüzü` | Kuyruğun yönünü gösteren küçük dalak parçası |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesit | `Pancreas front material`, `Duodenum window material`, `Front arteries material`, `Front veins material`, `Front vessel lumen material` |
| Pankreas | `Pancreas material`, `Pancreas front material`, `Pancreas cut surface material` |
| Duodenum (mide çıkışıyla) | `Duodenum material`, `Duodenum window material`, `Duodenal mucosa material`, `Duodenal cut wall material`, `Stomach outlet material` |
| Arterler ve portal venler (dalak parçasıyla) | `Pancreatic arteries material`, `Front arteries material`, `Portal system veins material`, `Front veins material`, `Vessel lumen material`, `Front vessel lumen material`, `Spleen material`, `Spleen cut surface material` |
| Aort ve vena kava | `Aorta material`, `Vena cava material`, `Great vessel lumen material` |

Pankreasın ön yüzünde uzanan ince damarlar (`Front ...`) ön yarıyla birlikte kalkar; yoksa kesitte boşlukta kalırlardı. Bu damarlar gövdelerinin (gastroduodenal arter, gastrokolik gövde, ön kemerin arkaya dönen parçası) kesildiği yerden aynı eksen ve aynı çapla sürer: kapalıyken ek yeri görünmez, kesitte her gövdenin ucu duvarlı ve lümenlidir. Kesitte yerinde kalan ince damarlar bezin arka yarısına yaslanır: transvers pankreatik arter gövdenin alt kenarını, alt mezenterik venin önünden geçerek izler. Pankreas ve safra kanallarının malzemeleri (`Pancreatic ducts material`, `Bile duct material`, `Bile duct lumen material`) hiçbir katmanda gizlenmez. `... lumen material` kesik damarların mat ve koyu içidir; kendi damarıyla birlikte gizlenmelidir. Aort ve vena kava ayrı gizlenebilir: çölyak trunkus ile superior mezenterik arterin kökü ve bunların aorttaki çıkış yerleri kapalıdır. Dalak parçası, damarların nereye gittiğini gösterdiğinden onlarla birlikte gizlenir.

`markers.json` 33 yapının işaret konumunu verir (glTF ekseni, metre). `view` kameranın yapıya baktığı taraf (yapıdan kameraya doğru), `normal` işaretin hangi açılardan belirgin görüneceğidir. Gövde, boyun ve duodenumun inen kısmında `normal` elle verilir: `body` için `-0.100 0.300 0.949`, `neck` için `0.000 0.300 0.954` (önden ve hafif yukarıdan), `descending` için `-0.500 0.100 0.860` (önden ve hastanın sağından). Bu üç işaret, ön parçalar kalkınca boşlukta kalmasın diye yapının gizlenmeyen kenarındadır, ama yapının kendisi önden görünür. `durum` alanı, yapının hangi katman gizliyken göründüğünü söyler (`kesit`, `pankreas`, `duodenum`, `ana` = aort ve vena kava).

## Teknik

- Yaklaşık 305 bin köşe, 552 bin üçgen, 4,8 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `KHR_texture_transform`, `EXT_texture_webp`, `KHR_materials_clearcoat`, `KHR_materials_specular`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: orta hat, L2 gövdesinin ön yüzü ve yarı yüksekliği

![Kesit açık](images/section.webp)

![Pankreas gizli: kanallar ve arkasındaki damarlar](images/ducts-and-vessels.webp)

Öbür görüntüler: [papilla ve halkasal kıvrımlar](images/papilla.webp), [arkadan, aort ve vena kava gizli](images/posterior.webp), [üstten](images/superior.webp).
