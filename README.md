# Excel Data Jobs Dynamic Dashboard 📊

Chào mừng bạn đến với dự án **Excel Data Jobs Dynamic Dashboard**! Đây là một dự án phân tích dữ liệu tuyển dụng ngành dữ liệu (Data Jobs) thực tế được xây dựng trực tiếp trên Microsoft Excel, lấy cảm hứng và thực hành từ các khóa học phân tích dữ liệu trực tuyến (như của Luke Barousse).

Dự án này tập trung vào việc làm sạch dữ liệu, xử lý thống kê nâng cao và xây dựng một **Dashboard tương tác (Interactive Dashboard)** động giúp người dùng khám phá xu hướng tuyển dụng, mức lương và các kỹ năng quan trọng trong ngành công nghiệp dữ liệu.

---

## 📂 Tổng quan về Bộ dữ liệu (Dataset)

Bộ dữ liệu chứa thông tin chi tiết về hơn **32,672** tin tuyển dụng trên toàn cầu với các đặc trưng chính:
- **Số lượng bản ghi:** 32,672 dòng dữ liệu.
- **Mức lương trung bình năm (Average Annual Salary):** ~$123,192 USD.
- **Mức lương trung vị năm (Median Annual Salary):** ~$115,000 USD.
- **Các vị trí công việc chính (Job Titles):**
  - **Data Analyst:** 9,606 tin tuyển dụng
  - **Data Scientist:** 8,495 tin tuyển dụng
  - **Data Engineer:** 6,783 tin tuyển dụng
  - *Cùng nhiều vị trí khác như: Senior Data Engineer, Senior Data Scientist, Senior Data Analyst, Business Analyst, Machine Learning Engineer, Software Engineer, Cloud Engineer...*
- **Quốc gia hàng đầu:** United States (25,141), Sudan (2,680), India (589), Canada (503), United Kingdom (285), Germany (263),...
- **Thông tin đi kèm:** Kỹ năng kỹ thuật yêu cầu (`job_skills`), hình thức làm việc (Full-time, Contractor, Part-time, Work from home), phúc lợi (bảo hiểm y tế), yêu cầu bằng cấp.

---

## 🗂️ Cấu trúc File Excel (`jobs_data_dynamic_dashboard.xlsx`)

File Excel được tổ chức thành các trang tính (worksheets) chuyên biệt:

1. **`Sheet1` (Raw Data):** Chứa dữ liệu thô ban đầu đã được định dạng chuẩn hóa, bao gồm thông tin chi tiết của từng tin tuyển dụng.
2. **`Dynamic` (Main Dashboard):** Giao diện tương tác chính cho người dùng. Tại đây chứa các biểu đồ trực quan hóa dữ liệu động, các thẻ chỉ số KPI chính và bộ lọc động giúp cập nhật kết quả tức thời khi thay đổi điều kiện lọc.
3. **`Title` / `Type` / `Country` (Data Processing):** Các bảng phụ trợ xử lý dữ liệu và tính toán thống kê (như tính toán trung vị lương, đếm số lượng công việc) theo từng vị trí, hình thức làm việc và quốc gia. Các bảng này làm nhiệm vụ làm sạch, phân nhóm và làm nguồn dữ liệu đầu vào cho Dashboard tương tác.

---

## 🛠️ Các tính năng Excel nâng cao được áp dụng

Để xây dựng hệ thống dashboard tự động cập nhật, dự án đã áp dụng các kỹ thuật Excel chuyên sâu:
- **Hàm mảng động (Dynamic Array Formulas):** `UNIQUE`, `FILTER`, `SORT` để tự động hóa việc trích xuất danh sách các giá trị không trùng lặp và lọc dữ liệu theo điều kiện chọn lọc.
- **Hàm thống kê điều kiện nâng cao:** `AVERAGEIFS`, `MEDIAN` kết hợp công thức mảng để tính toán nhanh các chỉ số lương trung vị và trung bình cho từng nhóm cụ thể.
- **Dò tìm dữ liệu thông minh:** Sử dụng `XLOOKUP` và `INDEX / MATCH` để liên kết dữ liệu giữa trang Dashboard và các bảng xử lý phụ trợ.
- **Data Validation & Dropdown Lists:** Tạo các nút bấm/danh sách thả xuống trực quan tại tab `Dynamic` cho phép lựa chọn vị trí công việc, quốc gia hoặc hình thức làm việc.
- **Định dạng có điều kiện (Conditional Formatting):** Tô màu nổi bật các mức lương cao/thấp hoặc các chỉ số quan trọng để dễ dàng nhận biết thông tin.
- **Trực quan hóa dữ liệu (Pivot Charts & Dynamic Charts):** Các biểu đồ cột, biểu đồ tròn và các thanh đo lường tự động co giãn kích thước và cập nhật số liệu theo tương tác của người dùng.

---

## 🚀 Hướng dẫn sử dụng

1. Tải file **[jobs_data_dynamic_dashboard.xlsx](./jobs_data_dynamic_dashboard.xlsx)** về máy tính của bạn.
2. Mở file bằng **Microsoft Excel** (Khuyến khích sử dụng phiên bản Excel 365 hoặc Excel 2021 trở lên để hỗ trợ đầy đủ các hàm mảng động như `FILTER` và `UNIQUE`).
3. Truy cập vào trang tính **`Dynamic`**.
4. Sử dụng danh sách thả xuống ở phần **JOB TITLE** (hoặc các slicer lọc khác nếu có) để chọn vị trí công việc bạn quan tâm (ví dụ: *Data Analyst*, *Data Engineer*...).
5. Toàn bộ biểu đồ và các chỉ số lương, kỹ năng đi kèm trên màn hình sẽ tự động cập nhật theo vị trí bạn đã chọn!

---

*Dự án tham khảo và làm lại bởi **Giang Trường**.*
_Cre: https://www.youtube.com/watch?v=pCJ15nGFgVg&t=16686s_
