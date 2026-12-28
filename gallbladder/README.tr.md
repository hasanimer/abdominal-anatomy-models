# Safra kesesi ve safra yolları: 3B anatomi modeli

[English](README.md) | Türkçe

![Kesit açık görünüm](images/section.webp)

Bütün parçalar ayrı ve adlandırılmış nesnelerdir. Model klasik atlas pozundadır: karaciğer yana kaldırılmıştır; gerçekte kesenin gövdesini ve boynunu önden örter. Ölçüler ve sınırlılıklar için bkz. [SOURCES.tr.md](SOURCES.tr.md).

**Durum:** hekim incelemesi bekliyor. Model yapay zekâ desteğiyle üretilmiştir; şematiktir, tanı ya da ameliyat planlaması için değildir.

## Parçalar

| Nesne | İçerik |
| --- | --- |
| `Gallbladder`, `Gallbladder window`, `Gallbladder cut edge` | Kese ile sistik kanalın dış yüzü, açılabilen ön pencere, kesit yüzü (seroza, subseroza, kas, mukoza) |
| `Mucosa`, `Mucosa window` | Mukoza kıvrımları ve spiral (Heister) kıvrımlar |
| `Bile duct` | Sağ ve sol hepatik kanal, ana hepatik kanal, koledok, pankreas kanalının son bölümü |
| `Hepatic artery`, `Cystic artery`, `Cystic artery superficial branch`, `Bile duct artery` | Hepatik arterler, gastroduodenal arter, sistik arter ve dalları, safra kanalı duvarının arterleri |
| `Portal vein`, `Cystic vein` | Portal ven ve dalları; keseden karaciğer yatağına giren kısa venler |
| `Cystic lymph node`, `Liver bed`, `Duodenal papilla` | Sistik lenf düğümü, karaciğer yatağı, büyük papilla |

## Katmanlar

glTF'de katmanlar malzeme adıyla açılıp kapatılır:

| Katman | Gizlenecek malzemeler |
| --- | --- |
| Kesit | `Gallbladder window material`, `Mucosa window material`, `Cystic artery window material` |
| Damarlar | `Hepatic artery material`, `Cystic artery material`, `Cystic artery window material`, `Cystic vein material`, `Portal vein material`, `Bile duct artery material`, `Cystic lymph node material` |
| Ana safra yolları | `Bile duct material`, `Bile duct artery material`, `Duodenal papilla material` |
| Karaciğer yatağı | `Liver bed material` |

`markers.json` 19 yapının işaret konumunu ve bakış yönünü verir (glTF ekseni, metre).

## Teknik

- Yaklaşık 325 bin köşe, 630 bin üçgen, 4,9 MB
- `EXT_meshopt_compression`, `KHR_mesh_quantization`, `EXT_texture_webp`, `KHR_materials_clearcoat`
- Eksen: +X hastanın solu, +Y yukarı, +Z ön; birim metre. Köken: sistik kanal ile ana hepatik kanalın kavşağı
