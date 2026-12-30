# Galeri World & Cuaca — Menara Api Gunung Salak (Godot 4.7.2)

Seluruh **8 foto** dirender langsung dari `scenes/main_forest_lookout.tscn` pada resolusi **1280×720** setelah pembaruan **Menara Api Gunung Salak** (`forest-lookout-godot` commit `e66e01e`). Cuaca aktif yang terekam meliputi rintik hujan (`RainParticles`), kabut tanah tipis (`GroundMistParticles`), *exponential* & *volumetric fog* biru senja, pencahayaan bulan (`MoonLight`), dan pantulan hangat lampu/lentera kabin.

## 1. Aerial Panorama (Seluruh Basin & Horizon 420m)
![Aerial panorama Menara Api Gunung Salak dengan horizon berkabut seamless](images/angle_1_aerial_world.png)
- **Sudut**: Udara tenggara (`(36, 32.2, 38)` → `(-2, 6.7, -10)`), FOV `76°`, `far = 480m`.
- **Terlihat**: Seluruh cekungan hutan Gunung Salak, menara bercahaya di tengah, jalan tanah vulkanik, dan kabut *volumetric* senja. *OuterTerrainSkirt* `±420m` menghilangkan garis batas gelap `240m × 240m` yang sebelumnya tampak di balik punggungan bukit.

## 2. Overview Barat Daya (Preset `overview`)
![Overview dari arah barat daya dengan hujan, kabut lembah, dan jalan tanah basah](images/angle_2_overview_sw.png)
- **Sudut**: Elevasi barat daya (preset `scripts/view_capture_hook.gd --view=overview`).
- **Terlihat**: Menara besi Perhutani di atas plateau, jalan tanah basah/lumpur vulkanik, rintangan pohon tumbang, bebatuan photogrammetry, rintik hujan, kabut lembah, dan horizon pegunungan yang menyatu halus.

## 3. Overview Timur Laut (Reverse Elevated View)
![Overview dari arah timur laut memperlihatkan rangka besi menara, atap seng, dan kabut](images/angle_3_overview_ne.png)
- **Sudut**: Elevasi timur laut di belakang knoll menara (`(18, 21.93, -36)` → `(0, 8.7, -8)`), FOV `74°`, `far = 480m`.
- **Terlihat**: Siluet rangka besi menara & atap seng gelombang tanpa halangan pohon, bayangan kisi rangka oleh cahaya bulan di plateau, jalan akses berkabut, rintik hujan, dan bukit horizon tanpa garis batas.

## 4. Akses Jalan Tanah & Rintangan Pohon Tumbang (Preset `road`)
![Pendekatan jalan tanah basah dengan rintangan pohon tumbang menuju menara pengawas](images/angle_4_road_approach.png)
- **Sudut**: Ketinggian mata di jalan tanah selatan (preset `--view=road`).
- **Terlihat**: Permukaan jalan tanah vulkanik yang basah berkilau, rintangan pohon tumbang melintang (`RoadFallenTreeObstacle`), bongkahan batu besar, semak tropis/pegunungan, kabut tanah tipis, hujan, dan menara bercahaya di kejauhan.

## 5. Turnout & Papan Nama Perhutani (Preset `turnout`)
![Sudut turnout menampilkan papan PERHUTANI KPH BOGOR / MENARA API GUNUNG SALAK utuh dan menara menyala](images/angle_5_turnout_sign.png)
- **Sudut**: Level mata di area turnout selatan (preset `--view=turnout`).
- **Terlihat**: Papan nama baru **`PERHUTANI KPH BOGOR / MENARA API GUNUNG SALAK / POS PANTAU KARHUTLA`** tampil **utuh dan terbaca penuh** di dalam bingkai (mengatasi potongan tepi kiri pada versi sebelumnya), dengan rangka besi menara, atap seng menyala, kabut tanah, dan rintik hujan di atas bukit.

## 6. Lembah & Landmark Hutan (Preset `landmarks`)
![Sudut lembah memperlihatkan area papan jalur ditutup, pos bayangan, dan pepohonan berkabut](images/angle_6_landmarks_valley.png)
- **Sudut**: Ketinggian `5.5m` dari turnout selatan menghadap lembah timur (`(-2, y+5.5, 12)` → `(32, 2.2, 24)`, preset `--view=landmarks`).
- **Terlihat**: Papan `TrailClosedSign` (tampak belakang), siluet `ShadowOutpost` tanpa cahaya di tengah lembah, bebatuan & tanah basah, patok tepi jalan, pepohonan gunung lebat, rintik hujan, dan kabut malam.

## 7. Balkon Menara & Lampu Sorot (Preset `walkway`)
![Balkon luar menara besi Perhutani dengan atap seng, lampu sorot, dan papan peta di dalam kabin](images/angle_7_tower_walkway.png)
- **Sudut**: Sudut luar balkon menara `7.2m` (preset `--view=walkway`).
- **Terlihat**: Struktur rangka besi & pagar balkon Perhutani, atap seng gelombang (`CorrugatedHipRoof`) yang diterangi pantulan hangat dari dalam, lampu sorot sudut balkon (`BalconySpotlight`), papan peta kawasan terlihat melalui kaca panorama, tangga *switchback*, hujan, dan latar hutan berkabut.

## 8. Interior Kabin Pengawas (Preset `cabin`)
![Interior kabin lengkap dengan papan peta kawasan, poster pendaki hilang, foto kabut, dan meja penuh prop](images/angle_8_cabin_interior.png)
- **Sudut**: Dalam kabin pengawas (preset `--view=cabin`).
- **Terlihat**: `CabinPinboard` dengan **peta kawasan**, **poster pendaki hilang**, dan **foto kabut**; meja kayu penuh prop (`BaseRadio`, `HandheldHT`, `BinocularsProp`, `LogbookProp`, `CoffeeThermos`, `InstantNoodles`, `FlashlightProp`, `Lantern_01`, `cassette_player`, `clipboard`); rak `Shelf_01` dan kursi `WoodenChair_01`; serta jendela panorama menghadap hutan hujan berkabut.

---

### Ringkasan Perbaikan Visual Dibanding Versi Sebelumnya
- **Angle 1 & 2 (Horizon)**: Garis tepi gelap bidang `240m × 240m` sudah hilang sepenuhnya berkat *OuterTerrainSkirt* seamless hingga `±420m` dan `far = 480m`.
- **Angle 5 (Papan Nama)**: Identitas diperbarui ke **Perhutani KPH Bogor / Menara Api Gunung Salak** dan posisinya dirapikan agar tampil utuh tanpa terpotong tepi bingkai.
- **Model, Terrain & Material**: Menara besi atap seng, `BalconySpotlight`, `TowerGenset`, prop kabin lengkap, jalan tanah basah/lumpur vulkanik, rintangan pohon tumbang, landmark lembah, serta vegetasi tropis/pegunungan aktif di dalam scene.
