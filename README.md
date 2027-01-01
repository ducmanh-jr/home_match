<div align="center">

<img src="frontend/public/logo.png" alt="HomeMatch Logo" width="84" />

# HomeMatch — Hệ thống quản lý và hỗ trợ cho thuê nhà ở

Nền tảng kết nối trực tiếp người thuê và chủ nhà, tích hợp tìm kiếm bản đồ PostGIS, chat realtime SignalR, hợp đồng điện tử OTP, thanh toán VNPay và trợ lý ước lượng khoảng giá thuê bằng học máy (`[P10, P50, P90]`).

**Trải nghiệm trực tuyến:** [https://homematch2005.id.vn/](https://homematch2005.id.vn/)

[![CI](https://github.com/ducmanh-jr/home_match/actions/workflows/ci.yml/badge.svg)](https://github.com/ducmanh-jr/home_match/actions/workflows/ci.yml)
[![CD](https://github.com/ducmanh-jr/home_match/actions/workflows/cd.yml/badge.svg)](https://github.com/ducmanh-jr/home_match/actions/workflows/cd.yml)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Next.js 15.1](https://img.shields.io/badge/Next.js-15.1-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![PostgreSQL 16 + PostGIS 3.4](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS%203.4-336791?logo=postgresql&logoColor=white)](https://postgis.net/)
[![LightGBM + FastAPI](https://img.shields.io/badge/LightGBM-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

[Live Demo](https://homematch2005.id.vn/) · [Tổng quan](#1-ý-tưởng--thông-tin-đồ-án) · [Kiến trúc](#2-kiến-trúc--công-nghệ) · [Mô hình AI](#3-mô-hình-học-máy-ước-lượng-khoảng-giá-thuê) · [Giao diện](#4-giao-diện-tiêu-biểu) · [Khởi chạy](#5-cấu-trúc--khởi-chạy) · [Kiểm thử & CI/CD](#6-kiểm-thử-cicd--tài-liệu)

</div>

---

## 1. Ý tưởng & Thông tin đồ án

Thị trường phòng trọ và căn hộ mini tại Hà Nội, TP.HCM thường phân mảnh ở khâu tìm kiếm, thiếu công cụ quản lý sau khi chốt thuê và khó đánh giá mặt bằng giá khu vực. **HomeMatch** giải quyết trọn vòng đời thuê nhà trên một nền tảng thống nhất cho cả ba nhóm người dùng:

- **Người thuê:** tìm và lọc phòng theo bán kính tọa độ trên bản đồ (PostGIS + Leaflet), so sánh tối đa 3 phòng, xem khoảng giá tham khảo `[P10, P50, P90]` từ trợ lý AI, đặt lịch xem phòng, nhắn tin realtime, ký hợp đồng điện tử OTP và thanh toán hóa đơn qua VNPay.
- **Chủ nhà:** quản lý tòa nhà, phòng, tiện ích và biểu giá điện nước; đăng tin kiểm duyệt; xác nhận lịch xem; soạn hợp đồng PDF, quản lý sổ tiền cọc; chốt chỉ số điện nước, phát hành hóa đơn và theo dõi báo cáo dòng tiền, tuổi nợ.
- **Quản trị viên:** kiểm duyệt tin đăng, quản lý tài khoản người dùng, xử lý báo cáo vi phạm và quản trị danh mục hệ thống.

**Đồ án học phần Học máy nâng cao** — Khoa Công nghệ Thông tin, Trường Đại học Xây dựng Hà Nội · GVHD: **ThS. Nguyễn Đình Quý** · Lớp: 68CS3.

| Thành viên | MSSV | Phụ trách Web App & Hạ tầng | Phụ trách Mô hình Học máy |
| :--- | :---: | :--- | :--- |
| Nguyễn Huy Hoàng | 0208368 | Nhắn tin (`Messaging`), đặt lịch xem (`Viewings`), thông báo (`Notifications`) | Huấn luyện, hiệu chỉnh mô hình và đánh giá (MAE, MdAPE, Coverage) |
| Nguyễn Đức Mạnh | 0210668 | Quản trị (`Admin`), hóa đơn & thanh toán (`Billing`), Docker & CI/CD | Thu thập dữ liệu, tiền xử lý, chuẩn hóa địa lý và hỗ trợ hiệu chỉnh |
| Nguyễn Tất Mạnh | 0210768 | Hợp đồng điện tử (`Leasing`), xác thực (`Identity`), phối hợp `Billing` | Phân tích khám phá dữ liệu (EDA) và trích xuất đặc trưng |
| Dương Tiến Hùng | 0208668 | Quản lý nhà/phòng (`Properties`), tin đăng & tìm kiếm (`Listings`) | Đóng gói dịch vụ suy luận FastAPI, Docker và tích hợp hệ thống |

---

## 2. Kiến trúc & Công nghệ

Backend được tổ chức theo kiến trúc **Modular Monolith** kết hợp **Clean Architecture** (`.NET 10`), tách riêng dịch vụ suy luận **AI Price Service** (`Python / FastAPI`) giao tiếp nội bộ qua HTTP kèm header `X-Internal-Key`.

```mermaid
flowchart LR
    U["Người dùng · Browser / Mobile"] -->|"HTTPS / WSS"| CF["Cloudflare · DNS & Full Strict SSL"]
    CF -->|"TLS 1.2 / 1.3"| NGX["Nginx Reverse Proxy · Port 80 / 443"]
    NGX -->|"/"| FE["Next.js 15 · Port 3000"]
    NGX -->|"/api/* · /hubs/*"| BE["HomeMatch.Api · .NET 10 · Port 5000"]
    FE -.->|"SSR Internal"| BE
    BE -->|"EF Core 10 · 8 Schema"| DB[("PostgreSQL 16 + PostGIS 3.4")]
    BE -->|"HTTP :8000 · X-Internal-Key"| AI["FastAPI Price Service · LightGBM"]
    BE -->|"S3 API"| R2["Cloudflare R2 · Ảnh / PDF HĐ"]
    BE -->|"Redirect / IPN · HMAC-SHA512"| VNP["VNPay Sandbox"]
    BE -->|"SMTP STARTTLS"| MAIL["Gmail SMTP · OTP & Xác thực"]
```

| Thành phần | Công nghệ sử dụng |
| :--- | :--- |
| **Frontend** | Next.js 15.1 (App Router, standalone), React 19, TypeScript 5.7, Tailwind CSS 3.4, Leaflet 1.9 |
| **Backend** | ASP.NET Core .NET 10, Minimal APIs, EF Core 10, Identity, JWT Bearer, SignalR, FluentValidation |
| **Database & Storage** | PostgreSQL 16 + PostGIS 3.4 (`geography(Point, 4326)` + GiST index), Cloudflare R2 (`AWSSDK.S3`) |
| **AI Price Service** | Python 3.11, LightGBM Quantile, BallTree (Spatial KNN), Optuna, SHAP, FastAPI, Uvicorn |
| **Tích hợp & DevOps** | VNPay Sandbox, Gmail SMTP, Docker Compose, Nginx, GitHub Actions (GHCR, Trivy), xUnit, pytest |

### 8 Module Backend độc lập

| Module | Schema DB | Nghiệp vụ cốt lõi |
| :--- | :--- | :--- |
| `Identity` | `identity` | Đăng ký, xác thực email, JWT + Refresh Token Rotation, RBAC, hồ sơ & quản trị tài khoản |
| `Properties` | `properties` | Tòa nhà, phòng cho thuê, tiện ích, địa giới hành chính và biểu giá điện/nước/dịch vụ |
| `Listings` | `listings` | Tin đăng, media R2, kiểm duyệt Admin, tìm kiếm bán kính PostGIS, so sánh & gọi dịch vụ AI |
| `Viewings` | `viewings` | Đặt lịch xem trực tiếp/trực tuyến, kiểm tra trùng khung giờ ở cấp phòng vật lý |
| `Messaging` | `messaging` | Hội thoại theo tin đăng, chat realtime qua SignalR `ChatHub`, bản nháp & khách quan tâm |
| `Leasing` | `leasing` | Hợp đồng thuê, PDF, ký điện tử OTP hai bên, hash SHA-256, bàn giao & sổ tiền cọc |
| `Billing` | `billing` | Chỉ số điện nước, phát hành hóa đơn, tuổi nợ, báo cáo dòng tiền & thanh toán VNPay |
| `Notifications` | `notifications` | Lưu trữ thông báo in-app và đẩy realtime qua SignalR theo tùy chọn người dùng |

- **Cô lập kiến trúc:** mỗi module chia 4 tầng (`Domain -> Application -> Infrastructure -> Presentation`), quản lý `DbContext` và schema riêng, không FK/JOIN xuyên schema; giao tiếp liên module qua `HomeMatch.Shared/Contracts`.
- **An toàn dữ liệu & bảo mật:** mọi cột tiền tệ dùng `BIGINT` (`CHECK >= 0`); phân quyền 2 lớp (vai trò tại Endpoint + quyền sở hữu tại Handler); kiểm tra Magic Bytes cho tệp tải lên; xác thực chữ ký `HMAC-SHA512` và xử lý idempotent cho VNPay IPN.

---

## 3. Mô hình Học máy Ước lượng Khoảng giá thuê

### Bài toán, Dữ liệu & Đặc trưng
Thay vì dự đoán một mức giá đơn lẻ, mô hình ước lượng **khoảng giá chào thuê ba phân vị `[P10, P50, P90]`** (VNĐ/tháng) cho phòng trọ và căn hộ mini tại Hà Nội và TP. Hồ Chí Minh:

- **Dữ liệu (26.041 bản ghi sạch):** tổng hợp từ 3 nguồn `phongtro123` (11.858), `chotot` (9.384) và `thuephongtro` (4.799), gồm Hà Nội (6.979 tin) và TP.HCM (19.062 tin). Dữ liệu đã được lọc trùng giữa các nguồn, loại bỏ ngoại lệ (500.000–50.000.000 VNĐ/tháng; diện tích 10,0–88,0 m² ở phân vị 1%–99%) và chuẩn hóa tọa độ địa lý. Mô hình chỉ áp dụng cho Hà Nội & TP.HCM và học trên **giá chào thuê niêm yết** (không phải giá chốt hợp đồng thực tế), biến đổi mục tiêu bằng `log1p(price)` và đổi ngược bằng `expm1`.
- **Chống rò rỉ dữ liệu:** chia tập bằng `GroupShuffleSplit` theo `building_key` (18.804 Train / 3.925 Validation / 3.312 Test) để tránh các phòng cùng tòa nhà xuất hiện ở cả tập học và tập kiểm thử. Chỉ mục không gian BallTree chỉ được xây dựng trên tập Train; khi tính đặc trưng `knn_median_ppm2` cho chính mẫu Train, hệ thống loại bỏ bản thân mẫu đó và các tin cùng `building_key` (Validation và Test chỉ tra cứu trên Train).
- **38 đặc trưng đầu vào (`feature_schema.json`):**

| Nhóm đặc trưng | SL | Các đặc trưng tiêu biểu |
| :--- | :---: | :--- |
| Cơ bản & phân loại | 11 | `area_sqm`, `floor`, `max_occupants`, `rooms`, `images_count`, `province`, `district`, `ward`, `room_type`, `property_type`, `geo_precision` |
| Vị trí & khoảng cách | 4 | `lat`, `lng`, `dist_to_cbd_km`, `dist_to_nearest_uni_km` |
| Tương tác & tổng hợp | 5 | `log_area`, `area_per_room`, `dist_cbd_x_area`, `n_amenities`, `furnish_score` |
| Tiện ích nhị phân (0/1) | 16 | `am_AIR_CONDITIONER`, `am_PRIVATE_WC`, `am_FURNISHED_FULL`, `am_BALCONY`, `am_ELEVATOR`, `am_KITCHEN`, `am_WASHING_MACHINE`, `am_WIFI`, ... |
| Không gian KNN | 2 | `knn_median_ppm2` (giá/m² trung vị 15 phòng gần nhất), `knn_count_1km` (mật độ tin trong bán kính 1 km) |

### Phương pháp & Kết quả thực nghiệm (artifact `20261101-v1`)
Ba mô hình **LightGBM Quantile Regression** ($\alpha \in \{0.1, 0.5, 0.9\}$) được tinh chỉnh siêu tham số bằng **Optuna** (`3-fold GroupKFold` theo `building_key`) và hiệu chỉnh khoảng dự đoán bằng **Split Conformal Prediction** trên tập Validation (n = 3.925): với độ lệch $s_i = \max(\hat{q}_{0.1}(x_i) - y_i,\; y_i - \hat{q}_{0.9}(x_i))$ trên thang `log1p`, giá trị bù $q_{\text{off}} = 0.0868$ (lấy tại phân vị $\min(1, (n + 1) \cdot 0.83 / n)$) được trừ khỏi cận dưới và cộng vào cận trên. Sau khi đổi ngược qua `expm1`, ba phân vị được **sắp xếp tăng dần** để xử lý giao cắt (đảm bảo P10 ≤ P50 ≤ P90) và làm tròn về bội số 50.000 VNĐ.

- **So sánh trên cùng tập Validation (n = 3.925):** Baseline (trung vị theo cặp `district × room_type`) đạt MdAPE = 23,08% (MAE = 1.680.936 VNĐ); mô hình LightGBM giảm MdAPE xuống **16,11%** (cải thiện 6,97 điểm phần trăm, R² = 0,7415).
- **Đánh giá độc lập trên tập Test (n = 3.312):**

| Chỉ số đánh giá (Test) | Giá trị | Ghi chú |
| :--- | :---: | :--- |
| **MdAPE** | 16,60% | Sai số phần trăm trung vị (các quận tiêu biểu đạt 11,96%–14,08%) |
| **MAE** | 1.474.203 VNĐ | Sai số tuyệt đối trung bình giữa P50 và giá chào thuê |
| **Within ±10% / ±20%** | 33,36% / 57,34% | Tỷ lệ mẫu có P50 lệch không quá 10% / 20% |
| **Coverage [P10, P90]** | 80,43% | Tỷ lệ giá thực tế trên toàn bộ tập Test nằm trong khoảng dự đoán sau hiệu chỉnh Conformal (≥ 80%) |

| Top 20 đặc trưng theo SHAP (`model_p50`) | Biểu đồ Beeswarm tác động lên `P50` |
| :---: | :---: |
| <img src="docs/images/readme/shap-top20.png" alt="SHAP Top 20 đặc trưng" width="96%" /> | <img src="docs/images/readme/shap-beeswarm.png" alt="SHAP Beeswarm" width="96%" /> |

### Tích hợp vào hệ thống
Dịch vụ suy luận đóng gói bằng **FastAPI** (`POST /v1/price-estimate`, xác thực `X-Internal-Key`), được Backend `.NET` gọi qua `GET /api/v1/listings/{id}/price-benchmark` khi người dùng bật trợ lý định giá trên trang chi tiết tin đăng:

<p align="center">
  <img src="docs/images/readme/price-assistant-result.png" alt="Kết quả trợ lý định giá HomeMatch" width="82%" />
</p>

---

## 4. Giao diện tiêu biểu

| Trang chủ | Tìm kiếm & Bản đồ PostGIS (99 ghim) |
| :---: | :---: |
| <img src="docs/images/readme/ui-home.png" alt="Trang chủ HomeMatch" width="100%" /> | <img src="docs/images/readme/ui-listings-map.png" alt="Bản đồ tìm kiếm phòng PostGIS" width="100%" /> |
| **Quản lý hợp đồng điện tử & Tiền cọc** | **Báo cáo tài chính & Phân loại công nợ** |
| <img src="docs/images/readme/ui-leasing-contracts.png" alt="Quản lý hợp đồng thuê" width="100%" /> | <img src="docs/images/readme/ui-landlord-reports.png" alt="Báo cáo tài chính chủ nhà" width="100%" /> |

---

## 5. Cấu trúc & Khởi chạy

```text
HomeMatch/
├── frontend/                  # Next.js 15 App Router, React 19, TypeScript (cổng 3000)
├── backend/                   # .NET 10 Modular Monolith: Api, Shared, 8 Modules, tests (cổng 5000)
├── homematch-price-model/     # Scraper, pipeline dữ liệu, notebooks, artifacts LightGBM & FastAPI (cổng 8000)
├── infrastructure/            # Nginx (HTTP/SSL), script deploy.sh (backup & auto-rollback)
├── .github/workflows/         # CI/CD: ci.yml & cd.yml (GHCR, Trivy, SSH deploy)
├── docs/                      # Tài liệu kiến trúc, API, DB, testing, UI/UX & ai-price-model
├── compose.yaml               # Docker Compose (dev/local) & compose.prod.yaml (production)
└── AGENTS.md                  # Quy chuẩn phát triển & Git
```

**Yêu cầu môi trường:** Docker & Docker Compose (hoặc .NET 10 SDK, Node.js 22+, Python 3.11+ nếu chạy local).

### Khởi chạy nhanh bằng Docker Compose

```bash
cp .env.example .env
docker compose up -d --build
```

| Dịch vụ | Địa chỉ | Ghi chú |
| :--- | :--- | :--- |
| Ứng dụng (qua Nginx) | `http://localhost` | `/` chuyển tới Frontend; `/api/` và `/hubs/` chuyển tới Backend |
| Frontend (Direct) | `http://localhost:3000` | Next.js 15 Standalone |
| Swagger UI / OpenAPI | `http://localhost:5000/swagger` | Kích hoạt ở môi trường `Development` |
| AI Price Service | `http://localhost:8000/docs` | FastAPI Swagger (`GET /health`) |

### Chạy Local Development (mở 3 terminal tại thư mục gốc)

```bash
# Terminal 1 — PostgreSQL + PostGIS & Backend (.NET 10, tự migrate & seed ở Development)
docker compose up -d db
dotnet run --project backend/src/HomeMatch.Api

# Terminal 2 — Frontend (Next.js 15)
cd frontend && npm install && npm run dev

# Terminal 3 — AI Price Service (FastAPI, tùy chọn)
cd homematch-price-model && pip install -r requirements.txt
uvicorn service.app.main:app --port 8000 --reload
```

Tài khoản mẫu tự tạo khi `ASPNETCORE_ENVIRONMENT=Development`: `landlord@homematch.vn` và `tenant@homematch.vn` (mật khẩu `Password123@`) — chỉ dùng cho môi trường phát triển, tuyệt đối không sử dụng trên Production. Tài khoản Admin trên Production cấu hình qua `BootstrapAdmin__Email` và `BootstrapAdmin__Password` (xem mẫu biến môi trường tại [`.env.example`](.env.example)).

---

## 6. Kiểm thử, CI/CD & Tài liệu

```bash
dotnet build backend/HomeMatch.sln && dotnet test backend/HomeMatch.sln
cd frontend && npm run build
cd homematch-price-model && python -m pytest -v
```

| Bộ kiểm thử | Kết quả | Phạm vi |
| :--- | :---: | :--- |
| `HomeMatch.UnitTests` | 309 / 309 Pass | Architecture, Shared và nghiệp vụ 8 module Backend |
| `HomeMatch.IntegrationTests` | 70 / 70 Pass | Xác thực JWT, phân quyền RBAC, API endpoints & bảo mật |
| AI Price Service (`pytest`) | 15 / 15 Pass | Tiền xử lý (`test_clean`), suy luận (`test_predict`), FastAPI (`test_api`) |

- **CI/CD & Production:** [`ci.yml`](.github/workflows/ci.yml) kiểm tra tự động Backend, Frontend, Docker Compose và Docker Build; [`cd.yml`](.github/workflows/cd.yml) build & đẩy image lên GHCR, quét lỗ hổng bằng Trivy và SSH chạy `infrastructure/scripts/deploy.sh` (tự backup PostgreSQL, kiểm tra `/health` và rollback khi lỗi) tại [`https://homematch2005.id.vn`](https://homematch2005.id.vn) sau Cloudflare Full Strict SSL.
- **Tài liệu kỹ thuật:** [`AGENTS.md`](AGENTS.md) · [`Kiến trúc`](docs/architecture/modular-monolith.md) · [`API`](docs/api/api-guidelines.md) · [`Phân quyền`](docs/api/authorization-matrix.md) · [`Cơ sở dữ liệu`](docs/database/schema-design.md) · [`Kiểm thử`](docs/testing/TestReport.md) · [`Docker & CI/CD`](docs/guides/docker-setup.md) · [`Mô hình AI`](docs/ai-price-model/).
- **Quy tắc Git:** không commit trực tiếp lên `main`; làm việc trên nhánh `feature/<module>-<task>`, commit 1 dòng tiếng Việt không dấu, tạo Pull Request review trước khi merge.
