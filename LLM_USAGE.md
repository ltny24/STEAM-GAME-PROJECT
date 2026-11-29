# Nhật ký sử dụng LLM — Võ Nguyễn Vân Anh

> Bản ghi cá nhân cho đồ án CSC17104. Trước khi nộp nhật ký chung của nhóm, cần bổ sung bản ghi của các thành viên còn lại theo mục 6 của đề bài.

Các mục dưới đây gộp những lượt trao đổi cùng một công việc. AI hỗ trợ giải thích, rà soát, biên tập và tích hợp notebook; các đề xuất được đối chiếu với đề bài, dữ liệu và kết quả chạy kiểm tra trước khi đưa vào bản làm việc.

| Thời điểm | Công cụ | Nội dung đã hỏi | Cách sử dụng và điều chỉnh câu trả lời |
|---|---|---|---|
| 27/10–01/11/2026 | ChatGPT/Codex | Đối chiếu `Final Project.pdf`, `CSC17104_2026_Final_Project.pdf` với các phần 3.1, 3.2.1 và cột phân loại trong notebook; xác định phạm vi và những điểm còn thiếu. | Dùng bản rà soát để chỉnh thứ tự mục, bổ sung giới hạn của dữ liệu và xác định các cột phân loại. Giữ những quyết định thuộc phạm vi cá nhân; không đưa các phần cột số, dữ liệu thiếu và mối quan hệ vào phần việc của mình. |
| 27/10–01/11/2026 | ChatGPT/Codex | Giải thích `pd.read_csv()`, việc các cell thống kê có thay đổi `df` hay không, cách đếm nhãn nhiều giá trị và nguyên nhân cell chạy chậm. | AI giải thích và hỗ trợ sửa các code cell để thống kê đúng cột phân loại, tách nhãn dạng danh sách và không đếm trực tiếp `packages` như nhãn đơn. Đối chiếu kết quả trên mẫu và toàn bộ 89.618 dòng; giữ lệnh đọc CSV theo quyết định của mình. |
| 01/11/2026 | ChatGPT/Codex | Rà soát diễn giải dữ liệu, số liệu trong bảng, văn phong Markdown và các output lỗi/cảnh báo trước khi bàn giao. | AI hỗ trợ biên tập các đoạn Markdown và chỉnh code liên quan. Số liệu được tính lại từ dữ liệu; các nhận định chưa đủ căn cứ được sửa hoặc bỏ, nhất là cách hiểu giá trị `0`, `packages` và các cột thời gian chơi hai tuần. Xóa output lỗi cũ và kiểm tra cấu trúc notebook. |
| 01/11/2026 | ChatGPT/Codex | Đồng bộ notebook lên nhánh `Van-Anh`, ghép phần EDA từ `Nhu-Ngoc`, `Nhu-Y` và `Van-Anh`, rồi kiểm tra thêm file ở `notebooks/` của nhánh `Nhu-Y`. | AI hỗ trợ thao tác Git, ghép và đánh số lại các mục, sửa chỗ phụ thuộc dữ liệu giữa các phần. Kiểm tra cấu trúc notebook, cú pháp code và chạy thử các bước chuẩn bị dữ liệu; bản ghép được lưu ở commit local `501d71f`. File thứ hai của `Nhu-Y` được xác nhận có cùng nội dung với file đã dùng. |

## Q4 — Số DLC và tổng thành tựu

Các mục dưới đây tóm tắt những lượt trao đổi có ảnh hưởng đến bản notebook Q4 lưu ngày 19/11/2026.

