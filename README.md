# Panduan Docker Compose - Peminjaman Ruangan

## Prasyarat

- Docker & Docker Compose sudah terinstall
- Port 3000, 5000, 5432 tersedia

Verifikasi: `docker --version && docker-compose --version`

## Menempatkan Repository

`docker-compose.yml` memakai path relatif `../backend` dan `../frontend`, jadi struktur folder harus seperti ini:

```
peminjaman-ruangan/
├── infrastructure/
│   └── docker-compose.yml
├── backend/
└── frontend/
```

Contoh setup:

```bash
mkdir peminjaman-ruangan
cd peminjaman-ruangan
git clone https://github.com/RenoAji/2026-peminjaman-ruangan-infrastructure.git infrastructure
git clone https://github.com/RenoAji/2026-peminjaman-ruangan-backend.git backend
git clone https://github.com/RenoAji/2026-peminjaman-ruangan-frontend.git frontend
```

## Quick Start

```bash
cd infrastructure
docker-compose up --build
```

Tunggu hingga muncul: `Application started. Press Ctrl+C to shut down.`

## Akses Aplikasi

| Service  | URL                   |
| -------- | --------------------- |
| Frontend | http://localhost:3000 |
| Backend  | http://localhost:5000 |
| Database | localhost:5432        |

## Perintah Dasar

```bash
docker-compose ps                    # Lihat status
docker-compose logs -f backend       # Lihat logs real-time
docker-compose down                  # Hentikan services
docker-compose down -v               # Hentikan & hapus data
docker-compose restart               # Restart services
```

## Testing

```bash
# Test Backend
curl http://localhost:5000

# Test Database
docker-compose exec postgres psql -U postgres -d peminjaman_ruangan -c "SELECT 1;"
```

## Troubleshooting

### Port sudah digunakan

Ubah port di `docker-compose.yml`:

```yaml
backend:
  ports:
    - "5001:80" # Ubah dari 5000 ke 5001
```

### Container error

```bash
docker-compose down -v
docker-compose up --build
```

### Backend tidak connect ke database

Pastikan connection string di `docker-compose.yml` benar.
Sesuaikan dengan konfigurasi dan credentials database Anda:

```yaml
ConnectionStrings__DefaultConnection=Host=postgres;Port=5432;Database=peminjaman_ruangan;Username=postgres;Password=postgres
```

### Frontend tidak akses backend

Backend diakses melalui:

- Dalam container: `http://backend:80`
- Dari host: `http://localhost:5000`

**Services**: PostgreSQL 16 | ASP.NET Core | Frontend | Network: app-network
