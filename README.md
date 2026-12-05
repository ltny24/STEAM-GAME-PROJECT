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

- **Dữ liệu và thước đo.** Steam tháng 03/2025 ghi nhận mỗi game tại một mốc. So sánh theo năm phát hành cho thấy khác biệt giữa các nhóm tuổi, còn diễn biến của từng game cần dữ liệu nhiều mốc. Lượng sở hữu chỉ có dạng khoảng. Danh sách ngôn ngữ trống và các giá trị đặc biệt như mã đánh giá `-1` cũng cần được diễn giải theo từng nguồn.
- **Tích hợp dữ liệu và phạm vi mẫu.** Q1 ghép được 88.813/89.618 game với Hugging Face, trong đó 429 game có số nền tảng khác nhau giữa hai nguồn. Q2 loại 36.419 game thiếu dữ liệu đánh giá. Ở Q3, 12.418/40.175 game phát hành giai đoạn 2022–2024 thiếu nhãn, và kết quả trên nhóm 2022–2024 đã được xem trong quá trình thăm dò. Q6 chỉ xét game PC ghép được theo tên, còn thời lượng HLTB dựa trên báo cáo tự nguyện.
- **Phương pháp và diễn giải.** Chọn một thể loại chính trong Q5 và Q6 giúp mỗi game chỉ xuất hiện ở một nhóm, đồng thời lược đi đặc điểm đa thể loại. Ngân sách, quảng bá và chất lượng nội dung vẫn có thể liên quan đến cả biến giải thích lẫn kết quả. Các phân tích mô tả mối liên hệ quan sát được. Kết quả Q3 giới hạn ở việc nhận diện Hit tại mốc quan sát trên game đủ nhãn. Tỷ số Steam/HLTB của Q6 so sánh hai số liệu tổng hợp theo game, nên chưa cho biết tỷ lệ người chơi hoàn thành cốt truyện.

### 5.3. Hướng phát triển

- **Theo dõi cùng game qua nhiều mốc.** Lưu giá, lượt đánh giá, tỷ lệ tích cực, lượng sở hữu và hoạt động người chơi theo tuần hoặc theo tháng. Để đánh giá khả năng dự báo Hit trước phát hành, lưu riêng các đặc trưng tại thời điểm dự báo và đo nhãn sau cùng một khoảng theo dõi cho mọi game.
- **Bổ sung thông tin sản phẩm và thị trường.** Phân biệt ngôn ngữ giao diện, phụ đề và lồng tiếng, thu thập giá theo khu vực, lịch giảm giá và ngày ra mắt từng DLC. Nếu tách được thành tựu của game gốc và của DLC, có thể kiểm tra hệ thống thành tựu mở rộng ra sao sau từng đợt phát hành.
- **Làm rõ dữ liệu đánh giá và thời lượng chơi.** Đối chiếu lịch sử đánh giá để hiểu các trường hợp thiếu hoặc dưới ngưỡng hiển thị. Ghi rõ phiên bản CSV HLTB và kiểm tra mẫu game ghép theo tên. Khi xác định được các thành tựu tương ứng với từng chương, có thể dùng tỷ lệ mở khóa làm chỉ báo tiến độ chơi để đối chiếu với tỷ số thời lượng.
- **Phân tích nội dung phản hồi.** Xem xét văn bản đánh giá theo chủ đề như nhịp độ, cốt truyện, lỗi kỹ thuật và giá trị nội dung để hiểu vì sao các game có thời lượng tương tự lại được đánh giá khác nhau.

### 5.4. Nhìn lại quá trình thực hiện của từng thành viên

#### Thành viên 1 — Võ Nguyễn Vân Anh

*Bản nháp để thành viên xác nhận trước khi nộp.*

**Khó khăn và cách khắc phục**

Ở Q3, bản dữ liệu tháng 03/2025 không cho biết thông tin nào đã có trước ngày phát hành hoặc mỗi game mất bao lâu để đạt Hit. Em thu hẹp câu hỏi sang nhận diện Hit tại thời điểm quan sát, so sánh các mô hình trên cùng ba lượt xác thực và ghi rõ những lựa chọn chịu ảnh hưởng của việc xem nhóm 2022–2024. Ở Q4, em cần phân biệt giữa việc tổng thành tựu cao hơn và việc tổng thành tựu tăng cùng tỷ lệ với số DLC. Em dùng mức tăng ước lượng khi số DLC gấp đôi để so sánh với mốc 100%, rồi kiểm tra lại theo thể loại, giai đoạn phát hành và các quy tắc lọc.

