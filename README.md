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

#### Individual Reflection (Nhìn lại cá nhân)
- **Khó khăn đã gặp & Cách vượt qua:**
  - *Dữ liệu thực tế nhiều nhiễu và phân phối lệch:* Nhiều cột chứa chuỗi danh sách/từ điển sai định dạng, phân phối lệch mạnh và hơn 91% game có thời lượng chơi bằng 0. Ban đầu gặp khó khăn vì nếu lọc bỏ đơn thuần sẽ làm mất phần lớn mẫu, nên đã tìm hiểu kỹ cơ chế thu thập của Steam để viết parser an toàn bằng `ast.literal_eval`, phân tầng mẫu có điều kiện và biến đổi logarit nhằm giữ đúng bản chất dữ liệu.
  - *Lỗi môi trường & xung đột Git khi làm việc nhóm:* Nhóm từng gặp lỗi thiếu thư viện trong notebook (`ModuleNotFoundError`) và xung đột file `.ipynb` khi gộp nhánh. Sau đó nhóm thống nhất dùng chung một môi trường Conda (`min_ds-env`), tách nhánh rõ ràng cho từng phần và kiểm tra kỹ trước khi merge lên `main`.
- **Những gì đã học được:**
  - Nắm vững quy trình phân tích một bài toán thực tế từ làm sạch dữ liệu, khám phá (EDA) đến kiểm định thống kê (OLS với sai số chuẩn vững HC3, kiểm định Wald, Bootstrap 1.000 lần) và kiểm tra độ bền của kết quả.
  - Hình thành thói quen đọc số liệu gắn với bối cảnh: khi thấy kết quả đáng chú ý (như nhóm top 10% ở thể loại Action chiếm tới 90% lượng người sở hữu ở Q5, hay game càng dài điểm tích cực càng có xu hướng giảm ở Q6), luôn đặt câu hỏi về cơ chế đằng sau, tránh ngộ nhận tương quan thành nhân quả và chú trọng trình bày mạch lạc để người đọc dễ theo dõi.
- **Cách sử dụng công cụ LLM:**
  - Sử dụng **Gemini** như một công cụ hỗ trợ tra cứu và gỡ lỗi (được ghi nhận đầy đủ trong `LLM_USAGE.md`), tập trung vào 3 nội dung chính:
    1. Tra cứu cú pháp trực quan hóa nâng cao (`sns.heatmap` tam giác trên, `hexbin` xử lý chồng điểm) và cách dùng `scipy.stats.bootstrap` tính khoảng tin cậy 95%.
    2. Tìm nguyên nhân và khắc phục các lỗi môi trường Conda/Jupyter cũng như lỗi cú pháp Python.
    3. Phản biện lại cách đặt câu hỏi nghiên cứu và bố cục trình bày (như phân biệt *Engagement* với *Retention* trên dữ liệu snapshot, hay sắp xếp lại mục lục theo góp ý của giảng viên).
  - Toàn bộ mã nguồn chạy trên dữ liệu thật, kết quả kiểm định và phần tự đánh giá đều được trực tiếp thực hiện và kiểm chứng.

*(Các thành viên khác — Hồ Thị Như Ngọc và Võ Nguyễn Vân Anh — bổ sung phần tương ứng tại đây sau khi hoàn tất.)*

---

## 8. Gioi Han, Huong Phat Trien & Nhin Lai (Limitations, Future Work & Individual Reflection)

### 8.1. Phan cua Le Thi Nhu Y (MSSV: 24127595 — Q5, Q6 & Tong ket EDA)

#### Limitations (Gioi han ve du lieu, phuong phap va pham vi)
- **Ve du lieu:**
  - *Anh chup cat ngang (Cross-sectional snapshot 03/2025):* Khong theo doi cung mot tua game qua nhieu nam, nen so sanh theo cohort phat hanh phan anh khac biet giua cac the he game chu khong do truc tiep su suy giam nguoi choi theo thoi gian.
  - *Do phan giai tho cua `estimated_owners`:* Luu duoi dang khoang luy thua (vi du `0 - 20000`, `20000 - 50000`), lam giam do chi tiet o nhom game quy mo nho.
  - *Thien lech tu bao cao (HowLongToBeat):* Thoi luong cot truyen trong Q6 do cong dong game thu tam huyet tu dong gop, co the chenh lech so voi toc do choi cua nguoi dung dai chung.
