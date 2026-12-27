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
- Fitur yang butuh server asal (kirim RSVP/ucapan/komentar ke database
  wekita.co) tidak ikut ter-backup; formulirnya masih menunjuk ke
  `wekita.co/wp-admin/admin-ajax.php`, jadi hanya berfungsi selama
  layanan asal hidup. Ucapan yang sudah tampil di halaman ikut tersimpan
  apa adanya di `index.html`.
- Tautan eksternal (Google Maps lokasi, WhatsApp) tetap menunjuk keluar
  seperti aslinya.
