# HƯỚNG DẪN ĐỌC HIỂU CODE & TRẢ LỜI VẤN ĐÁP MÔN HỆ THỐNG THÔNG TIN KHÔNG GIAN (GIS)

**Đề tài:** Xây dựng bản đồ GIS tương tác phân tích Tài nguyên Vườn quốc gia, Hệ thống sông ngòi và Phân bố lượng mưa – Nguy cơ ngập lụt tại Việt Nam  
**Giảng viên hướng dẫn:** TS. Đào Nam Anh  

---

## 1. Bức tranh tổng thể của bài Demo (Giải thích trong 30 giây trước thầy)

1. **Đầu vào (`Datasets/`):** Kết hợp trọn vẹn cả **2 mô hình dữ liệu cốt lõi của GIS**:
   - **4 lớp Vector (`.gpkg` - OGC GeoPackage):**
     1. `Vietnam_adm1.gpkg` (`MultiPolygon`): 63 tỉnh/thành phố + **Quần đảo Hoàng Sa (TP. Đà Nẵng)** và **Quần đảo Trường Sa (Tỉnh Khánh Hòa)**.
     2. `Vietnam_flood_zones.gpkg` (`Polygon`): 20 vùng trũng ngập lụt trọng điểm hạ lưu sông lớn (`HighRisk=1`) và vùng nhạy cảm triều cường, xâm nhập mặn, sinh thái biển đảo (`HighRisk=0`).
     3. `Vietnam_national_parks.gpkg` (`Point`): 44 Vườn Quốc gia, Khu Dự trữ Sinh quyển Thế giới, Khu Ramsar đất ngập nước và Khu Bảo tồn Biển của Việt Nam.
     4. `Vietnam_major_rivers.gpkg` (`LineString`): 13 trục sông chính đại diện cho các hệ thống lưu vực sông lớn của Việt Nam (Hồng, Đà, Lô, Thái Bình, Mã, Cả, Gianh, Hương, Vu Gia – Thu Bồn, Ba, Đồng Nai, Tiền, Hậu).
   - **1 lớp Raster (`.tif` - GeoTIFF):**
     5. `Vietnam_Rainfall_15km.tif`: Dữ liệu vệ tinh khí tượng **NASA POWER (`PRECTOTCORR`)** đo tổng lượng mưa trung bình năm (`mm/năm`) trên toàn lãnh thổ Việt Nam với độ phân giải lưới `0.15°` (~16 km).

2. **Xử lý GIS cốt lõi trên Jupyter Notebook:**
   - **Đồng bộ Hệ quy chiếu (`to_crs`):** Chuẩn hóa các lớp về `EPSG:4326` (WGS84 - độ kinh/vĩ) để hiển thị WebGIS, và dùng hệ chiếu phẳng mét `EPSG:32648` (`UTM Zone 48N` của Việt Nam) khi cần tạo **vùng đệm hành lang lũ ven sông (`buffer` 15 km)** và tính **tâm hình học (`centroid`)**.
   - **Liên kết không gian (`Spatial Join` - `gpd.sjoin`):** Tự động kiểm tra điểm nằm trong vùng (`predicate="within"` / `sjoin_nearest`) để thống kê số lượng và tổng diện tích rừng bảo tồn (`ha`) theo từng tỉnh/thành phố, cũng như truy vấn các vùng ngập lụt giao cắt với hành lang sông lớn.
   - **Vector hóa ma trận Raster (`Rasterio` + `shapely.geometry.box`):** Biến 1.549 điểm ảnh (`pixel`) lượng mưa thành 1.549 ô lưới vuông `Polygon` để người xem rê chuột đến bất kỳ tỉnh nào cũng đọc được ngay lượng mưa (`mm/năm`).

3. **Trực quan hóa trực tiếp ngay trên Jupyter Notebook (5 khối biểu đồ & bản đồ, không xuất file HTML rời):**
   - **Biểu đồ 1:** Bản đồ 4 khung đối sánh trực tiếp 4 cấu trúc dữ liệu GIS (`Polygon`, `LineString`, `Point`, `Raster`) trên lãnh thổ Việt Nam và Hoàng Sa, Trường Sa.
   - **Biểu đồ 2:** Biểu đồ cột đôi phân tích diện tích bảo tồn theo 3 nhóm hệ sinh thái và xếp hạng **Top 10 tỉnh/thành dẫn đầu** từ phép truy vấn `Spatial Join`.
   - **Biểu đồ 3:** Bản đồ phóng to tâm mưa lũ **Huế – Đà Nẵng – Quảng Nam** đối chiếu ma trận Pixel gốc với lưới ô vuông `Polygon` và hành lang `Buffer 15 km` quanh Sông Hương, Vu Gia – Thu Bồn.
   - **Biểu đồ 4:** Biểu đồ cột nhóm *Min – Trung bình – Max* và biểu đồ hộp *Boxplot* phân tán lượng mưa theo 4 vùng địa lý kèm ngưỡng cảnh báo mưa lũ lớn (`1.800 mm/năm`).
   - **Bản đồ tương tác 5 (`Folium` / `Leaflet.js`):** Hiển thị trực tiếp ngay ở ô cuối của Jupyter với **3 bản đồ nền**, **6 lớp chuyên đề bật/tắt độc lập (`LayerControl`)**, thang màu lượng mưa `Branca`, hộp thông tin `Tooltip` / `Popup` và thước đo thực địa `MeasureControl`.

