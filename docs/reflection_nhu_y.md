# Phần đóng góp cá nhân

> **Thành viên:** Lê Thị Như Ý (MSSV: 24127595)  
> **Phụ trách chính:** Câu hỏi nghiên cứu **Q5** (Mức độ tập trung người sở hữu theo thể loại), **Q6** (Nghịch lý thời lượng game), phần **Tổng kết EDA** (Notebook 01) và điều phối trình bày chung.

---

## 1. Limitations (Giới hạn về dữ liệu, phương pháp và phạm vi)

- **Về dữ liệu:**
  - *Ảnh chụp cắt ngang (Cross-sectional snapshot 03/2025):* Không theo dõi cùng một tựa game qua nhiều năm, nên so sánh theo cohort phát hành phản ánh khác biệt giữa các thế hệ game chứ không đo trực tiếp sự suy giảm người chơi theo thời gian.
  - *Độ phân giải thô của `estimated_owners`:* Lưu dưới dạng khoảng lũy thừa (ví dụ `0 - 20000`, `20000 - 50000`), làm giảm độ chi tiết ở nhóm game quy mô nhỏ.
  - *Thiên lệch tự báo cáo (HowLongToBeat):* Thời lượng cốt truyện trong Q6 do cộng đồng game thủ tâm huyết tự đóng góp, có thể chênh lệch so với tốc độ chơi của người dùng đại chúng.
- **Về phương pháp:**
  - *Không suy diễn nhân quả:* Các mô hình OLS (sai số chuẩn HC3), tương quan Spearman và kiểm định Wald chỉ phản ánh mối liên hệ có điều kiện trong dữ liệu quan sát.
  - *Quy ước thể loại chính:* Gán mỗi game vào thể loại đầu tiên để giữ đơn vị quan sát duy nhất đã đơn giản hóa đặc tính của các game lai đa thể loại.
  - *Biến gây nhiễu chưa quan sát:* Chưa kiểm soát được ngân sách marketing, danh tiếng studio hay chất lượng đồ họa/âm thanh do tập dữ liệu không có các trường này.
- **Về phạm vi:**
  - Phân tích thực hiện ở cấp độ từng tựa game (game-level), không mô tả hành vi chi tiết của từng người chơi cá nhân.

---

## 2. Future Work (Hướng phát triển nếu có thêm thời gian)

- **Thu thập dữ liệu chuỗi thời gian:** Theo dõi biến động người chơi, lượt đánh giá và lịch sử giảm giá theo tuần/mùa để tách bạch tác động của thời gian thực với khác biệt thế hệ game.
- **Khai thác tỷ lệ mở khóa thành tựu (Steam Web API):** Bổ sung dữ liệu tỷ lệ hoàn thành thành tựu theo từng chương cốt truyện để đo chính xác điểm rơi (drop-off) của người chơi thay cho tỷ số thời lượng thô.
- **Phân tích nội dung bình luận (Text / Aspect-based Sentiment):** Kết hợp NLP trên văn bản review để bóc tách cụ thể lý do người chơi khen hoặc chê về nhịp độ, độ dài và giá trị nội dung game.

---

## 3. Individual Reflection (Nhìn lại cá nhân)

- **Khó khăn đã gặp & Cách vượt qua:**
  - *Dữ liệu thực tế nhiều nhiễu và phân phối lệch:* Nhiều cột chứa chuỗi danh sách/từ điển sai định dạng, phân phối lệch mạnh và hơn 91% game có thời lượng chơi bằng 0. Ban đầu gặp khó khăn vì nếu lọc bỏ đơn thuần sẽ làm mất phần lớn mẫu, nên em đã tìm hiểu kỹ cơ chế thu thập của Steam để viết parser an toàn bằng `ast.literal_eval`, phân tầng mẫu có điều kiện và biến đổi logarit nhằm giữ đúng bản chất dữ liệu.
  - *Lỗi môi trường & xung đột Git khi làm việc nhóm:* Nhóm từng gặp lỗi thiếu thư viện trong notebook (`ModuleNotFoundError`) và xung đột file `.ipynb` khi gộp nhánh. Sau đó nhóm thống nhất dùng chung một môi trường Conda, tách nhánh rõ ràng cho từng phần và kiểm tra kỹ trước khi merge lên `main`.
- **Những gì đã học được:**
  - Nắm vững quy trình phân tích một bài toán thực tế từ làm sạch dữ liệu, khám phá (EDA) đến kiểm định thống kê (OLS với sai số chuẩn vững HC3, kiểm định Wald, Bootstrap 1.000 lần) và kiểm tra độ bền của kết quả.
  - Hình thành thói quen đọc số liệu gắn với bối cảnh: khi thấy kết quả đáng chú ý (như nhóm top 10% ở thể loại Action chiếm tới 90% lượng người sở hữu ở Q5, hay game càng dài điểm tích cực càng có xu hướng giảm ở Q6), luôn đặt câu hỏi về cơ chế đằng sau, tránh ngộ nhận tương quan thành nhân quả và chú trọng trình bày mạch lạc để người đọc dễ theo dõi.
- **Cách sử dụng công cụ LLM:**
  - Sử dụng **Gemini** như một công cụ hỗ trợ tra cứu và gỡ lỗi (được ghi nhận đầy đủ trong `LLM_USAGE.md`), tập trung vào 3 nội dung chính:
    1. Tra cứu cú pháp trực quan hóa nâng cao (`sns.heatmap` tam giác trên, `hexbin` xử lý chồng điểm) và cách dùng `scipy.stats.bootstrap` tính khoảng tin cậy 95%.
    2. Tìm nguyên nhân và khắc phục các lỗi môi trường Conda/Jupyter cũng như lỗi cú pháp Python.
    3. Phản biện lại cách đặt câu hỏi nghiên cứu và bố cục trình bày (như phân biệt *Engagement* với *Retention* trên dữ liệu snapshot, hay sắp xếp lại mục lục theo góp ý của giảng viên).
  - Toàn bộ mã nguồn chạy trên dữ liệu thật, kết quả kiểm định và phần tự đánh giá đều được trực tiếp thực hiện và kiểm chứng.

