# rio-ai

Backup statis undangan "The Wedding of Rio & Ai" dari https://wekita.co/rio-ai/
dibuat 27 Desember 2026 atas izin Rio & Ai, untuk jaga-jaga bila layanan asal
menghapus data atau mengalami gangguan.

Isi folder ini adalah akar situsnya: `index.html` + folder `assets/`
(foto, musik, CSS, JavaScript, dan font sudah lokal, tidak bergantung ke
server wekita.co untuk tampil).

Nama tamu bisa diganti lewat parameter URL, contoh:
`index.html?to=Nama+Tamu`

## Cara hosting

- GitHub Pages: buat repo bernama `rio-ai`, unggah isi folder ini ke akar
  repo, aktifkan Pages dari branch utama. Alamatnya menjadi
  `https://<username>.github.io/rio-ai/`.
- STB/server sendiri: salin isi folder ini ke folder web server
  (mis. `/var/www/rio-ai/`) dan arahkan web server (nginx/Caddy/Apache)
  ke folder tersebut. Tidak butuh PHP/database.

## Batasan backup statis

- Tampilan undangan, foto, musik, hitung mundur, dan nama tamu `?to=`
  berfungsi penuh secara statis.
- 17 ucapan lama dibekukan apa adanya di `index.html` sebagai
  kenang-kenangan. Tanggal posting aslinya tersimpan pada tiap ucapan,
  dan label seperti "6 bulan, 3 minggu lalu" dihitung ulang di browser
  setiap halaman dibuka, jadi umurnya terus bertambah dengan benar
  walaupun server wekita.co sudah mati. Ucapan baru sesudah backup ini
  memang tidak dikejar/ditambahkan.
- Formulir kirim RSVP/ucapan masih menunjuk ke server wekita.co dan
  hanya berfungsi selama layanan asal hidup; itu bukan bagian dari
  arsip kenang-kenangan statis ini.
- Tautan eksternal (Google Maps lokasi, WhatsApp) tetap menunjuk keluar
  seperti aslinya.
