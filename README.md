# 🛡️ The Overseer — Infrastructure Sentinel

Sistem pemantauan infrastruktur otomatis berbasis **Golang** yang dirancang untuk memantau stabilitas layanan (uptime) dan latensi secara real-time. Proyek ini mengintegrasikan **Prometheus** sebagai database deret waktu (time-series) dan **Grafana** sebagai pusat visualisasi data melalui arsitektur kontainer **Docker**.

## 🚀 Fitur Utama
- **Real-time Uptime Tracking**: Mendeteksi status HTTP 200 OK vs Error setiap 10 detik.
- **Latency Monitoring**: Mengukur waktu respons server dalam milidetik (ms).
- **Containerized Architecture**: Seluruh infrastruktur (Prometheus & Grafana) berjalan di atas Docker untuk isolasi yang bersih.
- **Automated Metrics Exposure**: Agen Golang yang mengekspos metrik secara otomatis untuk ditarik oleh Prometheus.

## 🛠️ Tech Stack
- **Language**: Go (Golang)
- **Monitoring**: Prometheus
- **Visualization**: Grafana
- **Containerization**: Docker & Docker Compose
- **Target Monitor**: `eucalyptus.my.id`

## 🏗️ Arsitektur Sistem
1. **The Probe (Golang)**: Melakukan ping ke target dan mengekspos data pada port `:8080/metrics`.
2. **Prometheus**: Menarik data (scraping) dari The Probe secara berkala.
3. **Grafana**: Menampilkan data dari Prometheus ke dalam dashboard visual yang interaktif.

## 🚦 Cara Menjalankan
1. Pastikan Docker sudah terpasang.
2. Jalankan infrastruktur:
   ```bash
   docker-compose up -d
