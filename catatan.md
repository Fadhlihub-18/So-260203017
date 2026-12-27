mem-300m (swap ada): tidak selesai dalam 60 detik
noswap-500m: OOM=true, status=running (llama-server dibunuh SIGKILL, proses utama Ollama tetap hidup)
noswap-400m: OOM=true, status=running (sama dengan 500m)
noswap-300m: OOM=true, status=exited (seluruh container mati)
thread-8 (4 CPU, tanpa pesaing): tidak selesai dalam 180 detik
core2-thread-4 (2 CPU, 4 thread, 10 token): selesai tetapi sangat lambat, 0,4 token per detik, context_switch 14.290
pesaing-thread-1: 5,9 / 5,8 / 5,7 token per detik (konsisten)
pesaing-thread-2: ulangan 1 = 1,9; ulangan 2 = 0,7 (context_switch negatif, kemungkinan runner restart, dianggap artefak); ulangan 3 = 16,3 (menyimpang, penyebab belum pasti, dugaan: pesaing sudah berhenti atau runner dimuat ulang)
pesaing-thread-2-ulang: 1,7 / 2,2 / 2,6 token per detik, context_switch 8.895 sampai 12.724, memori stabil 1.443 MB. Mengonfirmasi percobaan pertama: ulangan 3 yang 16,3 adalah artefak.