**Những gì em học được**

Em học cách kiểm tra nguồn, đơn vị quan sát và ý nghĩa của biến trước khi chọn phương pháp phân tích. Khi đánh giá một kết quả, em xem mức chênh lệch so với một mốc tham chiếu, mức độ bất định và liệu kết luận có còn đúng khi thay đổi giả định hợp lý. Em cũng học cách ghi lại phiên bản dữ liệu và các quyết định phân tích để người khác có thể chạy lại notebook và đối chiếu kết luận với kết quả.

**Cách em sử dụng LLM**

Em dùng Codex để trao đổi về các giả định, so sánh phương án chia mẫu, hỗ trợ triển khai và gỡ lỗi notebook. Các lượt hỗ trợ được ghi trong [LLM_USAGE.md](LLM_USAGE.md).

#### Thành viên 2 — Hồ Thị Như Ngọc

**Khó khăn và cách khắc phục**

Khi khám phá dữ liệu số, em gặp các phân phối lệch phải, nhiều giá trị 0 và một số điểm cực trị. Em đối chiếu IQR với điểm Z và xem lại các bản ghi cụ thể trước khi quyết định cách xử lý. Em cũng kiểm tra mẫu hình thiếu dữ liệu và chuyển mã `-1` sang giá trị thiếu ở các cột đánh giá liên quan đến từng câu hỏi.

Ở Q1, em chuẩn hóa khóa `appid` và `appID` để ghép hai nguồn, giữ toàn bộ game từ CSV chính và kiểm tra riêng 429 trường hợp có số nền tảng khác nhau. Ở Q2, em dùng biến đổi `log1p`, hồi quy với sai số chuẩn vững HC3 và kiểm định tương tác Wald. Em kiểm tra độ bền của kết quả bằng cách loại 1% game có nhiều lượt đánh giá nhất.

**Những gì em học được**

Em hiểu rõ hơn cách phân biệt bản ghi bất thường với lỗi dữ liệu, cũng như cách kiểm tra độ phủ và sai khác khi ghép hai nguồn. Em học cách đọc độ lớn của ước lượng và khoảng tin cậy trước khi bàn đến ý nghĩa thực tiễn. Nếu thực hiện lại, em sẽ thống nhất quy tắc phân tầng, xử lý giá trị thiếu và kiểm tra khóa ngay từ đầu để các notebook áp dụng nhất quán.

**Cách em sử dụng LLM**

Em tham khảo Copilot về thống kê mô tả, phát hiện ngoại lệ, ghép dữ liệu và hồi quy có tương tác. Em cũng dùng Gemini để tra cú pháp và tìm hiểu cách kiểm tra độ bền. Em đối chiếu các gợi ý với kết quả chạy notebook. Chi tiết được ghi trong [LLM_USAGE.md](LLM_USAGE.md).

#### Thành viên 3 — Lê Thị Như Ý

**Khó khăn và cách khắc phục**

Một số trường danh sách và từ điển được lưu dưới dạng chuỗi, còn dữ liệu thời lượng chơi có nhiều giá trị 0. Em dùng `ast.literal_eval` để đọc các trường có cấu trúc, xác định điều kiện giữ mẫu theo từng câu hỏi và dùng biến đổi logarit ở những biến lệch mạnh. Khi nhóm gặp lỗi thiếu thư viện và xung đột tệp notebook, các thành viên thống nhất dùng chung môi trường Conda và kiểm tra notebook trước khi gộp nhánh.

**Những gì em học được**

Qua Q5 và Q6, em học cách diễn giải chỉ số theo đúng nhóm mẫu và cách đo. Chẳng hạn, tỷ trọng **90,1%** ở nhóm 10% game Action dẫn đầu là kết quả trước khi chuẩn hóa theo giai đoạn phát hành và nhóm giá. Tỷ số thời lượng ở Q6 được tính ở cấp game, nên việc nghiên cứu hành vi từng người chơi cần dữ liệu chi tiết hơn. Nếu thực hiện lại, em sẽ chốt định nghĩa các chỉ số sớm hơn và tìm dữ liệu nhiều mốc để nghiên cứu vòng đời game.

**Cách em sử dụng LLM**

Em dùng Gemini để tra cú pháp trực quan hóa và bootstrap, hỗ trợ tìm nguyên nhân lỗi Python và Conda, đồng thời góp ý về cách đặt câu hỏi, cách trình bày kết quả và cách phân biệt mức độ tương tác với khả năng giữ chân người chơi. Chi tiết được ghi trong [LLM_USAGE.md](LLM_USAGE.md).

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
