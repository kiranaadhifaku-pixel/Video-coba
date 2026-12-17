# Setahun, Dua Versi Kiki

Video animasi vertikal berdurasi 59 detik tentang kekuatan menabung kecil yang rutin, dengan tokoh Kiki, gadis kecil gemoy berusia 9 tahun.

![Format](https://img.shields.io/badge/format-9%3A16-blue)
![Durasi](https://img.shields.io/badge/durasi-59%20detik-orange)
![Bahasa](https://img.shields.io/badge/narasi-Bahasa%20Indonesia-red)
![Gaya](https://img.shields.io/badge/gaya-stickman%20minimalis-lightgrey)

## Ringkasan Konsep

Kiki mendapat uang jajan Rp 5.000 per hari, lalu tiba-tiba terbelah menjadi dua versi:

| Versi | Kebiasaan | Hasil setelah setahun |
|-------|-----------|-----------------------|
| **Kiki Rajin** (tema hangat kuning/oranye) | Menabung Rp 2.000 per hari | Tabungan Rp 730.000 (2.000 x 365 hari), berangkat liburan akhir tahun ke Jatim Park, Kota Batu |
| **Kiki Nanti** (tema dingin biru keabu-abuan) | Jajan terus dan bilang "nabungnya besok aja" | Dompet kosong, hanya bisa menonton dari jendela |

**Pesan utama:** bukan soal uang yang banyak, tapi soal rutin. Kelewat sehari tidak apa-apa, asal jangan dua hari berturut-turut.

## Target Audiens

- Anak-anak usia 7-12 tahun yang mulai belajar mengelola uang jajan
- Orang tua yang ingin mengenalkan kebiasaan menabung dengan cara menyenangkan
- Penonton Shorts, Reels, dan TikTok yang menyukai konten edukasi ringan dan lucu

## Spesifikasi Teknis

| Item | Detail |
|------|--------|
| Format | Vertikal 9:16, 1080x1920 |
| Frame rate | 30 fps |
| Codec | H.264, audio AAC |
| Durasi | Tepat 59 detik |
| Narasi | Bahasa Indonesia, santai dan ceria, tempo sekitar 2 kata per detik |
| Gaya visual | Stickman minimalis bergaya coretan tangan, layar terbagi dua (atas = Rajin, bawah = Nanti) |
| Audio | Narasi text-to-speech, efek suara hasil sintesis kode, musik latar minimalis |

## Aturan Produksi

- **Tidak memakai model video atau generator gambar AI** (Sora, Veo, Runway, Kling, Pika, Midjourney, dan sejenisnya).
- Semua visual dibuat sebagai gambar diam berbasis motion graphics (vektor/canvas).
- Karakter dan objek digerakkan lewat kode (keyframe, easing, rig sendi, squash and stretch).
- Frame dirender sendiri, lalu digabung menjadi MP4 dengan ffmpeg.
- Tidak menjiplak logo atau foto asli Jatim Park. Gerbang dan wahana digambar sendiri dengan tulisan teks "JATIM PARK" saja.
- Harga tiket tidak disebut di narasi. Angka Rp 730.000 hanya berfungsi sebagai "uang liburan" Kiki.

## Struktur Repositori

```
.
├── README.md        # Ringkasan proyek (file ini)
├── script.md        # Naskah dan arahan visual per scene
└── metadata.json    # Judul, deskripsi, dan tag untuk publikasi
```

## Dokumen Terkait

- [Naskah dan arahan visual](script.md)
- [Metadata publikasi](metadata.json)
