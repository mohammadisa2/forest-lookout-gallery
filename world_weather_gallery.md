# Galeri World & Cuaca — Forest Lookout (Godot 4.7.2)

Seluruh 7 foto dirender langsung dari `scenes/main_forest_lookout.tscn` pada resolusi **1280×720** tanpa mengubah file apa pun di dalam repositori. Cuaca aktif yang terekam meliputi rintik hujan (`RainParticles`), kabut tanah tipis (`GroundMistParticles`), *exponential* & *volumetric fog* bernuansa biru senja, pencahayaan bulan (`MoonLight`), dan pantulan hangat lentera kabin.

## 1. Aerial Panorama (Seluruh Basin & Horizon)
![Aerial panorama seluruh world forest lookout dan kabut volumetric](images/angle_1_aerial_world.png)
- **Sudut**: Udara tenggara (`(36, 32.2, 38)` → `(-2, 6.7, -10)`), FOV `76°`.
- **Terlihat**: Seluruh cekungan terrain `240m × 240m`, punggungan bukit horizon, sebaran hutan konifer (`550` pohon), jalan kerikil di sisi timur-selatan, menara bercahaya di tengah, serta lapisan kabut *volumetric* senja.

## 2. Overview Barat Daya (Preset `overview`)
![Overview dari arah barat daya dengan hujan dan kabut lembah](images/angle_2_overview_sw.png)
- **Sudut**: Elevasi barat daya (preset `scripts/view_capture_hook.gd --view=overview`).
- **Terlihat**: Menara pengawas di atas plateau, jalan kerikil utama dan area turnout di kanan bawah, bebatuan photogrammetry, garis-garis hujan di langit senja, dan kabut lembah.

## 3. Overview Timur Laut (Reverse Elevated View)
![Overview dari arah timur laut memperlihatkan menara, jalan, dan bukit jauh](images/angle_3_overview_ne.png)
- **Sudut**: Elevasi timur laut di belakang knoll menara (`(18, 22.6, -36)` → `(0, 8.7, -8)`), FOV `74°`.
- **Terlihat**: Menara pengawas tanpa halangan pohon, kelokan jalan kerikil yang basah/berkabut di kiri, bayangan pepohonan di bawah cahaya bulan, rintik hujan, serta punggungan gunung di kejauhan.

## 4. Akses Jalan Kerikil (Preset `road`)
![Pendekatan dari jalan kerikil menuju menara pengawas dalam cuaca hujan dan kabut](images/angle_4_road_approach.png)
- **Sudut**: Ketinggian mata di jalan kerikil selatan (preset `--view=road`).
- **Terlihat**: Jalan kerikil lebar `6.4m` dengan tekstur *wet/rough*, patok reflektor tepi jalan, bongkahan batu di bahu jalan, *ground mist* di antara pepohonan, dan siluet menara pengawas yang diterangi cahaya kabin hangat.

## 5. Turnout & Cuaca Hujan dari Bawah
![Sudut bawah dari area turnout memperlihatkan hujan, kabut tanah, dan menara menyala](images/angle_5_weather_forest.png)
- **Sudut**: Level mata di area turnout selatan (`(-3.6, 3.43, 7.6)` → `(0, 10.0, -14)`), FOV `74°`.
- **Terlihat**: Rintik hujan turun diagonal di bawah langit malam biru gelap, kabut tanah tipis menyelimuti tangga & kaki menara, bayangan tajam konifer di lereng plateau kerikil, serta ujung papan `USFS DISTRICT 4 LOOKOUT TOWER` di kiri.

## 6. Catwalk / Walkway Menara (Preset `walkway`)
![Pemandangan dari walkway menara menghadap kabin, pintu terbuka, dan hutan berkabut](images/angle_6_tower_walkway.png)
- **Sudut**: Sudut catwalk luar menara `7.2m` (preset `--view=walkway`).
- **Terlihat**: Kontras pencahayaan hangat lampu porch/interior terhadap suasana luar biru dingin, struktur atap kayu & kaca panorama, tangga *switchback* kanan, serta tajuk konifer dan bukit berkabut di latar belakang.

## 7. Interior Kabin Menara (Preset `cabin`)
![Interior kabin pengawas dengan meja kayu, lentera menyala, rak, dan pemandangan hutan berkabut](images/angle_7_cabin_interior.png)
- **Sudut**: Dalam kabin pengawas (preset `--view=cabin`).
- **Terlihat**: Properti CC0 (`Shelf_01`, `WoodenTable_01`, `WoodenChair_01`, `Lantern_01`, `cassette_player`, `clipboard`), pantulan hangat lentera pada lantai & dinding kayu, serta jendela panorama menghadap hutan konifer yang diselimuti hujan dan kabut.

---

### Catatan Observasi Visual
- Pada **Aerial Panorama (Angle 1)**, karena ketinggian kamera cukup tinggi dan jarak pandang jauh, batas luar bidang terrain `240m × 240m` sedikit terlihat sebagai garis gelap tipis di belakang punggungan bukit.
- Pada **Turnout & Cuaca (Angle 5)**, papan nama `USFS DISTRICT 4 LOOKOUT TOWER` berada di tepi kiri bingkai sehingga sebagian terpotong tepi layar.
- Seluruh render selesai tanpa error skrip maupun perubahan di repo (`git status` bersih).
