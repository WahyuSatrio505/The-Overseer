<img width="1920" height="934" alt="Screenshot from 2026-02-24 10-38-05" src="https://github.com/user-attachments/assets/0ef1b42d-b281-4491-9e8e-8620f4323a5c" /># 🛡️ The Overseer — Infrastructure Sentinel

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

   <img width="1920" height="934" alt="Screenshot from 2026-02-24 10-33-24" src="https://github.com/user-attachments/assets/ee6e7782-f6f0-4b4f-8ef9-53461f330bec" />
<img width="1920" height="934" alt="Screenshot from 2026-02-24 10-38-05" src="https://github.com/user-attachments/assets/57c17475-dfe8-4e30-9662-b56129b30456" />

<img width="1920" height="964" alt="Screenshot from 2026-02-24 11-25-52" src="https://github.com/user-attachments/assets/4d79bee8-fb8f-485f-a8da-0c6478ac1262" />

<img width="1920" height="1011" alt="Screenshot from 2026-02-24 11-30-47" src="https://github.com/user-attachments/assets/b566f10f-b133-4b03-8733-dcdb9193ef86" />

<img width="1920" height="1011" alt="Screenshot from 2026-02-24 11-50-59" src="https://github.com/user-attachments/assets/2615730e-8e4a-47e3-81bc-65c39a050cee" />

