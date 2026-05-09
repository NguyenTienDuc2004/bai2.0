
# Bài Tập 2 - Web Quản Lý Tiệm Cầm Đồ

**Môn:** Phát triển ứng dụng với mã nguồn mở (TEE0421)  
**Lớp:** 58KTPM  
**Sinh viên:** Nguyễn Tiến Đức  
**MSSV:** K225480106081  
**Link demo:** https://django.nguyentienduc04.io.vn  
**Deadline:** 23h59 ngày 09/05/2026

---

## Phần 1 - Thiết kế Cơ Sở Dữ Liệu

### Sơ đồ CSDL (vẽ tay)
<img width="2554" height="1954" alt="image" src="https://github.com/user-attachments/assets/32f7324f-cf0b-4bce-8822-8e69af9a37be" />


### Mô tả các bảng

#### Bảng `KhachHang`
| Trường | Kiểu | Mô tả |
|--------|------|-------|
| id | INT (PK) | Mã khách hàng |
| ho_ten | VARCHAR(100) | Họ tên |
| so_dien_thoai | VARCHAR(15) | Số điện thoại |
| dia_chi | TEXT | Địa chỉ |
| cccd | VARCHAR(20) | Căn cước công dân |

#### Bảng `TaiSan`
| Trường | Kiểu | Mô tả |
|--------|------|-------|
| id | INT (PK) | Mã tài sản |
| ten_tai_san | VARCHAR(200) | Tên tài sản |
| mo_ta | TEXT | Mô tả chi tiết |
| trang_thai | VARCHAR(20) | Đang cầm / Đã chuộc / Quá hạn |
| gia_tri_dinh_gia | FLOAT | Giá trị định giá (VNĐ) |

#### Bảng `NhanVien`
| Trường | Kiểu | Mô tả |
|--------|------|-------|
| id | INT (PK) | Mã nhân viên |
| ho_ten | VARCHAR(100) | Họ tên |
| chuc_vu | VARCHAR(50) | Chức vụ |
| so_dien_thoai | VARCHAR(15) | Số điện thoại |

#### Bảng `HopDongCamDo`
| Trường | Kiểu | Mô tả |
|--------|------|-------|
| id | INT (PK) | Mã hợp đồng |
| khach_hang_id | INT (FK) | Khóa ngoại → KhachHang |
| tai_san_id | INT (FK) | Khóa ngoại → TaiSan |
| nhan_vien_id | INT (FK) | Khóa ngoại → NhanVien |
| ngay_cam | DATE | Ngày cầm đồ |
| ngay_dao_han | DATE | Ngày đáo hạn |
| so_tien_cho_vay | FLOAT | Số tiền cho vay |
| lai_suat | FLOAT | Lãi suất %/tháng |
| trang_thai | VARCHAR(20) | Đang vay / Đã trả / Quá hạn |

#### Bảng `LichSuThanhToan`
| Trường | Kiểu | Mô tả |
|--------|------|-------|
| id | INT (PK) | Mã thanh toán |
| hop_dong_id | INT (FK) | Khóa ngoại → HopDongCamDo |
| ngay_thanh_toan | DATE | Ngày thanh toán |
| so_tien | FLOAT | Số tiền thanh toán |
| ghi_chu | TEXT | Ghi chú |

### Quan hệ giữa các bảng
- `KhachHang` 1 — n `HopDongCamDo`
- `TaiSan` 1 — n `HopDongCamDo`
- `NhanVien` 1 — n `HopDongCamDo`
- `HopDongCamDo` 1 — n `LichSuThanhToan`

---
```
tiem_cam_do/
│
├── docker-compose.yml
│
└── django_app/
    │
    ├── Dockerfile
    ├── requirements.txt
    ├── manage.py
    │
    ├── camdo/
    │   ├── __init__.py        ← import pymysql
    │   ├── settings.py        ← cấu hình MariaDB
    │   └── urls.py
    │
    └── core/
        ├── models.py          ← 5 bảng CSDL
        ├── views.py           ← trang home
        ├── admin.py           ← trang quản trị
        └── templates/
            └── core/
                └── home.html  ← template Jinja2
```
## Phần 2 - Docker với 3 Service

### Cấu trúc thư mục dự án
```
tiem_cam_do/
│
├── docker-compose.yml
│
└── django_app/
    │
    ├── Dockerfile
    ├── requirements.txt
    ├── manage.py
    │
    ├── camdo/
    │   ├── __init__.py
    │   ├── settings.py
    │   └── urls.py
    │
    └── core/
        ├── models.py
        ├── views.py
        ├── admin.py
        └── templates/
            └── core/
                └── home.html
```tml  ← template Jinja2

### Service 1 - MariaDB
```yaml
db:
  image: mariadb:10.11
  environment:
    MYSQL_ROOT_PASSWORD: root123
    MYSQL_DATABASE: tiem_cam_do
    MYSQL_USER: django_user
    MYSQL_PASSWORD: django123
  ports:
    - "3307:3306"
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/5d86c5b0-bede-4ad7-b836-d0b0c1f6e222" />

### Service 2 - phpMyAdmin
```yaml
phpmyadmin:
  image: phpmyadmin:latest
  environment:
    PMA_HOST: db
    PMA_USER: django_user
    PMA_PASSWORD: django123
  ports:
    - "8081:80"
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/2f9b78e5-e556-4a0a-bffb-89781b5ed6be" />

