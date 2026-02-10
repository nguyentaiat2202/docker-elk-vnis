# ELK VNIS - Customer ELK Stack (Docker)

ELK Stack (Elasticsearch + Kibana) cho khách hàng VNIS, deploy bằng Docker Compose.

## Yêu cầu

- Ubuntu 20.04+ (hoặc tương đương)
- Docker + Docker Compose
- RAM: tối thiểu 8GB
- Disk: tối thiểu 50GB

## Cấu hình tự động

| Thành phần | Chi tiết |
|---|---|
| Elasticsearch | 7.17.24, single-node, 2GB heap |
| Kibana | 7.17.24, port 5601 |
| ILM Policy | Tự xóa log sau 45 ngày |
| Index Pattern | `waflog-*` |
| Dashboard | VNIS (auto-import) |

## Deploy

```bash
# Cài Docker (nếu chưa có)
curl -fsSL https://get.docker.com | sh

# Deploy
git clone https://github.com/nguyentaiat2202/docker-elk-vnis.git
cd docker-elk-vnis
docker compose up -d
```

Chờ ~1 phút để setup tự động hoàn tất.

## Truy cập

- **Kibana**: `http://<IP>:5601`
- **Elasticsearch**: `http://<IP>:9200`
- **Dashboard**: Kibana > Dashboard > VNIS

## Quản lý

```bash
docker compose ps          # Xem trạng thái
docker compose logs -f     # Xem logs
docker compose down        # Dừng
docker compose down -v     # Dừng và xóa data
docker compose restart     # Khởi động lại
```

## Cấu trúc

```
docker-elk-vnis/
├── docker-compose.yml      # ES + Kibana + auto-setup
├── vnis-dashboard.json     # Dashboard VNIS
└── README.md
```
