# BRIEF — 08_napi_terowongan: "Narapidana yang Menggali Terowongan ke Bank"

- Episode: `08_napi_terowongan` · tema dunia: **penjara** (BARU — dunia ke-4 kit) · gaya: **bongkar** · bahasa: Indonesia
- Look: `mixed` · durasi perkiraan: **57,1 dtk** · **117 kata, 2,05 kata/dtk** · 10 shot
- Judul: "Narapidana yang Menggali Terowongan ke Bank"
- Fiksi: YA — adaptasi fiksi dari acuan #22 Ricks Clips "The Prisoner Who Tunneled Into a Bank"
  (analysis/7dGWuCeZ8Ic.md); BUKAN klaim kejadian nyata. Tidak ada klaim fakta nyata.
- Acuan #22 (terverifikasi): 55,33 dtk, 1 cut, continuous, 2 shot raksasa, LUFS -14,1,
  caption y 70,5%, 131 ganti caption, palet abu-abu + cokelat + navy + emas (#b5afa9, #88858a,
  #4a4d68, #735e54, #e0dbd0, #46323d, #1f2049, #c68f52), sat 0,335. Episode ini MEMAKAI
  struktur + mekanisme acuan (hook paradoks → jebakan logika → penggeledahan → "Bersih" →
  sipir memberi sekop → kotak makan siang → bagi dua) tapi look MIXED 10 shot (bukan
  continuous 2 shot), tokoh/nama/palet/angka BARU, narasi Bahasa Indonesia.
- Render: **GitHub public saja** bila L memberi kata "gas" (seperti 07). JANGAN render lokal
  full; stills DRAFT 540p saja di lane ini.
- Status suara: BELUM ada voice asli. Timeline memakai perkiraan tempo profil (2,4 kata/dtk).
  Full render R5/audio akan fail sampai ada `voice.wav` + `words.json` (tahap berikutnya,
  agent lain — BUKAN tugas episode ini).

## Naskah final (117 kata, 57,1 dtk, 2,05 kata/dtk — terverifikasi lint)

1. [klaim] "Raka menggali terowongan *delapan belas meter* dari selnya, tapi bukan menuju *kebebasan*."
2. [tokoh] "Terowongan itu tembus ke *brankas* bank di seberang jalan."
3. [korban] "Wulan, teller bank, menghitung *dua miliar rupiah* di brankas itu."
4. [bukti] "Tapi Raka tetap terkunci di penjara, dan uang itu tak bisa *dibelanjakan*."
5. [penyelidik] "Raka merangkak pulang membawa *karung uang*, dan Joko hanya menatapnya. *Selamat!* Kau napi pertama yang membobol masuk."
6. [penyelidik] "Tiap malam, Darma berpatroli di koridor, tapi selalu melewatkan *sel dua puluh empat*."
7. [penyelidik] "Suatu pagi, Darma menggeledah seluruh blok. Ia membalik kasur Raka, dan tidak ada apa-apa. *Bersih!*"
8. [penyebab] "Ternyata, Darma sendiri yang memberi Raka *sekop* itu."
9. [penjelasan] "Tiap pagi, uang itu keluar lewat *kotak makan siang* para sipir."
10. [callback] "*Setengah* untuk mereka, *setengah* untuk Raka, saat ia *bebas* nanti."

Beat bongkar berurutan (wajib gaya `bongkar`): klaim → tokoh → korban → bukti → penyelidik
→ penyelidik → penyelidik → penyebab → penjelasan → callback. ✔
Angka jangkar (3, konsisten narasi = overlay = papan):
- **18 meter** — narasi shot 1 + overlay counter "18 METER" (shot 2, terowongan).
- **Rp2 miliar** — narasi shot 3 + overlay counter "Rp2 MILIAR" (shot 3, brankas).
- **Sel 24** — narasi shot 6 ("sel dua puluh empat") + papan set "BLOK C · SEL 24" (seluruh
  shot sel) + overlay chip "SEL 24" (shot 6).
- Tambahan: bagi dua "50 : 50" — overlay counter "50 : 50" (shot 10, callback).

## Cek fakta / orisinalitas

- Benih: adaptasi acuan #22 (Ricks Clips, 7dGWuCeZ8Ic) — judul/topik TIDAK ada di korpus
  16 lama + 18 baru selain acuan itu sendiri; episode ini adaptasi resmi lane ini, bukan
  duplikat episode kit lain (04/05/06/07 beda tema, tokoh, dan jawaban).
- Fiksi: semua nama (Raka, Darma, Wulan, Joko), angka (18 meter, Rp2 miliar, sel 24,
  50:50) adalah rekaan adaptasi — angka acuan TIDAK dipakai mentah (acuan tidak menyebut
  meter/rupiah; "half for them, half for him" dipertahankan sebagai 50:50).
- Frasa blocklist: tidak ada yang dipakai. Kostum blocklist: dicek mesin (lint) — lihat § audit.

## Audit 19 dimensi (dari `factory.py brief`, sesudah perbaikan — diisi angka ukur)

| # | Dimensi | Nilai terukur | Status | Keputusan / alasan bila menyimpang |
|---|---|---|---|---|
| 1 | Resolusi 1080p 9:16 | output 1080×1920 @30, komposisi Video | LOLOS | — |
| 2 | Gerak kamera | push-in 28% waktu, kamera bergerak 78% (target mixed 15–50% / 40–85%) | LOLOS | — |
| 3 | Pola kamera | 18 setup: WS 3, CU 5, MS 6, ECU 2, FS 2; run identik maks 1 | LOLOS | Hook WS→CU, establishing WS sel + bank, insert ECU terowongan/uang, pengungkapan pull-out (push 0,93). WS dipakai untuk FS subjek-tunggal (lihat riwayat v6: FS tunggal di kit ini setara CU, kepala ~90% lebar frame) |
| 4 | Suara | 23 sfx (24/menit); voice BELUM ada | LOLOS* | *SFX lolos; voice + words.json masih 0 — blocker render penuh, bukan kegagalan naskah. |
| 5 | Caption/teks | 1–3 kata/tampilan, y 70%, 24 kata disorot kuning, 2,05 kata/dtk | LOLOS | Kata kuning: lihat HILITE di look.ts |
| 6 | Warna | palet abu-abu penjara (#8a8d94 / #4a4d68) + cokelat tanah terowongan (#735e54) + emas brankas (#c68f52); tod indoor → golden penutup | LOLOS | Beda dari 07 (hijau pasar), 04 (merah semangka), 05 (SPBU), 06 (kampung siang) |
| 7 | Karakter | cast 4 BARU: raka, darma, wulan, joko | LOLOS | Tokoh utama BARU, id valid di kedua tier Lite+Full |
| 8 | Kostum karakter | dicek vs blocklist.json — LINT OK, 0 warning kostum | LOLOS | — |
| 9 | Aksi karakter | 10 jenis gerakan: idle 5, walk 3, push 2, point 2, present 2, wave 2 (+ think/slump/talk/eureka) | LOLOS | Aksi: push (menggali), walk (merangkak/patroli), point, think, present, talk, slump, eureka, cheer, wave |
| 10 | Latar tempat | penjara (sel 24 + sel 23 + koridor + terowongan + bank/brankas + gerbang + jalan) — dunia BARU PenjaraWorld | LOLOS | 5–8 lokasi/sudut: sel, koridor, terowongan, brankas, gerbang, jalan |
| 11 | Efek | fx 2 (kick ×2 di "Bersih!" + "Ternyata"), transisi cut 8 / flash 1, overlay 8 | LOLOS | Kick + flash hanya di twist/jawaban |
| 12 | Ekspresi wajah | 7 ekspresi: smirk 6, neutral 4, surprised 4, tired 2, worried 2, angry 1 (+1) | LOLOS | Kontras per beat: tired → smirk → worried → surprised → angry → smirk → happy |
| 13 | Penambahan karakter | 4 id baru (raka, darma, wulan, joko) di charparts.ts Lite+Full + library/characters | LOLOS | — |
| 14 | Adegan per shot | 10 shot, rata-rata 5,7 dtk/shot, 1 gagasan/shot | LOLOS | Kalimat 2 kejadian dipecah (penggeledahan vs "Bersih!") |
| 15 | Property | 0 prop berstatus, 2 insert makro (prop: cahaya, uang), 8 overlay | LOLOS | Benda yang disebut narasi tampil saat kata diucapkan (ECU di kata kunci). **Fakta kit: `props` hanya jangkar kamera — sekop/uang TIDAK dirender sebagai benda; sekop dibawa callout overlay "SEKOP", uang dibawa counter "Rp2 MILIAR" + karung di set; jangkar ECU terowongan adalah cakram lampu emas (benda set yang nyata), bukan sekop.** |
| 16 | Komposisi | CU/ECU 39%, FS/WS 28% | LOLOS | — |
| 17 | Visual HD tanpa blur | HD_STRICT true | LOLOS | — |
| 18 | Ritme cut | hard cut 1,6/10 dtk, transisi halus 1,4/10 dtk (target 0,8–3,0) | LOLOS | look mixed |
| 19 | Grafik HD tanpa blur | overlay vektor (18 METER, Rp2 MILIAR, SEL 24, 50 : 50, SEKOP, KARUNG UANG, KOTAK MAKAN SIANG) + caption vektor | LOLOS | — |

Hasil mesin: **LINT OK (57,1 dtk, 117 kata, 2,05 kata/dtk, 10 shot), 0 FAIL, 0 warning; GATES PASS hard=0, waived=0, warnings=0** (terverifikasi firsthand, run gates 11 Des 2026).

## Identitas visual — 8 sumbu vs 3 episode terakhir (syarat ≥5/8 beda)

| Sumbu | 05_nama_pelanggan (spbu/hangat/hardcut) | 06_ojek_telepon (kampung/sejarah/continuous) | 07_kangkung_hilang (pasar/misteri/mixed) | 08_napi_terowongan | Beda? |
|---|---|---|---|---|---|
| 1. Siluet kepala & badan | operator rompi putih; kakek peci | koordinator/rudi dumpling | sari dress; dita kid scale 0,64 | raka overalls oranye + kacamata; darma suit navy rahang kotak; wulan suit teal; joko krem | YA |
| 2. Rambut & topi | operator topi merah; kakek peci | rudi topi kuning; montir topi oranye | sari cloche biru + bob; yuni sanggul; dita topi pink | raka slick tanpa topi + kacamata; darma cap navy; wulan bob tanpa topi; joko part | YA |
| 3. Pola baju | rompi putih garis biru | jas biru koordinator | dress hijau + dots; dress ungu + dots | overalls oranye polos; suit navy/teal polos, tanpa dots | YA |
| 4. Gaya set | SPBU, pompa | warung/bengkel/jalan kampung | lapak sayur + lapak tempe, pasar pagi | sel penjara + terowongan tanah + brankas bank + gerbang (dunia BARU) | YA |
| 5. Palet & waktu | SPBU siang | kampung siang → golden | hijau kangkung + biru muda pagi → golden | abu-abu penjara + cokelat tanah + emas brankas; indoor → golden | YA |
| 6. Tanda tangan kamera | hardcut, CU tebak nama | continuous, whip/dolly | mixed, ECU petunjuk/jejak + push pelan | mixed, ECU terowongan/uang + walk koridor + pull-out pengungkapan (0,93) | YA |
| 7. Motif sisipan grafis | counter nama/tebakan | counter 20 pengemudi / 15 menit / 2 juta | counter hitung 12→11 IKAT + Rp500 | counter "18 METER" / "Rp2 MILIAR" / "50 : 50" + chip "SEL 24" (angka konsisten narasi) | SEBAGIAN (motif counter sama, angka/konteks beda) |
| 8. Suara | tick/pop tebak | whoosh/whip telepon | tick + whoosh/jejak + ding koin | tick + whoosh terowongan + hit "Bersih!" + ding bebas (pola sfx misteri; voice belum ada — sama-sama menunggu voice) | SEBAGIAN |

**Beda: 6/8 penuh + 2 sebagian → LOLOS (≥5/8).** Tokoh utama baru, kostum tidak mirip
blocklist, palet/set/look berbeda dari ketiganya.
Catatan variasi dimensi (§E workflow): dimensi visual 3d-chunky SAMA seperti 07 (keputusan
parent di spec — "seperti kangkung"); sistem caption karaoke SAMA seperti 07 (keputusan
parent). Variasi dipenuhi lewat 8 sumbu di atas (6 penuh + 2 sebagian).

## Poin tambahan tema/narasi (20–25)

| # | Poin tambahan | Cara dipenuhi | Status |
|---|---|---|---|
| 20 | Hook paradoks 0–3 dtk | 1 kalimat, 12 kata, paradoks "menggali 18 meter tapi bukan menuju kebebasan" + angka di hook; WS sel → CU Raka di kata "tapi" (titik balik; CU dipindah dari "delapan" supaya callout "SEKOP" tidak menutupi mata — lihat riwayat v5/v6) | LOLOS |
| 21 | Petunjuk terlihat SEBELUM jawaban | Shot 6: Darma berpatroli melewatkan sel 24 (terlihat, belum dijelaskan) → shot 8 jawaban: Darma yang memberi sekop | LOLOS |
| 22 | Angka jangkar konsisten | 18 meter (narasi shot 1 = overlay shot 2); Rp2 miliar (narasi = overlay shot 3); sel 24 (narasi shot 6 = papan set + chip shot 6); 50:50 (narasi = overlay shot 10) | LOLOS |
| 23 | Properti pusat: sekop | Sekop tampil di hook (callout "SEKOP" shot 1, Raka menggali) DAN di penjelasan akhir (callout "SEKOP" shot 8 di kata "ternyata", MS Darma+Raka + ECU terowongan shot 2) | LOLOS |
| 24 | Palet penjara | tod indoor (sel/terowongan/bank, abu-abu + cokelat) → day (gerbang) → golden (penutup jalan, kebebasan) sebagai "penjara → bebas" | LOLOS |
| 25 | Penutup memantulkan hook | Hook: "menggali 18 meter tapi bukan menuju kebebasan"; penutup: "setengah untuk Raka, saat ia bebas nanti" + Raka melambai di jalan (bebas) | LOLOS |

## Perbaikan yang dilakukan selama kerja

- **v1 (spec awal): LINT OK, GATES FAIL hard=204, warnings=18.**
  - CROP patroli0 ×32 (f952-972): Darma keluar frame kiri saat FS grup mengikuti 2 orang (Raka diam + Darma jalan 9 m). OCCL korban0 ×127 (f310-372): wajah Wulan di balik meja teller — kamera MS duduk di y 0,8, di bawah bibir meja (y 1,0). OCCL geledah0 ×44 (f1056-1142): Darma (x −10,5) menutupi Joko (x −10,5, z sama). FEET/OFFC patroli0 (warning).
  - Akar masalah dipelajari dari `camdbg`: kamera MS Wulan di (18, 0,8, 5,2) — di bawah meja.
- **v2:** Wulan pindah ke depan meja (`penjara.brankas` [18, 4,4], seperti Sari 07 yang pindah ke sisi pelanggan); prop uang pindah ke karung emas di atas meja [15,4, 1,15, 3,2]; Darma patroli jalan diperpendek −14→−5 m jadi −12→−7 m, FS sub jadi `darma` saja, CU pakai `pan`; Darma geledah dx −1,0 → −2,0 (x −11,5). → **GATES FAIL hard=1**: CROP patroli1 ×1 (f1038) — 1 frame pipi Darma keluar saat CU tiba sementara Darma masih jalan.
- **v3:** Darma berhenti di depan sel 24 di frame lokal 150 (path [[0,−12,7],[150,−9,5,7]]). → **GATES FAIL hard=1**: CROP patroli1 ×1 (f1018) — pipi kiri keluar; Darma masih jalan 2 frame sebelum berhenti saat CU sudah settle (profil samping di CU: pipi melebar 0,83 NDC).
- **v4:** Darma tiba di frame lokal 120 (path [[0,−12,7],[120,−9,5,7]]) — diam + menghadap kamera jauh sebelum CU settle (f996). → **GATES PASS hard=0, waived=0, warnings=0.**
- **v5 (cacat stills, bukan gates):** still 01 (f60) menunjukkan callout "SEKOP" menutupi MATA Raka selama CU hook (callout pos mid = 24% tinggi, CU kepala memenuhi frame). Perbaikan: (a) CU hook pindah dari kata "delapan" ke kata "tapi" (titik balik; callout 0,64–2,44 dtk selesai sebelum CU mulai ~3,4 dtk); (b) callout "SEKOP" shot 8 pindah dari kata "sekop" ke kata "ternyata" (tampil saat MS Darma+Raka, bukan saat CU Raka). → **LINT OK + GATES PASS hard=0, waived=0, warnings=0 (tetap).** (Catatan: perbaikan (a) ternyata TIDAK menyelesaikan cacat di FS — lihat v6.)
- **v6 (akar masalah FS tunggal — temuan dari still 01 pasca-v5):** still 01 f60 (masih FS, CU baru mulai f103) TETAP menunjukkan callout "SEKOP" di mata Raka. Diagnosis via `camdbg` + baca `camera.ts`: FS subjek-tunggal di kit ini BUKAN wide — solver `solveFit` menyesuaikan jarak ke kotak badan (kepala→lutut, 1,25 m) ke rect FS, hasilnya kamera d≈2,1 m dan kepala memenuhi ~90% lebar frame (sama ketatnya dengan CU). FS lebar 07 hanya lebar karena sub-nya 3 orang tersebar 8 m. Perbaikan: key pertama shot hook, patroli, dan kotak (semua FS subjek-tunggal) diubah ke **WS** (rect lebih sempit → jarak ~4 m, kepala ~44%, set terlihat: sel/koridor/gerbang). FS grup (geledah 3 orang, bebas 2 orang) tetap FS. → **LINT OK + GATES PASS hard=0, waived=0, warnings=0 (tetap).** Pelajaran kit: jangan pakai FS untuk subjek tunggal bila overlay/callout harus bersih dari wajah — pakai WS.
- **v7 (ECU terowongan = blur cokelat kosong):** still 03/04 (f230/f240) menunjukkan ECU terowongan hanya blur cokelat — jangkar `sekop` di lantai kosong (prop factory tidak dirender, gundukan tanah 0,22 m terlalu kecil/gelap). Perbaikan: jangkar diganti `cahaya` di cakram lampu emas ujung terowongan [−28,88, 1,0, 8,0] (material lamp basic 1,6/1,5/1,2 — terang di terowongan gelap); ECU az 0→−90 (kamera di barat lampu, menatap cakram dari depan), el 38→25. → **LINT OK + GATES PASS hard=0, waived=0, warnings=0 (tetap).**
- **v8 (pintu sel + 2 callout — temuan stills batch v6/v7):** (a) still 08 (f705) panel pintu sel menutupi separuh wajah Raka; still 12 (f1125) menutupi ~1/4 wajah Joko — panel di `PenjaraWorld` (`r=[0, 1.1, 0]`, proyeksi x −10,35..−9,45) tepat di garis pandang kamera koridor; gates tidak menangkap karena panel BUKAN solid. Perbaikan: pintu diputar edge-on `r=[0, 0, 0]` (panel 0,06 m × 1,0 m, berengsel di ujung timur jeruji x −9,9, menjorok ke koridor z 3,4..4,4 — tidak bisa menutupi wajah siapa pun). Alternatif yang DITOLAK: pindah panel ke sisi timur pintu x −7,4 (ternyata Joko berdiri di x −7,5 — tetap terhalang); hapus panel (kehilangan detail pintu terbuka). (b) still 14: callout "SEKOP" (mid 24%) menutupi papan "BLOK C · SEL 24" di MS lebar shot 8 (papan muncul di ~26–30% saat kamera jauh) → callout pindah ke `tc` (7,5%, langit/atas dinding, bersih dari papan dan wajah). (c) still 17: callout "KOTAK MAKAN SIANG" (mid 24%) menutupi WAJAH Darma di MS ketat shot 9 (kepala di ~15–30%) → callout pindah ke `low` (50%, di bawah wajah, di atas caption 70%). Callout shot 1 ("SEKOP", WS) dan shot 5 ("KARUNG UANG", MS) tetap `mid` — sudah terverifikasi bersih di still 01/08. → **LINT OK + GATES PASS hard=0, waived=0, warnings=0 (tetap).**
- **v9 (ECU cahaya = cokelat polos, cakram tidak terlihat):** still 04 (f230, v7/v8) menunjukkan hanya counter "18 METER" di latar cokelat polos — cakram lampu emas TIDAK terlihat. Diagnosis via `camdbg` + baca `spbu.tsx`: cakram ada di x −28,88, TAPI dinding timur terowongan di x −29 (rentang −29,1..−28,9) — cakram 0,02 m di LUAR ruangan, tersembunyi di balik dinding dari kamera (kamera di barat, x −30,8). Perbaikan: cakram pindah ke x −29,5 (di dalam ruangan, 0,5 m dari dinding) + skala 0,8→0,4 (diameter 0,8 m, muat di frame ECU 1,08 m); jangkar `cahaya` ikut ke [−29,5, 1, 8]. **Jebakan:** radius jangkar 0,3→0,4 sempat membuat GATES FAIL hard=18 (FGBLOCK f276-308: kamera ECU mundur ke barat, Raka di x −30 masuk frame dan menutupi cakram 50%) — radius jangkar dikembalikan 0,3 DAN path jalan Raka dipendekkan [−34→−30] jadi [−34→−32] (ia berhenti di barat kamera ECU x −31,5, selalu di luar frame ECU; cahaya tetap terlihat di latar MS). → **LINT OK + GATES PASS hard=0, waived=0, warnings=0 (kembali).** Pelajaran kit: jangkar prop harus di DALAM ruangan yang sama dengan kamera (bukan di balik dinding); radius jangkar mengubah jarak kamera ECU dan bisa memicu FGBLOCK dari tokoh yang berjalan.
- **Koreksi frame stills (bukan cacat spec):** still 03 awal diambil f240 — ternyata sudah masuk kunci ECU (MS hanya f174–198); frame benar f185. Still 05 awal f380 — ternyata sudah masuk transisi ECU (ECU mulai f373); frame benar f340.
- **Ekspresi:** lint menolak "grin" (regex engine_facts hanya baca baris pertama tipe Expr) → diganti "smirk" (shot 5). Jangan pakai grin/rage/shock di spec.

## Gap yang diketahui (bukan cacat gates/stills)

- **Headlamp Raka tidak ter-render.** Spec/VISUALISASI menyebut Raka memakai headlamp (ciri acuan #22), tapi sistem karakter kit tidak punya aksesori headlamp (topi yang ada: cap/cloche/peci/dll). Raka teridentifikasi lewat overalls oranye + kacamata + aksi menggali. Menambah headlamp butuh tipe topi baru di engine — di luar tugas episode ini, dicatat di sini supaya tidak diklaim ada.
- **CU kit sangat ketat** (kepala ~90% lebar frame, push default 1,05) — sama seperti CU 07 (parameter identik: fov 32, push default). Wajah tetap utuh dalam frame (gates CROP lolos); ini gaya house kit, bukan cacat.

## Tinjauan stills (verifikasi visual firsthand)

Stills DRAFT 540×960 di `code/out/08_napi_terowongan/stills/` (19 file: 18 per setup + 17b verifikasi papan gerbang):

| # | File | Frame | Isi | Verdict |
|---|---|---|---|---|
| 1 | 01_hook_fs_raka.jpg | f60 | FS Raka menggali + callout SEKOP | BERSIH (v6, v8 re-render): WS sel, Raka ~35% tinggi frame, callout SEKOP di atas kepala, papan "SEL 24" terbaca (nit: "BLOK" terpotong tepi kiri) |
| 2 | 02_hook_cu_raka.jpg | f130 | CU Raka di "tapi" | BERSIH (v8 re-render): CU Raka, tanpa callout, wajah utuh |
| 3 | 03_tokoh_ms_raka.jpg | f185 | MS Raka berjalan di terowongan | BERSIH (v9): Raka berjalan, gundukan tanah, caption "terowongan" — cahaya ujung tugas ECU (kamera MS menghadap utara, cakram di timur di luar frame MS) |
| 4 | 04_tokoh_ecu_cahaya.jpg | f230 | ECU cahaya emas ujung terowongan + counter 18 METER | BERSIH (v9): cakram cahaya TERLIHAT — lingkaran terang memenuhi frame, counter "18 METER" + caption "ke brankas" terbaca (nit: cakram putih-panas, bukan emas — material `lamp` dipakai bersama seluruh kit, tidak diubah) |
| 5 | 05_korban_ms_wulan.jpg | f340 | MS Wulan di depan meja brankas | BERSIH (v8, frame benar): Wulan utuh menunjuk, pintu brankas emas di latar, caption "teller" |
| 6 | 06_korban_ecu_uang.jpg | f405 | ECU papan "$" emas + counter Rp2 MILIAR (karung emas di atas meja terhalang papan dari sudut ECU — papan $ yang terbaca; karung lantai terlihat di latar MS) | DITERIMA: papan "$" + counter "Rp2 MILIAR" terbaca |
| 7 | 07_bukti_ms_raka.jpg | f540 | MS Raka (pull-out) | BERSIH (v8 re-render): pose pasrah, caption tidak menutupi wajah |
| 8 | 08_pulang_ms_raka_joko.jpg | f705 | MS Raka+Joko + callout KARUNG UANG | BERSIH (v8): pintu edge-on — wajah Raka UTUH (verifikasi perbaikan v8), Joko utuh, callout bersih, papan "SEL 24" terbaca |
| 9 | 09_pulang_cu_joko.jpg | f795 | CU Joko di "selamat" | BERSIH (v8 re-render): wajah utuh, caption "kau napi" di dada |
| 10 | 10_patroli_fs_darma.jpg | f930 | FS Darma patroli koridor | BERSIH (v8 re-render): WS koridor, Darma profil berjalan, jeruji + papan di latar |
| 11 | 11_patroli_cu_darma.jpg | f1010 | CU Darma di "melewatkan" + chip SEL 24 | BERSIH (v8 re-render): wajah utuh menghadap kamera (nit: chip "SEL 24" hanya menyentuh tepi topi) |
| 12 | 12_geledah_fs.jpg | f1125 | FS Darma+Raka+Joko (geledah) | BERSIH (v8): pintu edge-on — wajah Joko UTUH (verifikasi perbaikan v8), Darma + Raka utuh, papan "BLOK C · SEL 24" terbaca (nit: ujung atas pintu menyentuh tepi bawah papan) |
| 13 | 13_geledah_cu_darma.jpg | f1180 | CU Darma di "membalik" | BERSIH (v8 re-render): wajah marah utuh, Raka hanya selipan di tepi kanan |
| 14 | 14_penyebab_ms.jpg | f1305 | MS Darma+Raka (flash "Ternyata") | BERSIH (v8): callout "SEKOP" di atas (tc) — papan "BLOK C · SEL 24" kini TERBACA PENUH (verifikasi perbaikan v8), Darma + Raka utuh |
| 15 | 15_penyebab_cu_raka.jpg | f1375 | CU Raka di "sekop" | BERSIH (v8 re-render): tanpa callout, wajah terkejut utuh |
| 16 | 16_kotak_fs_darma.jpg | f1440 | FS Darma di gerbang | BERSIH (nit: papan "GERBANG UTAMA" terpotong tepi kanan, terbaca "GERBANG UTA"; kotak makan siang pink terlihat di atas meja) |
| 17 | 17_kotak_ms_darma.jpg | f1500 | MS Darma + callout KOTAK MAKAN SIANG | BERSIH (v8): callout di bawah (low) — wajah Darma UTUH (verifikasi perbaikan v8), callout hanya menutupi torso bawah, caption "makan" tidak tertutup |
| 17b | 17b_gate_sign.jpg | f1530 | MS Darma di gerbang (akhir path, verifikasi papan) | DITERIMA (nit): Darma utuh, caption "para sipir." — papan hanya terbaca "AMA" (Darma sudah lewat gerbang; teks lengkap terungkap bertahap sepanjang shot: "GERBANG UTA" → "NG UTAMA" → "AMA"). Papan dekoratif, bukan jangkar plot — diterima apa adanya. |
| 18 | 18_bebas_fs.jpg | f1590 | FS Raka+Darma + counter 50 : 50 | BERSIH (v8 re-render): keduanya melambai, wajah utuh, counter "50 : 50" terbaca |

Cacat yang ditemukan dan diperbaiki (iterasi stills):
- **v5 — callout "SEKOP" menutupi mata Raka** (still 01 f60, CU hook): callout pos mid (24%) jatuh tepat di mata saat CU. Diperbaiki dengan memindah CU hook ke kata "tapi" + callout "SEKOP" shot 8 ke kata "ternyata" (lihat riwayat v5 di atas).
- **v6 — callout "SEKOP" TETAP menutupi mata di FS hook** (still 01 f60 pasca-v5): ternyata FS subjek-tunggal sama ketatnya dengan CU, jadi memindah CU saja tidak cukup. Diperbaiki dengan mengubah key pertama hook/patroli/kotak dari FS ke WS (lihat riwayat v6). Still 01/02/10/11/16/17 di-render ulang sesudah v6.
- **v8 — panel pintu sel menutupi wajah** (still 08 Raka, still 12 Joko): pintu diputar edge-on `r=[0, 0, 0]` di `PenjaraWorld` (lihat riwayat v8). Still 08/12 (dan semua still sel lain) di-render ulang sesudah v8.
- **v8 — callout menutupi papan/wajah di MS** (still 14 "SEKOP" menutupi papan "BLOK C · SEL 24"; still 17 "KOTAK MAKAN SIANG" menutupi wajah Darma): callout shot 8 pindah ke `tc`, callout shot 9 pindah ke `low` (lihat riwayat v8). Still 14/17 di-render ulang sesudah v8 — keduanya BERSIH (verifikasi firsthand).
- **v9 — ECU cahaya tidak menunjukkan cakram** (still 04): cakram di luar ruangan (x −28,88, di balik dinding timur x −29) → cakram pindah ke x −29,5 + skala 0,4, jangkar ikut, path Raka dipendekkan ke −32 (lihat riwayat v9). Still 03/04 di-render ulang sesudah v9.
- **Koreksi frame stills (bukan cacat spec):** still 03 awal diambil f240 — ternyata sudah masuk kunci ECU (MS hanya f174–198); frame benar f185. Still 05 awal f380 — ternyata sudah masuk transisi ECU (ECU mulai f373); frame benar f340. Keduanya di-render ulang dengan frame benar di batch v8.

## Yang belum / butuh tahap berikutnya

1. **Voice**: `voice.wav` + `words.json` (Whisper `--language id`) untuk
   `code/factory/episodes/08_napi_terowongan/` → build ulang → timeline nyata. Tanpa ini,
   render penuh gagal di R5/audio (bukan kegagalan naskah/gambar).
2. **Kata "gas"**: trigger render GitHub Actions setelah repo siap (repo disiapkan terpisah;
   render GH TIDAK di-dispatch di tugas ini).

## File

- Spec: `code/factory/episodes/08_napi_terowongan.json`
- Hasil build: `code/src/videos/08_napi_terowongan/` (timeline.ts, stage.ts, takes.ts, set.tsx, look.ts, solids.ts, script.txt)
- Karakter baru: `code/src/engine/chars/charparts.ts` + `code/src/engine/chars_full/charparts.ts` (raka, darma, wulan, joko), `library/characters/characters.json`
- Dunia baru: `code/src/engine/kits/spbu/spbu.tsx` (PenjaraWorld + TunnelInside), `code/src/engine/kits/spbu/spbuData.ts` (penjaraSolids), `code/factory/factory.py` (theme penjara + anchor + gen_set/gen_look/gen_solids)
- Visualisasi: `code/src/videos/08_napi_terowongan/VISUALISASI.md`
