# Final-Project-Technology-Development

# Ketentuan FP
- FP dikerjakan secara **Individu**
- FP dikumpulkan di github classroom sebelum tanggal 27 Februari 2026, 23:59 WIB
- Diperbolehkan menggunakan AI asal harus bijak dan dapat dipertanggungjawabkan
- Demo FP akan dilaksanakan secara **offline** pada hari yang ditentukan
- Diperbolehkan menambah fitur-fitur diluar ketentuan FP GCS (Nilai tambah)
  
# Web-Based Ground Control Station (GCS)

## 1. Sistem Pemantauan
Sistem harus memiliki panel utama yang menampilkan data penerbangan.

Data yang ditampilkan:
- Altitude
- Current Waypoint
- Groundspeed
- Airspeed
- Distance to Waypoint
- Yaw

> Nilai Plus: Implementasi pembaruan data secara real-time (bisa menggunakan websocket | flask-socketio )
> [Example](https://www.geeksforgeeks.org/python/flask-web-sockets/).

## 2. Sistem Pengaturan Parameter
Sistem dapat mengatur nilai semua parameter (semua parameter dalam `Full Parameter List`)
- Membaca semua parameter
- Mengedit semua parameter
- Gunakan pagination karena data yang sangat banyak

## 3. Sistem Tuning
Sistem dapat mengatur(membaca & mengedit) parameter dalam `Basic Tuning`
Minimal terdiri dari:

| Name | Key |
|------|-----|
| Period | NAVL1_PERIOD |
| Dumping | NAVL1_DAMPING |
| Bang Max | ROLL_LIMIT_DEG |
| Pitch Max | PTCH_LIM_MAX_DEG |
| Pitch Min | PTCH_LIM_MIN_DEG |


## 4. Generate Mission
Sistem dapat menggenerate mission dengan menginputkan jarak relative dari home point untuk melakukan full mission berbentuk poligon, minimal ada pilihan generate 3, 4, 5, 6, 7 , atau 8 waypoint yang berbentuk sebuah bidang datar. jarak landing dari wp terakhir sejauh 150 meter.
Example:

- Persegi

<img width="625" height="593" alt="mission-ex" src="https://github.com/user-attachments/assets/17feeaf2-4eb5-4471-b834-36c3f56260c4" />

## 5. UI Friendly
Dalam membuat ui dapat menggunakan framework atau html,css, js biasa

## 6. Pengaturan Mode Penerbangan
Sistem menyediakan kontrol untuk mengubah mode penerbangan wahana secara instan.
- Pilihan Mode Wajib: STABILIZE, MANUAL, AUTO, dan GUIDED.
- Sistem harus membaca mode wahana saat ini dan menampilkannya di UI.

## 7. Switch Status
- Sistem memiliki mekanisme pemicu untuk melakukan perintah ARM dan DISARM.
- Status Armed atau Disarmed harus selalu terlihat jelas di layar utama.

## 8. Log
Log dalam terminal dapat dilihat melalui website

log yang ditampilakan terdiri dari semua event diatas (log sistem pemantauan, log sistem pengaturan parameter, log sistem tuning, log generate mission, log pengaturan mode penerbangan, log switch status, log log)