---

## 2. Top 5 câu hỏi thầy hay hỏi khi vấn đáp & cách trả lời ăn điểm tuyệt đối

### Câu 1: Tại sao trong code vừa có `EPSG:4326` lại vừa có `EPSG:32648`?
* **Trả lời:**
  - `EPSG:4326` (**WGS84**) là hệ tọa độ cầu tính bằng **Độ (Kinh độ, Vĩ độ)**. Thư viện bản đồ Web `Folium / Leaflet.js` bắt buộc dùng hệ này để vẽ lên trình duyệt.
  - Tuy nhiên, 1 độ kinh tuyến và 1 độ vĩ tuyến không dài bằng nhau theo mét nên không thể dùng `EPSG:4326` để tạo vùng đệm `buffer` theo km hay tính diện tích, trọng tâm chính xác. Vì vậy, nhóm chiếu dữ liệu sang **`EPSG:32648` (UTM Zone 48N)** — hệ chiếu phẳng chuẩn cho lãnh thổ Việt Nam (kinh tuyến trục 105°Đ, đơn vị **Mét**) — để tạo hành lang ngập lụt `15.000 m` (15 km) quanh sông và tính tâm Thủ đô Hà Nội, sau đó chiếu ngược về `EPSG:4326` để hiển thị.

### Câu 2: Tại sao phải chuyển file ảnh `.tif` (Raster) sang các ô vuông `box` (Vector Polygon)?
* **Trả lời:** File `.tif` là ma trận số 2 chiều. Nếu chỉ dán ảnh tĩnh PNG đè lên bản đồ Web thì không thể tương tác từng ô. Nhóm dùng `rasterio` lấy tọa độ tâm `(x, y)` của 1.549 pixel nằm trong lãnh thổ Việt Nam rồi dùng `shapely.geometry.box` dựng thành 1.549 ô vuông `Polygon` cạnh `0.15°`, nhờ đó `Folium` gắn được `GeoJsonTooltip` hiển thị chính xác lượng mưa `mm/năm` tại từng ô khi di chuột.

### Câu 3: Hàm `gpd.sjoin(..., predicate="within")` hoạt động thế nào?
* **Trả lời:** Đó là phép **Liên kết không gian (Spatial Join)** giải bài toán *Point-in-Polygon* (hoặc *Polygon-intersects-Polygon*). Nó dùng cây chỉ mục không gian R-Tree để kiểm tra hình học xem tọa độ từng Vườn quốc gia nằm trong đường biên giới đa giác của tỉnh nào, từ đó tự động cộng tổng diện tích bảo tồn (`Area_ha`) theo tỉnh mà không cần gõ nối bảng thủ công.

### Câu 4: Tại sao dùng định dạng `.gpkg` (GeoPackage) thay vì `.shp` (Shapefile)?
* **Trả lời:** `Shapefile` là chuẩn cũ bị tách thành 4–6 file lẻ, giới hạn tên cột 10 ký tự và rất hay lỗi font tiếng Việt UTF-8. Còn `GeoPackage (.gpkg)` là chuẩn mở hiện đại của OGC trên nền cơ sở dữ liệu `SQLite`, gom tất cả vào 1 file duy nhất, lưu tiếng Việt có dấu hoàn hảo và mở trực tiếp được trên **QGIS**.

### Câu 5: Từ bản đồ GIS này rút ra được quy luật môi trường – ngập lụt gì ở Việt Nam?
* **Trả lời:** Khi bật chồng lớp **Lượng mưa Raster**, **Sông lớn**, **Vùng ngập lụt** và **Vườn quốc gia**:
  1. Dải **Trung Trung Bộ (Thừa Thiên Huế, Quảng Nam, Quảng Trị, Quảng Ngãi, Hà Tĩnh)** có lượng mưa cao nhất cả nước (vượt `2.400 – 2.900+ mm/năm`), sông ngắn và dốc từ dãy Trường Sơn đổ thẳng ra đồng bằng hẹp ven biển nên tạo thành chuỗi vùng nguy cơ ngập lụt sâu nhất.
  2. Các **Vườn quốc gia rừng đặc dụng đầu nguồn** (như Phong Nha – Kẻ Bàng, Bạch Mã, Sông Thanh, Pù Mát, Vũ Quang, Hoàng Liên) phân bố đúng ở thượng nguồn các hệ thống sông lớn và các tâm mưa lớn, đóng vai trò lá chắn sinh thái giữ nước, giảm lũ quét cho vùng hạ du.
  3. Ngược lại, vùng **Nam Trung Bộ (Ninh Thuận – Bình Thuận)** có lượng mưa thấp nhất cả nước (~`1.100 – 1.350 mm/năm`), đặc trưng hệ sinh thái khô hạn bán hoang mạc (như VQG Núi Chúa).
