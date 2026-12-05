# Phân tích Steam Games

## Mục lục

- [1. Tổng quan đồ án](#1-tổng-quan-đồ-án)
- [2. Thành viên và Phân công công việc](#2-thành-viên-và-phân-công-công-việc)
  - [2.1. Thành viên nhóm](#21-thành-viên-nhóm)
  - [2.2. Phân công công việc](#22-phân-công-công-việc)
- [3. Dữ liệu](#3-dữ-liệu)
  - [3.1. Mô tả bộ dữ liệu](#31-mô-tả-bộ-dữ-liệu)
  - [3.2. Nguồn và giấy phép dữ liệu](#32-nguồn-và-giấy-phép-dữ-liệu)
  - [3.3. Các công trình công khai liên quan](#33-các-công-trình-công-khai-liên-quan)
- [4. Câu hỏi nghiên cứu](#4-câu-hỏi-nghiên-cứu)
- [5. Tổng kết và nhìn lại](#5-tổng-kết-và-nhìn-lại)
  - [5.1. Phát hiện chính](#51-phát-hiện-chính)
  - [5.2. Hạn chế](#52-hạn-chế)
  - [5.3. Hướng phát triển](#53-hướng-phát-triển)
  - [5.4. Nhìn lại quá trình thực hiện của từng thành viên](#54-nhìn-lại-quá-trình-thực-hiện-của-từng-thành-viên)
    - [Thành viên 1 — Võ Nguyễn Vân Anh](#thành-viên-1--võ-nguyễn-vân-anh)
    - [Thành viên 2 — Hồ Thị Như Ngọc](#thành-viên-2--hồ-thị-như-ngọc)
    - [Thành viên 3 — Lê Thị Như Ý](#thành-viên-3--lê-thị-như-ý)
- [6. Cấu trúc kho mã nguồn](#6-cấu-trúc-kho-mã-nguồn)
- [7. Hướng dẫn tái lập kết quả](#7-hướng-dẫn-tái-lập-kết-quả)
  - [7.1. Thiết lập môi trường](#71-thiết-lập-môi-trường)
  - [7.2. Chuẩn bị dữ liệu](#72-chuẩn-bị-dữ-liệu)
  - [7.3. Chạy notebook](#73-chạy-notebook)

## 1. Tổng quan đồ án

Đồ án môn **Lập trình cho Khoa học Dữ liệu**, Trường Đại học Khoa học Tự nhiên, ĐHQG TP.HCM. Nhóm sử dụng dữ liệu Steam tháng 03/2025 để tìm hiểu mối liên hệ giữa đặc điểm của game và các chỉ số về người sở hữu, đánh giá, thời lượng chơi. Sáu câu hỏi gồm năm phân tích thống kê và một bài toán học máy nhận diện game đạt tiêu chí Hit tại mốc quan sát.

## 2. Thành viên và Phân công công việc

### 2.1. Thành viên nhóm

| Thành viên | MSSV | Câu hỏi phụ trách |
| --- | --- | --- |
| Lê Thị Như Ý | 24127595 | Q5, Q6 |
| Hồ Thị Như Ngọc | 24127089 | Q1, Q2 |
| Võ Nguyễn Vân Anh | 24127016 | Q3, Q4 |

### 2.2. Phân công công việc

| Thành viên | Công việc chung |
| --- | --- |
| Lê Thị Như Ý | Phân tích mối quan hệ giữa các biến, tổng kết EDA và điều phối phần trình bày. |
| Hồ Thị Như Ngọc | Khám phá các biến số, phân tích dữ liệu thiếu và quản lý nhật ký sử dụng LLM. |
| Võ Nguyễn Vân Anh | Thu thập dữ liệu, khảo sát tổng quan và các biến phân loại, phụ trách môi trường chạy. |

Xem thêm [phân công theo giai đoạn](CONTRIBUTIONS.md) và [nhật ký sử dụng LLM](LLM_USAGE.md).

## 3. Dữ liệu

### 3.1. Mô tả bộ dữ liệu

Bản CSV tháng 03/2025 dùng trong đồ án có **89.618 game**. Mỗi dòng đại diện cho một game, định danh bằng `appid`. Dữ liệu gồm ngày phát hành, giá, thể loại, ngôn ngữ, hệ điều hành, DLC, thành tựu, thời lượng chơi tổng hợp và đánh giá. Lượng người sở hữu do SteamSpy ước tính theo khoảng. Các trường mô tả số liệu tại thời điểm thu thập, kể cả với game phát hành từ nhiều năm trước. Xem [Notebook 01](notebooks/01_collection_exploration.ipynb) để biết cách đọc các trường và xử lý giá trị đặc biệt.

### 3.2. Nguồn và giấy phép dữ liệu

| Nguồn | Vai trò và điều kiện sử dụng |
| --- | --- |
| [Steam Games Dataset 2025 trên Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) | Nguồn chính, do Artemiy Ermilov và cộng sự công bố. Dữ liệu được thu thập từ Steam API và SteamSpy. Bộ dữ liệu công bố theo giấy phép MIT. Khi phân phối lại, giữ thông báo bản quyền và giấy phép của nguồn. |
| [FronkonGames trên Hugging Face](https://huggingface.co/datasets/FronkonGames/steam-games-dataset) | Q1 dùng ba cờ hỗ trợ Windows, macOS và Linux, ghép theo mã game và đối chiếu với trường `os` của CSV chính. |
| [HowLongToBeat](https://howlongtobeat.com/) | Q6 dùng thời lượng do cộng đồng báo cáo và ghép với Steam theo tên game đã chuẩn hóa. |

### 3.3. Các công trình công khai liên quan

Các notebook của nhóm không ghi nhận việc tham khảo notebook hoặc phân tích công khai nào sử dụng cùng bộ dữ liệu Steam tháng 03/2025.

## 4. Câu hỏi nghiên cứu

| Câu hỏi | Nội dung | Notebook |
| --- | --- | --- |
| Q1 | Số ngôn ngữ và hệ điều hành hỗ trợ liên hệ thế nào với lượng sở hữu ước tính? Mối liên hệ này thay đổi ra sao khi xét đến thể loại và tuổi đời game? | [Q1](notebooks/02_analysis_q1.ipynb) |
| Q2 | Quy mô sở hữu, tuổi đời và thể loại game liên hệ thế nào với mức độ tham gia đánh giá? Mối liên hệ giữa số lượt đánh giá và tỷ lệ tích cực có khác nhau theo thể loại, và các kết quả chính có giữ được khi kiểm soát các yếu tố liên quan và thay đổi cách xử lý ngoại lệ? | [Q2](notebooks/02_analysis_q2.ipynb) |
| Q3 | Từ thông tin mô tả và thành tích của các game ra mắt trước đó trong bản Steam tháng 03/2025, mô hình nhận diện game đạt Hit tốt đến đâu trên các nhóm phát hành muộn hơn, và nhóm đặc trưng nào đóng góp nhiều nhất? | [Q3](notebooks/03_ml_question.ipynb) |
| Q4 | Ở game có ít nhất một DLC, tổng thành tựu tăng nhanh hay chậm hơn số DLC khi quy mô DLC tăng? Xu hướng có còn khi so sánh game cùng thể loại và giai đoạn phát hành? | [Q4](notebooks/02_analysis_q4.ipynb) |
| Q5 | Trong từng thể loại, 10% game có lượng sở hữu ước tính cao nhất chiếm bao nhiêu phần lượng sở hữu ước tính cộng gộp? Kết quả thay đổi thế nào khi so sánh cùng giai đoạn phát hành, cùng nhóm giá hoặc khi dùng ngưỡng 5% và 20%? | [Q5](notebooks/02_analysis_q5.ipynb) |
| Q6 | Trong mẫu game PC ghép giữa Steam và HowLongToBeat (HLTB), thời lượng hoàn thành liên hệ thế nào với lượng sở hữu ước tính và tỷ số giữa thời gian chơi Steam và thời lượng HLTB? Thời lượng cốt truyện liên hệ thế nào với tỷ lệ đánh giá tích cực sau khi xét thể loại, tuổi game, giá và số lượt đánh giá? | [Q6](notebooks/02_analysis_q6.ipynb) |

## 5. Tổng kết và nhìn lại

### 5.1. Phát hiện chính

1. **Độ phủ hỗ trợ, lượng sở hữu và mức độ tham gia đánh giá.** Số ngôn ngữ và số hệ điều hành hỗ trợ đều có tương quan thuận yếu với lượng sở hữu ước tính, với hệ số Spearman lần lượt là **0,153** và **0,108**. Q1 ghi nhận khác biệt theo thể loại và nhóm tuổi ở mức mô tả. Trong 53.199 game có dữ liệu đánh giá hợp lệ, lượng sở hữu cao hơn và tuổi game lớn hơn đều đi cùng nhiều lượt đánh giá hơn trong mô hình đã xét thể loại. Khi số lượt đánh giá gấp đôi, tỷ lệ tích cực ước tính chỉ cao hơn khoảng **0,9–1,9 điểm phần trăm** tùy thể loại, sau khi xét lượng sở hữu và tuổi game. [Q1](notebooks/02_analysis_q1.ipynb) · [Q2](notebooks/02_analysis_q2.ipynb)
2. **Rừng ngẫu nhiên xếp hạng game Hit tốt hơn đối chứng theo thể loại.** Trên 27.757 game đủ nhãn phát hành giai đoạn 2022–2024, Average Precision (AP) đạt **25,59%**, so với **3,95%** của đối chứng. Khi lần lượt bỏ tính năng Steam, số ngôn ngữ và lịch sử nhà phát hành, AP giảm trung bình **3,52**, **2,98** và **2,37 điểm phần trăm** trên ba lượt xác thực. [Q3](notebooks/03_ml_question.ipynb)
3. **Tổng thành tựu tăng chậm hơn số DLC.** Trong 14.230 game có DLC, sau khi xét thể loại và giai đoạn phát hành, số DLC gấp đôi đi cùng tổng thành tựu trung bình cao hơn **29,4%** (khoảng tin cậy bootstrap 95% **21,3–38,5%**). Kết luận này giữ được qua các cách lọc đã thử. [Q4](notebooks/02_analysis_q4.ipynb)
4. **Lượng sở hữu ước tính tập trung hơn ở nhóm game Action dẫn đầu.** Khi lấy trung bình đều tỷ trọng của nhóm 10% dẫn đầu trên cùng bảy tầng giai đoạn phát hành và nhóm giá, Action đạt **84,2%**, tiếp theo là Indie **73,6%**, Adventure **69,0%** và Casual **65,5%**. Action vẫn đứng đầu khi đổi ngưỡng nhóm dẫn đầu hoặc dùng cận dưới và cận trên của khoảng sở hữu. [Q5](notebooks/02_analysis_q5.ipynb)
5. **Phát hiện bất ngờ nhất: game dài có thời gian chơi trung vị cao hơn nhưng tỷ số so với thời lượng cốt truyện lại thấp hơn.** Trong mẫu game PC ghép giữa Steam và HowLongToBeat (HLTB), trung vị của tỷ số tính riêng cho từng game là **1,16** ở nhóm cốt truyện đến 5 giờ và **0,24** ở nhóm trên 50 giờ. Trong mô hình đánh giá, thời lượng cốt truyện gấp đôi đi cùng tỷ lệ tích cực thấp hơn **0,52 điểm phần trăm** sau khi xét các biến kiểm soát. [Q6](notebooks/02_analysis_q6.ipynb)

### 5.2. Hạn chế

**Võ Nguyễn Vân Anh (Q3, Q4)**

- **Phạm vi đánh giá Hit:** Ở Q3, 12.418/40.175 game phát hành giai đoạn 2022–2024 thiếu nhãn, và kết quả trên nhóm 2022–2024 đã được xem trong quá trình thăm dò. Kết quả Q3 giới hạn ở việc nhận diện Hit tại mốc quan sát trên game đủ nhãn.
- **Đơn vị đo thành tựu:** Ở Q4, tổng số thành tựu ghi nhận ở cấp game, chưa tách được thành tựu của game gốc, DLC và các bản cập nhật.

**Hồ Thị Như Ngọc (Q1, Q2)**

- **Dữ liệu người sở hữu chỉ ở mức ước lượng khoảng:** Biến `estimated_owners` được ghi nhận theo từng khoảng rộng thay vì con số cụ thể. Ngoài ra, ở câu hỏi Q2, có `36.419/89.618` tựa game mang mã thiếu `-1` ở hai cột `num_reviews_total` và `pct_pos_total`, nên kết quả phân tích chỉ đại diện cho 53.199 game có dữ liệu hợp lệ.
- **Thiên kiến sống sót:** Việc loại bỏ các game không đủ ngưỡng đánh giá vô tình khiến tập dữ liệu nghiêng về những tựa game đã vượt mức tương tác tối thiểu của cộng đồng. Vì vậy, kết quả rút ra không thể áp dụng chung cho nhóm game mới hoặc ít người biết đến.
- **Tỷ lệ thiếu dữ liệu đánh giá gần đây quá lớn:** Hai cột `num_reviews_recent` và `pct_pos_recent` bị thiếu tới `92,54%` dữ liệu, buộc các phân tích liên quan phải báo cáo riêng trên cỡ mẫu hợp lệ thay vì suy rộng cho toàn bộ thị trường.
- **Dữ liệu chỉ phản ánh tại một thời điểm:** Bộ dữ liệu là bản snapshot của Steam vào tháng 03/2025 nên không thể theo dõi sự biến động của lượng người mua, đánh giá hay độ phủ ngôn ngữ theo thời gian. Các so sánh theo tuổi đời thực chất là phép đối chiếu giữa các game phát hành ở những giai đoạn khác nhau.
- **Vẫn còn sai lệch nhỏ khi gộp dữ liệu đa nguồn:** Hai nguồn CSV và HuggingFace Parquet khớp được `88.813/89.618` tựa game (đạt `99,1%`). Tuy nhiên, trong nhóm game khớp nhau vẫn có 429 trường hợp lệch số lượng nền tảng hỗ trợ, có thể do khác biệt về thời điểm thu thập hoặc cách ghi nhận giữa hai nguồn.
- **Hạn chế trong cách định nghĩa biến:** Những game có danh sách ngôn ngữ trống được quy ước là 0 ngôn ngữ, nhưng thực tế chưa chắc các game này hoàn toàn không hỗ trợ ngôn ngữ nào. Ngoài ra, một tựa game thường thuộc nhiều thể loại cùng lúc nên các nhóm thể loại có sự chồng chéo nhất định.
- **Giới hạn của phương pháp phân tích:** Biến `owner` không phải dữ liệu liên tục, ý nghĩa của khoảng `0–0` chưa thật sự rõ ràng, và tổng hai cột `positive` + `negative` không khớp với `num_reviews_total` ở phần lớn dòng dữ liệu. Do đó, các kết quả tương quan và hồi quy chỉ phản ánh mối liên hệ có điều kiện chứ không chứng minh quan hệ nhân quả.

**Lê Thị Như Ý (Q5, Q6)**

- **Ảnh chụp cắt ngang (Cross-sectional snapshot 03/2025):** Không theo dõi cùng một tựa game qua nhiều năm, nên so sánh theo cohort phát hành phản ánh khác biệt giữa các thế hệ game chứ không đo trực tiếp sự suy giảm người chơi theo thời gian.
- **Độ phân giải thô của `estimated_owners`:** Lưu dưới dạng khoảng lũy thừa (ví dụ `0 - 20000`, `20000 - 50000`), làm giảm độ chi tiết ở nhóm game quy mô nhỏ.
- **Thiên lệch tự báo cáo (HowLongToBeat):** Thời lượng cốt truyện trong Q6 do cộng đồng game thủ tâm huyết tự đóng góp, có thể chênh lệch so với tốc độ chơi của người dùng đại chúng.
- **Không suy diễn nhân quả:** Các mô hình OLS (sai số chuẩn HC3), tương quan Spearman và kiểm định Wald chỉ phản ánh mối liên hệ có điều kiện trong dữ liệu quan sát.
- **Quy ước thể loại chính:** Gán mỗi game vào thể loại đầu tiên để giữ đơn vị quan sát duy nhất đã đơn giản hóa đặc tính của các game lai đa thể loại.
- **Biến gây nhiễu chưa quan sát:** Chưa kiểm soát được ngân sách marketing, danh tiếng studio hay chất lượng đồ họa/âm thanh do tập dữ liệu không có các trường này.
- **Phạm vi phân tích:** Phân tích thực hiện ở cấp độ từng tựa game (game-level), không mô tả hành vi chi tiết của từng người chơi cá nhân.

### 5.3. Hướng phát triển

**Võ Nguyễn Vân Anh (Q3, Q4)**

- **Dữ liệu dự báo Hit:** Để đánh giá khả năng dự báo Hit trước phát hành, lưu riêng các đặc trưng tại thời điểm dự báo và đo nhãn sau cùng một khoảng theo dõi cho mọi game.
- **Thành tựu theo từng DLC:** Nếu tách được thành tựu của game gốc và của DLC, có thể kiểm tra hệ thống thành tựu mở rộng ra sao sau từng đợt phát hành.

**Hồ Thị Như Ngọc (Q1, Q2)**

- **Thu thập dữ liệu theo chuỗi thời gian:** Theo dõi biến động của lượng người sở hữu, lượt đánh giá, tỷ lệ tích cực, giá bán và lượng người chơi đồng thời theo từng tuần để đánh giá chính xác sự thay đổi theo thời gian thay vì chỉ phân tích trên một thời điểm cố định.
- **Mở rộng dữ liệu đánh giá chi tiết:** Thu thập thêm lịch sử đánh giá để làm rõ cơ chế xuất hiện của mã thiếu `-1`, đồng thời khảo sát riêng nhóm game dưới ngưỡng đánh giá và so sánh hiệu quả trước/sau các bản cập nhật lớn.
- **Phân tích sâu hơn về ngôn ngữ và thị trường:** Bổ sung dữ liệu về giá bán theo từng khu vực cũng như mức độ bản địa hóa như giao diện, phụ đề hay lồng tiếng đầy đủ để đo lường giá trị thực tế của từng ngôn ngữ thay vì chỉ đếm tổng số lượng.
- **Bổ sung các biến tác động quan trọng:** Đưa thêm các yếu tố như ngân sách, uy tín nhà phát triển, tần suất giảm giá, lịch ra mắt DLC và chất lượng của game vào mô hình để kiểm soát nhiễu chặt chẽ hơn.
- **Khai thác nội dung bình luận người chơi:** Ứng dụng các mô hình NLP/LLM để phân tích nội dung bình luận chi tiết, từ đó liên kết các yếu tố như lỗi kỹ thuật, cốt truyện, thời lượng hay lối chơi với mức độ hài lòng của người dùng.

**Lê Thị Như Ý (Q5, Q6)**

- **Thu thập dữ liệu chuỗi thời gian:** Theo dõi biến động người chơi, lượt đánh giá và lịch sử giảm giá theo tuần/mùa để tách bạch tác động của thời gian thực với khác biệt thế hệ game.
- **Khai thác tỷ lệ mở khóa thành tựu (Steam Web API):** Bổ sung dữ liệu tỷ lệ hoàn thành thành tựu theo từng chương cốt truyện để đo chính xác điểm rơi (drop-off) của người chơi thay cho tỷ số thời lượng thô.
- **Phân tích nội dung bình luận (Text / Aspect-based Sentiment):** Kết hợp NLP trên văn bản review để bóc tách cụ thể lý do người chơi khen hoặc chê về nhịp độ, độ dài và giá trị nội dung game.

### 5.4. Nhìn lại quá trình thực hiện của từng thành viên

#### Thành viên 1 - Võ Nguyễn Vân Anh

**Khó khăn và cách khắc phục**

Ở Q3, bản dữ liệu tháng 03/2025 không cho biết thông tin nào đã có trước ngày phát hành hoặc mỗi game mất bao lâu để đạt Hit. Em thu hẹp câu hỏi sang nhận diện Hit tại thời điểm quan sát, so sánh các mô hình trên cùng ba lượt xác thực và ghi rõ những lựa chọn chịu ảnh hưởng của việc xem nhóm 2022–2024. Ở Q4, em cần phân biệt giữa việc tổng thành tựu cao hơn và việc tổng thành tựu tăng cùng tỷ lệ với số DLC. Em dùng mức tăng ước lượng khi số DLC gấp đôi để so sánh với mốc 100%, rồi kiểm tra lại theo thể loại, giai đoạn phát hành và các quy tắc lọc.

**Những gì em học được**

Em học cách kiểm tra nguồn, đơn vị quan sát và ý nghĩa của biến trước khi chọn phương pháp phân tích. Khi đánh giá một kết quả, em xem mức chênh lệch so với một mốc tham chiếu, mức độ bất định và liệu kết luận có còn đúng khi thay đổi giả định hợp lý. Em cũng học cách ghi lại phiên bản dữ liệu và các quyết định phân tích để người khác có thể chạy lại notebook và đối chiếu kết luận với kết quả.

**Cách em sử dụng công cụ LLM**

Em dùng Codex để trao đổi về các giả định, so sánh phương án chia mẫu, hỗ trợ triển khai và gỡ lỗi notebook. Các lượt hỗ trợ được ghi trong [LLM_USAGE.md](LLM_USAGE.md).

#### Thành viên 2 - Hồ Thị Như Ngọc

**Khó khăn và cách khắc phục**

Khó khăn đầu tiên em gặp phải là xử lý các biến định lượng bị lệch phải rất mạnh, chứa nhiều giá trị 0 và điểm ngoại lai. Trong bước EDA dữ liệu số, cột `positive` có độ lệch lên đến `156,81`, `price` là `20,72`; hai biến thời gian chơi có `91,06%` giá trị bằng 0 và `peak_ccu` có `78,89%` giá trị bằng 0. Để không xóa nhầm dữ liệu có giá trị thực tế, em đã đối chiếu kết quả giữa IQR và Z-score, đồng thời kiểm tra trực tiếp các trường hợp cực trị (chẳng hạn hai tựa game có giá `999,98 USD`). Cách làm này giúp em phân biệt đâu là cảnh báo thống kê thuần túy, đâu là dữ liệu lỗi, qua đó giữ lại được ngữ cảnh kinh doanh của bộ dữ liệu.

Khó khăn thứ hai nằm ở việc xử lý dữ liệu thiếu. Khi phát hiện mã `-1` được dùng để đánh dấu dữ liệu thiếu ở các cột đánh giá, em đã tách các giá trị đại diện này khỏi dữ liệu thực, chuyển chúng về `NaN` theo đúng phạm vi từng câu hỏi và lập ma trận để quan sát quy luật thiếu dữ liệu. Nhờ nhận ra đánh giá toàn thời gian thiếu `40,64%` còn đánh giá gần đây thiếu tới `92,54%`, em tránh được việc áp dụng quy tắc làm sạch cho toàn bộ notebook.

Ở câu hỏi Q1, khó khăn nhất là xử lý dữ liệu dạng danh sách và gộp dữ liệu từ hai nguồn khác nhau. Em đã chuẩn hóa khóa `appid`/`appID`, dùng `left join` để bảo toàn toàn bộ tập dữ liệu gốc từ file CSV, tách và đếm các giá trị trong `supported_languages` cùng `os`, sau đó kiểm tra riêng 429 trường hợp bị lệch số lượng nền tảng.

Sang câu hỏi Q2, bài toán trở nên phức tạp hơn do biến `owner` ở dạng khoảng, số lượt đánh giá lệch mạnh, thể loại chồng chéo và có mã thiếu `-1`. Để giải quyết, em kết hợp biến đổi `log1p`, tính tương quan Spearman, ước lượng khoảng tin cậy bootstrap 95%, chạy hồi quy OLS với sai số chuẩn vững HC3, kiểm định tương tác Wald và kiểm tra độ ổn định của kết quả bằng cách loại bỏ 1% game có lượt đánh giá cao nhất.

**Những gì em học được**

Qua đồ án này, em nắm vững hơn quy trình khám phá dữ liệu số (EDA): từ việc đọc thống kê mô tả, phân vị, độ lệch phân phối cho đến phát hiện ngoại lai bằng IQR/Z-score và truy vết các giá trị cực trị. Em cũng hiểu rằng dữ liệu thiếu đôi khi mang một ý nghĩa nghiệp vụ riêng chứ không đơn thuần là lỗi thu thập hay mặc định bằng 0.

Thông qua hai câu hỏi nghiên cứu Q1 và Q2, em rèn được kỹ năng tạo biến mới, tích hợp dữ liệu đa nguồn, kiểm soát biến gây nhiễu và lượng hóa mức độ bất định của mô hình. Quan trọng hơn, em nhận ra một kết quả có ý nghĩa thống kê chưa chắc đã mang lại tác động lớn trong thực tế, cũng như luôn phải cẩn trọng để không suy diễn quan hệ nhân quả từ các phân tích tương quan hay hồi quy quan sát.

Bên cạnh chuyên môn, em còn học được cách phối hợp làm việc nhóm trên Git theo từng branch, giải quyết xung đột mã nguồn khi gộp notebook và trao đổi phản biện để thống nhất phương pháp xử lý cũng như cách trực quan hóa dữ liệu.

**Cách em sử dụng công cụ LLM**

Trong quá trình làm bài, em sử dụng Copilot để tham khảo cú pháp tính thống kê mô tả, phát hiện ngoại lai, kiểm tra dữ liệu thiếu, gộp bảng CSV–Parquet, tính khoảng tin cậy và xây dựng mô hình hồi quy có biến tương tác. Em cũng dùng Gemini để tra cứu cú pháp và tham khảo kỹ thuật kiểm tra độ bền mô hình (loại bỏ 1% game có lượt đánh giá cao nhất).

Toàn bộ quá trình này đều được em ghi nhận minh bạch trong file `LLM_USAGE.md`. Em chỉ xem các công cụ này như trợ lý gợi ý hướng tiếp cận và gỡ lỗi cú pháp; sau đó em luôn tự viết lại mã nguồn, chạy thử trên notebook, tự kiểm tra đầu ra, đối chiếu từng con số và điều chỉnh lại nếu thấy kết quả chưa hợp lý, tuyệt đối không để LLM viết thay phần kết luận hay bài thu hoạch cá nhân.

**Nếu được làm lại từ đầu**

Nếu bắt đầu lại dự án, em sẽ thống nhất quy tắc phân tầng mẫu và xử lý dữ liệu thiếu ngay từ giai đoạn đầu thay vì xử lý rời rạc trên từng notebook. Đồng thời, em sẽ sớm chuẩn hóa quy trình gộp dữ liệu `CSV–Parquet`, viết sẵn các hàm kiểm tra khóa chính, xử lý giá trị đại diện và kiểm tra độ ổn định mô hình để tiết kiệm thời gian gỡ lỗi và đảm bảo tính nhất quán giữa các phần phân tích.

#### Thành viên 3 - Lê Thị Như Ý

**Khó khăn và cách khắc phục**

Khi bắt tay vào làm, khó khăn đầu tiên mà em gặp phải là dữ liệu thực tế khá bẩn và lệch. Nhiều cột lưu dưới dạng chuỗi danh sách hoặc từ điển bị sai định dạng, phân phối dữ liệu lệch cực mạnh và có tới hơn 91% game có thời lượng chơi bằng 0. Lúc đầu em định lọc bỏ đi cho gọn, nhưng làm vậy thì mất gần hết mẫu dữ liệu. Vì thế, em phải tìm hiểu kỹ lại cơ chế thu thập của Steam để viết một hàm parse an toàn bằng ast.literal_eval, kết hợp phân tầng mẫu có điều kiện và biến đổi logarit nhằm xử lý nhiễu mà vẫn giữ đúng bản chất ban đầu.

Bên cạnh vấn đề dữ liệu, lúc làm việc nhóm tụi em cũng liên tục gặp lỗi thiếu thư viện (ModuleNotFoundError) do mỗi người cài một môi trường khác nhau, chưa kể mỗi lần gộp nhánh là file .ipynb lại xung đột tùm lum. Để khắc phục, cả nhóm đã thống nhất dùng chung một môi trường Conda, tách nhánh rõ ràng cho từng phần việc và kiểm tra kỹ trước khi merge lên nhánh main.

**Những gì em học được**

Qua đồ án này, điều lớn nhất em học được là nắm vững quy trình giải quyết một bài toán thực tế. Em hiểu rõ cách đi từ bước làm sạch dữ liệu thô, khám phá (EDA) cho đến chạy kiểm định thống kê (như hồi quy OLS với sai số chuẩn vững HC3, kiểm định Wald, Bootstrap 1.000 lần) và kiểm tra độ bền của kết quả.

Quan trọng hơn, em hình thành được thói quen đọc số liệu gắn liền với bối cảnh. Mỗi khi thấy một kết quả đáng chú ý, chẳng hạn như ở Q5 nhóm top 10% thể loại Action chiếm tới 90% lượng người sở hữu, hay ở Q6 game càng dài thì điểm tích cực lại có xu hướng giảm, em luôn tự đặt câu hỏi về cơ chế thực tế đằng sau để tránh ngộ nhận tương quan thành nhân quả, đồng thời chú trọng trình bày mạch lạc để người đọc dễ theo dõi.

**Cách em sử dụng công cụ LLM**

Trong quá trình làm, em dùng Gemini như một trợ lý hỗ trợ tra cứu nhanh và gỡ lỗi, tất cả đều được ghi nhận đầy đủ trong file LLM_USAGE.md. Cụ thể, em dùng công cụ này để tra cứu cú pháp trực quan hóa nâng cao (như vẽ sns.heatmap tam giác trên, dùng hexbin xử lý chồng điểm), cách dùng scipy.stats.bootstrap tính khoảng tin cậy 95%, cũng như tìm nguyên nhân khắc phục các lỗi môi trường Conda/Jupyter và lỗi cú pháp Python.

Ngoài ra, em còn dùng AI để phản biện lại cách đặt câu hỏi nghiên cứu và bố cục trình bày, ví dụ như phân biệt rõ Engagement với Retention trên dữ liệu snapshot hay sắp xếp lại mục lục theo góp ý của giảng viên. Toàn bộ phần mã nguồn chạy trên dữ liệu thật, các kết quả kiểm định cũng như phần tự đánh giá đều do em trực tiếp thực hiện và kiểm chứng.

**Nếu được làm lại từ đầu**

Nếu bắt đầu lại dự án, em sẽ dành nhiều thời gian hơn để tìm hiểu sâu về đặc thù dữ liệu Steam và định nghĩa rõ các chỉ số ngay trước khi bắt tay vào code. Việc này giúp em tránh được bẫy nhầm lẫn giữa các khái niệm (như Engagement và Retention trên dữ liệu dạng snapshot) và đỡ phải sửa lại câu hỏi nghiên cứu giữa chừng. Ngoài ra, nếu có thêm thời gian, em cũng muốn thử thu thập thêm dữ liệu chuỗi thời gian (time-series) thay vì chỉ dùng một bản snapshot cố định, từ đó có góc nhìn sát thực tế hơn về vòng đời và xu hướng giữ chân người chơi của các tựa game.

## 6. Cấu trúc kho mã nguồn

```text
STEAM-GAME-PROJECT/
├── README.md
├── CONTRIBUTIONS.md
├── LLM_USAGE.md
├── environment.yml
├── requirements.txt
├── data/                           # Đặt dữ liệu theo mục 7.2
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis_q{1,2,4,5,6}.ipynb
│   └── 03_ml_question.ipynb
├── src/
│   └── data_loader.py              # Hàm tìm, nạp và xử lý dữ liệu dùng chung
└── slides.pdf                      # Tệp trình bày cần bổ sung trước khi nộp
```

Bảng kết quả và biểu đồ được hiển thị ngay trong notebook. Khi lưu notebook sau khi chạy, các biểu đồ được lưu cùng tệp .ipynb.

## 7. Hướng dẫn tái lập kết quả

**Xem kết quả đã lưu.** Mở notebook theo liên kết ở [mục 4](#4-câu-hỏi-nghiên-cứu). Các bảng và biểu đồ đã có trong tệp `.ipynb`. Nếu GitHub không hiện bản xem trước, tải tệp bằng nút tải trên trang GitHub hoặc lấy repo về máy, sau đó mở notebook trong JupyterLab. Có thể xuất bản HTML để xem trong trình duyệt mà không cần khởi động kernel. Ví dụ, chạy từ thư mục gốc của repo sau khi cài môi trường ở mục 7.1.

```bash
jupyter nbconvert --to html notebooks/02_analysis_q6.ipynb
```

Mở tệp `notebooks/02_analysis_q6.html` được tạo. Có thể thay tên tệp đầu vào bằng tên notebook khác. Để tính lại kết quả, làm theo mục 7.1–7.3.

### 7.1. Thiết lập môi trường

Lấy repo và chuyển vào thư mục dự án.

```bash
git clone --branch main https://github.com/ltny24/STEAM-GAME-PROJECT.git
cd STEAM-GAME-PROJECT
```

Tạo môi trường Conda của đồ án.

```bash
conda env create -f environment.yml
conda activate steam_project
conda install -c conda-forge pyarrow
```

Nếu dùng môi trường Python riêng, cài bằng `python -m pip install -r requirements.txt pyarrow`. `pyarrow` dùng để đọc tệp Parquet của Q1.

### 7.2. Chuẩn bị dữ liệu

Tạo `data/raw/` và `data/processed/` trong thư mục dự án nếu chưa có. Tải và đặt đúng tệp theo từng notebook.

| Đường dẫn trong dự án | Cách chuẩn bị | Notebook sử dụng |
| --- | --- | --- |
| `data/raw/games_march2025_cleaned.csv` | Tải [Steam Games Dataset 2025 trên Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset?resource=download), giải nén và lấy đúng tệp `games_march2025_cleaned.csv`. | 01, Q6 |
| `data/processed/steam_games_mar2025.csv` | Tải [CSV đã xử lý của nhóm](https://raw.githubusercontent.com/ltny24/STEAM-GAME-PROJECT/7fc02b55c201e26be47dfd34ef6c374f80bf70d1/data/processed/steam_games_mar2025.csv) và lưu đúng tên tệp. | Q3, Q4, Q5 |
| `data/raw/steam_games_mar2025.csv` | Sao chép chính CSV đã xử lý ở hàng trên sang `data/raw/` với cùng tên. Q1 và Q2 đọc bản sao này. | Q1, Q2 |
| `data/raw/hf_steam_games_dataset_train.parquet` | Q1 tự tải Parquet từ Hugging Face nếu tệp chưa có và máy có Internet. Cũng có thể [tải Parquet](https://huggingface.co/datasets/FronkonGames/steam-games-dataset/resolve/e60ecd84c185dcf03fb7d01366b0ec6b08f682b7/data/train-00000-of-00001.parquet) và đặt đúng tên ở cột bên trái. | Q1 |
| `data/raw/hltb_dataset.csv` | Cần đúng CSV HowLongToBeat mà nhóm đã dùng. Hiện repo chưa có tệp hay đường dẫn tải bản này. Có thể xem output đã lưu của Q6 trong notebook hoặc bản HTML. | Q6 |

Chuẩn bị tệp đã xử lý trước khi chạy các notebook cần tệp này. Notebook 01 đọc CSV từ Kaggle để khám phá dữ liệu.

### 7.3. Chạy notebook

1. Từ thư mục gốc, chạy `jupyter lab`. Trong JupyterLab, mở các tệp bên dưới từ thư mục `notebooks/` và chọn kernel của môi trường vừa cài.
2. Chạy [Notebook 01](notebooks/01_collection_exploration.ipynb) để xem kết quả khám phá dữ liệu.
3. Chọn **Restart Kernel and Run All Cells** cho từng notebook sau khi chuẩn bị đầu vào tương ứng ở mục 7.2. Các bài phân tích có thể chạy riêng: [Q1](notebooks/02_analysis_q1.ipynb), [Q2](notebooks/02_analysis_q2.ipynb), [Q4](notebooks/02_analysis_q4.ipynb), [Q5](notebooks/02_analysis_q5.ipynb) và [Q6](notebooks/02_analysis_q6.ipynb).
4. Chạy [Notebook 03](notebooks/03_ml_question.ipynb) để tính lại kết quả Q3. Huấn luyện lại mô hình trong phép loại từng nhóm đặc trưng và kiểm định bootstrap có thể mất nhiều phút.
