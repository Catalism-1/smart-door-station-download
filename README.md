# Smart Door Station — APK Download

APK Android untuk internal testing aplikasi Smart Door Station.

> **Versi terbaru: v0.1.3 — Internal Testing**

## Download

Unduh APK terbaru melalui halaman **Releases** di repository ini.

## Fitur

* Server Online: Vercel + Aiven MySQL
* Server Lokal: backend laptop melalui WiFi atau hotspot
* Mode Demo tanpa backend
* Kontrol buka dan tutup pintu
* Kunci darurat dan reset sensor
* Mode otomatis dan manual
* Monitoring status pintu, NFC reader, koneksi IoT, dan LCD
* Riwayat akses RFID/NFC

## Setup Server Online

1. Instal APK.
2. Buka aplikasi.
3. Masuk ke **Pengaturan Koneksi**.
4. Pilih **Server Online**.
5. Masukkan:

```text
https://smart-door-station.vercel.app/api/
```

6. Tekan **Test Koneksi**, lalu simpan.

## Riwayat Rilis

### v0.1.3 — Internal Testing

Rilis internal untuk pengujian integrasi Android, backend, dan ESP8266 RFID.

* Perbaikan koneksi **Server Lokal** dan **Server Online**.
* Perbaikan kontrol pintu: Buka, Tutup, Kunci Darurat, Reset Sensor, serta Mode Manual dan Otomatis.
* Integrasi backend dengan database untuk status pintu dan access logs.
* Firmware ESP8266 terintegrasi: RFID RC522, LCD I2C, servo kunci pintu, buzzer, dan kontrol dari aplikasi melalui backend.
* Perbaikan sinkronisasi status pintu antara aplikasi dan perangkat ESP8266.

Catatan pengujian:

* Untuk internal testing dan simulasi rangkaian IoT.
* Fitur pendaftaran kartu RFID masih dalam tahap verifikasi lanjutan.

## Catatan

Rilis ini untuk internal testing dan simulasi rangkaian IoT. Jangan gunakan untuk mengontrol pintu atau sistem keamanan nyata.
