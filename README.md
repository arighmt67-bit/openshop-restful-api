# OpenShop RESTful API on Google Cloud Run

[![CI/CD Cloud Run](https://github.com/arighmt67-bit/openshop-restful-api/actions/workflows/deploy-gcp.yml/badge.svg)](https://github.com/arighmt67-bit/openshop-restful-api/actions/workflows/deploy-gcp.yml)
[![Release](https://img.shields.io/github/v/release/arighmt67-bit/openshop-restful-api?style=flat&color=2ea44f)](https://github.com/arighmt67-bit/openshop-restful-api/releases)
[![Google Cloud Run](https://img.shields.io/badge/GCP-Cloud%20Run-4285F4?logo=google-cloud&logoColor=white)](https://cloud.google.com/run)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Backend RESTful API untuk e-commerce catalog menggunakan Django REST Framework (DRF) yang di-deploy ke **Google Cloud Run (Serverless)** menggunakan pendekatan GitOps modern, Workload Identity Federation (Keyless Auth), dan arsitektur hemat biaya (Free Tier Compliance).

---

## 🏛️ Arsitektur Sistem

```
[ Developer / Git Push ]
         │
         ▼
[ GitHub Actions Runner ]
   ├── Step 1: Flake8 Code Quality & Unit Test Suite
   ├── Step 2: Dockerfile Container Build Validation
   ├── Step 3: Authenticate via GCP Workload Identity Federation (OIDC)
   ├── Step 4: Build & Push OCI Image to Google Artifact Registry
   └── Step 5: Rolling Deployment to Google Cloud Run
         │
         ▼
[ Google Cloud Run (asia-southeast2 Jakarta) ]
   ├── Autoscaling (min: 0, max: 2) -> 100% Rp 0 Free Tier
   ├── In-Memory / SQLite Container Storage
   └── Gunicorn WSGI HTTP Server
```

---

## 🛡️ Standar Rilis & Kualitas (Engineering Standards)

Mengikuti prinsip modern software delivery (Trunk-Based Development & Semantic Versioning):
1. **Keyless Authentication**: Bebas dari risiko kebocoran Service Account Key JSON. Menggunakan **Workload Identity Federation (WIF OIDC)**.
2. **Automated CI/CD**: Setiap commit ke branch `main` atau pembuatan git tag (`v*.*.*`) memicu unit test, container build, dan deploy otomatis.
3. **Strict Zero-Cost Guardrails**:
   * `--min-instances 0`: Container tidur total saat idle (Rp 0).
   * `--max-instances 2`: Menghindari tagihan membengkak akibat traffic spike.
   * `--memory 512Mi`: Ringan dan efisien.
   * `--cpu-throttling`: Hanya hitung CPU saat request HTTP diproses.

---

## 🚀 API Endpoints

| Method | Endpoint | Deskripsi | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/products/` | Mengambil seluruh katalog produk | `200 OK` |
| `POST` | `/products/` | Menambahkan produk baru | `201 Created` |
| `GET` | `/products/<id>/` | Mengambil detail spesifik produk | `200 OK` |
| `PUT` | `/products/<id>/` | Memperbarui informasi produk | `200 OK` |
| `DELETE` | `/products/<id>/` | Menghapus produk dari katalog | `204 No Content` |

---

## 👤 Author & Maintainer

**Ari Rahmat Romadhon**  
*Cloud, DevOps & Security Engineer*  
- GitHub: [@arighmt67-bit](https://github.com/arighmt67-bit)
