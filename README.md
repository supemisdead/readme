
----------

# 🌱 Aplikasi Penyiram Tanaman Otomatis Berbasis ESP32

## 📌 Deskripsi Proyek

Proyek ini merupakan sistem penyiram tanaman otomatis menggunakan **ESP32** yang bekerja berdasarkan nilai kelembaban tanah dari sensor. Ketika tanah terdeteksi kering, sistem akan mengaktifkan pompa air secara otomatis untuk menyiram tanaman.

Sistem ini bertujuan untuk:

-   Menghemat air
    
-   Membantu perawatan tanaman tanpa penyiraman manual
    
-   Cocok untuk kebun kecil, pot tanaman, atau green house mini
    

----------

## ⚙️ Komponen yang Digunakan

-   ESP32
    
-   Sensor Kelembaban Tanah (Soil Moisture Sensor)
    
-   Relay Module
    
-   Pompa Air DC
    
-   Selang air
    
-   Kabel jumper
    
-   Breadboard (opsional)
    
-   Power supply
    

----------

## 🧠 Cara Kerja Sistem

1.  Sensor membaca kelembaban tanah.
    
2.  ESP32 memproses data sensor.
    
3.  Jika tanah kering (di bawah batas tertentu):
    
    -   Relay aktif
        
    -   Pompa air menyala
        
4.  Jika tanah sudah lembab:
    
    -   Pompa mati otomatis
        

----------

## 🔌 Diagram Blok

```
[Sensor Kelembaban]
          ↓
       [ESP32]
          ↓
       [Relay]
          ↓
     [Pompa Air]

```

----------

## 🧾 Flowchart Sistem

```
Mulai
  ↓
Baca Sensor
  ↓
Apakah Tanah Kering?
  ↓          ↓
 Ya          Tidak
  ↓            ↓
 Pompa ON    Pompa OFF
  ↓
Ulangi

```

----------

## 💻 Contoh Program Arduino (ESP32)

```cpp
#define sensorPin 34
#define relayPin  26

void setup() {
  Serial.begin(115200);
  pinMode(relayPin, OUTPUT);
  digitalWrite(relayPin, HIGH); // Pompa mati awal
}

void loop() {
  int sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);

  if (sensorValue > 3000) { // Tanah kering
    digitalWrite(relayPin, LOW); // Pompa ON
  } else {
    digitalWrite(relayPin, HIGH); // Pompa OFF
  }

  delay(2000);
}

```

----------

## 🛠️ Instalasi & Penggunaan

1.  Rangkai komponen sesuai skema.
    
2.  Upload program ke ESP32 menggunakan Arduino IDE.
    
3.  Hubungkan pompa ke relay.
    
4.  Letakkan sensor ke dalam tanah.
    
5.  Sistem akan menyiram otomatis saat tanah kering.
    

----------

## 📈 Pengembangan Selanjutnya

-   Tambah LCD/OLED untuk menampilkan data
    
-   Kontrol via aplikasi Android
    
-   Monitoring via WiFi (IoT)
    
-   Tambah sensor suhu dan kelembaban udara
    
-   Sistem notifikasi
    

----------

## 📚 Kesimpulan

Sistem ini membantu menyiram tanaman secara otomatis berdasarkan kondisi tanah, sehingga efisien dan praktis digunakan untuk perawatan tanaman sehari-hari.

----------

Kalau mau, aku bisa buatkan juga:  
✅ Versi **lebih formal (laporan sekolah)**  
✅ Versi **README GitHub profesional**  
✅ Versi dengan **IoT (Blynk / Firebase / MQTT)**  
✅ Versi pakai **flowchart gambar**  
✅ Versi pakai **bahasa Inggris**

Tinggal bilang mau versi yang mana 😄
