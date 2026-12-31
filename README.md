# Tugas Akhir Sistem Operasi: Model Bahasa sebagai Beban Kerja

Penulis: Muhammad Nur Fadhli (NIM 260203017)

Repositori ini berisi percobaan untuk menjelaskan apa yang dilakukan sistem operasi saat model bahasa kecil (`qwen2.5:0.5b` lewat Ollama) berjalan di dalam container Docker.

Yang dikerjakan:

- **Bagian A:** memori dan batas sumber daya (page fault, swap, OOM, cgroups)
- **Bagian B:** thread dan penjadwalan CPU (context switch, pembatasan CPU, proses pesaing)

Bagian C (opsional, pagar untuk AI agent) tidak dikerjakan.

## Isi repositori

| Berkas | Fungsi |
|---|---|
| `ukur.py` | Alat ukur dari dosen. Mengirim pertanyaan yang sama 3 kali dan mencatat nilai tengah ke `hasil.csv`. |
| `fungsi.sh` | Fungsi `jalankan` untuk membuat container `so-ollama` yang baru, dengan opsi tambahan. |
| `hasil.csv` | Data mentah semua percobaan. Juga memuat baris dari Tugas 13 dan 14 (`dasar`, `muat-hangat`, `muat-dingin`, `aman`). |
| `catatan.md` | Percobaan yang gagal, tidak selesai, atau punya anomali, yang tidak tercatat di `hasil.csv`. |
| `prediksi.md` | Prediksi yang ditulis sebelum mengukur. |
| `spesifikasi.txt` | Spesifikasi komputer uji. |

Kolom `hasil.csv`: `label, ulangan, threads, muat_detik, token, token_per_detik, pgfault, pgmajfault, context_switch, memori_mb`.

## Spesifikasi komputer uji

- CPU: AMD Ryzen 3 2200U with Radeon Vega Mobile Gfx
- CPU logis (`nproc`): 4
- RAM: 5,2 GiB (yang terlihat di WSL2)
- Sistem: Ubuntu di WSL2 (Windows)
- Docker: 29.10.2
- Ollama: image `ollama/ollama:0.40.22`, model `qwen2.5:0.5b` (397 MB)

Angka kecepatan dan titik runtuh akan berbeda di komputer lain. Yang seharusnya sama adalah polanya.

## Prasyarat

- WSL2 dengan Ubuntu (atau Linux biasa)
- Docker (Docker Desktop dengan integrasi WSL aktif, atau Docker Engine)
- Python 3 tanpa pustaka tambahan
- Ruang disk sekitar 7 GB, RAM 8 GB disarankan

## Menjalankan ulang

Semua perintah dijalankan di terminal Ubuntu, di folder repositori ini.

### 1. Persiapan (sekali saja)

```bash
git clone https://github.com/Fadhlihub-18/So-260203017.git
cd So-260203017
docker pull ollama/ollama:0.40.22
docker run -d --name so-ollama -p 127.0.0.1:11434:11434 \
  -v so-ollama:/root/.ollama ollama/ollama:0.40.22
docker exec so-ollama ollama pull qwen2.5:0.5b
docker rm -f so-ollama
source fungsi.sh
```

Setiap membuka terminal baru, jalankan `source fungsi.sh` lagi di folder ini. Setiap percobaan memakai container baru lewat `jalankan`.

### 2. Kondisi dasar

```bash
jalankan
python3 ukur.py --label dasar
```

### 3. Bagian A: memori

Dengan swap (batas swap = batas memori + 1 GB):

```bash
jalankan --memory 2g --memory-swap 3g
python3 ukur.py --label mem-2g

jalankan --memory 1g --memory-swap 2g
python3 ukur.py --label mem-1g

jalankan --memory 700m --memory-swap 1700m
python3 ukur.py --label mem-700m

jalankan --memory 500m --memory-swap 1500m
python3 ukur.py --label mem-500m

jalankan --memory 400m --memory-swap 1400m
python3 ukur.py --label mem-400m

jalankan --memory 300m --memory-swap 1300m
python3 ukur.py --label mem-300m --ulang 1 --batas-waktu 60
```

Tanpa swap (ulangi untuk `500m`, `400m`, dan `300m`):

```bash
jalankan --memory 500m --memory-swap 500m
python3 ukur.py --label noswap-500m --ulang 1 --batas-waktu 60
docker inspect so-ollama --format 'OOM={{.State.OOMKilled}} status={{.State.Status}}'
docker logs so-ollama 2>&1 | grep -i killed | head -3
```

### 4. Bagian B: thread dan CPU

Semua CPU (`jalankan` cukup sekali):

```bash
jalankan
python3 ukur.py --label thread-1 --threads 1
python3 ukur.py --label thread-2 --threads 2
python3 ukur.py --label thread-4 --threads 4
python3 ukur.py --label thread-8 --threads 8
```

Dibatasi dua CPU:

```bash
jalankan --cpuset-cpus 0,1
python3 ukur.py --label core2-thread-1 --threads 1
python3 ukur.py --label core2-thread-2 --threads 2
python3 ukur.py --label core2-thread-4 --threads 4 --token 10 --batas-waktu 90
```

Dengan proses pesaing (ulangi dari `jalankan` untuk tiap jumlah thread; pesaing berhenti sendiri setelah 200 detik):

```bash
jalankan --cpuset-cpus 0,1
docker exec -d so-ollama sh -c 'timeout 200 sh -c "while :; do :; done" & timeout 200 sh -c "while :; do :; done"'
python3 ukur.py --label pesaing-thread-1 --threads 1 --token 40
```

## Hasil utama

| Percobaan | Hasil |
|---|---|
| Dasar | 15,6 token per detik, `pgmajfault` 0 |
| Memori 400 MB, dengan swap | 15,9 token per detik, `pgmajfault` 429 |
| Memori 300 MB, dengan swap | tidak selesai dalam 60 detik |
| 500 / 400 / 300 MB, tanpa swap | `OOM=true` (300 MB: container berhenti) |
| 4 thread di 4 CPU | 16,7 token per detik |
| 8 thread di 4 CPU | tidak selesai dalam 180 detik |
| 1 / 2 / 4 thread di 2 CPU | 13,8 / 20,2 / 0,4 token per detik |
| Dua CPU dengan pesaing, 1 thread | 5,8 token per detik |
| Dua CPU dengan pesaing, 2 thread | 2,2 token per detik |

Angka lengkap ada di `hasil.csv`. Analisis ada di laporan.

## Catatan penting

- Percobaan yang melewati batas waktu adalah **hasil**, bukan kegagalan. Catat di `catatan.md`, lalu jalankan `jalankan ...` lagi sebelum percobaan berikutnya, karena model masih sibuk.
- Selisih kecepatan di bawah sekitar 20 persen dianggap derau, kecuali berulang secara konsisten.
- Tutup aplikasi berat dan pasang pengisi daya sebelum mengukur.
- Thread yang lebih banyak daripada CPU bisa sangat lambat, sebab itu percobaan 4 thread di 2 CPU hanya meminta 10 token.
- Nilai `context_switch` negatif pernah muncul sekali (`pesaing-thread-2`, ulangan 2), kemungkinan karena proses model restart di antara dua pembacaan. Percobaan diulang (`pesaing-thread-2-ulang`) dan data aslinya dibiarkan di `hasil.csv`.

## Pembersihan

Lakukan hanya setelah semua percobaan dan pengumpulan selesai:

```bash
docker rm -f so-ollama
docker volume rm so-ollama so-ollama-aman
docker image rm so-sibuk ollama/ollama:0.40.22
```
