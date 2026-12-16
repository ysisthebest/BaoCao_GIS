# Bản đồ GIS Tương tác: Phân tích Tài nguyên Vườn Quốc gia, Hệ thống Sông ngòi & Lượng mưa – Nguy cơ Ngập lụt Việt Nam

Dự án thực hành môn **Hệ thống thông tin không gian (GIS)** trên nền tảng **Python, Jupyter Notebook, GeoPandas, Rasterio, Matplotlib & Folium (Leaflet.js)**.

Toàn bộ **4 bộ biểu đồ/bản đồ phân tích GIS** và **Bản đồ Web GIS tương tác đa lớp** đều được **hiển thị trực tiếp ngay bên trong các ô kết quả của Jupyter Notebook** (không xuất tệp HTML rời ra ngoài).

## 1. Cấu trúc thư mục dự án

```text
gis_moi_truong_viet_nam/
├── Interactive Mapping.ipynb                # Mã nguồn chính hiển thị trực tiếp 4 bộ biểu đồ GIS + Bản đồ tương tác Folium
├── Datasets/                                # Bộ 5 lớp cơ sở dữ liệu địa không gian thực tế của Việt Nam
│   ├── Vietnam_adm1.gpkg                    # Vector MultiPolygon: 63 tỉnh/thành + Quần đảo Hoàng Sa & Trường Sa
│   ├── Vietnam_flood_zones.gpkg             # Vector Polygon: 20 vùng trũng ngập lụt hạ lưu & vùng nhạy cảm ven biển/đảo
│   ├── Vietnam_national_parks.gpkg          # Vector Point: 44 Vườn quốc gia, Khu dự trữ sinh quyển, Ramsar & Bảo tồn biển
│   ├── Vietnam_major_rivers.gpkg            # Vector LineString: 13 trục sông lớn thuộc các hệ thống lưu vực sông Việt Nam
│   ├── Vietnam_Rainfall_15km.tif            # Raster GeoTIFF: Tổng lượng mưa trung bình năm từ vệ tinh NASA POWER (mm/năm)
│   └── tmp/                                 # Thư mục tự động sinh 5 tệp trung gian chuẩn GeoJSON UTF-8
├── BaoCao_GIS_MoiTruong_NgapLut_VietNam.docx # Báo cáo chuyên đề Word hoàn chỉnh
├── HUONG_DAN_GIAI_THICH_CODE.md             # Tài liệu giải thích từng bước code & câu hỏi vấn đáp GIS
└── requirements.txt                         # Danh sách thư viện Python cần cài đặt
```

## 2. Hướng dẫn chạy trực tiếp trên Jupyter Notebook

```powershell
pip install -r requirements.txt
jupyter notebook "Interactive Mapping.ipynb"
```

* Mở `Interactive Mapping.ipynb` là có thể xem sẵn toàn bộ biểu đồ và bản đồ tương tác đã lưu trong ô kết quả, hoặc bấm **Run -> Run All Cells** để thực thi lại toàn trình ngay trước giảng viên.
