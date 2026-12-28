# Karın anatomisi 3B modelleri

[English](README.md) | Türkçe

Cerrahlar, tıp öğrencileri, eğitimciler, tıbbi çizerler ve yazılımcılar için insan karın anatomisinin on bir ayrıntılı 3B modeli: **karaciğer, safra kesesi ve safra yolları, pankreas, dalak, mide, özofagus ve diyafram, ince ve kalın bağırsak, pelvis tabanı, periton, böbrekler ve karın duvarı**.

Modeller, three.js ve öbür WebGL görüntüleyicilerinde açılan GLB (glTF) dosyalarıdır. Yayımlanmış ölçülere göre yapılmıştır; ad belirtilerek ve ticari olmayan amaçla ücretsiz kullanılabilir ([CC BY-NC 4.0](#lisans)).

| | | |
| :---: | :---: | :---: |
| [![Safra kesesi ve safra yolları](gallbladder/images/anterior.webp)](gallbladder/README.tr.md)<br>Safra kesesi ve safra yolları | [![Karaciğer](liver/images/anterior.webp)](liver/README.tr.md)<br>Karaciğer | [![Pankreas ve duodenum](pancreas/images/anterior.webp)](pancreas/README.tr.md)<br>Pankreas ve duodenum |
| [![Dalak](spleen/images/anterior.webp)](spleen/README.tr.md)<br>Dalak | [![Mide, abdominal özofagus ve omentumlar](stomach/images/anterior.webp)](stomach/README.tr.md)<br>Mide, abdominal özofagus ve omentumlar | [![Özofagus ve diyafram](esophagus-diaphragm/images/anterior.webp)](esophagus-diaphragm/README.tr.md)<br>Özofagus ve diyafram |
| [![İnce ve kalın bağırsak](bowel/images/anterior.webp)](bowel/README.tr.md)<br>İnce ve kalın bağırsak | [![Pelvis tabanı ve anal sfinkterler](pelvic-floor/images/anterior.webp)](pelvic-floor/README.tr.md)<br>Pelvis tabanı ve anal sfinkterler | [![Periton ve karın boşluğu](peritoneum/images/anterior.webp)](peritoneum/README.tr.md)<br>Periton ve karın boşluğu |
| [![Böbrekler ve üreterler](kidneys/images/anterior.webp)](kidneys/README.tr.md)<br>Böbrekler ve üreterler | [![Deri ve karın ön duvarı](skin/images/anterior.webp)](skin/README.tr.md)<br>Deri ve karın ön duvarı |  |

> **Durum:** Bütün modeller **hekim incelemesi bekliyor**. Şematiktir, en sık görülen yerleşimi gösterir; tanı ya da ameliyat planlaması için kullanılamaz.

## Modeller

| Model | İçerik | Dosya |
| --- | --- | --- |
| [Safra kesesi ve safra yolları](gallbladder/README.tr.md) | kese, sistik kanal, karaciğer dışı safra yolları | [`gallbladder-detailed.glb`](gallbladder/gallbladder-detailed.glb) |
| [Karaciğer](liver/README.tr.md) | Couinaud segmentleri, damar ve safra yolu ağaçları, bağlar | [`liver-detailed.glb`](liver/liver-detailed.glb) |
| [Pankreas ve duodenum](pancreas/README.tr.md) | kanallar, portal sistem, çölyak trunkus ile superior mezenterik arterin dalları | [`pancreas-detailed.glb`](pancreas/pancreas-detailed.glb) |
| [Dalak](spleen/README.tr.md) | segmentler, hilus ve dalak içi damarlar, bağlar, bir aksesuar dalak | [`spleen-detailed.glb`](spleen/spleen-detailed.glb) |
| [Mide, abdominal özofagus ve omentumlar](stomach/README.tr.md) | duvar katmanları, mide kıvrımları, iki kurvaturun damarları, vagus dalları | [`stomach-detailed.glb`](stomach/stomach-detailed.glb) |
| [Özofagus ve diyafram](esophagus-diaphragm/README.tr.md) | üç açıklık, kruslar, arkuat ligamentler, vagus ve frenik sinirler | [`esophagus-diaphragm-detailed.glb`](esophagus-diaphragm/esophagus-diaphragm-detailed.glb) |
| [İnce ve kalın bağırsak](bowel/README.tr.md) | mezenter, damarlar, beş kesit penceresi | [`intestine-detailed.glb`](bowel/intestine-detailed.glb) |
| [Pelvis tabanı ve anal sfinkterler](pelvic-floor/README.tr.md) | erkek; levator ani, sfinkterler, mezorektum, rektal damarlar, pudendal sinir | [`pelvic-floor-detailed.glb`](pelvic-floor/pelvic-floor-detailed.glb) |
| [Periton ve karın boşluğu](peritoneum/README.tr.md) | omentumlar, mezenterler, bursa omentalis, on periton boşluğu, sagittal kesit | [`peritoneum-detailed.glb`](peritoneum/peritoneum-detailed.glb) |
| [Böbrekler ve üreterler](kidneys/README.tr.md) | toplayıcı sistem, mesane tabanı, böbrek üstü bezleri, büyük damarlar | [`kidneys-detailed.glb`](kidneys/kidneys-detailed.glb) |
| [Deri ve karın ön duvarı](skin/README.tr.md) | deri yüzeyinden peritona kadar katmanlı blok; ölçeği düzgün değildir | [`skin-detailed.glb`](skin/skin-detailed.glb) |

Her modelin sayfasında parçaları, gizlenebilen katmanları ve bilinen sınırlılıkları yazar. `SOURCES.tr.md` dosyaları ölçüleri, alındıkları yayınları ve tahmine dayanan yerleri verir.

## Kullanım

- **Biçim:** Her model tek bir GLB dosyasıdır; en çok 6 MB, yaklaşık 260 bin ile 340 bin köşe. Dosyalar `EXT_meshopt_compression`, `KHR_mesh_quantization` ve `EXT_texture_webp` kullanır; yükleyiciye meshopt çözücüsü gerekir.
- **Katmanlar:** Parçalar **malzeme adıyla** gösterilip gizlenir. Malzeme adları İngilizcedir (`Liver capsule material`). Nesne adları, safra kesesi dışında, Türkçedir.
- **Kesitler:** Öndeki parçalar gizlenince kesit açılır; çoğunun malzeme adında `window` geçer. Her kesitin tam listesi modelin sayfasındadır. Kesitin arkasındaki iç yapılar ve duvar kalınlıkları gerçek geometridir. Deri bloğunun kesit yüzleri baştan açıktır.
- **İşaretler:** `markers.json` her işaretin konumunu ve normalini verir. Safra kesesi dışındaki modellerde yapının hangi katman durumunda göründüğü de yazar.
- **Renkler:** Kırmızı atardamar, mavi toplardamar ve yeşil-sarı safra öğretim renkleridir.

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { MeshoptDecoder } from "three/addons/libs/meshopt_decoder.module.js";

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene } = await loader.loadAsync("liver/liver-detailed.glb");

// Karaciğerin kesitini aç
scene.traverse((o) => {
  if (o.isMesh && o.material.name.includes("window")) o.visible = false;
});
```

### Modelleri birlikte gösterme

Birim metredir. Deri bloğu dışında +X hastanın solu, +Y yukarı, +Z öndür.

| Modeller | Köken |
| --- | --- |
| Pankreas, böbrekler, mide, dalak, özofagus ve diyafram, periton | orta hat, L2 gövdesinin ön yüzü ve yarı yüksekliği; aynı sahneye dönüştürme yapılmadan yüklenir |
| Bağırsaklar, pelvis tabanı | orta hat, L4-L5 düzeyi, omurganın önü |
| Karaciğer | orta hat, L1'in üst kenarı; L2 çerçevesine taşımak için yaklaşık (0, +0,046, −0,016) m eklenir |
| Safra kesesi, deri bloğu | kendi kökeni; modelin sayfasında yazar |

Splenik damarlar ya da abdominal özofagus gibi bazı yapılar birden çok modelde bulunur. Hangisinin gizleneceği model sayfalarında yazar. Periton modelinin kendi sadeleştirilmiş organları vardır; tek başına ya da bu organlar gizlenerek gösterilmesi uygundur.

## Modeller nasıl yapıldı?

Modeller; yayımlanmış makale ve ders kitaplarındaki ölçülerden, yapay zekâ desteğiyle, Blender'da kodla üretildi. Üçüncü taraf ağ, doku ya da fotoğraf kullanılmadı. Otomatik denetimler bitmiş ağları yayımlanmış aralıklarla karşılaştırdı ve istenmeyen kesişmeleri aradı. Bu denetimler hekim incelemesinin yerini tutmaz. Üretim kodu bu depoda yer almaz.

## Düzeltmeler

Anatomik bir hata görürseniz lütfen "issue" açın. Modeli ve yapıyı, mümkünse kaynağını yazın.

## Lisans

© 2026 [hasanimer](https://github.com/hasanimer). Bu depodaki modeller, görseller, veriler ve belgeler [Creative Commons Atıf-GayriTicari 4.0 Uluslararası Lisansı](https://creativecommons.org/licenses/by-nc/4.0/deed.tr) ile lisanslanmıştır; bkz. [LICENSE](LICENSE). Kaynak gösterilen yayınlar kendi hak sahiplerine aittir.

Ad belirterek, lisansa bağlantı vererek ve yaptığınız değişikliği yazarak ticari olmayan amaçla kullanabilir, paylaşabilir ve uyarlayabilirsiniz. Önerilen atıf:

> Abdominal anatomy 3D models by hasanimer, CC BY-NC 4.0, https://github.com/hasanimer/abdominal-anatomy-models

Ticari kullanım için hak sahibinden ayrıca yazılı izin alınması gerekir.
