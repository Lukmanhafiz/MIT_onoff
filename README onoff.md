# 💡 ESP32 Lamp Control via MIT App Inventor & Node-RED

Proyek ini adalah sistem kontrol lampu berbasis **ESP32**, **Node-RED**, dan **MIT App Inventor**.  
Aplikasi Android buatan MIT App Inventor dapat menghidupkan dan mematikan lampu secara **real-time** melalui jaringan lokal menggunakan **HTTP & WebSocket**.

---

## 🧩 Fitur Utama

- ✅ Kontrol **ON/OFF lampu** dari aplikasi Android  
- 🔁 Komunikasi dua arah menggunakan **Node-RED WebSocket**  
- 🌐 Komunikasi berbasis **HTTP POST** dari MIT App  
- ⚙️ ESP32 menerima dan mengeksekusi perintah dari Node-RED  
- 📱 Aplikasi Android (file `.aia`) dapat dimodifikasi sesuai kebutuhan  

---

## 🏗️ Struktur Proyek

```
📦 kontrol-lampu-mit
├── onoffMIT_.ino         ← Kode utama untuk ESP32
├── mitonoff.json         ← Flow Node-RED
├── kontrol_switch.aia    ← File project MIT App Inventor
└── README.md             ← Dokumentasi proyek
```

---

## ⚙️ Perangkat yang Digunakan

| Komponen | Fungsi |
|-----------|--------|
| 🧠 ESP32 DevKit | Mikrokontroler utama |
| 💡 LED / Lampu | Beban yang dikontrol |
| 🔌 Node-RED | Server komunikasi dan dashboard |
| 📱 MIT App Inventor | Aplikasi kontrol lampu Android |

---

## 🔧 Instalasi

### 1️⃣ Upload kode ke ESP32
1. Buka file `onoffMIT_.ino` di **Arduino IDE**.  
2. Pastikan board yang dipilih adalah **ESP32 Dev Module**.  
3. Ubah kredensial WiFi sesuai jaringan kamu:
   ```cpp
   const char* ssid = "NOC";
   const char* password = "noc2023!";
   ```
4. Upload ke ESP32.

---

### 2️⃣ Import flow ke Node-RED
1. Buka Node-RED Editor di browser:  
   👉 `http://<ip-node-red>:1880`
2. Klik **menu > Import > pilih file `mitonoff.json`**
3. Klik **Deploy** untuk menyimpan.
4. Node `http in` diatur di path `/mitapp`, dan WebSocket di `/luk`.

---

### 3️⃣ Import project ke MIT App Inventor
1. Buka [MIT App Inventor](https://appinventor.mit.edu/).  
2. Pilih **Import project (.aia) from my computer**.  
3. Pilih file `kontrol_switch.aia`.  
4. Sesuaikan alamat URL di blok MIT App agar sesuai dengan IP Node-RED kamu:
   ```
   http://<ip-node-red>:1880/mitapp
   ```

---

## 🧠 Penjelasan Flow Node-RED (`mitonoff.json`)

Flow ini memiliki tiga bagian utama:

| Node | Fungsi |
|------|---------|
| `HTTP In /mitapp` | Menerima data dari aplikasi MIT App |
| `Function - Kirim ke ESP32` | Memformat data ke bentuk pesan WebSocket |
| `WebSocket Out` | Mengirim perintah ke ESP32 (misalnya ON/OFF) |

---

## 📱 MIT App Inventor

Aplikasi memiliki dua tombol:
- 🔘 **ON** → mengirim `{ "ON": "" }` ke Node-RED  
- 🔘 **OFF** → mengirim `{ "OFF": "" }` ke Node-RED  

Pesan ini akan diteruskan ke ESP32 melalui WebSocket untuk mengontrol lampu.

---

## 🧾 Contoh Alur Komunikasi

```
MIT App  →  Node-RED (HTTP POST)
Node-RED →  ESP32 (WebSocket)
ESP32    →  Relay/Lampu
```

---

## 🖼️ Tampilan MIT App Inventor (kontrol_switch.aia)

```
+---------------------------+
|   Lamp Control            |
| [ON]        [OFF]         |
| Status: Connected          |
+---------------------------+
```

---

## 📜 Lisensi

Proyek ini bersifat **Open Source (MIT License)**.  
Silakan digunakan, dimodifikasi, dan dikembangkan untuk keperluan pembelajaran maupun proyek IoT.

---

## 👤 Author

**Lukman Hafiz**  
📧 lukman@example.com  
💻 GitHub: [@lukmanhafiz](https://github.com/lukmanhafiz)
