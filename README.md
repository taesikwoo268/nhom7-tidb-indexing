# Nhóm 7 — Chi phí chỉ mục phụ trên TiDB và MySQL InnoDB

Đề tài đo chi phí của chỉ mục phụ trên TiDB v8.5.5 so với MySQL 8.4.11 InnoDB, trên bảng vận đơn `shipments`, ở ba mặt: dung lượng (B.1, RQ3), đọc (RQ1, RQ2) và ghi (RQ4). Phạm vi lấy từ [đề cương nhóm](docs/ke_hoach_do_an_tidb_vs_mysql_1.md); tên module và các bước triển khai nằm trong [kế hoạch kỹ thuật](docs/2026-11-16-tidb-indexing-van-don.vi.md). Báo cáo LaTeX đã nộp và được giữ ngoài repo.

## Cấu trúc

```text
project/
├── bench/        # Dùng chung: cấu hình hồ sơ, kết nối, sinh dữ liệu, DDL, nạp dữ liệu, kiểm tra, RQ4
├── docker/       # Compose TiDB 8.5.5 (1 PD, 1 TiDB, 3 TiKV) và MySQL 8.4.11, hồ sơ XS
├── experiments/  # Điểm chạy và tổng hợp B.1, RQ1, RQ2, RQ3, RQ4
├── scripts/      # Chuyển hệ, nạp dữ liệu, chạy chính thức từng phần, demo, ảnh minh chứng
├── sysbench/     # Workload insert/update bằng Lua cho RQ4
├── tests/        # Kiểm thử generator, DDL, mô hình dung lượng, parser và cấu hình
├── results/      # CSV kết quả và tổng hợp; raw/, runs/ là dữ liệu cục bộ (xem results/README.md)
├── docs/         # Đề cương, kế hoạch kỹ thuật, checklist từng thành viên
└── code/         # Compose TiDB v7.5.0 của giai đoạn đầu, không dùng cho kết quả chính thức
```

## Chuẩn bị

