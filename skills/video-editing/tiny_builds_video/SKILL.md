# Tiny Builds Video (/tinybuild)

Skill video miniature construction ASMR: bangun miniatur apa pun
(rumah kampung, kabin gunung, lighthouse, toko roti, bengkel, dll.)
dari plot kosong sampai jadi dan "ditinggali", episode 60–80 detik,
tahap-per-cut, tangan raksasa sebagai penanda skala, audio ASMR natural.
Format ini lolos QC kreator 2026-12-21 lewat episode perdana
"Tiny Kampung House by the Lake" (72 detik, 8 segmen,
`~/workspace/video-projects/rme-full-build-lake-house-001/`).

Prinsip format dipelajari dari referensi Short miniature construction
(analisis: `~/workspace/rme/reference-analysis-micro-build-creation.md`),
tetapi subjek, set, material, dan adegan selalu orisinal; tema
kampung Indonesia hanya salah satu pilihan setting, bukan satu-satunya. Jangan menyalin rumah, kendaraan, figurine, atau adegan
referensi, dan jangan menyalin cacatnya (morphing antar shot, lampu
menyala tanpa sebab, figurine muncul tiba-tiba).

## Pemicu

- `/tinybuild` + subjek, mis. `/tinybuild rumah panggung tepi danau`,
  `/tinybuild jembatan bambu`, `/tinybuild warung kopi mini`.
- Tanpa subjek: tawarkan 3 subjek orisinal yang belum pernah dibuat,
  tunggu pilihan kreator atau "gas" untuk rekomendasi.

## Aturan inti (wajib, tidak bisa ditawar)

1. **RME core adalah hukumnya.** Baca `~/workspace/rme/RME-CORE.md`
   sebelum produksi, plus profil material terkait di
   `~/workspace/rme/profiles/` (bamboo, timber, thatch, stone, masonry,
   concrete, steel, glass, earth, modular, water, electrical-fixture).
   Profil tidak pernah mengalahkan core.
2. **Kausalitas terlihat.** Lampu hanya menyala setelah fixture
   terpasang → sumber daya tersambung (battery/solar/kabel) → saklar
   ditekan/knob diputar secara terlihat. Aturan sama untuk api, aliran
   air, dan gerakan karena angin. Dinding tidak pernah berubah jadi
   panel menyala/kaca.
3. **Full build, bukan tahap akhir.** Episode mulai dari plot kosong
   dan berakhir di payoff "ditinggali". Prasyarat tahap tidak boleh
   sudah terpasang diam-diam di luar urutan dependency.
4. **Berhenti di approval kreator.** Jangan posting, menjadwalkan, atau
   mengirim ke webhook/platform mana pun tanpa ACC eksplisit per kasus.
   Konten AI fotorealistik wajib label AI saat diposting.

## Format episode (terkunci dari episode perdana)

- Vertikal 9:16, 720×1280, total 60–80 detik.
- **8 segmen** generate terpisah, masing-masing ±10 detik, dipotong
  ±9 detik (trim 0,5–9,5), disambung **hard cut** antar tahap.
  Total acuan 72 detik.
- Delapan tahap dependency-aware (sesuaikan subjek, urutan logika
  konstruksi tidak boleh dilanggar):
  1. **Site & material** — plot kosong ditandai tali/pasak; tumpukan
     material, alat, gerobak mini terlihat sebagai hook visual.
  2. **Fondasi** — gali, batu fondasi, tiang didirikan dan dipasak.
  3. **Lantai & rangka** — platform lantai, tiang sudut, balok atas.
  4. **Dinding** — panel dipasang satu per satu, bukaan pintu/jendela
     ditinggalkan kosong.
  5. **Rangka atap** — rafter/truss didudukkan, reng dipasang.
  6. **Penutup atap** — jerami/genteng berlapis dari bawah ke atas.
  7. **Detail & fixture** — pintu, jendela, lentera digantung dan
     daya disambungkan; lentera tetap MATI.
  8. **Landscaping & payoff** — jalan batu, tanaman, bangku; saklar
     ditekan baru lampu menyala; figurine diletakkan tangan secara
     terlihat melakukan aktivitas hidup (mancing, menyapu, menjemur).
- Kamera utama high-angle ±45° front three-quarter, bangunan di tengah,
  backdrop air/alam di sepertiga atas frame. Segmen detail boleh lebih
  dekat; reframing lewat cut, gerakan dalam shot minimal.
- Tepat **sepasang tangan manusia raksasa** dari tepi frame; tanpa
  wajah, orang utuh, hewan, teks, logo, watermark.
- Audio ASMR natural sinkron kontak fisik tiap segmen; tanpa musik,
  narasi, bisikan, suara orang. Level diselaraskan loudnorm per segmen
  saat penyambungan (acuan I=-16, TP=-1.5).

