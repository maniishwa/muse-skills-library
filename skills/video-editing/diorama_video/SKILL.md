# Diorama Video (/diorama)

Skill video diorama 3D low-poly: satu dunia mini utuh (bendungan,
jembatan, gunung berapi, kota tua, pelabuhan, landmark Indonesia lain)
dibangun sebagai geometri 3D dari kode, kamera aerial pan/zoom
antar-adegan mengikuti narasi edukasi. Format ini dikunci kreator
2026-12-21 lewat prototipe Bendungan Cirata 5 detik v3
(renderer acuan di folder proyek prototipe kreator) yang di-ACC kreator
"OK mantap" setelah dua koreksi: objek harus padat-kaya, dan teks
mengikuti gaya /motion tanpa tulisan pojok kanan bawah.

Nilai jual format ini: **render 100% lokal pakai kode, nol kuota
generate video, nol AI image/video.** Produksi tidak tergantung limit
mingguan generate; yang membatasi hanya waktu render lokal.

Inspirasi format boleh dari referensi publik (mis. video diorama
bendungan yang beredar), tetapi subjek, dunia, adegan, naskah, dan
teks selalu orisinal. Jangan menyalin frame, judul, label, atau
urutan adegan referensi orang lain.

## Pemicu

- `/diorama` + subjek, mis. `/diorama Bendungan Cirata`,
  `/diorama Jembatan Barelang`, `/diorama Gunung Bromo`.
- Tanpa subjek: tawarkan 3 subjek landmark Indonesia yang belum
  pernah dibuat dan visualnya kuat, tunggu pilihan kreator atau
  "gas" untuk rekomendasi.

## Aturan inti (wajib, tidak bisa ditawar)

1. **Render lokal pakai kode.** Seluruh dunia adalah geometri 3D nyata
   yang dibangun kode (Python renderer / Three.js / setara) dan
   dirender lokal. Dilarang memakai generate video AI atau image AI
   sebagai dunia, latar, atau objek utama. Nol kuota generate adalah
   janji format ini; jangan diam-diam menghabiskan kuota.
2. **Objek PADAT dan KAYA (aturan keras kreator, anti kotak-kotak /
   anti polos).** Koreksi kreator 2026-12-21 atas prototipe v1:
   "Object-object nya kurang padat dan kaya." Standar lolosnya adalah
   kepadatan v2/v3 Cirata (~248 ribu segitiga statis, naik dari
   ~29 ribu di v1). Wajib:
   - Pohon bertajuk berlapis rapat dengan variasi jenis, ukuran, dan
     warna (tajuk multi-bola/kerucut bertumpuk + cabang; pinus, palem
     berpelepah bila cocok), bukan bola polos di atas batang.
   - Terrain subdivisi halus, kontur/terasering berband warna +
     pematang, tekstur/grain prosedural, batu, semak, rumpun rumput.
   - Bangunan berdetail permukaan nyata: undakan + garis beton,
     marka jalan, pagar pembatas, lampu jalan, jendela menyala,
     ventilasi, spillway/gerbang, menara transmisi lattice + kabel,
     atap bertekstur — bukan slab/balok besar polos.
   - Kilau air lembut: gradasi mulus + jalur specular matahari.
     Ubin/kotak terang sebagai kilau air = QC FAIL (cacat v1).
   - Bayangan (blob/directional) di bawah pohon, bangunan, kendaraan
     supaya dunia tidak flat.
   - Properti pendukung rapat: rumah desa, keramba, perahu, jembatan
     kecil, jalan berkelok bermarka, kendaraan bervariasi.
   - Tepi dunia tertutup frame di semua sudut kamera; ujung
     terrain/waduk motong di sudut frame = QC FAIL.
   Objek sederhana, permukaan datar tanpa detail, atau dunia yang
   terbaca "kotak-kotak" = **QC FAIL**, walaupun kamera bergerak dan
   narasi sinkron. QC frame wajib menilai kepadatan objek secara
   eksplisit per adegan, dibandingkan dengan patokan v3 Cirata.
