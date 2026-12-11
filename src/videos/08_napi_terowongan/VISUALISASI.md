# VISUALISASI — 08_napi_terowongan (10 shot, look mixed, penjara + bank)

Palet: abu-abu penjara #8a8d94 / #4a4d68 (dominan) + cokelat tanah terowongan #735e54 +
emas brankas #c68f52 (aksen) + navy #1f2049. tod indoor (shot 1–8) → day (shot 9) → golden (shot 10).
Set: PenjaraWorld — Blok C (sel 24 + sel 23, jeruji, ranjang susun, lubang lantai),
terowongan (ruang tanah gelap, cahaya emas di ujung), bank (pintu brankas emas raksasa,
meja teller, karung uang), gerbang (pos + meja + kotak makan siang pink), jalan luar.
Kostum: Raka — overalls oranye #e8662a + kacamata hitam, rambut slick jambul (tanpa topi);
Darma — suit navy gelap #1e4a6e + cap navy + kumis + lencana emas; Wulan — suit teal #2f6f73
+ dasi merah; Joko — overalls krem #f2e3c0 + oranye.
Kamera signature: ECU terowongan/uang + walk koridor + pull-out pengungkapan (push 0,93).
**Pementasan (pelajaran stills 07):** tokoh utama TIDAK berdiri di belakang jeruji/meja
saat close-up — Raka/Darma/Wulan selalu di sisi terbuka (pintu sel terbuka / depan meja)
di shot close; jeruji hanya membingkai dari samping atau di FS. Joko di shot 5 berdiri
di sisi pintu terbuka (bukan di balik jeruji) supaya CU "Selamat!" bersih.
**Pintu sel (v8):** panel pintu di `PenjaraWorld` diputar edge-on (`r=[0, 0, 0]`, berengsel
di ujung timur jeruji x −9,9, menjorok ke koridor z 3,4..4,4) — rotasi lama 1,1 menutupi
wajah Raka (shot 5) dan Joko (shot 7); gates tidak menangkap karena panel BUKAN solid.
**Fakta kit:** `props` factory hanya jangkar kamera, TIDAK dirender sebagai benda — sekop/
karung uang tidak punya wujud 3D; sekop ditunjukkan lewat callout overlay "SEKOP"
(shot 1 + shot 8), karung uang lewat callout "KARUNG UANG" (shot 5) + karung set di brankas
(shot 3), uang lewat counter "Rp2 MILIAR" (shot 3).

