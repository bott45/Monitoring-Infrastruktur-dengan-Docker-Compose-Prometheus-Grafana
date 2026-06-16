# Monitoring Infrastruktur dengan Docker Compose, Prometheus, dan Grafana

## Tujuan

Membangun sistem monitoring infrastruktur menggunakan Docker Compose, Prometheus, Grafana, Node Exporter, dan cAdvisor.

## Komponen

* Prometheus: Mengumpulkan dan menyimpan metrics.
* Grafana: Visualisasi metrics.
* Node Exporter: Menyediakan metrics CPU, RAM, dan Disk.
* cAdvisor: Menyediakan metrics container Docker.

## Langkah

1. Menjalankan stack menggunakan Docker Compose.
2. Mengonfigurasi Prometheus untuk melakukan scraping metrics.
3. Menghubungkan Grafana dengan Prometheus.
4. Membuat dashboard menggunakan query PromQL.

## Arsitektur

Node Exporter / cAdvisor
↓
Prometheus
↓
Grafana

## Query PromQL yang Digunakan

CPU:
rate(node_cpu_seconds_total[5m])

Memory:
node_memory_MemAvailable_bytes

Disk:
node_filesystem_size_bytes

## Hasil

Prometheus berhasil melakukan scraping metrics dan Grafana berhasil menampilkan dashboard monitoring.

