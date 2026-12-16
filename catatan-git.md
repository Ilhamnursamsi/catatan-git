# Catatan Lengkap Perintah Git (Standar Industri)

## 1. Persiapan & Koneksi Awal
* `git init` — Mengubah folder biasa di komputer menjadi repositori Git.
* `git clone <url>` — Mengunduh salinan repositori dari GitHub ke komputer.
* `git remote add origin <url>` — Menyambungkan folder lokal ke repositori kosong di GitHub.
* `git remote -v` — Mengecek alamat URL repositori GitHub (`fetch` dan `push`) yang terhubung.
* `git branch -M main` — Mengubah nama cabang utama lokal menjadi `main`.

## 2. Cek & Pantau Perubahan (Inspection)
* `git status` — Mengecek kondisi file (baru dibuat, diedit, atau siap di-*commit*).
* `git diff` — Melihat detail baris kode yang berubah sebelum melakukan `git add`.
* `git log --oneline` — Melihat daftar riwayat *commit* terdahulu secara ringkas beserta kode ID-nya.

## 3. Simpan & Kirim Kode (Alur Kerja Harian)
* `git add .` — Memasukkan semua perubahan file ke daftar siap simpan (*staging*).
* `git commit -m "pesan"` — Menyimpan perubahan ke riwayat lokal dengan catatan pesan.
* `git push -u origin <cabang>` — Mengirim cabang ke GitHub **pertama kali** sekaligus menguncinya sebagai pasangan *default*.
* `git push` — Mengirim perubahan terbaru ke GitHub (setelah pernah memakai `-u`).
* `git fetch` — Mengecek dan mengunduh info pembaruan terbaru dari GitHub tanpa mencampurkannya ke file lokal.
* `git pull` — Mengambil sekaligus menggabungkan pembaruan terbaru dari GitHub ke file komputer.

## 4. Cabang (Branching & Merging)
* `git branch` — Melihat daftar semua cabang di proyek (tanda `*` menunjukkan cabang aktif).
* `git switch -c <nama>` / `git checkout -b <nama>` — Membuat cabang baru sekaligus langsung pindah ke dalamnya.
* `git switch <nama>` / `git checkout <nama>` — Berpindah ke cabang lain yang sudah ada.
* `git merge <nama>` — Menggabungkan isi cabang lain ke dalam cabang yang sedang aktif sekarang.
* `git branch -d <nama>` — Menghapus cabang lokal yang sudah selesai digabungkan.
* `git push origin --delete <nama>` — Menghapus cabang di website GitHub.

## 5. Simpan Sementara & Penyelamat (Stash & Undo)
* `git stash` — Simpan draf perubahan sementara.
* `git stash pop` — Ambil kembali draf tersimpan.
* `git restore <file>` / `git checkout -- <file>` — Batalkan editan sebelum `add`.
* `git restore --staged <file>` — Keluarkan file dari `add`.
* `git reset --soft HEAD~1` — Batalkan `commit` terakhir (lokal).
* `git revert <id-commit>` — Batalkan `commit` yang sudah di-`push`.

## 6. Penanda Versi (Release)
* `git tag <nama-versi>` — Memberi label versi rilis permanen pada *commit* tertentu (contoh: `git tag v1.0.0`).