| Công cụ | Nội dung đã hỏi | Cách sử dụng và điều chỉnh câu trả lời |
|---|---|---|
| ChatGPT/Codex | Cập nhật Q4 và triển khai notebook 02 theo mẫu của nhóm. “Ta đi lần lượt từng bước, bắt đầu từ Preprocessing. Data phải đọc từ processed chứ?” | Tôi yêu cầu chia công việc theo từng phần và chọn CSV đã xử lý làm đầu vào. Codex hỗ trợ xây dựng notebook, gồm code tiền xử lý, phân tích và trực quan hóa. Theo yêu cầu của tôi, Codex kiểm tra lại nguồn dữ liệu và số dòng qua từng bước lọc. |
| ChatGPT/Codex | “Có lý do gì để chia số lượng DLC thành 4 nhóm như vậy không?” và “Tức là 4 mốc chia theo Q1, Q2, Q3 tứ phân vị?” Tôi cũng yêu cầu giải thích cách so sánh mức tăng khi số DLC gấp đôi. | Tôi dùng phần giải thích để phân biệt các khoảng DLC cố định của notebook 01 với tứ phân vị thành tựu trong từng nhóm. Tôi yêu cầu giải thích lại bằng ví dụ số để hiểu vì sao mốc tăng cùng tỷ lệ là 100% và vì sao tỷ số thành tựu/DLC chỉ dùng để mô tả. |
| ChatGPT/Codex | Kiểm tra output và diễn giải ở các mục phân tích khám phá, phân tích thống kê và trực quan hóa. “Kết luận nên ghi bằng Markdown.” | Tôi yêu cầu đối chiếu nhận xét với bảng kết quả và đặt nhận xét ngay sau bảng hoặc hình. Codex chạy lại các phần liên quan, soạn và chỉnh diễn giải, đồng thời chuyển kết luận do code sinh ra sang ô Markdown theo yêu cầu của tôi. |
| ChatGPT/Codex | Rà lại notebook từ đầu đến cuối và đối chiếu với mục 3.3–3.4 của đề bài. Giải thích `statsmodels`, làm rõ kết quả và lược nội dung lặp. | Từ bản rà soát, tôi yêu cầu làm rõ 29,4% là ước lượng chung của mô hình và giải thích vì sao khoảng tin cậy bootstrap của kết quả chính khác khoảng HC0 trong bảng độ bền. Codex chỉnh câu chữ theo các yêu cầu này và thêm `statsmodels` vào `requirements.txt` sau khi tôi đồng ý. |


## Q3 — Dữ liệu bổ sung

| Thời điểm | Công cụ | Nội dung yêu cầu | Công việc được hỗ trợ |
|---|---|---|---|
| 29/11/2026 | ChatGPT/Codex | Kiểm tra quy định của đề bài, đối chiếu các bản Steam 2023 và 05/2024, thu thập thêm dữ liệu phục vụ Q3. | Codex đối chiếu đề, kiểm tra nguồn và khóa ghép, viết và chạy phép đối chiếu dữ liệu, triển khai trình thu mẫu từ API Steam và Steam Spy. CSV ghi các phản hồi từ API cùng thời điểm truy xuất và trạng thái thiếu dữ liệu. Mẫu API phục vụ kiểm tra độ phủ. |
| 29/11/2026 | ChatGPT/Codex | Rà lại khả năng trả lời câu hỏi Q3 ban đầu về dự đoán trước phát hành, thảo luận giới hạn thời điểm quan sát của dữ liệu và cách đánh giá trên game phát hành muộn hơn. | Tôi yêu cầu ưu tiên kiểm chứng khả năng dự đoán từ dữ liệu hiện có và nêu rõ khi nào dữ liệu không đủ căn cứ. Sau khi làm rõ rằng các trường hiện tại được ghi nhận sau phát hành, Codex đề xuất giới hạn phạm vi kết luận theo mốc dữ liệu quan sát; tôi chốt bản tháng 03/2025 làm dữ liệu chính, còn các tập bổ sung chỉ dùng đối chiếu, không đưa vào huấn luyện mô hình. |
| 29/11/2026 | ChatGPT/Codex | Hoàn thiện thiết kế mô hình Q3: baseline, chia theo năm, lịch sử nhà phát hành/nhà phát triển, lựa chọn cấu hình trên validation, phép loại nhóm đặc trưng và kiểm định cuối. | Tôi yêu cầu giải thích lựa chọn bằng kết quả thực tế, tránh rò rỉ nhãn theo thời gian và giữ các cấu hình so sánh trên cùng ba nhóm game. Codex triển khai các phép so sánh trên validation, chỉ dùng thông tin lịch sử có trước năm dự đoán, rồi đánh giá một lần trên nhóm test đã chọn; tôi yêu cầu bổ sung ablation và kiểm định giả thuyết trước kết luận. |
| 29/11/2026 | ChatGPT/Codex | Rà soát, rút gọn và hoàn thiện notebook 03 sau khi tổng hợp các thử nghiệm Q3. | Tôi yêu cầu chọn những ý tưởng có bằng chứng tốt nhất, giữ lại mạch phân tích dễ kiểm tra và xem notebook đã đủ hoàn thiện để đưa lên nhánh làm việc hay chưa. Codex tinh gọn notebook, đối chiếu mô tả với output và chạy lại từ kernel sạch; kết quả được ghi kèm giới hạn về dữ liệu quan sát sau phát hành và khả năng khái quát. |