## Continuity bible (dibuat sebelum generate)

Tulis `continuity-bible-and-plan.md` di folder proyek dan kunci:
denah/layout tetap, posisi bukaan dan fixture, material + warna tetap,
posisi backdrop air, arah kamera utama, cahaya (siang mendung →
senja di payoff), dan scene state awal tiap segmen (hasil tahap
sebelumnya ada, tahap berikutnya belum). Setiap prompt segmen wajib
memuat bagian bible yang relevan dan scene state-nya.

Anchor image per segmen (start keyframe, dan end keyframe bila perlu)
sangat dianjurkan untuk menjaga kontinuitas antar segmen.

## Batas generate (pelajaran episode perdana)

Maksimal **6 video per request/pesan**. Episode 8 segmen tidak bisa
selesai dalam satu request: rencanakan sejak awal — generate maksimal
6 segmen, siapkan anchor + prompt segmen sisanya sebagai file
`segNN-PENDING-prompt.md`, lalu minta kreator mengirim pesan baru
("lanjut") untuk membuka budget berikutnya. Jangan memalsukan assembly
kurang segmen sebagai episode utuh, dan jangan retry generate yang
ditolak limit di request yang sama.

## QC (Gate A–H RME)

- QC tiap segmen: contact sheet 1 fps + ffprobe (durasi/resolusi/fps)
  + level audio. Segmen gagal major/critical diregenerasi sekali bila
  budget memungkinkan; defect dicatat apa adanya.
- QC keseluruhan: contact sheet episode (frame tiap ±4,5 detik),
  kontinuitas antar segmen, kausalitas lampu, volumedetect final.
- Verdict hanya `PASS` / `PASS_WITH_NOTES` / `FAIL` /
  `NOT_VERIFIABLE`. Gate H audio `NOT_VERIFIABLE` bila sinkron hanya
  dinilai dari level, bukan didengar langsung. Jangan mengubah
  `NOT_VERIFIABLE` jadi `PASS`.
- Tulis `qc-report.yaml` format SOP di folder proyek: output, segmen,
  Gate A–H, issues + severity, limitations jujur (AI video bukan
  simulasi fisika).

## Pengiriman

- Kirim **link download** (player in-chat lambat untuk kreator) plus
  lampiran video, sebutkan masa berlaku link.
- Laporan singkat: durasi/format, ringkasan 8 tahap, verdict Gate A–H,
  defect minor teramati, limitasi. Nyatakan belum diposting dan
  menunggu approval kreator.
- Caption siap posting (Inggris, target penonton luar) hanya bila
  kreator memintanya; jangan mengarang nama Page yang belum dipilih.

## Variasi subjek (agar tidak templated)

Variasikan bangunan, material dominan, backdrop, dan payoff tiap
episode, lintas setting: rumah panggung danau, jembatan bambu sungai,
warung kopi, kabin salju, lighthouse tepi laut, toko roti kota kecil,
bengkel, rumah pohon, stasiun mini, dapur tungku.
Satu episode = satu bangunan utuh; jangan mengulang denah/material/
payoff episode sebelumnya persis sama (risiko konten mass-produced
di kebijakan monetisasi).

## Standar kuota (dikunci kreator 2026-12-21)

Standar episode adalah **8 segmen untuk semua bangunan tiny**, apa pun
settingnya. Versi 6 segmen ditolak kreator karena mengurangi
kelengkapan proses dan durasi. Konsekuensi kuota diterima: 1 episode =
8 generate video (+1 per regenerasi segmen), jadi rencanakan produksi
maksimal satu episode full build per minggu per akun dan sampaikan
konsumsi kuota ini di awal sebelum produksi dimulai.

### Catatan kuota generate (2026-12-21)

Angka limit video dan biaya kuota per klip generate tidak dibuka
sistem. Bukti lapangan: sekitar 12-13 klip digenerate dalam satu
malam (prototype 2, jembatan 1-2 take, rumah danau mini 1, episode
full build 8 segmen) lalu generate berikutnya ditolak
`video_daily_budget_exhausted` (limit 7 hari). Kreator menjalankan uji
ritme 2 segmen per hari pada episode villa Barelang mulai 2026-12-21
pagi untuk mengukur pola pulihnya limit; hasil uji dicatat di sini
setelah diketahui, dan rencana produksi berikutnya memakai angka
nyata itu, bukan tebakan.
- 2026-12-21 13.46 WIB: uji generate 2 segmen di chat biasa, keduanya
  ditolak video_daily_budget_exhausted. Limit belum pulih ~13 jam
  setelah mentok; tidak ada pemulihan harian 2 klip sejauh ini.
  Generate dari scheduled task juga ditolak terpisah
  (scheduled_video_not_available: butuh subscription atau akun
  Facebook/Instagram terhubung), jadi uji kuota hanya bisa di chat.