| Shot | Narasi | Tempat | Tokoh, aksi, ekspresi | Kamera | Prop / efek / grafik |
|---|---|---|---|---|---|
| 1 hook | "Raka menggali terowongan *delapan belas meter* dari selnya, tapi bukan menuju *kebebasan*." | Sel 24, malam (indoor), lubang lantai + gundukan tanah | Raka menggali di lubang lantai (push, tired, tatap lantai); Joko tidak ada di shot ini (hindari jeruji di hook) | WS sel → CU Raka di kata "tapi" (arc, push 1,05) — WS ganti FS (v6): FS subjek-tunggal setara CU, callout "SEKOP" (0,64–2,44 dtk) menutupi mata saat CU | Lubang hitam + gundukan tanah di lantai; papan "BLOK C · SEL 24"; callout "SEKOP" di kata "menggali"; whoosh + tick |
| 2 tokoh | "Terowongan itu tembus ke *brankas* bank di seberang jalan." | Terowongan tanah (ruang gelap, indoor), cahaya emas di ujung | Raka berjalan merangkak ke arah cahaya emas (walk, smirk) | MS Raka (walk) → ECU cahaya emas di kata "tembus" | ECU di cakram lampu emas ujung terowongan (v7: jangkar "sekop" lama hanya lantai cokelat kosong — blur tanpa wujud); counter "18 METER" di kata "tembus"; pop |
| 3 korban | "Wulan, teller bank, menghitung *dua miliar rupiah* di brankas itu." | Bank, brankas emas (indoor) | Wulan menghitung sambil menunjuk karung uang (point, neutral); karung uang di meja + lantai | MS Wulan → ECU papan "$" emas di kata "miliar" (jangkar karung di atas meja; dari sudut ECU yang terbaca papan $ + counter — karung lantai terlihat di latar MS) | Pintu brankas emas raksasa di belakang; papan "BANK"; counter "Rp2 MILIAR" di kata "dua"; pop |
| 4 bukti | "Tapi Raka tetap terkunci di penjara, dan uang itu tak bisa *dibelanjakan*." | Sel 24 (indoor) | Raka berpikir, tangan di dagu (think, worried); Joko diam di ranjang (idle, neutral) | MS Raka, tenang (push 1,04) | Ranjang susun + kasur; jeruji di tepi kiri frame saja; tick |
| 5 penyelidik | "Raka merangkak pulang membawa *karung uang*, dan Joko hanya menatapnya. *Selamat!* Kau napi pertama yang membobol masuk." | Sel 24, pintu terbuka (indoor) | Raka menunjukkan karung (present, grin); Joko menatap lalu bicara (talk, surprised) | MS berdua → CU Joko di kata "selamat" (arc) | Callout "KARUNG UANG" di kata "karung"; pop di "karung", ding di "selamat" |
| 6 penyelidik | "Tiap malam, Darma berpatroli di koridor, tapi selalu melewatkan *sel dua puluh empat*." | Koridor blok C (indoor) | Darma berjalan patroli (walk, neutral); Raka menggali di latar sel (push, tired) | WS koridor [darma] → CU Darma di kata "melewatkan" (WS ganti FS, v6 — FS tunggal setara CU; Raka tetap terlihat di latar sel) | Petunjuk adil: Darma lewat tanpa memeriksa sel 24 (terlihat SEBELUM jawaban shot 8); chip "SEL 24" di kata "sel"; whoosh |
| 7 penyelidik | "Suatu pagi, Darma menggeledah seluruh blok. Ia membalik kasur Raka, dan tidak ada apa-apa. *Bersih!*" | Sel 24 + koridor (indoor) | Darma menggeledah (point, angry); Raka menunduk (slump, worried); Joko diam (idle, neutral) | FS [darma, raka, joko] → CU Darma di kata "membalik" | Kick + hit di kata "Bersih!"; kasur terbalik (kasur lantai); whoosh |
| 8 penyebab | "Ternyata, Darma sendiri yang memberi Raka *sekop* itu." | Sel 24, pintu terbuka (indoor) | Darma menyerahkan sekop (present, smirk); Raka terkejut menerima (idle→eureka, surprised) | MS berdua (pull-out 0,93, pengungkapan) → CU Raka di kata "sekop" | Transisi flash + kick di kata "Ternyata"; callout "SEKOP" di kata "ternyata" (v5: dipindah dari "sekop" supaya tidak menutupi wajah CU Raka; v8: pos mid→tc karena mid menutupi papan "BLOK C · SEL 24" di MS lebar); hit |
| 9 penjelasan | "Tiap pagi, uang itu keluar lewat *kotak makan siang* para sipir." | Gerbang utama (day) | Darma berjalan membawa kotak (walk, smirk); kotak makan siang pink di meja | WS gerbang [darma] → MS Darma di kata "kotak" (WS ganti FS, v6) | Meja + kotak makan siang pink (set); papan "GERBANG UTAMA"; callout "KOTAK MAKAN SIANG" di kata "kotak" (v8: pos mid→low karena mid menutupi wajah Darma di MS ketat); pop |
| 10 callback | "*Setengah* untuk mereka, *setengah* untuk Raka, saat ia *bebas* nanti." | Jalan luar, golden (senja hangat) | Raka melambai (wave, happy, tatap kamera); Darma melambai (wave, smirk) | FS berdua (push 1,03) | tod golden; counter "50 : 50" di kata "setengah" (pertama); ding di kata "bebas"; penutup memantulkan hook: terowongan bukan ke kebebasan, tapi Raka bebas juga akhirnya |

Catatan visual:
- Petunjuk adil pada penonton: Darma melewatkan sel 24 (shot 6) → penggeledahan bersih
  (shot 7) → jawaban: Darma memberi sekop (shot 8). Tidak ada jawaban tanpa petunjuk.
- Yang TIDAK terlihat (sengaja): isi karung uang dari dekat (hanya karung set + counter);
  wajah ibu/siapa pun di luar penjara; sekop sebagai benda 3D (hanya callout + aksi).
- Benda kunci: sekop — satu-satunya benda yang disebut 2× (hook + penyebab), selalu
  dengan callout kuning "SEKOP".
- Angka di layar = narasi: 18 METER (shot 2), Rp2 MILIAR (shot 3), SEL 24 (papan set +
  chip shot 6), 50 : 50 (shot 10).
- Stills/preview: render lokal 540p DRAFT di `out/08_napi_terowongan/`; render final
  1080×1920 hanya via GitHub Actions (perintah L, bila ada kata "gas").