Cần Python 3.10 trở lên, Docker Desktop với WSL2 và Compose v2. Cài môi trường:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -e ".[dev]"
```

Các script PowerShell tự dùng Python trong `.venv`. Đặt giới hạn WSL2 trong `%UserProfile%\.wslconfig`:

```ini
[wsl2]
memory=10GB
swap=4GB
```

File `.env` (tạo từ `.env.example`) chỉ đặt `MACHINE_ID` (M1, M2 hoặc M3), `PROFILE=XS` và cổng MySQL nếu 3306 đã bị chiếm (ví dụ `MYSQL_PORT=3307`). Mọi cấu hình còn lại lấy từ Git, không sửa tay.

Trước mỗi lượt đo, cắm sạc rồi chạy lệnh kiểm tra. Lệnh này từ chối khi sai hồ sơ, Docker thiếu bộ nhớ hoặc CPU, máy đang chạy pin, hoặc có file cấu hình khác Git. `team_hash` phải giống nhau trên cả ba máy.

```powershell
.venv\Scripts\python -m bench.cli check
```

Mỗi lúc chỉ chạy một hệ. Compose dùng tên dự án `nhom7xs`; khi chuyển hệ, volume được giữ lại. Nạp dữ liệu (cùng seed nên hai hệ có cùng dữ liệu, kiểm tra bằng số dòng và tổng `cod_amount`):

```powershell
.\scripts\use_engine.ps1 -Engine mysql
.\scripts\load.ps1 -Engine mysql -Rows 1000000
.\scripts\use_engine.ps1 -Engine tidb -Switch
.\scripts\load.ps1 -Engine tidb -Rows 1000000
```

Không so số tuyệt đối giữa các máy; chỉ so hai hệ trên cùng một máy.

## Chạy từng phần

Mọi script chính thức chạy cả MySQL lẫn TiDB và tự chuyển hệ. Bị ngắt thì chạy lại đúng lệnh đó.

### B.1 — Dung lượng bảng và chỉ mục (M2)

Đo ở 1 và 3 triệu dòng trong database riêng `logistics_b1` (script tự nạp), rồi tính mô hình dung lượng từ định dạng lưu trữ và đối chiếu với số đo.

```powershell
.\scripts\b1_official.ps1
.venv\Scripts\python -m experiments.b1_summary results/b1_storage_M2.csv results/b1_model.csv
```

Kết quả: `results/b1_storage_<máy>.csv` (số đo), `results/b1_model.csv` (mô hình, kèm ngoại suy 10 triệu dòng), `results/b1_summary.csv` và `results/fig/b1_model_vs_measured.png`. Dung lượng TiDB đọc bằng `tikv-ctl size` trên các Region đã tách riêng, là kích thước logic của một bản sao trước khi nén.

### RQ1 — Covering index khi đọc (M2, M1, M3)

```powershell
# Chạy thử khoảng 5 phút
.\scripts\rq1_official.ps1 -Reps 1 -Params 20 -Output results/runs/rq1_trial.csv
# Chính thức: 1 triệu dòng (M3), 3 triệu dòng (M2 chính, M1 đối chiếu)
.\scripts\rq1_official.ps1
.\scripts\rq1_official.ps1 -Rows 3000000
# Bảng, mô hình t = a + b×R và hình
.venv\Scripts\python -m experiments.rq1_summary results/rq1_M2.csv
```

- **Thiết kế:** A là chỉ mục không covering, B là covering. Riêng Q1, A là UNIQUE, A2 là chỉ mục thường cùng khóa với B; hiệu ứng covering lấy từ A2 và B. Chỉ mục được ép bằng hint và mọi kế hoạch được kiểm tra trước khi đo.
- **Bộ nhớ đệm kết quả của TiDB bị tắt** trong lúc đo (`docker/tidb-rq1.yml`); script trả TiDB về cấu hình chung khi kết thúc.
- **R** là số dòng khớp. Q2R chọn mốc thời gian để có khoảng 10, 100, 1.000 và 10.000 dòng.
- Thời gian RPC, xử lý và chờ của TiDB lấy từ 10 lệnh `EXPLAIN ANALYZE` mỗi lượt; `rest_ms` chỉ là xấp xỉ.

Kết quả: `results/rq1_<máy>.csv`, `_summary.csv`, `_fit.csv`; kế hoạch thô trong `results/raw/<run_id>/`.

### RQ2 — Ngưỡng độ chọn lọc (M3)

Dùng bảng 3 triệu dòng (database `logistics_3000000`, cùng bảng với RQ1 ở 3 triệu dòng). Truy vấn `cod_amount BETWEEN lo AND hi` ở 10 mức từ 0,001% đến 50%, ba chế độ: ép dùng `idx_cod`, bỏ qua chỉ mục (quét bảng), và để optimizer tự chọn.

```powershell
$env:DB_NAME = "logistics_3000000"
.\scripts\use_engine.ps1 -Engine mysql -Switch
.\scripts\load.ps1 -Engine mysql -Rows 3000000
.venv\Scripts\python -m experiments.rq2_selectivity mysql 3000000
.\scripts\use_engine.ps1 -Engine tidb -Switch
.\scripts\load.ps1 -Engine tidb -Rows 3000000
.venv\Scripts\python -m experiments.rq2_selectivity tidb 3000000
.venv\Scripts\python -m experiments.rq2_summary results/rq2_M3.csv
```

Mặc định 5 vòng, 20 khoảng giá trị mỗi mức đến 2% và 3 khoảng từ 5% trở lên. Kết quả: `results/rq2_<máy>.csv`, `_summary.csv` (điểm giao nhau, điểm optimizer đổi phương án), `_fit.csv`.

### RQ3 — Kiểu khóa chính (M2)

Database riêng `logistics_rq3`, script tự nạp. TiDB có ba biến thể (`id` clustered, `id` nonclustered, `tracking_code` clustered), MySQL có hai. Đo dung lượng `idx_sender_created` và độ trễ tra cứu.

```powershell
# Chạy thử
.\scripts\rq3_official.ps1 -Rows 100000 -Reps 1 -Params 50 -Tag test
# Chính thức: 1 triệu dòng, 3 vòng
.\scripts\rq3_official.ps1
.venv\Scripts\python -m experiments.rq3_summary results/rq3_M2.csv results/rq3_size_M2.csv
```

Kết quả: `results/rq3_<máy>.csv` (tra cứu), `results/rq3_size_<máy>.csv` (dung lượng) và hai file `_summary.csv`.

### RQ4 — Chi phí ghi khi tăng số chỉ mục (M2)

Sysbench 64 luồng, 60 giây mỗi lượt, 3 vòng, 6 bộ chỉ mục, 2 loại tải (W1 thêm đơn, W2 cập nhật trạng thái); TiDB đo ở C3 (3 bản sao) và C1 (1 bản sao, chỉ bộ 0 và 5), tổng 84 lượt.

```powershell
# Chạy thử một tổ hợp
.venv\Scripts\python -m bench.cli rq4 tidb 1000000 --seconds 10 --reps 1 --indexes 1 --replicas 1 --mode update --output results/runs/rq4_trial.csv
# Chính thức
.\scripts\rq4_official.ps1
.venv\Scripts\python -m experiments.rq4_summary results/rq4_official_bin.csv
```

Mỗi lượt ghi trên một bản sao mới của `shipments`. p95/p99 lấy từ histogram độ trễ của sysbench; byte ghi là chênh lệch bộ đếm block I/O của container database trong cửa sổ đo. Số chính thức nằm trong `results/rq4_official_bin.csv`: MySQL đo lại với collation `utf8mb4_bin` cho khớp TiDB; đợt MySQL đầu với `utf8mb4_unicode_ci` giữ trong `results/rq4_official.csv` để kiểm tra ảnh hưởng của collation.

### Demo

Demo chạy trong project Docker riêng `nhom7demo`, không đụng dữ liệu đo.

```powershell
.\scripts\demo.ps1 co_ban_tidb      # hoặc co_ban_mysql: CRUD, giao dịch, UNIQUE, kế hoạch thực thi
.\scripts\demo.ps1 chiu_loi_tidb    # tắt một TiKV khi đang có tải ghi (C3)
.\scripts\demo.ps1 them_node        # thêm tikv4 khi đang có tải
.\scripts\demo.ps1 dung             # tắt cụm demo
.\scripts\demo.ps1 don              # xóa container và volume của project demo
```

Log nằm trong `results/runs/demo_*.txt`, số liệu chịu lỗi và thêm node trong `results/demo_*.csv`. `.\scripts\minh_chung.ps1` in gọn kết quả kiểm tra cấu hình, kế hoạch thực thi và log demo để chụp minh chứng.

## Kiểm thử

```powershell
.venv\Scripts\python -m pytest
```
