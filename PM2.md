# 🚀 Dokumentasi Penginstalan dan Penggunaan PM2 untuk Aplikasi Nuxt.js

1. Prasyarat
Pastikan prasyarat berikut sudah terpenuhi di server Anda (misalnya, VPS):
Node.js dan npm/yarn: Sudah terinstal. Nuxt.js memerlukan lingkungan Node.js.
Aplikasi Nuxt.js: Aplikasi Anda sudah siap untuk di-deploy dan telah di-build untuk mode production (Server-Side Rendering/SSR).
2. Instalasi PM2
PM2 harus diinstal secara global agar dapat digunakan sebagai perintah sistem.
Bash
    ## Menggunakan npm
    ```bash
      sudonpm install -g pm2
    ```

    ## ATAU menggunakan yarn
    ```
    yarn global add pm2
    ```

    Setelah instalasi, verifikasi dengan menjalankan:
    ```Bash
    pm2 --version
    ```

3. Build Aplikasi Nuxt.js
Sebelum menjalankan aplikasi di mode production dengan PM2, Anda harus melakukan build terlebih dahulu.
Arahkan ke direktori proyek Nuxt.js Anda dan jalankan perintah build:
    ```Bash
    cd /path/to/your/nuxt-project
    npm run build
    ```
    # ATAU
    ```
    yarn build
    ```

    Perintah ini akan menghasilkan output yang siap disajikan, biasanya di direktori .output (untuk Nuxt 3 dengan Nitro) atau .nuxt dan dist (untuk Nuxt 2).

  4. Konfigurasi PM2 (Ecosystem File)
  Disarankan untuk menggunakan Ecosystem File untuk mengelola aplikasi Nuxt.js dengan PM2. Ini memungkinkan Anda menentukan konfigurasi seperti nama aplikasi, mode eksekusi, jumlah instance, dan variabel lingkungan.
  
      Buat file bernama ecosystem.config.js di root proyek Nuxt.js Anda:

      ## Di root proyek Nuxt.js Anda
      ```Bash
      touch ecosystem.config.js
      ```

      Isi file ecosystem.config.js sesuai dengan versi Nuxt Anda:

      ### 📝 Konfigurasi untuk Nuxt 3 (dengan Nitro)
      Gunakan file entry point yang dihasilkan oleh Nitro, yaitu ./.output/server/index.mjs.
      ```bash
      JavaScript
      module.exports = {
        apps: [
          {
            name: 'nuxt-training-agent', // Nama yang akan muncul di daftar PM2
            exec_mode: 'cluster',         // Aktifkan mode Cluster (untuk load balancing/High Availability)
            instances: 'max',             // Jalankan sebanyak mungkin instance sesuai core CPU
            script: './.output/server/index.mjs', // Lokasi entry point setelah build
            port: 3000,                   // Port aplikasi Nuxt (jika diperlukan)
            env: {
              NODE_ENV: 'production',
              # Tambahkan variabel lingkungan spesifik training agent Anda di sini
              # Contoh:
              # AGENT_MODEL: 'gpt-4',
            },
            // Untuk membatasi memori agar aplikasi di-restart jika melampaui batas
            max_memory_restart: '300M',
          },
        ],
      };
      ```

      ### 📝 Konfigurasi untuk Nuxt 2
      Gunakan script Nuxt bawaan untuk memulai server production, yaitu nuxt start atau menunjuk langsung ke entry point lama.
      ```bash
      JavaScript
      module.exports = {
        apps: [
          {
            name: 'nuxt-example',
            exec_mode: 'cluster',
            instances: 'max',
            script: 'npm',      // Gunakan npm
            args: 'start',      // Jalankan script 'start' di package.json
            port: 3000,
            env: {
              NODE_ENV: 'production',
              # Tambahkan variabel lingkungan spesifik training agent Anda di sini
            },
            max_memory_restart: '300M',
          },
        ],
      };
      ```

      Catatan: Pastikan di package.json Anda memiliki script "start": "nuxt start".

  5. Menjalankan Aplikasi dengan PM2
  Setelah konfigurasi selesai, jalankan aplikasi menggunakan PM2 dari direktori root proyek:
      ```Bash
        pm2 start ecosystem.config.js
      ```

      PM2 akan membaca file konfigurasi dan memulai aplikasi Anda, memanfaatkan mode cluster untuk performa dan ketahanan.

6. Perintah-Perintah Dasar PM2
Gunakan perintah-perintah ini untuk mengelola aplikasi Anda:
Perintah
Deskripsi
    ```Bash
    pm2 ls atau pm2 list
    ```
    Menampilkan daftar semua proses yang dikelola PM2.
    ```Bash
    pm2 status
    ```
    Sama seperti pm2 ls.
    ```Bash
    pm2 show <name>
    ```
    Menampilkan detail konfigurasi dan status proses. Ganti <name> dengan nama aplikasi di ecosystem.config.js (misalnya, nuxt-training-agent).
    ```Bash
    pm2 logs <name>
    ```
    Menampilkan logs aplikasi secara real-time. Tambahkan -f untuk follow.
    ```Bash
    pm2 reload <name>
    ```
    Melakukan reload aplikasi tanpa downtime (zero-downtime reload).
    ```Bash
    pm2 restart <name>
    ```
    Melakukan restart penuh pada aplikasi.
    ```Bash
    pm2 stop <name>
    ```
    Menghentikan proses aplikasi (aplikasi tidak berjalan, tetapi tetap dalam daftar PM2).
    ```Bash
    pm2 delete <name>
    ```
    Menghentikan dan menghapus proses aplikasi dari daftar PM2.
    ```Bash
    pm2 save
    ```
    Penting! Menyimpan daftar proses yang sedang berjalan. Aplikasi akan otomatis dimulai ulang saat server reboot.
    ```Bash
    pm2 startup
    ```
    Menghasilkan perintah untuk mengaktifkan PM2 secara otomatis saat sistem boot (melalui systemd atau init.d). Ikuti petunjuk yang ditampilkan.


7. Pengaturan Startup Otomatis
    Untuk memastikan aplikasi Nuxt.js Anda tetap berjalan setelah server reboot, Anda harus menyiapkan PM2 startup script:
    Jalankan perintah startup (PM2 akan mendeteksi sistem operasi Anda):
    ```Bash
    pm2 startup
    ```

    Ikuti instruksi yang ditampilkan (biasanya Anda akan diminta menjalankan perintah sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u <user> --hp /home/<user>).
    
    Simpan daftar proses yang sedang aktif agar PM2 tahu proses mana yang harus dijalankan saat startup:
    ```Bash
    pm2 save
    ```

