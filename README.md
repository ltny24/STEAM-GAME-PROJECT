# Steam Game Data Analysis — Final Project
> **FIT@HCMUS · CSC17104 – Programming for Data Science**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Conda](https://img.shields.io/badge/Environment-Conda-green)](https://docs.conda.io/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Lab-orange)](https://jupyter.org/)
[![License](https://img.shields.io/badge/Data%20License-Kaggle%20Open-blue)](https://www.kaggle.com/)

---

## 1. Thành viên nhóm & Phân công nhiệm vụ (Team & Task Breakdown)

| # | Họ và tên | MSSV | GitHub | Vai trò & Quyền sở hữu câu hỏi |
|:---:|---|:---:|:---:|---|
| 1 | **Lê Thị Như Ý** | **24127595** | [@ltny24](https://github.com/ltny24) | **Business Strategy Lead**<br>• Phụ trách **Q5** & **Q6**<br>• Phân tích Tương quan & Tổng kết EDA (Notebook 01)<br>• Điều phối slide thuyết trình `slides.pdf` |
| 2 | **Hồ Thị Như Ngọc** | **24127089** | [@htnngoc2418-art](https://github.com/htnngoc2418-art) | **Deep Integration Lead**<br>• Phụ trách **Q1** & **Q2**<br>• Viết mục Numerical Columns & Missing Data (Notebook 01)<br>• Quản lý nhật ký `LLM_USAGE.md` |
| 3 | **Võ Nguyễn Vân Anh** | **24127016** | @... | **Machine Learning Lead**<br>• Phụ trách **Q3 (Machine Learning)** & **Q4**<br>• Phân tích Numerical EDA & Missing Data (Notebook 01)<br>• Quản trị môi trường Conda `environment.yml` |

> *Chi tiết lịch trình và phân chia công việc từng giai đoạn xem tại [CONTRIBUTIONS.md](CONTRIBUTIONS.md).*

---

## 2. Cấu trúc thư mục (Repository Structure)

Cấu trúc dự án tuân thủ Mục 4 (Deliverables and repository structure) của đề bài CSC17104:

```text
STEAM-GAME-PROJECT/
├── README.md                           # Giới thiệu đồ án, thành viên, câu hỏi & hướng dẫn
├── environment.yml                     # Cấu hình môi trường Conda chuẩn
├── requirements.txt                    # Danh sách thư viện phụ trợ (pip)
├── LLM_USAGE.md                        # Nhật ký minh bạch sử dụng công cụ AI (Mục 6)
├── CONTRIBUTIONS.md                    # Bảng phân công chi tiết và tiến độ làm việc
├── .gitignore                          # Chặn các file rác, file tạm và dữ liệu lớn (>100MB)
├── data/
│   ├── raw/                            # Chứa file dữ liệu gốc (không commit lên Git)
│   │   └── games_march2025_cleaned.csv # (~468 MB, tải từ Kaggle)
│   └── processed/                      # Chứa dữ liệu đã tiền xử lý / làm sạch
├── src/                                # Các Python modules tái sử dụng
│   ├── __init__.py
│   ├── data_loader.py                  # Hàm tiện ích load & validate dữ liệu
│   └── preprocessing.py                # Pipeline tiền xử lý và lọc cột
├── notebooks/
│   ├── 01_collection_exploration.ipynb # Phase 3.1 (Thu thập) & Phase 3.2 (EDA chi tiết)
│   ├── 02_analysis.ipynb               # Phase 3.4 (5 câu hỏi phân tích Non-ML)
│   └── 03_ml_question.ipynb            # Phase 3.4 (1 bài toán Machine Learning hoàn chỉnh)
└── slides.pdf                          # Slide báo cáo thuyết trình (15 phút)
```

---

## 3. Mô tả Bộ Dữ Liệu & Nghiên Cứu Liên Quan (Dataset & Existing Work)

### 3.1 Thông tin bộ dữ liệu chính
* **Bộ dữ liệu**: Steam Games Dataset (Tháng 03/2025).
* **Nguồn thu thập**: [Kaggle — Steam Games Dataset (March 2025)](https://www.kaggle.com/).
* **Kích thước**: Hơn **50,000 dòng** và **47 cột** (Dung lượng: ~468 MB ở dạng file CSV).
* **Bản quyền (License)**: Dữ liệu công khai phục vụ mục đích nghiên cứu và giáo dục theo điều khoản của Kaggle Open Data.
* **Phương thức thu thập gốc**: Tác giả thu thập tự động thông qua Steam Store API và SteamSpy API.

### 3.2 Khai báo nghiên cứu có sẵn trên Kaggle (Declaration of Existing Work)
*(Cập nhật danh sách các public notebook trên Kaggle liên quan đến dataset này và giải thích điểm khác biệt của đề tài nhóm để tránh đạo văn theo Mục 2 của đề bài).*

### 3.3 Dữ liệu bổ sung — Hugging Face

Dataset này chỉ dùng để đối chiếu các cờ nền tảng `windows`, `mac`, `linux` trong RQ1; không thay thế dataset Kaggle chính.

| Thuộc tính | Thông tin |
|---|---|
| **Nguồn** | [FronkonGames/steam-games-dataset trên Hugging Face](https://huggingface.co/datasets/FronkonGames/steam-games-dataset) |
| **Tệp trên Hugging Face** | `data/train-00000-of-00001.parquet` |
| **Tên tệp trong dự án** | `hf_steam_games_dataset_train.parquet` |
| **Vị trí** | `data/raw/hf_steam_games_dataset_train.parquet` |

Không cần tải file thủ công. Sau khi đặt CSV Kaggle vào `data/raw/`, mở và chạy notebook
[`notebooks/02_analysis.ipynb`](./notebooks/02_analysis.ipynb). Notebook sẽ tự tải tệp từ Hugging Face vào
`data/raw/hf_steam_games_dataset_train.parquet` nếu tệp chưa có; cần kết nối Internet trong lần chạy đầu tiên.
Tệp parquet được bỏ qua bởi Git, không commit tệp dữ liệu này lên repository.

---

## 4. Danh Sách Câu Hỏi Nghiên Cứu (Research Questions)

Theo quy định đề bài CSC17104, nhóm 3 thành viên thực hiện 6 câu hỏi nghiên cứu: mỗi thành viên chịu trách nhiệm chính 2 câu, gồm 1 bài toán Machine Learning hoàn chỉnh và 5 câu hỏi phân tích Non-ML phủ các tiêu chí đa chiều (D1 – D6).

### Bảng phân công 6 câu hỏi nghiên cứu:

| STT | Câu hỏi nghiên cứu | Người phụ trách | Định hướng & Loại phân tích | File Notebook |
|:---:|---|:---:|:---:|:---:|
| **Q1** | **Mở rộng Độ phủ & Quy mô Người chơi**:<br>Số lượng ngôn ngữ và hệ điều hành được hỗ trợ có mối liên hệ như thế nào với lượng người sở hữu ước tính, và mối liên hệ này thay đổi ra sao khi xét đến thể loại và tuổi đời game? | **Hồ Thị Như Ngọc**<br>(24127089) | Non-ML (Kiểm soát Confounders: Thể loại & Tuổi đời) | `02_analysis.ipynb` |
| **Q2** | **Quy mô đánh giá và lượng người sở hữu**:<br>Những yếu tố về quy mô người sở hữu, tuổi đời và thể loại game có mối liên hệ như thế nào với mức độ tham gia đánh giá của người chơi, và mối liên hệ giữa mức độ tham gia đánh giá với tỷ lệ đánh giá tích cực có thay đổi giữa các thể loại hay không; liệu những mối liên hệ này có duy trì khi kiểm soát các yếu tố liên quan và thay đổi cách xử lý ngoại lệ? | **Hồ Thị Như Ngọc**<br>(24127089) | Non-ML (D2–D6: tái cấu trúc, biến dẫn xuất, kiểm soát nhiễu, bất định, độ bền) | `02_analysis.ipynb` |
| **Q3** | **Dự đoán Hit Game trước ngày phát hành**:<br>Dựa trên các đặc điểm cấu hình ban đầu lúc phát hành như mức giá (price), thể loại (categories, genres, tags), số lượng ngôn ngữ hỗ trợ (supported_languages, full_audio_languages) và độ phủ nền tảng (windows, mac, linux), chúng ta có thể nhận diện/dự đoán khả năng một tựa game sẽ trở nên thành công (có estimated_owners thuộc top 20% cao nhất và pct_pos_total > 80%) hay không? | **Võ Nguyễn Vân Anh**<br>(24127016) | **Machine Learning**<br>(Classification Pipeline, Time-based Split, Error Analysis) | `03_ml_question.ipynb` |
| **Q4** | **Giá trị Nội dung Bổ sung (DLC & Achievements)**:<br>Mật độ phân bổ thành tựu trên mỗi gói mở rộng (achievements/dlc_count) có chiều hướng tác động như thế nào đến tỷ lệ đánh giá tích cực gần đây của người chơi (pct_pos_recent), sau khi đã kiểm soát yếu tố chất lượng chuyên môn của trò chơi (metacritic_score)? | **Võ Nguyễn Vân Anh**<br>(24127016) | Non-ML (Feature Engineering & Quality Control) | `02_analysis.ipynb` |
| **Q5** | **Mức độ tập trung ownership theo thể loại game**:<br>Trong mỗi thể loại, nhóm 10% game có lượng người sở hữu ước tính cao nhất chiếm bao nhiêu phần ownership ước tính cộng gộp? Mức tập trung khác nhau thế nào giữa các thể loại lớn, và có còn khi so sánh cùng cohort phát hành, cùng nhóm giá? Kết quả có vững khi thay ngưỡng top 10% bằng top 5% hoặc top 20% không? | **Lê Thị Như Ý**<br>(24127595) | Non-ML (D2: cohort phát hành; D3: biến tỷ trọng ownership; D4: kiểm soát cohort & nhóm giá; D5: bootstrap CI; D6: kiểm tra ngưỡng và cận ownership) | `02_analysis.ipynb` |
| **Q6** | **Nghịch lý thời lượng game (The Game Length Paradox)**:<br>Trong các game PC ghép được giữa snapshot Steam tháng 03/2025 và dữ liệu HowLongToBeat (HLTB), thời lượng hoàn thành do cộng đồng báo cáo liên hệ như thế nào với quy mô người sở hữu và tỷ lệ tiêu thụ nội dung thực tế trên Steam? Mức độ kéo dài nội dung có đi cùng tỷ lệ đánh giá tích cực cao hơn sau khi kiểm soát thể loại, tuổi game, giá bán và quy mô phản hồi không? | **Lê Thị Như Ý**<br>(24127595) | Non-ML (D1–D6: ghép dữ liệu ngoại HLTB, tái cấu trúc phân tầng, biến dẫn xuất, hồi quy OLS kiểm soát Confounders & Wald test, bootstrap CI, độ nhạy đa chiều) | `02_analysis.ipynb` |

---

## 5. Các Phát Hiện Chính (Key Findings)

*(Cập nhật sau khi hoàn tất phân tích dữ liệu — tóm tắt 3–5 phát hiện quan trọng nhất kèm phát hiện bất ngờ nhất).*

---

## 6. Hướng Dẫn Cài Đặt & Chạy Đồ Án (How to Run)

### Bước 1: Clone kho lưu trữ
```bash
git clone https://github.com/ltny24/STEAM-GAME-PROJECT.git
cd STEAM-GAME-PROJECT
```

### Bước 2: Thiết lập môi trường Conda
```bash
# Tạo môi trường từ file environment.yml
conda env create -f environment.yml

# Kích hoạt môi trường
conda activate steam_project
```
*(Nếu sử dụng pip: `pip install -r requirements.txt`)*

### Bước 3: Chuẩn bị dữ liệu
1. Tải file `games_march2025_cleaned.csv` từ Kaggle.
2. Đặt file vào thư mục: `data/raw/games_march2025_cleaned.csv`.

### Bước 4: Chạy các Notebook theo thứ tự
Khởi động Jupyter Lab:
```bash
jupyter lab
```
Chạy lần lượt các notebook:
1. `notebooks/01_collection_exploration.ipynb`
2. `notebooks/02_analysis.ipynb`
3. `notebooks/03_ml_question.ipynb`

---

## 7. Liêm Chính Học Thuật & Sử Dụng AI (Academic Integrity)

* Dự án tuân thủ nghiêm ngặt chuẩn mực liêm chính học thuật của FIT@HCMUS.
* Mọi trường hợp tham khảo tài liệu hoặc hỗ trợ từ công cụ AI đều được ghi nhận tại **[LLM_USAGE.md](LLM_USAGE.md)**.
* Các thành viên đều có khả năng giải thích chi tiết từng dòng mã nguồn trong buổi vấn đáp Q&A.

---

## 8. Giới Hạn, Hướng Phát Triển & Nhìn Lại (Limitations, Future Work & Individual Reflection)

### 8.1. Phần của Lê Thị Như Ý (MSSV: 24127595 — Q5, Q6 & Tổng kết EDA)

#### Limitations (Giới hạn về dữ liệu, phương pháp và phạm vi)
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

#### Future Work (Hướng phát triển nếu có thêm thời gian)
- **Thu thập dữ liệu chuỗi thời gian:** Theo dõi biến động người chơi, lượt đánh giá và lịch sử giảm giá theo tuần/mùa để tách bạch tác động của thời gian thực với khác biệt thế hệ game.
- **Khai thác tỷ lệ mở khóa thành tựu (Steam Web API):** Bổ sung dữ liệu tỷ lệ hoàn thành thành tựu theo từng chương cốt truyện để đo chính xác điểm rơi (drop-off) của người chơi thay cho tỷ số thời lượng thô.
- **Phân tích nội dung bình luận (Text / Aspect-based Sentiment):** Kết hợp NLP trên văn bản review để bóc tách cụ thể lý do người chơi khen hoặc chê về nhịp độ, độ dài và giá trị nội dung game.

#### Individual Reflection 
- **Khó khăn đã gặp & Cách vượt qua:**
    Khi bắt tay vào làm, khó khăn đầu tiên mà em gặp phải là dữ liệu thực tế khá bẩn và lệch. Nhiều cột lưu dưới dạng chuỗi danh sách hoặc từ điển bị sai định dạng, phân phối dữ liệu lệch cực mạnh và có tới hơn 91% game có thời lượng chơi bằng 0. Lúc đầu em định lọc bỏ đi cho gọn, nhưng làm vậy thì mất gần hết mẫu dữ liệu. Vì thế, em phải tìm hiểu kỹ lại cơ chế thu thập của Steam để viết một hàm parse an toàn bằng ast.literal_eval, kết hợp phân tầng mẫu có điều kiện và biến đổi logarit nhằm xử lý nhiễu mà vẫn giữ đúng bản chất ban đầu.
  
    Bên cạnh vấn đề dữ liệu, lúc làm việc nhóm tụi em cũng liên tục gặp lỗi thiếu thư viện (ModuleNotFoundError) do mỗi người cài một môi trường khác nhau, chưa kể mỗi lần gộp nhánh là file .ipynb lại xung đột tùm lum. Để khắc phục, cả nhóm đã thống nhất dùng chung một môi trường Conda, tách nhánh rõ ràng cho từng phần việc và kiểm tra kỹ trước khi merge lên nhánh main.
- **Những gì đã học được:**
    Qua đồ án này, điều lớn nhất em học được là nắm vững quy trình giải quyết một bài toán thực tế. Em hiểu rõ cách đi từ bước làm sạch dữ liệu thô, khám phá (EDA) cho đến chạy kiểm định thống kê (như hồi quy OLS với sai số chuẩn vững HC3, kiểm định Wald, Bootstrap 1.000 lần) và kiểm tra độ bền của kết quả.
  
    Quan trọng hơn, em hình thành được thói quen đọc số liệu gắn liền với bối cảnh. Mỗi khi thấy một kết quả đáng chú ý, chẳng hạn như ở Q5 nhóm top 10% thể loại Action chiếm tới 90% lượng người sở hữu, hay ở Q6 game càng dài thì điểm tích cực lại có xu hướng giảm, em luôn tự đặt câu hỏi về cơ chế thực tế đằng sau để tránh ngộ nhận tương quan thành nhân quả, đồng thời chú trọng trình bày mạch lạc để người đọc dễ theo dõi.
- **Cách sử dụng công cụ LLM:**
    Trong quá trình làm, em dùng Gemini như một trợ lý hỗ trợ tra cứu nhanh và gỡ lỗi, tất cả đều được ghi nhận đầy đủ trong file LLM_USAGE.md. Cụ thể, em dùng công cụ này để tra cứu cú pháp trực quan hóa nâng cao (như vẽ sns.heatmap tam giác trên, dùng hexbin xử lý chồng điểm), cách dùng scipy.stats.bootstrap tính khoảng tin cậy 95%, cũng như tìm nguyên nhân khắc phục các lỗi môi trường Conda/Jupyter và lỗi cú pháp Python.
  
    Ngoài ra, em còn dùng AI để phản biện lại cách đặt câu hỏi nghiên cứu và bố cục trình bày, ví dụ như phân biệt rõ Engagement với Retention trên dữ liệu snapshot hay sắp xếp lại mục lục theo góp ý của giảng viên. Toàn bộ phần mã nguồn chạy trên dữ liệu thật, các kết quả kiểm định cũng như phần tự đánh giá đều do em trực tiếp thực hiện và kiểm chứng.
- **Nếu được làm lại từ đầu**
    Nếu bắt đầu lại dự án, em sẽ dành nhiều thời gian hơn để tìm hiểu sâu về đặc thù dữ liệu Steam và định nghĩa rõ các chỉ số ngay trước khi bắt tay vào code. Việc này giúp em tránh được bẫy nhầm lẫn giữa các khái niệm (như Engagement và Retention trên dữ liệu dạng snapshot) và đỡ phải sửa lại câu hỏi nghiên cứu giữa chừng. Ngoài ra, nếu có thêm thời gian, em cũng muốn thử thu thập thêm dữ liệu chuỗi thời gian (time-series) thay vì chỉ dùng một bản snapshot cố định, từ đó có góc nhìn sát thực tế hơn về vòng đời và xu hướng giữ chân người chơi của các tựa game.
### 8.2. Phần của Hồ Thị Như Ngọc (MSSV: 24127089 — Q1, Q2, Numerical Columns và Missing Data)

#### Limitations

- **Dữ liệu người sở hữu chỉ ở mức ước lượng khoảng:** Biến `estimated_owners` được ghi nhận theo từng khoảng rộng thay vì con số cụ thể. Ngoài ra, ở câu hỏi Q2, có `36.419/89.618` tựa game mang mã thiếu `-1` ở hai cột `num_reviews_total` và `pct_pos_total`, nên kết quả phân tích chỉ đại diện cho 53.199 game có dữ liệu hợp lệ.
- **Thiên kiến sống sót:** Việc loại bỏ các game không đủ ngưỡng đánh giá vô tình khiến tập dữ liệu nghiêng về những tựa game đã vượt mức tương tác tối thiểu của cộng đồng. Vì vậy, kết quả rút ra không thể áp dụng chung cho nhóm game mới hoặc ít người biết đến.
- **Tỷ lệ thiếu dữ liệu đánh giá gần đây quá lớn:** Hai cột `num_reviews_recent` và `pct_pos_recent` bị thiếu tới `92,54%` dữ liệu, buộc các phân tích liên quan phải báo cáo riêng trên cỡ mẫu hợp lệ thay vì suy rộng cho toàn bộ thị trường.
- **Dữ liệu chỉ phản ánh tại một thời điểm:** Bộ dữ liệu là bản snapshot của Steam vào tháng 03/2025 nên không thể theo dõi sự biến động của lượng người mua, đánh giá hay độ phủ ngôn ngữ theo thời gian. Các so sánh theo tuổi đời thực chất là phép đối chiếu giữa các game phát hành ở những giai đoạn khác nhau.
- **Vẫn còn sai lệch nhỏ khi gộp dữ liệu đa nguồn:** Hai nguồn CSV và HuggingFace Parquet khớp được `88.813/89.618` tựa game (đạt `99,1%`). Tuy nhiên, trong nhóm game khớp nhau vẫn có 429 trường hợp lệch số lượng nền tảng hỗ trợ, có thể do khác biệt về thời điểm thu thập hoặc cách ghi nhận giữa hai nguồn.
- **Hạn chế trong cách định nghĩa biến:** Những game có danh sách ngôn ngữ trống được quy ước là 0 ngôn ngữ, nhưng thực tế chưa chắc các game này hoàn toàn không hỗ trợ ngôn ngữ nào. Ngoài ra, một tựa game thường thuộc nhiều thể loại cùng lúc nên các nhóm thể loại có sự chồng chéo nhất định.
- **Giới hạn của phương pháp phân tích:** Biến `owner` không phải dữ liệu liên tục, ý nghĩa của khoảng `0–0` chưa thật sự rõ ràng, và tổng hai cột `positive` + `negative` không khớp với `num_reviews_total` ở phần lớn dòng dữ liệu. Do đó, các kết quả tương quan và hồi quy chỉ phản ánh mối liên hệ có điều kiện chứ không chứng minh quan hệ nhân quả.

#### Future work

- **Thu thập dữ liệu theo chuỗi thời gian:** Theo dõi biến động của lượng người sở hữu, lượt đánh giá, tỷ lệ tích cực, giá bán và lượng người chơi đồng thời theo từng tuần để đánh giá chính xác sự thay đổi theo thời gian thay vì chỉ phân tích trên một thời điểm cố định.
- **Mở rộng dữ liệu đánh giá chi tiết:** Thu thập thêm lịch sử đánh giá để làm rõ cơ chế xuất hiện của mã thiếu `-1`, đồng thời khảo sát riêng nhóm game dưới ngưỡng đánh giá và so sánh hiệu quả trước/sau các bản cập nhật lớn.
- **Phân tích sâu hơn về ngôn ngữ và thị trường:** Bổ sung dữ liệu về giá bán theo từng khu vực cũng như mức độ bản địa hóa như giao diện, phụ đề hay lồng tiếng đầy đủ để đo lường giá trị thực tế của từng ngôn ngữ thay vì chỉ đếm tổng số lượng.
- **Bổ sung các biến tác động quan trọng:** Đưa thêm các yếu tố như ngân sách, uy tín nhà phát triển, tần suất giảm giá, lịch ra mắt DLC và chất lượng của game vào mô hình để kiểm soát nhiễu chặt chẽ hơn.
- **Khai thác nội dung bình luận người chơi:** Ứng dụng các mô hình NLP/LLM để phân tích nội dung bình luận chi tiết, từ đó liên kết các yếu tố như lỗi kỹ thuật, cốt truyện, thời lượng hay lối chơi với mức độ hài lòng của người dùng.

#### Individual reflection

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

*(Các thành viên khác — Võ Nguyễn Vân Anh — bổ sung phần tương ứng tại đây sau khi hoàn tất.)*

---
<p align="center">
  <sub>FIT@HCMUS · Khoa học Dữ liệu 4.0 · Học kỳ II (2025–2026)</sub>
</p>