- **Ve phuong phap:**
  - *Khong suy dien nhan qua:* Cac mo hinh OLS (sai so chuan HC3), tuong quan Spearman va kiem dinh Wald chi phan anh moi lien he co dieu kien trong du lieu quan sat.
  - *Quy uoc the loai chinh:* Gan moi game vao the loai dau tien de giu don vi quan sat duy nhat da don gian hoa dac tinh cua cac game lai da the loai.
  - *Bien gay nhieu chua quan sat:* Chua kiem soat duoc ngan sach marketing, danh tieng studio hay chat luong do hoa/am thanh do tap du lieu khong co cac truong nay.
- **Ve pham vi:**
  - Phan tich thuc hien o cap do tung tua game (game-level), khong mo ta hanh vi chi tiet cua tung nguoi choi ca nhan.

#### Future Work (Huong phat trien neu co them thoi gian)
- **Thu thap du lieu chuoi thoi gian:** Theo doi bien dong nguoi choi, luot danh gia va lich su giam gia theo tuan/mua de tach bach tac dong cua thoi gian thuc voi khac biet the he game.
- **Khai thac ty le mo khoa thanh tuu (Steam Web API):** Bo sung du lieu ty le hoan thanh thanh tuu theo tung chuong cot truyen de do chinh xac diem roi (drop-off) cua nguoi choi thay cho ty so thoi luong tho.
- **Phan tich noi dung binh luan (Text / Aspect-based Sentiment):** Ket hop NLP tren van ban review de boc tach cu the ly do nguoi choi khen hoac che ve nhip do, do dai va gia tri noi dung game.

#### Individual Reflection (Nhin lai ca nhan)
- **Kho khan da gap & Cach vuot qua:**
  - *Du lieu thuc te nhieu nhieu va phan phoi lech:* Nhieu cot chua chuoi danh sach/tu dien sai dinh dang, phan phoi lech manh va hon 91% game co thoi luong choi bang 0. Ban dau gap kho khan vi neu loc bo don thuan se lam mat phan lon mau, nen da tim hieu ky co che thu thap cua Steam de viet parser an toan bang `ast.literal_eval`, phan tang mau co dieu kien va bien doi logarit nham giu dung ban chat du lieu.
  - *Loi moi truong & xung dot Git khi lam viec nhom:* Nhom tung gap loi thieu thu vien trong notebook (`ModuleNotFoundError`) va xung dot file `.ipynb` khi gop nhanh. Sau do nhom thong nhat dung chung mot moi truong Conda (`min_ds-env`), tach nhanh ro rang cho tung phan va kiem tra ky truoc khi merge len `main`.
- **Nhung gi da hoc duoc:**
  - Nam vung quy trinh phan tich mot bai toan thuc te tu lam sach du lieu, kham pha (EDA) den kiem dinh thong ke (OLS voi sai so chuan vung HC3, kiem dinh Wald, Bootstrap 1.000 lan) va kiem tra do ben cua ket qua.
  - Hinh thanh thoi quen doc so lieu gan voi boi canh: khi thay ket qua dang chu y (nhu nhom top 10% o the loai Action chiem toi 90% luong nguoi so huu o Q5, hay game cang dai diem tich cuc cang co xu huong giam o Q6), luon dat cau hoi ve co che dang sau, tranh ngo nhan tuong quan thanh nhan qua va chu trong trinh bay mach lac de nguoi doc de theo doi.
- **Cach su dung cong cu LLM:**
  - Su dung **Gemini** nhu mot cong cu ho tro tra cuu va go loi (duoc ghi nhan day du trong `LLM_USAGE.md`), tap trung vao 3 noi dung chinh:
    1. Tra cuu cu phap truc quan hoa nang cao (`sns.heatmap` tam giac tren, `hexbin` xu ly chong diem) va cach dung `scipy.stats.bootstrap` tinh khoang tin cay 95%.
    2. Tim nguyen nhan va khac phuc cac loi moi truong Conda/Jupyter cung nhu loi cu phap Python.
    3. Phan bien lai cach dat cau hoi nghien cuu va bo cuc trinh bay (nhu phan biet *Engagement* voi *Retention* tren du lieu snapshot, hay sap xep lai muc luc theo gop y cua giang vien).
  - Toan bo ma nguon chay tren du lieu that, ket qua kiem dinh va phan tu danh gia deu duoc truc tiep thuc hien va kiem chung.

*(Cac thanh vien khac — Ho Thi Nhu Ngoc va Vo Nguyen Van Anh — bo sung phan tuong ung tai day sau khi hoan tat.)*

---
<p align="center">
  <sub>FIT@HCMUS · Khoa học Dữ liệu 4.0 · Học kỳ II (2025–2026)</sub>
</p>
