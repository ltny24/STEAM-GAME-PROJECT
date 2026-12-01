# Steam Game Data Analysis — Final Project
> **FIT@HCMUS · CSC17104 – Programming for Data Science**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Conda](https://img.shields.io/badge/Environment-Conda-green)](https://docs.conda.io/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Lab-orange)](https://jupyter.org/)
[![License](https://img.shields.io/badge/Data%20License-Kaggle%20Open-blue)](https://www.kaggle.com/)

---

## 1. Thanh vien nhom & Phan cong nhiem vu (Team & Task Breakdown)

| # | Ho va ten | MSSV | GitHub | Vai tro & Quyen so huu cau hoi |
|:---:|---|:---:|:---:|---|
| 1 | **Le Thi Nhu Y** | **24127595** | [@ltny24](https://github.com/ltny24) | **Business Strategy Lead**<br>• Phu trach **Q5** & **Q6**<br>• Phan tich Tuong quan & Tong ket EDA (Notebook 01)<br>• Dieu phoi slide thuyet trinh `slides.pdf` |
| 2 | **Ho Thi Nhu Ngoc** | **24127089** | @[htnngoc2418-art](https://github.com/htnngoc2418-art) | **Deep Integration Lead**<br>• Phu trach **Q1** & **Q2**<br>• Viet Muc Numerical Columns & Missing Data (Notebook 01)<br>• Quan ly nhat ky `LLM_USAGE.md` |
| 3 | **Vo Nguyen Van Anh** | **24127016** | @... | **Machine Learning Lead**<br>• Phu trach **Q3 (Machine Learning)** & **Q4**<br>• Phan tich Numerical EDA & Missing Data (Notebook 01)<br>• Quan tri moi truong Conda `environment.yml` |

> *Chi tiet lich trinh va phan chia cong viec tung giai doan xem tai [CONTRIBUTIONS.md](CONTRIBUTIONS.md).*

---

## 2. Cau truc thu muc (Repository Structure)

Cau truc du an tuan thu Muc 4 (Deliverables and repository structure) cua de bai CSC17104:

```text
STEAM-GAME-PROJECT/
├── README.md                           # Gioi thieu do an, thanh vien, cau hoi & huong dan
├── environment.yml                     # Cau hinh moi truong Conda chuan
├── requirements.txt                    # Danh sach thu vien phu tro (pip)
├── LLM_USAGE.md                        # Nhat ky minh bach su dung cong cu AI (Muc 6)
├── CONTRIBUTIONS.md                    # Bang phan cong chi tiet va tien do lam viec
├── .gitignore                          # Chan cac file rac, file tam va du lieu lon (>100MB)
├── data/
│   ├── raw/                            # Chua file du lieu goc (khong commit len Git)
│   │   └── games_march2025_cleaned.csv # (~468 MB, tai tu Kaggle)
│   └── processed/                      # Chua du lieu da tien xu ly / lam sach
├── src/                                # Cac Python modules tai su dung
│   ├── __init__.py
│   ├── data_loader.py                  # Ham tien ich load & validate du lieu
│   └── preprocessing.py                # Pipeline tien xu ly va loc cot
├── notebooks/
│   ├── 01_collection_exploration.ipynb # Phase 3.1 (Thu thap) & Phase 3.2 (EDA chi tiet)
│   ├── 02_analysis.ipynb               # Phase 3.4 (5 cau hoi phan tich Non-ML)
│   └── 03_ml_question.ipynb            # Phase 3.4 (1 bai toan Machine Learning hoan chinh)
└── slides.pdf                          # Slide bao cao thuyet trinh (15 phut)
```

---

## 3. Mo ta Bo Du Lieu & Nghien Cuu Lien Quan (Dataset & Existing Work)

### 3.1 Thong tin bo du lieu chinh
* **Bo du lieu**: Steam Games Dataset (Thang 03/2025).
* **Nguon thu thap**: [Kaggle — Steam Games Dataset (March 2025)](https://www.kaggle.com/).
* **Kich thuoc**: Hon **50,000 dong** va **47 cot** (Dung luong: ~468 MB o dang file CSV).
* **Ban quyen (License)**: Du lieu cong khai phuc vu muc dich nghien cuu va giao duc theo dieu khoan cua Kaggle Open Data.
* **Phuong thuc thu thap goc**: Tac gia thu thap tu dong thong qua Steam Store API va SteamSpy API.

### 3.2 Khai bao nghien cuu co san tren Kaggle (Declaration of Existing Work)
*(Cap nhat danh sach cac public notebook tren Kaggle lien quan den dataset nay va giai thich diem khac biet cua de tai nhom de tranh dao van theo Muc 2 cua de bai).*

### 3.3 Du lieu bo sung — Hugging Face

Dataset nay chi dung de doi chieu cac co nen tang `windows`, `mac`, `linux` trong RQ1; khong thay the dataset Kaggle chinh.

| Thuoc tinh | Thong tin |
|---|---|
| **Nguon** | [FronkonGames/steam-games-dataset tren Hugging Face](https://huggingface.co/datasets/FronkonGames/steam-games-dataset) |
| **Tep tren Hugging Face** | `data/train-00000-of-00001.parquet` |
| **Ten tep trong du an** | `hf_steam_games_dataset_train.parquet` |
| **Vi tri** | `data/raw/hf_steam_games_dataset_train.parquet` |

Khong can tai file thu cong. Sau khi dat CSV Kaggle vao `data/raw/`, mo va chay notebook
[`notebooks/02_analysis.ipynb`](./notebooks/02_analysis.ipynb). Notebook se tu tai tep tu Hugging Face vao
`data/raw/hf_steam_games_dataset_train.parquet` neu tep chua co; can ket noi Internet trong lan chay dau tien.
Tep parquet duoc bo qua boi Git, khong commit tep du lieu nay len repository.

---

## 4. Danh Sach Cau Hoi Nghien Cuu (Research Questions)

Theo quy dinh de bai CSC17104, nhom 3 thanh vien thuc hien 6 cau hoi nghien cuu: moi thanh vien chiu trach nhiem chinh 2 cau, gom 1 bai toan Machine Learning hoan chinh va 5 cau hoi phan tich Non-ML phu cac tieu chi da chieu (D1 - D6).

### Bang phan cong 6 cau hoi nghien cuu:

| STT | Cau hoi nghien cuu | Nguoi phu trach | Dinh huong & Loai phan tich | File Notebook |
|:---:|---|:---:|:---:|:---:|
| **Q1** | **Mo rong Do phu & Quy mo Nguoi choi**:<br>Số lượng ngôn ngữ và hệ điều hành được hỗ trợ có mối liên hệ như thế nào với lượng người sở hữu ước tính, và mối liên hệ này thay đổi ra sao khi xét đến thể loại và tuổi đời game? | **Ho Thi Nhu Ngoc**<br>(24127089) | Non-ML (Kiem soat Confounders: The loai & Tuoi doi) | `02_analysis.ipynb` |
| **Q2** | **Quy mô đánh giá và lượng người sở hữu**:<br>Những yếu tố về quy mô người sở hữu, tuổi đời và thể loại game có mối liên hệ như thế nào với mức độ tham gia đánh giá của người chơi, và mối quan hệ giữa mức độ tham gia đánh giá với tỷ lệ đánh giá tích cực có thay đổi giữa các thể loại hay không; liệu những mối quan hệ này có duy trì khi kiểm soát các yếu tố liên quan và thay đổi cách xử lý ngoại lệ? | **Ho Thi Nhu Ngoc**<br>(24127089) | Non-ML (D2–D6: tái cấu trúc, biến dẫn xuất, kiểm soát nhiễu, bất định, độ bền) | `02_analysis.ipynb` |
| **Q3** | **Du doan Hit Game truoc ngay phat hanh**:<br>Dựa trên các đặc điểm cấu hình ban đầu lúc phát hành như mức giá (price), thể loại (categories, genres, tags), số lượng ngôn ngữ hỗ trợ (supported_languages, full_audio_languages) và độ phủ nền tảng (windows, mac, linux), chúng ta có thể nhận diện/dự đoán khả năng một tựa game sẽ trở nên thành công (có estimated_owners thuộc top 20% cao nhất và pct_pos_total > 80%) hay không? | **Vo Nguyen Van Anh**<br>(24127016) | **Machine Learning**<br>(Classification Pipeline, Time-based Split, Error Analysis) | `03_ml_question.ipynb` |
| **Q4** | **Gia tri Noi dung Bo sung (DLC & Achievements)**:<br>Mật độ phân bổ thành tựu trên mỗi gói mở rộng (achievements/dlc_count) có chiều hướng tác động như thế nào đến tỷ lệ đánh giá tích cực gần đây của người chơi (pct_pos_recent), sau khi đã kiểm soát yếu tố chất lượng chuyên môn của trò chơi (metacritic_score)? | **Vo Nguyen Van Anh**<br>(24127016) | Non-ML (Feature Engineering & Quality Control) | `02_analysis.ipynb` |
| **Q5** | **Mức độ tập trung ownership theo thể loại game**:<br>Trong mỗi thể loại, nhóm 10% game có lượng người sở hữu ước tính cao nhất chiếm bao nhiêu phần ownership ước tính cộng gộp? Mức tập trung khác nhau thế nào giữa các thể loại lớn, và có còn khi so sánh cùng cohort phát hành, cùng nhóm giá? Kết quả có vững khi thay ngưỡng top 10% bằng top 5% hoặc top 20% không? | **Le Thi Nhu Y**<br>(24127595) | Non-ML (D2: cohort phát hành; D3: biến tỷ trọng ownership; D4: kiểm soát cohort & nhóm giá; D5: bootstrap CI; D6: kiểm tra ngưỡng và cận ownership) | `02_analysis.ipynb` |
| **Q6** | **Nghịch lý thời lượng game (The Game Length Paradox)**:<br>Trong các game PC ghép được giữa snapshot Steam tháng 03/2025 và dữ liệu HowLongToBeat (HLTB), thời lượng hoàn thành do cộng đồng báo cáo liên hệ như thế nào với quy mô người sở hữu và tỷ lệ tiêu thụ nội dung thực tế trên Steam? Mức độ kéo dài nội dung có đi cùng tỷ lệ đánh giá tích cực cao hơn sau khi kiểm soát thể loại, tuổi game, giá bán và quy mô phản hồi không? | **Le Thi Nhu Y**<br>(24127595) | Non-ML (D1–D6: ghép dữ liệu ngoại HLTB, tái cấu trúc phân tầng, biến dẫn xuất, hồi quy OLS kiểm soát Confounders & Wald test, bootstrap CI, độ nhạy đa chiều) | `02_analysis.ipynb` |

---

## 5. Cac Phat Hien Chinh (Key Findings)

*(Cap nhat sau khi hoan tat phan tich du lieu — tom tat 3-5 phat hien quan trong nhat kem phat hien bat ngo nhat).*

---

## 6. Huong Dan Cai Dat & Chay Do An (How to Run)

### Buoc 1: Clone kho luu tru
```bash
git clone https://github.com/ltny24/STEAM-GAME-PROJECT.git
cd STEAM-GAME-PROJECT
```

### Buoc 2: Thiet lap moi truong Conda
```bash
# Tao moi truong tu file environment.yml
conda env create -f environment.yml

# Kich hoat moi truong
conda activate steam_project
```
*(Neu su dung pip: `pip install -r requirements.txt`)*

### Buoc 3: Chuan bi du lieu
1. Tai file `games_march2025_cleaned.csv` tu Kaggle.
2. Dat file vao thu muc: `data/raw/games_march2025_cleaned.csv`.

### Buoc 4: Chay cac Notebook theo thu tu
Khoi dong Jupyter Lab:
```bash
jupyter lab
```
Chay lan luot cac notebook:
1. `notebooks/01_collection_exploration.ipynb`
2. `notebooks/02_analysis.ipynb`
3. `notebooks/03_ml_question.ipynb`

---

## 7. Liem Chinh Hoc Thuat & Su Dung AI (Academic Integrity)

* Du an tuan thu nghiem ngat chuan muc liem chinh hoc thuat cua FIT@HCMUS.
* Moi truong hop tham khao tai lieu hoac ho tro tu cong cu AI deu duoc ghi nhan tai **[LLM_USAGE.md](LLM_USAGE.md)**.
* Cac thanh vien deu co kha nang giai thich chi tiet tung dong ma nguon trong buoi van dap Q&A.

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
  <sub>FIT@HCMUS · Khoa hoc Du lieu 4.0 · Hoc ky II (2025–2026)</sub>
</p>
