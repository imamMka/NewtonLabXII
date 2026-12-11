# Newton Lab — Simulasi Hukum III Newton

Website statis (HTML, CSS, JavaScript) untuk pembelajaran Hukum III Newton. Tidak menggunakan framework, package, database, atau proses build. File utama adalah `index.html`.

## Deploy ke Netlify

**Cara paling mudah — Netlify Drop**
1. Ekstrak `newton-lab-deploy.zip`.
2. Buka https://app.netlify.com/drop.
3. Seret folder `newton-lab-deploy` ke area upload.
4. Netlify akan menerbitkan website dan memberikan URL publik.

File `netlify.toml` sudah mengatur folder publik ke direktori proyek (`.`).

## Deploy ke Vercel

**Melalui GitHub**
1. Buat repository GitHub baru.
2. Unggah seluruh isi folder proyek ini ke root repository (pastikan `index.html` berada di root).
3. Buka https://vercel.com/new lalu impor repository tersebut.
4. Pilih Framework Preset **Other**. Karena ini website statis, kosongkan Build Command dan gunakan Output Directory `.` bila diminta.
5. Klik **Deploy**.

**Melalui Vercel CLI**
1. Buka terminal di folder proyek ini.
2. Jalankan `npx vercel --prod`.
3. Ikuti instruksi login dan deployment dari CLI.

File `vercel.json` menyertakan header keamanan dasar. Tidak ada environment variable yang perlu diatur.

## Menjalankan secara lokal

Buka `index.html` langsung di browser modern seperti Chrome, Edge, Firefox, atau Safari.

## Isi dan fitur

- Simulasi dua kereta yang saling mendorong.
- Kontrol massa benda A dan B serta besar gaya interaksi.
- Visualisasi gaya aksi dan reaksi yang sama besar dan berlawanan arah.
- Perhitungan percepatan dengan rumus `a = F/m`.
- Kontrol mulai, jeda, ulangi, dan kuis interaktif.

Model simulasi ideal: lintasan tanpa gesekan; gaya interaksi bekerja selama 1,2 detik.