3. **Teks gaya /motion, tanpa watermark pojok.** Judul kinetic
   word-pop gaya /motion (sticker, kata kunci sticker hijau sage
   #6da544 teks putih, hard shadow), subtitle sticker kata-per-kata
   sinkron narasi (kata aktif hijau, terbaca di HP, tanpa panel
   latar), label pill fakta kecil melayang. **DILARANG** tulisan
   "Visualisasi ilustratif" atau watermark/kredit apa pun di pojok
   kanan bawah — dihapus permanen atas perintah kreator 2026-12-21.
4. **Fakta diverifikasi, jangan mengarang angka.** Setiap angka di
   narasi dan label pill (kapasitas, tahun, dimensi, luas) diverifikasi
   dari sumber tepercaya sebelum produksi dan sumbernya dicatat di
   metadata episode. Angka tidak terverifikasi tidak boleh tampil.
5. **Berhenti di approval kreator.** Jangan posting, menjadwalkan,
   atau mengirim ke webhook/platform mana pun tanpa ACC eksplisit per
   kasus.

## Format episode (terkunci dari prototipe)

- Vertikal 9:16, **720×1280**, 24 fps (acuan prototipe). Durasi
  episode penuh mengikuti narasi, target 30–60 detik; contoh/uji
  gaya boleh 5 detik.
- **Satu dunia utuh, kamera yang jalan.** Bukan hero tunggal di
  panggung (itu /motion) dan bukan tahap-per-cut (itu /tinybuild):
  dunia diorama yang sama dijelajahi kamera aerial pan/zoom/putar
  pelan antar-adegan.
- Adegan berubah mengikuti narasi, urutan acuan:
  **sejarah/asal → pembangunan → jadi/bentuk final → fungsi/cara
  kerja → sekarang/manfaat → penutup** (kembali ke komposisi aerial
  pembuka bila loop diinginkan). Tiap adegan menonjolkan bagian dunia
  yang sedang dibicarakan narasi, mulai bergerak pada kata pemicunya.
- **Gerakan antar-frame wajib** di setiap adegan: kamera bergerak
  plus minimal dua gerak dunia (kendaraan jalan, air/kilau bergerak,
  awan melayang, perahu bobbing, lampu/aktivitas). Dunia diam yang
  hanya digeser kamera = QC FAIL.
- Cahaya satu arah konsisten (acuan prototipe: matahari sore hangat),
  langit dan awan lembut, warna low-poly jenuh seperti maket.
- Narasi Bahasa Indonesia, TTS `--language id --speed 105` kecuali
  kreator menyediakan rekaman/suara lain; hook gaya FB Pro
  "Kamu tau nggak..." lalu "Ternyata...". Musik latar tema-matched
  CC0/sintesis pelan di bawah narasi bila episode penuh; contoh gaya
  boleh tanpa musik, dinyatakan apa adanya.
- Judul kinetic word-pop muncul di awal (kata pop stagger dengan
  spring overshoot, kata kunci hijau), tidak menempel tepi frame dan
  tidak menutupi subjek utama. Label pill fakta slide masuk per
  adegan, tidak tabrakan subtitle.

## Gerbang approval (pola skill kreator)

Lima gerbang, tidak ada yang di-skip atau auto-approve; kreator
menjawab APPROVE / REVISE / REGENERATE di tiap gerbang. Kreator boleh
memerintahkan "gas" untuk menjalankan dengan default yang dinyatakan
di awal.

1. **Gate 1 — Konsep & naskah.** Subjek, judul hook, fakta inti +
   sumbernya, naskah per adegan, CTA. Belum membangun apa pun.
2. **Gate 2 — Dunia & aset.** Daftar aset dunia per adegan
   (`ASSET-CHECKLIST.md` item-per-item: terrain, bangunan utama,
   vegetasi, properti, kendaraan, teks) ditandai ADA/BELUM; yang
   BELUM dibangun dan diverifikasi di still sebelum render penuh.
   Spesifikasi kepadatan objek ditulis eksplisit di sini.
3. **Gate 3 — Storyboard.** Frame still per adegan dari renderer
   (sudut kamera, komposisi, judul/subtitle/pill) untuk dinilai
   kepadatan dan keterbacaannya sebelum render final.
4. **Gate 4 — Produksi.** Render penuh lokal, narasi, subtitle
   kata-per-kata dari timing audio asli, musik. Nyatakan suara yang
   dipakai apa adanya (TTS bawaan bukan suara kreator).
5. **Gate 5 — QC final & pengiriman.** QC di bawah ini, lalu kirim
   link download dan berhenti menunggu approval kreator sebelum
   posting.

## QC (dari MP4 final, bukan dari niat renderer)

- Ekstrak frame per adegan dari MP4 final dan lihat sendiri:
  kepadatan/kekayaan objek per adegan (aturan inti 2), tepi dunia
  tertutup, kilau air lembut, bayangan ada, tidak ada slab polos.
- Gerakan antar-frame terukur/terlihat per adegan (kamera +
  kendaraan/air/awan); adegan statis = FAIL.
- Judul word-pop terbaca, tidak kepotong tepi; subtitle sinkron
  kata aktifnya dengan narasi dan terbaca di ukuran HP; label pill
  tidak tabrakan subtitle.
- **Pojok kanan bawah bersih** — tidak ada "Visualisasi ilustratif",
  watermark, atau kredit. Ada = FAIL.
- ffprobe: 720×1280, durasi sesuai target, audio narasi ada,
  ukuran file dicatat.
- Verdict hanya `PASS` / `PASS_WITH_NOTES` / `FAIL` /
  `NOT_VERIFIABLE`, dengan defect dicatat apa adanya. Jangan
  mengklaim PASS untuk dimensi yang tidak diperiksa.

### Checklist perbaikan warisan prototipe Cirata

Cacat v2/v3 yang diakui dan wajib dirapikan pada produksi berikutnya,
jangan diwariskan diam-diam:

- [ ] Sungai hilir bergaris-garis seperti tangga (segmen pita air) —
      buat aliran mulus menyatu terrain, tanpa clipping.
- [ ] Jalan hilir kadang tampil sebagai pita gelap bergerigi —
      haluskan tepi dan markanya.
- [ ] Penstock terbaca sirip pipih, bukan pipa bulat — silinder
      bersegmen melengkung mulus.
- [ ] Atap powerhouse slab gelap besar — beri tekstur, ventilasi,
      dan detail tepi.
- [ ] Peluncur spillway bergaris segitiga — permukaan mulus berbusa
      di kaki peluncur.
- [ ] Sinkronisasi subtitle prototipe masih proporsional per segmen,
      bukan forced-alignment per kata — episode penuh memakai timing
      kata dari audio asli seakurat yang bisa diverifikasi.

## Pengiriman

- Kirim **link download** (player in-chat lambat untuk kreator) plus
  sebutkan masa berlaku link; lampiran video bila perlu.
- Laporan singkat: durasi/format, ringkasan adegan, verdict QC,
  defect minor teramati, sumber fakta. Nyatakan render lokal nol
  kuota, belum diposting, menunggu approval kreator.
- Caption siap posting hanya bila kreator memintanya.

## Variasi subjek (agar tidak templated)

Variasikan subjek, lanskap dominan, palet cahaya, dan sudut cerita
tiap episode: bendungan lain (Saguling, Karangkates, Jatigede),
jembatan (Barelang, Suramadu, Ampera), gunung berapi (Bromo, Merapi,
Krakatau), pelabuhan, kota tua, tambang, sawah terasering, danau
kaldera, mercusuar. Satu episode = satu dunia utuh; jangan mengulang
dunia/naskah episode sebelumnya persis sama (risiko konten
mass-produced di kebijakan monetisasi). Catat subjek yang sudah
dipakai agar tidak duplikat.

## KAMUS KAMERA EMOSI (locked 2026-12-21 — gerakan kamera mengikuti emosi narasi)

Locked as a dictionary: aturan kamera lama bilang kamera harus bergerak; kamus ini bilang gerakan MANA untuk emosi APA. Ia mempertegas aturan kamera yang sudah ada di skill ini, bukan menggantikannya. Proven readable in a 5-second test (six labelled moves in sequence, antar-frame QC passed).

| Gerakan | Cara | Emosi / fungsi | Jatah |
|---|---|---|---|
| **Pull-back** | kamera mundur, karakter makin kecil | sendirian, ditinggal, kalah | bebas, lawan push-in |
| **Pan / tracking** | pan = kamera berputar di tempat mengikuti arah pandang; tracking = kamera ikut berpindah mengikuti subjek | menoleh menemukan sesuatu; mengikuti perjalanan/aksi | bebas |
| **Tilt naik** | dari bawah naik pelan ke muka | berkuasa, mengancam — senjata hantu/tokoh dominan | sekali per video, di klimaks |
| **Crash zoom** | zoom dihentak masuk ke muka, bukan zoom pelan | kaget, penekanan | maks 2x video panjang, di kata pemicu kaget |
| **Hitchcock zoom** | muka tetap segitu, background meregang (dolly lawan perubahan FOV) | dunia berubah, titik balik sadar | 1x per judul, di titik balik |
| **Crane naik** | kamera naik, ruangan/set kebuka semua | lega, titik balik, reveal akhir | bebas, terutama penutup |

Aturan pengikat:
1. **Terikat emosi + kata pemicu.** Scene table wajib kolom **Gerakan Kamera + Emosi + Kata Pemicu** per beat: gerakan apa, emosi narasi apa yang dilayaninya, kata VO apa yang memulainya. Kamera bergerak karena cerita bilang begitu, bukan karena bosan — gerakan tanpa kaitan emosi narasi = QC fail, sama seperti gerakan tokoh generik.
2. **Jatah bumbu keras dibatasi.** Crash zoom dan Hitchcock zoom adalah bumbu keras: melebihi jatah di tabel = revisi, kebanyakan merusak rasa dan jadi komedi/murahan.
3. **QC antar-frame final MP4.** Tiap gerakan kamus diverifikasi dari frame berurutan MP4 final (awal vs akhir gerakan terbaca: karakter mengecil, background meregang, set kebuka), bukan dari niat scene table. Gerakan yang tidak terbaca di frame = belum lolos.

**Dosis /diorama: VERSI AERIAL SAJA.** Yang berlaku crane naik (bahasa asli diorama), pull-back menunjukkan skala raksasa, push-in ke detail, pan aerial antar-bagian dunia — semua terikat emosi/kata pemicu narasi. **Crash zoom dan Hitchcock zoom DILARANG** di /diorama: keduanya merusak rasa maket tenang yang jadi janji format ini.
