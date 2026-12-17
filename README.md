# Đồ án DS111: Hồi quy giá máy lạnh treo tường trên Tiki

Phân tích dữ liệu và dự đoán giá bán **máy lạnh treo tường** trên Tiki (**229 sản phẩm gốc**, còn **210 sản phẩm sạch** sau khi loại 6 tin hệ thống Multi và 13 tin trùng lặp), trích xuất từ bộ dữ liệu **60.014 sản phẩm** (16 cột) do nhóm tự crawl.

## Cấu trúc thư mục hiện tại

```text
├── data/
│   ├── raw/
│   │   ├── tiki_may_lanh_229.csv       # 229 sản phẩm Máy lạnh treo tường đã lọc
│   │   └── tiki_products_60k.jsonl     # (Local only, .gitignore) 60.014 sản phẩm gốc
│   └── processed/
│       ├── may_lanh_base.csv           # 210 sản phẩm sạch (có HP, Inverter, brand_group, origin_group)
│       ├── D1_R1_M1.csv ... D4_R2_M2.csv  # 4 pipeline dữ liệu (R1/R2 × M1/M2)
│       ├── ket_qua_kich_ban.csv        # Bảng kết quả 12 kịch bản + 3 baseline (RepeatedKFold 5×5)
│       ├── ket_qua_theo_fold.csv       # Chi tiết từng fold
│       ├── so_sanh_kich_ban.csv        # Chênh RMSE so với kịch bản tốt nhất (SE hiệu chỉnh Nadeau–Bengio), dùng để chọn mô hình
│       ├── he_so_mo_hinh.csv           # Bảng hệ số mô hình được chọn (D1 · LR) kèm 95% CI & p-value
│       ├── duong_gia_theo_hp.csv       # Đường giá dự đoán theo HP (Linear vs Polynomial)
│       └── du_doan_ngoai_mau.csv       # Giá dự đoán ngoài mẫu 5-fold CV cho 210 sản phẩm
├── figures/                            # 9 biểu đồ báo cáo đồng bộ style (PNG 300 DPI & PDF)
├── 01_workbook_xu_ly_du_lieu.ipynb     # Workbook 6 bước xử lý dữ liệu (Người A)
├── 02_eda.ipynb                        # Phân tích khám phá dữ liệu 7 mục (Người B)
├── 03_kich_ban_xu_ly.ipynb             # 4 pipeline & so sánh 12 kịch bản + 3 baseline (Người A)
├── 04_mo_hinh.ipynb                    # Mô hình tốt nhất, hệ số & đường giá theo HP (Người A)
├── 05_insight.ipynb                    # Trả lời 5 câu hỏi insight & xuất bộ biểu đồ báo cáo (Người B)
├── .gitignore
└── README.md
```

## Tiến độ đã thực hiện

- **Người A (Tuần 1–3 — Đã xong):**
  - `01_workbook_xu_ly_du_lieu.ipynb`: lọc 229 tin máy lạnh, trích HP/Inverter/BTU/mã model, loại 6 tin Multi và 13 tin trùng lặp, xuất `may_lanh_base.csv` (210 tin).
  - `03_kich_ban_xu_ly.ipynb` & `04_mo_hinh.ipynb`: tạo 4 pipeline D1–D4, đánh giá 12 kịch bản + 3 baseline trên `RepeatedKFold 5×5`, xuất `he_so_mo_hinh.csv`, `duong_gia_theo_hp.csv`, `du_doan_ngoai_mau.csv`.
- **Người B (Tuần 1–3 — Đã xong):**
  - `02_eda.ipynb`: hoàn thành đầy đủ 7 mục EDA theo Bài 04.
  - `05_insight.ipynb`: hoàn thành trả lời 5 câu hỏi insight (Inverter, phần bù thương hiệu, độ tuyến tính theo HP, chênh lệch giá cùng model giữa các shop, kiểm chứng giảm giá thật/ảo) và xuất đồng bộ 9 biểu đồ báo cáo (PNG 300 DPI & PDF) vào `figures/`.

## Quy trình làm việc với Git

```powershell
# Kéo code mới nhất trước khi làm
git pull

# Lưu thay đổi và đẩy lên GitHub
git add <tên_file>
git commit -m "mo ta ngan gon thay doi"
git push
```