<img width="1907" height="1072" alt="image" src="https://github.com/user-attachments/assets/b9c77aa6-54e3-41d1-acbc-605fb85b4117" />
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/3c67c4d1-2260-4ec2-8b5b-f456483f9c56" />

### Service 3 - Django
```yaml
web:
  build: ./django_app
  volumes:
    - ./django_app:/app    ← mount để chỉnh sửa code trực tiếp
  ports:
    - "8000:8000"
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/6d1bfead-a661-4147-a8c2-986d4b3cf23e" />
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/942c59be-f5ad-4c2b-9beb-e27084c7a296" />

### Dockerfile
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/76275931-1461-4c83-88f5-19fa8e272e7a" />

### Kết nối Django với MariaDB (settings.py)
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'tiem_cam_do',
        'USER': 'django_user',
        'PASSWORD': 'django123',
        'HOST': 'db',
        'PORT': '3306',
    }
}
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/00a056fb-9c29-4873-a18a-f37165499590" />

### Models (models.py)
```python
class HopDongCamDo(models.Model):
    khach_hang = models.ForeignKey(KhachHang, on_delete=models.PROTECT)
    tai_san = models.ForeignKey(TaiSan, on_delete=models.PROTECT)
    nhan_vien = models.ForeignKey(NhanVien, on_delete=models.PROTECT)
    ngay_cam = models.DateField()
    ngay_dao_han = models.DateField()
    so_tien_cho_vay = models.FloatField()
    lai_suat = models.FloatField(default=3.0)
    trang_thai = models.CharField(max_length=20, choices=TRANG_THAI)
```
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/c881505a-399d-4001-bbf8-4029bd2fd792" />
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/5f97b0c0-719c-4197-a4a8-beab0dd82ecc" />

### View trang home (views.py)
```python
def home_page(request):
    hom_nay = timezone.now().date()
    con_no_den_han = HopDongCamDo.objects.filter(
        ngay_dao_han__lte=hom_nay,
        trang_thai='dang_vay'
    ).select_related('khach_hang', 'tai_san')
    return render(request, 'core/home.html', {
        'con_no_den_han': con_no_den_han,
        'hom_nay': hom_nay,
    })
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ea22bff4-db83-423d-93e5-af24cae477fb" />

---

## Kết Quả Thực Hiện

### Bước 1 - Khởi động Docker
```bash
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```
3 container Running (camdo_db, camdo_web, camdo_pma)
<img width="1478" height="593" alt="image" src="https://github.com/user-attachments/assets/638fc159-7569-40d4-a35b-5ce4fa01ac13" />
Kết quả docker compose exec web python manage.py migrate với tất cả OK
<img width="1480" height="758" alt="image" src="https://github.com/user-attachments/assets/1d0cc15f-e3ef-4c44-92ad-dda777f31903" />


### Bước 2 - Trang Admin Django
**URL:** https://django.nguyentienduc04.io.vn/admin
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/8ed51e43-9aa5-42cc-846c-865e2512aacd" />


Tính năng:
- Thêm/sửa/xóa Khách hàng
- Thêm/sửa/xóa Tài sản
- Thêm/sửa/xóa Hợp đồng cầm đồ
- Khóa ngoại hiển thị dạng text (tên khách hàng, tên tài sản)
- Tìm kiếm và lọc dữ liệu

### Bước 3 - phpMyAdmin
**URL:** http://172.23.54.118:8081

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/75f0a844-cefc-4bf4-bf46-3e4b049c1c75" />


### Bước 4 - Trang Home (con nợ đến hạn)
**URL:** https://django.nguyentienduc04.io.vn

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/617faba8-4163-4e0f-a834-1c1436459fc4" />


### Bước 5 - Cloudflare Tunnel
```bash
cloudflared tunnel run 0bedcbed-c24d-4961-a371-10fe1fde90a4
```

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/f54c5349-7def-4949-bd2f-450ba61524bb" />


**Sub-domain:** https://django.nguyentienduc04.io.vn

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/a67c0495-8dea-444a-ba20-e3b108cf4f3c" />
*

---

## Công Nghệ Sử Dụng
| Công nghệ | Phiên bản | Mục đích |
|-----------|-----------|----------|
| Ubuntu | 24.04 LTS | Hệ điều hành |
| Docker | latest | Container |
| Docker Compose | latest | Quản lý service |
| MariaDB | 10.11 | Cơ sở dữ liệu |
| phpMyAdmin | latest | Quản lý CSDL |
| Python | 3.11 | Ngôn ngữ lập trình |
| Django | 4.2 | Web framework |
| PyMySQL | 1.1.0 | Driver kết nối DB |
| Cloudflare Tunnel | 2026.3.0 | Public lên internet |
---

## Kết Luận

Qua bài tập này, em đã thực hiện được:

- Thiết kế CSDL cho hệ thống quản lý tiệm cầm đồ gồm 5 bảng với các quan hệ khóa ngoại
- Triển khai Docker với 3 service: MariaDB, phpMyAdmin, Django chạy đồng thời
- Kết nối Django với MariaDB thông qua PyMySQL
- Tạo migration để tạo bảng tự động trong CSDL
- Trang Admin cho phép thêm/sửa/xóa dữ liệu, khóa ngoại hiển thị dạng text
- Template Jinja2 hiển thị danh sách con nợ đến hạn chưa trả tiền
- Cloudflare Tunnel public ứng dụng lên internet qua domain `django.nguyentienduc04.io.vn`

Bài tập giúp em hiểu rõ hơn về cách triển khai ứng dụng web thực tế sử dụng Docker, Django và các công nghệ mã nguồn mở.
