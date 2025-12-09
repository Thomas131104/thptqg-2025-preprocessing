# THPTQG-2025 Preprocessing

Repo này chứa toàn bộ mã nguồn và notebook phục vụ cho việc **tiền xử lý dữ liệu kỳ thi THPT Quốc Gia 2025**.  
Dữ liệu sau khi được làm sạch và chuẩn hóa sẽ được sử dụng cho [THPTQG-2025-Dashboard](https://github.com/Thomas131104/thptqg-2025-dashboard).

---

## 🚀 Các bước chính

1. **Đọc file dữ liệu**
   - Import dữ liệu từ các file CSV/Excel gốc.
   - Kiểm tra định dạng và cấu trúc dữ liệu.

2. **Xử lý riêng dữ liệu môn Ngoại ngữ**
   - Chuẩn hóa tên môn (Anh, Nhật, Pháp, Trung, Đức, Hàn).  
   - Gom nhóm theo từng môn ngoại ngữ để đảm bảo dữ liệu nhất quán.

3. **Gom theo tổ hợp môn**
   - Xác định các tổ hợp môn thi (A00, B00, C00, D01, …).  
   - Gom dữ liệu theo từng tổ hợp để chuẩn bị cho phân tích.

4. **Tính toán theo tổ hợp môn**
   - Tính điểm trung bình, min/max, phân phối điểm cho từng tổ hợp.  
   - Xuất dữ liệu đã xử lý vào thư mục `output/`.

5. **Gộp dữ liệu đã tiền xử lý ở 2 năm vào 1 file duy nhất**

---

## 🔧 Công nghệ sử dụng

- **Python**: Pandas, NumPy, Polars
- **Jupyter Notebook**: để viết và chạy các bước xử lý
- **Matplotlib/Seaborn**: kiểm tra dữ liệu bằng biểu đồ

---

## 📂 Cấu trúc thư mục

- `data/`: Dữ liệu thô (raw data).
- `output/`: Dữ liệu sau khi xử lý, dùng cho dashboard.
- `EDA_advanced_2006.ipynb`: Phân tích dữ liệu năm 2006.
- `EDA_advanced_2018.ipynb`: Phân tích dữ liệu năm 2018.
- `Test_geography.ipynb`: Kiểm tra dư liệu địa lý và dữ liệu bảng mã tỉnh thành có ăn khớp không.
- `Untitled0.ipynb`: Gộp kết quả của 2 file ipynb phân tích và xử lý dữ liệu 2 năm 2006 và 2018.
- `requirements.txt`: Thư viện cần thiết.

---

## 🎯 Giá trị

- Đảm bảo dữ liệu đầu vào cho dashboard **sạch và chuẩn hóa**.  
- Thể hiện kỹ năng **data preprocessing**: đọc file, xử lý đặc thù (ngoại ngữ), gom tổ hợp, tính toán.  
- Có thể tái sử dụng cho các project khác liên quan đến phân tích dữ liệu giáo dục.

---

## 📌 Liên kết

- [THPTQG-2025-Dashboard](https://github.com/Thomas131104/thptqg-2025-dashboard) – nơi dữ liệu đã xử lý được trực quan hóa

