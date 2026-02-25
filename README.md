# 🛒 Customer Segmentation using RFM Analysis & K-Means Clustering

## 📖 Bối cảnh dự án (Business Context)
Trong ngành bán lẻ, việc hiểu rõ hành vi khách hàng là chìa khóa để tối ưu hóa chi phí Marketing và tăng trưởng doanh thu. Dự án này sử dụng dữ liệu giao dịch thực tế để phân tích, chấm điểm khách hàng theo mô hình **RFM (Recency - Frequency - Monetary)**, sau đó ứng dụng Machine Learning (**K-Means Clustering**) để tự động phân nhóm khách hàng.

## 🛠️ Công nghệ sử dụng (Tech Stack)
* **Ngôn ngữ:** Python
* **Xử lý dữ liệu:** Pandas, NumPy
* **Machine Learning:** Scikit-learn (K-Means, StandardScaler)
* **Trực quan hóa:** Seaborn, Matplotlib, Plotly (3D Interactive)

## 🧠 Quy trình thực hiện (Methodology)
1. **Data Cleaning:** Xử lý giá trị rỗng (Missing values), loại bỏ các giao dịch lỗi, đơn hủy (Cancellations) và bút toán âm.
2. **RFM Engineering:** Tính toán 3 chỉ số quan trọng cho từng khách hàng:
   * **R (Recency):** Số ngày kể từ lần mua cuối cùng.
   * **F (Frequency):** Tổng số đơn hàng đã giao dịch.
   * **M (Monetary):** Tổng giá trị chi tiêu.
3. **Clustering:** Chuẩn hóa dữ liệu (StandardScaler), sử dụng Elbow Method để tìm số cụm tối ưu (k=3), và áp dụng thuật toán K-Means.

## 📊 Kết quả & Đề xuất Kinh doanh (Business Insights)
Thuật toán đã chia tập khách hàng thành 3 nhóm trọng điểm:

* 👑 **Cluster 1: Khách hàng VIP / Cá Mập**
  * *Đặc điểm:* Mua hàng rất gần đây, mua cực kỳ thường xuyên và chi tiêu khổng lồ.
  * *Action:* Chăm sóc đặc biệt 1-1, tặng quà tri ân cao cấp, mời tham gia trải nghiệm sản phẩm mới sớm nhất để giữ chân.
* 🛍️ **Cluster 0: Khách hàng Trung thành / Tiềm năng**
  * *Đặc điểm:* Mua sắm khá đều đặn, đem lại nguồn thu ổn định.
  * *Action:* Gửi thẻ tích điểm, voucher khuyến mãi mua combo (Upsell/Cross-sell) để kích thích họ chi tiêu nhiều hơn.
* 🧊 **Cluster 2: Khách hàng Ngủ đông / Đã rời bỏ**
  * *Đặc điểm:* Đã rất lâu không quay lại (hơn 1 năm), tần suất và giá trị mua thấp.
  * *Action:* Hạn chế chạy Ads tốn kém. Thay vào đó, gửi Email Marketing các chiến dịch "Xả kho giảm giá sâu" để cố gắng đánh thức nhu cầu.

## 🚀 Hướng dẫn chạy dự án
1. Clone repository này về máy.
2. Do file dữ liệu gốc khá nặng, vui lòng tải dataset `online_retail_II.csv` từ [Kaggle/Nguồn] và đặt vào cùng thư mục.
3. Cài đặt các thư viện cần thiết: `pip install pandas numpy scikit-learn seaborn matplotlib plotly`
4. Mở và chạy toàn bộ các ô trong file `RFM.ipynb`.