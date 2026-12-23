# Discovery Park · EDUVERSE ONE

Game 3D Unity WebGL (Unity 6000.3.29f1, R16_P0, binaan `DiscoveryPark_R16_CEOFeedback_R4`) untuk portal EDUVERSE ONE (https://eduverse-sekolah.web.app).

Main: https://g-79516261-collab.github.io/eduverse-discovery-park/

## Kenapa dihos di sini
Binaan ini kira-kira 81 MB. Pelan percuma Firebase (Spark) EDUVERSE hanya membenarkan kira-kira 10 GB pemindahan data sebulan untuk seluruh laman. Jika kuota itu habis, seluruh laman ditutup sehingga akhir bulan. Atas keputusan CEO (23 Dis 2026), game ini dihos di GitHub Pages supaya kuota Firebase EDUVERSE tidak terjejas.

## Fungsi
- Eksplorasi solo. Tiada log masuk murid, ranking, multiplayer atau penghantaran markah ke pelayan.
- Kawalan: WASD bergerak, Shift lari, Space lompat, E interaksi, klik kanan + seret untuk kamera. Telefon: pusing ke sisi, kawalan sentuh.
- Pautan "‹ EDUVERSE" kembali ke https://eduverse-sekolah.web.app/.
- Fail `.unityweb` dimampat gzip; loader Unity menyahmampat sendiri (decompression fallback), jadi tiada tetapan pelayan diperlukan.

## Status ujian
Pemuatan di GitHub Pages diuji dengan Chromium (lihat sejarah commit). Prestasi telefon fizikal, semua misi, bunyi dan simpanan antara sesi: BELUM DISAHKAN.

## Kemas kini binaan
Gantikan folder `Build/` dan `index.html` dengan binaan Unity WebGL baharu (kekalkan pautan kembali ke https://eduverse-sekolah.web.app/), kemudian push ke `main`.
