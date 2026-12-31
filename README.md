# Galeri World, Bangunan & Cuaca — Jangan Menyahut (Menara Api Gunung Salak, Godot 4.7.2)

Seluruh **40 tangkapan layar** dirender langsung dari `scenes/main_forest_lookout.tscn` pada resolusi **1280×720** (`Forward+`, preset grafis `ultra`) mengikuti pembaruan besar *3D world build* **`forest-lookout-godot`** (*Menara Api Gunung Salak, 1997* — area eksplorasi `480 × 480 m` dengan cakrawala pegunungan hingga `560 m`).

Galeri ini mendokumentasikan tiga fase waktu & cuaca (**`sore`**, **`malam`** kering, dan **`hujan`** berkabut *volumetric*), tiga status listrik (**`normal`**, **`padam`**, **`pulih`**), area **Kampung Terakhir** & **Intro**, **Rumah Jaga 3 tingkat + Genset**, **Menara Pengawas 16,2 m** beserta interior kabin, serta seluruh **15 landmark** dan zona hutan.

## Daftar Bagian
- [A. Panorama Dunia & Perbandingan Waktu/Cuaca (01–05)](#a-panorama-dunia--perbandingan-waktucuaca-0105)
- [B. Kampung Terakhir & Area Intro (06–14)](#b-kampung-terakhir--area-intro-0614)
- [C. Rumah Jaga, Genset & Jembatan Kayu (15–20)](#c-rumah-jaga-genset--jembatan-kayu-1520)
- [D. Menara Api Gunung Salak & Interior Kabin (21–27)](#d-menara-api-gunung-salak--interior-kabin-2127)
- [E. Landmark, Zona Hutan & Jalur Pendakian (28–40)](#e-landmark-zona-hutan--jalur-pendakian-2840)

---

## A. Panorama Dunia & Perbandingan Waktu/Cuaca (01–05)

### 1. Aerial Panorama Cekungan Gunung Salak (`sore`)
![Aerial panorama cekungan hutan Gunung Salak pada sore hari](images/01_aerial_world_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — sudut udara tenggara (`FOV 76°`, `far = 700m`).
- **Terlihat**: Cekungan hutan pinus & rimba tropis Gunung Salak, Menara Api setinggi `16,2 m` menembus tajuk pepohonan, jalur jalan & lembah sungai, serta punggungan pegunungan cakrawala berbalut kabut senja hangat.

### 2. Overview Menara 16,2 m — Fase Sore (`overview`, `sore`)
![Overview barat daya Menara Api 16,2 meter pada sore hari](images/02_overview_tower_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `overview` (`scripts/view_capture_hook.gd`).
- **Terlihat**: Siluet penuh menara rangka besi 6 tingkat (`BAYS = 6`, dek `16,2 m`) lengkap dengan tangga *switchback* melingkar, tajuk pinus & puspa di sekitarnya, jalur tanah, dan pencahayaan matahari sore keemasan.

### 3. Overview Menara — Fase Malam Kering (`overview`, `malam`)
![Overview Menara Api pada malam kering dengan cahaya bulan dan kabut tipis](images/03_overview_tower_malam.png)
- **Waktu / Listrik**: `malam` / `normal` — preset `overview` (transisi malam setelah pertama kali masuk kabin).
- **Terlihat**: Langit malam cerah tanpa hujan, kabut tipis, bayangan cahaya bulan di pepohonan pinus, dan cahaya hangat dari kabin pengawas di puncak menara.

### 4. Overview Menara — Fase Malam Hujan & Kabut Tebal (`overview`, `hujan`, `pulih`)
![Overview Menara Api saat hujan malam berkabut tebal dengan lampu sorot aktif](images/04_overview_tower_hujan.png)
- **Waktu / Listrik**: `hujan` / `pulih` — preset `overview` (fase hujan & kabut *volumetric* penuh setelah genset dinyalakan).
- **Terlihat**: Rintik hujan (`ForestWeather`), kabut *volumetric* biru pekat, pendar hangat kabin, dan sorotan lampu balkon menembus malam berkabut.

### 5. Overview Timur Laut Menara (`hujan`, `pulih`)
![Overview arah timur laut menara besi 6 tingkat di tengah hujan malam](images/05_overview_tower_ne_hujan.png)
- **Waktu / Listrik**: `hujan` / `pulih` — sudut elevasi timur laut di belakang knoll menara.
- **Terlihat**: Tampak belakang-atas struktur rangka baja 6 tingkat, tangga melingkar, atap seng gelombang yang memantulkan cahaya hangat dari dalam kabin, dan siluet hutan berkabut.

---

## B. Kampung Terakhir & Area Intro (06–14)

### 6. Kampung Terakhir — Jalan Desa (`sore`)
![Jalan desa Kampung Terakhir dengan rumah kampung, warung, dan mushola di kejauhan](images/06_kampung_jalan_desa_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — sisi selatan jalan masuk desa (`z ≈ 204`).
- **Terlihat**: Deretan rumah kampung beratap genteng (`kampung_house`) di kiri dan kanan jalan, kubah mushola di latar belakang, warung pinggir jalan, pepohonan pisang, serta jalan tanah yang sepi menjelang magrib.

### 7. Kampung Terakhir — Mushola & Menara (`sore`)
![Mushola kecil berkubah hijau lengkap dengan menara di Kampung Terakhir](images/07_kampung_mushola_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — pekarangan barat desa.
- **Terlihat**: Bangunan `small_mosque` berkubah hijau dengan menara di sisi kanannya, berlatar kanopi hutan pegunungan dan rimbun semak desa.

### 8. Kampung Terakhir — Warung Makan (`sore`)
![Warung Makan di pinggir jalan desa dengan bangku plastik, peti kayu, mushola, dan angkot](images/08_kampung_warung_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — menghadap barat laut melintasi jalan desa.
- **Terlihat**: Bangunan `warung` tertutup bertuliskan **WARUNG MAKAN**, bangku plastik (`plastic_stool`), peti kayu (`wooden_crate`), pohon pisang, kubah mushola di belakangnya, rumah kampung, angkot hijau terparkir, serta Gapura Hutan Lindung di ujung jalan.

### 9. Kampung Terakhir — Angkot, Saung & Jalan Basah (`sore`)
![Angkot hijau terparkir di pinggir jalan kampung basah berhadapan dengan rumah dan saung](images/09_kampung_angkot_saung_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — melihat ke selatan dari batas utara desa.
- **Terlihat**: Kilau jalan tanah basah memantulkan sinar sore, `angkot` terparkir di tepi jalan, rumah kampung & sandal karet di teras, saung (`paddy_hut`), dan vegetasi tropis pinggir jalan.

### 10. Gapura Hutan Lindung & Portal Masuk (`sore`)
![Gapura Hutan Lindung Gunung Salak dan palang portal bertuliskan tutup pukul 18.00](images/10_gapura_portal_pos_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — pendekatan menuju batas hutan (`BOOM_Z = 159`, `ROAD_PORTAL_Z = 152`).
- **Terlihat**: Palang `PortalJalanMasuk` merah-putih bertuliskan **`PORTAL DITUTUP PUKUL 18.00`**, `GapuraHutanLindung` beratap seng dengan papan hijau **`HUTAN LINDUNG GUNUNG SALAK / Jaga ucapan, jaga langkah`**, serta pos ronda & pagar bambu di sisi kiri.

### 11. Pos Ronda & Pagar Bambu (`sore`)
![Pos Ronda terbuka dengan pagar bambu, kursi plastik, dan galon air di sisi gapura](images/11_pos_ronda_pagar_bambu_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — dekat batas gerbang masuk (`z ≈ 158`).
- **Terlihat**: `guard_post` terbuka di pinggir jalan bertuliskan **POS RONDA** dengan kursi plastik, galon air (`water_gallon`), sandal karet, pagar bambu (`PagarBambu`), dan pilar batu gapura di tepi kanan.

### 12. Pikap Tua & Rintangan Pohon Tumbang (`sore`)
![Mobil pikap tua berhenti di jalan hutan sempit sebelum rintangan pohon tumbang](images/12_pikap_pohon_tumbang_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — titik awal pemain berjalan kaki (`VEHICLE_Z = 113`).
- **Terlihat**: Model `old_pickup_truck` setir kanan terhenti di badan jalan tanah, diapit dinding hutan rapat & pakis besar, menghadap rintangan pohon tumbang di depan (`ROAD_OBSTACLE_Z = 98`).

### 13. Sorotan Lampu Pikap & Batang Roboh (`malam`)
![Sorotan lampu depan mobil pikap menerangi jalan lumpur dan batang pohon roboh di malam hari](images/13_pikap_lampu_malam.png)
- **Waktu / Listrik**: `malam` / `normal` — di sisi depan pikap searah sorotan `LampuDepan`.
- **Terlihat**: Kerucut lampu depan pikap berwarna hangat menerangi permukaan jalan lumpur dan batang pohon tumbang (`RoadFallenTreeObstacle`) yang harus dilewati sambil jongkok.

### 14. Jalur Setapak Rimbun & Ranting Rendah (`sore`)
![Jalur setapak sempit dengan vegetasi rimbun dan dahan pohon melintang rendah](images/14_jalur_setapak_ranting_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — ujung jalan mobil menuju `Jalur Utama` (`z ≈ 93 → 81`).
- **Terlihat**: Peralihan ke jalur setapak sempit berumput lebat dengan rintangan dahan patah & terowongan ranting rendah (`RantingRendah_0` & `RantingRendah_1`) yang memaksa pemain merunduk.

---

## C. Rumah Jaga, Genset & Jembatan Kayu (15–20)

### 15. Rumah Jaga 3 Tingkat di Atas Tiang (`rumah_jaga`, `sore`)
![Rumah Jaga papan tiga tingkat di atas tiang di tengah hutan pinus pada sore hari](images/15_rumah_jaga_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `rumah_jaga`.
- **Terlihat**: Bangunan `Rumah Jaga` di kiri Jalur Utama: kolong tiang & drum biru, tangga depan naik ke dek bawah, satu kamar papan, tangga luar di sisi dinding naik ke dek atas tempat genset berada.

### 16. Rumah Jaga Malam Hari & Listrik Pulih (`rumah_jaga`, `malam`, `pulih`)
![Rumah Jaga pada malam hari dengan lampu teras, kamar, dan lampu tripod atas menyala](images/16_rumah_jaga_malam_pulih.png)
- **Waktu / Listrik**: `malam` / `pulih` — preset `rumah_jaga`.
- **Terlihat**: Kontras malam hari setelah genset pulih — cahaya hangat memancar dari pintu kamar, lampu teras, dan lampu kerja tripod di dek atas yang menerangi hutan pinus sekitar.

### 17. Interior Kamar Rumah Jaga (`malam`, `normal`)
![Interior kamar Rumah Jaga dengan ranjang besi, meja radio menyala, pintu lantai, dan loker merah](images/17_rumah_jaga_kamar_malam.png)
- **Waktu / Listrik**: `malam` / `normal` — sudut dalam kamar lantai tengah (`FLOOR_Y = 2,45 m`).
- **Terlihat**: Ranjang besi lengkap dengan kasur, selimut & bantal; meja kayu dengan radio tua berlayar hijau menyala (`LayarRadio`), lampu meja & bangku; pintu lubang lantai (*floor hatch*) berpaku menuju gudang bawah; loker logam merah; serta jendela menghadap pinus malam.

### 18. Gudang Bawah Rumah Jaga (`sore`)
![Gudang bawah tanah Rumah Jaga diterangi lampu minyak dengan rak kayu dan meja kerja](images/18_rumah_jaga_gudang_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — ruang gudang bawah tanah yang diakses lewat ramp papan di sisi bukit.
- **Terlihat**: Rak kayu (`RakGudang`), lantai beton berlumut, meja kerja kayu, peti, serta lampu minyak (`NyalaMinyak`) yang tetap menyala walau listrik padam.

### 19. Dek Atas Rumah Jaga — Genset & Lampu Tripod Kuning (`genset`, `malam`, `pulih`)
![Dek atas Rumah Jaga menampilkan genset, jeriken merah, dan lampu tripod kuning menyala](images/19_rumah_jaga_genset_pulih.png)
- **Waktu / Listrik**: `malam` / `pulih` — preset `genset` (pandangan pemain saat mencapai puncak tangga luar).
- **Terlihat**: Unit generator (`generator.gltf`), jeriken bahan bakar merah (`jerrycan.gltf`), lampu dinding dek atas, dan lampu sorot tripod kuning menyala terang menerangi pepohonan di bawahnya.

### 20. Jembatan Kayu & Sungai di Jalur Utama (`sore`)
![Jembatan Kayu dari gelondongan dan papan di atas aliran sungai Jalur Utama](images/20_jembatan_kayu_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — penyeberangan sungai utama (`RIVER_CROSSING_Z = 32`).
- **Terlihat**: `JembatanKayu` bertumpu dua gelondongan kayu, papan lapuk dengan satu papan hilang, pagar pengaman, aliran air sungai berbatu lumut di bawahnya, dan jalur menanjak menuju menara.

---

## D. Menara Api Gunung Salak & Interior Kabin (21–27)

### 21. Turnout & Papan Menara Api Gunung Salak (`turnout`, `hujan`, `pulih`)
![Papan Menara Api Gunung Salak 1.480 m di area turnout saat malam hujan berkabut](images/21_turnout_papan_menara_hujan.png)
- **Waktu / Listrik**: `hujan` / `pulih` — preset `turnout`.
- **Terlihat**: Papan kayu utuh bertuliskan **`MENARA API GUNUNG SALAK / 1.480 m / Dilarang naik setelah gelap`** dengan menara rangka baja 6 tingkat menjulang bercahaya di tengah hujan dan kabut malam.

### 22. Kaki Menara & Tangga Switchback 6 Tingkat (`sore`)
![Sudut rendah dari kaki menara menengadah ke rangka baja 6 tingkat dan tangga melingkar](images/22_menara_tangga_bawah_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — sudut rendah dari kaki selatan menara (`FOV 78°`).
- **Terlihat**: Skala penuh menara 6 tingkat (`16,2 m`) dengan rangka silang baja, enam rangkaian tangga melingkar (*switchback*), bordes sudut, dan kabin pengawas di puncak.

### 23. Balkon Menara & Lampu Sorot (`walkway`, `hujan`, `pulih`)
![Balkon luar Menara Api pada ketinggian 16,2 meter dengan lampu sorot dan atap seng bercahaya](images/23_menara_balkon_hujan.png)
- **Waktu / Listrik**: `hujan` / `pulih` — preset `walkway`.
- **Terlihat**: Pagar besi keliling balkon `16,2 m`, `BalconySpotlight` di sudut selatan, atap limas seng gelombang yang bermandikan pendar hangat kabin, jendela panorama, rintik hujan, dan pekatnya kabut malam.

### 24. Panorama 360° dari Balkon Menara (`sore`)
![Pemandangan tajuk hutan pinus dan rimba Gunung Salak dilihat dari balkon menara 16,2 meter](images/24_menara_panorama_dek_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — pandangan penjaga dari sudut barat laut balkon (`DECK_Y = 16,2 m`).
- **Terlihat**: Hamparan tajuk pohon pinus, puspa, dan rasamala dari atas ketinggian menara yang menyatu mulus ke punggungan bukit berkabut di kejauhan.

### 25. Interior Kabin Pengawas (`cabin`, `hujan`, `normal`)
![Interior kabin Menara Api lengkap dengan papan peta, poster, meja kerja penuh prop, rak, dan kursi](images/25_kabin_interior_hujan.png)
- **Waktu / Listrik**: `hujan` / `normal` — preset `cabin`.
- **Terlihat**: Ruang kabin berdinding kayu hangat lengkap dengan `CabinPinboard`, meja kerja penuh peralatan (`BaseRadio`, `HandheldHT`, teropong, buku log, termos kopi, mi instan, senter, lentera minyak, pemutar kaset, papan klip), rak `Shelf_01`, kursi kayu, pintu terbuka ke balkon hujan, serta jendela panorama.

### 26. Detail Papan Peta Kawasan, Poster & Meja Kerja (`hujan`, `normal`)
![Close-up papan pin kabin memperlihatkan Peta Kawasan, Poster Orang Hilang Rizky Pratama, Foto Kabut, dan prop meja](images/26_kabin_papan_peta_detail.png)
- **Waktu / Listrik**: `hujan` / `normal` — close-up `FOV 66°` menghadap dinding utara kabin.
- **Terlihat**: **Peta Kawasan** (terhubung langsung dengan koordinat `WorldMap`), **Poster Orang Hilang — Rizky Pratama (23)** berstempel *BELUM DITEMUKAN*, **Foto Kabut**, serta susunan dekat HT, radio pangkalan, papan klip, buku log, lentera minyak menyala, termos, dan gelas mi instan.

### 27. Interior Kabin Saat Listrik Padam (`cabin`, `malam`, `padam`)
![Interior kabin saat listrik padam hanya diterangi nyala lentera minyak di atas meja](images/27_kabin_listrik_padam.png)
- **Waktu / Listrik**: `malam` / `padam` — preset `cabin` (kondisi saat genset di Rumah Jaga mati).
- **Terlihat**: Seluruh lampu listrik padam total; hanya `CabinLanternLight` (lentera minyak yang berkerlip lembut) menerangi meja, peta dinding, dan poster di tengah gelita malam.

---

## E. Landmark, Zona Hutan & Jalur Pendakian (28–40)

### 28. Gerbang Bawah (`gerbang_bawah`, `hujan`, `normal`)
![Gerbang Bawah berdua pilar batu dengan gerbang besi terbuka, papan jalur, dan lampu pilar di malam hujan](images/28_gerbang_bawah_hujan.png)
- **Waktu / Listrik**: `hujan` / `normal` — gerbang jalur pendakian di utara menara (`(-20, -38)`).
- **Terlihat**: Dua pilar batu berlumut, daun gerbang besi yang dibiarkan terbuka, papan kayu atas bertuliskan **`JALUR PENDAKIAN / Tulis nama lengkap sebelum naik`** (dan sisi balik **`KE MENARA API`**), serta lampu pilar hangat yang menembus hujan.

### 29. Batu Putih (`batu_putih_1`, `sore`)
![Batu besar bercat putih bertanda merah di tepi jalur berhutan pinus](images/29_batu_putih_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `batu_putih_1` dekat Simpang A.
- **Terlihat**: Bongkahan batu besar berlapis cat putih kapur dengan marka cat gelap yang mengikuti kontur batu di tepi jalur bersemak pakis.

### 30. Pohon Tumbang Berlumut (`pohon_lumut`, `sore`)
![Batang pohon raksasa roboh penuh lumut dengan bonggol akar terangkat di zona rimba](images/30_pohon_lumut_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — dekat Simpang B (`(-18.6, -150.6)`), zona hutan `rimba`.
- **Terlihat**: Batang pohon besar tumbang berlapis bantalan lumut hijau tebal, lempeng akar tercabut (`root_plate`), cabang patah, dan rumpun pakis tanah di bawah kanopi rimba tropis.

### 31. Tenda Pendaki & Bekas Api Unggun (`tenda`, `sore`)
![Tenda pendaki oranye yang sobek pintunya beserta lingkaran batu api unggun padam dan balok duduk](images/31_tenda_pendaki_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `tenda` di utara peta (`(-58, -211)`).
- **Terlihat**: Tenda prisma oranye berdaun pintu tersibak/sobek lengkap dengan matras di dalam, tali pancang, lingkaran batu bekas api unggun berisi arang padam, dua batang kayu tempat duduk, panci, dan bungkus mi kosong.

### 32. Zona Rumpun Bambu & Simpang C (`rumpun_bambu`, `sore`)
![Jalur setapak melewati rumpun bambu tinggi dan patok simpang C](images/32_rumpun_bambu_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — zona hutan `bambu` barat (`(-124, -84)`).
- **Terlihat**: Rumpun bambu rapat di kiri-kanan jalur setapak beserta **Patok C** (Simpang Bambu) berlapis cat putih-merah sebagai penanda persimpangan yang tertera di peta kabin.

### 33. Jembatan Bambu di Atas Sungai (`jembatan`, `sore`)
![Jembatan bambu sederhana melintasi sungai berarus di sisi barat hutan](images/33_jembatan_bambu_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `jembatan` (`(-135, 17.3)`).
- **Terlihat**: `JembatanBambu` dengan gelagar, bilah lantai (termasuk satu bilah bolong), pegangan bambu, dan tiang penyangga menancap ke dasar aliran sungai (`water_flow.gdshader`).

### 34. Pos Bayangan (`pos_bayangan`, `sore`)
![Bangunan Pos Bayangan berdinding kayu gelap tanpa cahaya dengan pintu lepas dan jendela dipaku papan](images/34_pos_bayangan_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — bangunan pos kosong di barat daya (`(-150, 60)`).
- **Terlihat**: `ShadowOutpost` tanpa satu pun sumber cahaya: papan miring **`POS 2`** (dicoret tulisan tangan *bukan menara*), pintu terlepas engselnya, jendela dipalang papan, atap seng berkarat melendut, serta meja kosong & kursi tumbang di dalam.

### 35. Kawah Belerang (`kawah`, `sore`)
![Kawah Belerang dengan tanah memutih, kerak kuning belerang, kolam abu-abu mengepul, pohon mati, dan papan Awas Gas Beracun](images/35_kawah_belerang_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — zona `belerang` barat laut (`(-168, -166)`).
- **Terlihat**: Cekungan tanah pucat, bebatuan berkerak kuning belerang, kolam abu-abu di tengah, kepulan uap panas (`MeshKit.mist`), pepohonan mati, dan papan peringatan kuning **`AWAS GAS BERACUN`**.

### 36. Papan Jalur Ditutup & Palang Jalan Tambang (`jalur_ditutup`, `sore`)
![Palang merah putih dan papan peringatan merah Jalur Ditutup menuju bekas tambang pasir](images/36_jalur_ditutup_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — mulut jalan tambang yang ditutup (`(20.6, -33)`).
- **Terlihat**: Palang portal merah-putih berbeton yang menyisakan celah sempit di sisi jauh, serta papan grafis **`JALUR DITUTUP / SEJAK OKTOBER 1996 / DILARANG KE BEKAS TAMBANG PASIR`** (lengkap dengan coretan peringatan tangan).

### 37. Portal Gua Tambang Pasir, Rel & Lori (`gua_tambang`, `sore`)
![Mulut Gua Tambang Pasir berdinding gelondongan kayu dengan papan Tutup 1989, rel sempit, dan lori berkarat](images/37_gua_tambang_portal_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `gua_tambang` (`(99, -204)`).
- **Terlihat**: `PortalTambang` dengan tumpukan gelondongan penahan pasir, papan kayu **`TAMBANG PASIR / DITUTUP 1989`**, rel besi sempit yang menembus ke dalam lorong bertiang penyangga kayu gelap (`MineBuilder`), dan gerobak lori besi berkarat di depan mulut gua.

### 38. Galian Tambang Pasir Terbuka (`sore`)
![Pemandangan lebar cekungan galian pasir terbuka yang menembus bukit menuju mulut gua tambang](images/38_galian_tambang_lori_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — sudut tinggi dari tepi barat `MINE_PIT`.
- **Terlihat**: Skala penuh lubang galian pasir terbuka yang mengeruk lereng bukit, gundukan pasir, tumpukan papan kayu, jalur rel, dan portal gua di dinding tebing pasir.

### 39. Tebing Batu Timur (`tebing`, `sore`)
![Dinding Tebing Batu tinggi di sisi timur kawasan dengan jalur setapak dan pakis tiang](images/39_tebing_batu_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — zona `tebing` timur (`(139, -72)`).
- **Terlihat**: Dinding batuan curam sisi timur gunung (`CLIFF_X = 152`), bongkahan batu besar di kaki tebing, jalur setapak berlumut, dan deretan pakis tiang (`paku_tiang`) khas hutan tropis pegunungan.

### 40. Curug / Air Terjun (`curug`, `sore`)
![Curug air terjun menuruni tebing batu dengan kabut semprotan air dan aliran sungai berbatu](images/40_curug_air_terjun_sore.png)
- **Waktu / Listrik**: `sore` / `normal` — preset `curug` (`(141.5, 54)`).
- **Terlihat**: Air terjun berlapis tiga (`RiverBuilder._add_waterfall`) terjun dari bibir tebing timur ke kolam berbatu basah, efek kabut semprotan air (`KabutCurug`), dan aliran sungai yang mengalir ke barat melintasi hutan.

---

### Ringkasan Pembaruan Dibanding Galeri Versi Sebelumnya (8 Angle → 40 Angle)
- **Perluasan Dunia (`480 × 480 m`) & 3 Fase Waktu**: Kini mendokumentasikan transisi **`sore` → `malam` kering → `hujan` berkabut *volumetric*** serta status listrik **`normal` / `padam` / `pulih`**.
- **Kampung Terakhir & Area Intro Baru**: Tambahan lengkap rumah kampung, mushola berkubah hijau, warung makan, angkot, saung, pos ronda + pagar bambu, Gapura Hutan Lindung, portal, pikap tua bersorot lampu, batang tumbang, dan jalur ranting rendah.
- **Rumah Jaga 3 Tingkat & Genset**: Eksterior sore & malam `pulih`, interior kamar lengkap (ranjang, radio, loker merah, *floor hatch*), gudang bawah berlampu minyak, serta dek atas genset & lampu tripod kuning.
- **Menara Api 16,2 m & Detail Kabin**: Menara ditingkatkan menjadi 6 tingkat (`16,2 m`) dengan tangga *switchback* penuh, panorama 360° dari balkon, close-up Peta Kawasan & Poster Rizky Pratama, dan perbandingan kabin saat listrik padam.
- **Seluruh 15 Landmark & Zona Hutan**: Cakupan penuh Jembatan Kayu, Gerbang Bawah, Batu Putih, Pohon Tumbang Berlumut, Tenda Pendaki, Rumpun Bambu + Patok C, Jembatan Bambu, Pos Bayangan, Kawah Belerang, Papan Jalur Ditutup, Gua & Galian Tambang Pasir, Tebing Batu, dan Curug.
