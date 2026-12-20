# ADM 2026 | Four progressive local Spark labs

4 bài thực hành để học viên cao học PTIT chạy offline (sau khi cài phần mềm).

## Thông tin học viên
- Họ tên: Trần Thị Ly — Mã học viên: B26CHHT065 — Lớp: M26QT03KH03
- Học phần: INT4332 Khai phá dữ liệu nâng cao — Giảng viên: TS. Nguyễn Tất Thắng
- Repo: https://github.com/tranthily15/ADM-2026-B26CHHT065 (một repo cho cả 4 Lab; tag `lab01`, `lab02`, `lab03`, `lab04`)

## Lab 01 — Thiết lập Spark local và khảo sát dữ liệu

### Phiên bản đã dùng
| Thành phần | Giá trị |
|---|---|
| Hệ điều hành | Windows 11 Home Single Language (10.0.26200) |
| CPU / RAM | AMD Ryzen 5 5500U, 6 nhân / 7,3 GB |
| Python | 3.11.9 (môi trường ảo `.venv`) |
| Java | Oracle JDK 17.0.12 LTS, `JAVA_HOME = C:\Program Files\Java\jdk-17` |
| PySpark | 3.5.10 (cùng numpy 1.26.4, pandas 2.2.3, scikit-learn 1.5.2) |
| Chế độ Spark | `local[2]` |

### Lệnh cài và chạy (Windows PowerShell, tại thư mục gốc repo)
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -c "import pyspark; print(pyspark.__version__)"
.\.venv\Scripts\python.exe scripts\lab1_smoke.py
.\.venv\Scripts\python.exe scripts\lab1_explore.py
```
Máy không có lệnh `py` nên dùng `python` (3.11.9). Cảnh báo `winutils.exe` và `NativeCodeLoader` trên Windows chỉ là WARN, job vẫn chạy bình thường; không tải `winutils.exe` từ nguồn không rõ.

### Input và nguồn dữ liệu
`data/raw/hour.csv` là dữ liệu **mô phỏng** do `scripts/generate_data.py` tạo (seed 2026, 17.544 dòng, 17 cột theo schema UCI Bike Sharing), không phải quan sát thực tế. Nguồn tham chiếu: Fanaee-T, H. (2013), Bike Sharing [Dataset], UCI Machine Learning Repository, DOI 10.24432/C5W894, CC BY 4.0. Chi tiết xem `data/PROVENANCE.md`.

### Kết quả
- Smoke test (`reports/lab1/lab1_environment_5groups.json`): `local[2]`, 10.000 bản ghi, 2 partition, 5 nhóm × 2.000.
- Khảo sát dữ liệu (`scripts/lab1_explore.py`): 17.544 dòng × 17 cột; biến mục tiêu `cnt`; `temp` trung bình 0,4992, `hum` 0,5994, `windspeed` 0,2504, `cnt` trung bình 143,09 (độ lệch chuẩn 77,16, min 1, max 388).
- Thay đổi cá nhân: sửa `lab1_smoke.py` từ 5 nhóm × 2.000 thành 10 nhóm × 1.000 (`reports/lab1/lab1_environment_10groups.json`), sau đó khôi phục về 5 nhóm × 2.000 (`reports/lab1/lab1_environment_restored.json`).
- `casual` và `registered` gây rò rỉ dữ liệu vì `cnt = casual + registered`; `instant` chỉ là mã bản ghi nên không dùng làm đặc trưng.
- Ảnh chụp màn hình trong `reports/lab1/figures/`, báo cáo PDF `reports/lab1/ADM_B26CHHT065_Lab01.pdf`.

### Hạn chế
- Dữ liệu là mô phỏng nên không suy rộng thành kết luận về hành vi người dùng thật.
- `local[2]` chạy trên một máy với 2 luồng, không phải cluster nhiều máy.
- `inferSchema` chỉ dùng khi khảo sát; Lab 2 sẽ khai báo schema tường minh.

### Đóng góp
- Mã có sẵn từ gói starter: `common.py`, `lab1_smoke.py`, `generate_data.py`.
- Mã chạy thêm theo đề: `scripts/lab1_explore.py`.
- Tự thực hiện: [ĐIỀN phần bạn tự làm, ví dụ cài môi trường, chạy lệnh, sửa 3 dòng để đổi sang 10 nhóm, ghi nhật ký lỗi].
- AI (Claude) hỗ trợ: hướng dẫn cài đặt, gợi ý lệnh, soạn bản nháp báo cáo.

---

## Môi trường chuẩn
- Windows 10/11 x64 (PowerShell) hoặc Ubuntu 22.04/24.04.
- Python 3.11 x64, OpenJDK/Temurin 17, RAM >= 8 GB (khuyến nghị 16 GB), trống >= 6 GB.
- PySpark 3.5.10, chế độ `local[2]`; không yêu cầu Docker, Kafka, Hadoop cluster, cloud, GPU.
- Lưu thư mục ở đường dẫn đơn giản, không dấu, ví dụ `C:\ADM_Labs`.

## Windows PowerShell (chạy tại thư mục có README)
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
java -version
.\.venv\Scripts\python.exe scripts\lab1_smoke.py
.\.venv\Scripts\python.exe scripts\generate_data.py
.\.venv\Scripts\python.exe scripts\lab2_batch.py
.\.venv\Scripts\python.exe scripts\lab2_query.py
.\.venv\Scripts\python.exe scripts\lab2_stream.py
.\.venv\Scripts\python.exe scripts\lab3_clean.py
.\.venv\Scripts\python.exe scripts\lab3_validate.py
.\.venv\Scripts\python.exe scripts\lab4_models.py
.\.venv\Scripts\python.exe scripts\lab4_nn.py
.\.venv\Scripts\python.exe scripts\lab4_temporal.py
```

## Ubuntu
```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/lab1_smoke.py
.venv/bin/python scripts/generate_data.py
.venv/bin/python scripts/lab2_batch.py
.venv/bin/python scripts/lab2_query.py
.venv/bin/python scripts/lab2_stream.py
.venv/bin/python scripts/lab3_clean.py
.venv/bin/python scripts/lab3_validate.py
.venv/bin/python scripts/lab4_models.py
.venv/bin/python scripts/lab4_nn.py
.venv/bin/python scripts/lab4_temporal.py
```

Đối với Windows, cần cấu hình `JAVA_HOME` là thư mục JDK 17 (không phải `bin`). Khuyến nghị `java -version` và biến `JAVA_HOME` đều trỏ JDK 17; khởi động lại PowerShell sau khi thay đổi biến hệ thống. Nếu Windows phát sinh lỗi Hadoop native/winutils, thử chạy trong WSL2 Ubuntu, KHÔNG lấy winutils.exe từ nguồn không rõ xuất xứ.

## Dữ liệu và tính minh bạch
- `scripts/generate_data.py` tạo **dữ liệu nhân tạo** theo schema của UCI Bike Sharing với 17.544 quan sát, không truy cập mạng.
- Học viên có thể **thay** `data/raw/hour.csv` bằng dữ liệu thật `hour.csv` của UCI, URL: https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset (CC BY 4.0). Phải nêu dữ liệu thật / mô phỏng trong báo cáo, ghi nguồn.
- `lake/scale_demo` chỉ nhân bản dữ liệu 10 lần để thử nghiệm kỹ thuật; KHÔNG coi là 175 nghìn quan sát độc lập.
- `lab2_stream.py` dùng **file source**; đây là mô phỏng luồng phát sự kiện trên máy local, không phải Kafka production và không chứng minh độ trễ đầu-cuối production.
- **Cảnh báo:** `lab2_stream.py` xóa thư mục `stream/inbox`, `stream/checkpoint`, `lake/stream_bronze` khi chạy lại để có thí nghiệm tái lập. Sao lưu nếu cần.
- `lab3_clean.py` chủ động đưa lỗi vào dữ liệu ở bộ nhớ phục vụ bài tập; dữ liệu đầu vào Bronze không bị sửa.
- `lab4_nn.py` dùng MLP 2 tầng ẩn chạy CPU với scikit-learn, không phải huấn luyện deep learning phân tán.

## Kết quả kiểm tra cơ bản
- `reports/lab1_environment.json`: Spark local; 10.000 bản ghi; 5 nhóm × 2.000.
- `reports/lab2_batch.json`: Bronze bằng số bản ghi CSV; scale_demo = 10 × Bronze.
- `reports/lab2_stream.json`: 4 JSON files; 120 events được Spark tiếp nhận.
- `reports/lab3_quality.json`: thống kê lỗi và số bản ghi Silver.
- `reports/lab4_models.json`: mô hình LR, RF, baseline; RMSE/MAE/R²; tách train/test theo thời gian.
- `reports/lab4_nn.json`: kết quả MLP CPU.
- `reports/lab4_temporal.json`: thống kê dữ liệu động theo năm/tháng.

## Sử dụng trong chấm điểm
Mã nguồn là ví dụ tham chiếu có thể chạy, **không phải đáp án cho điểm tối đa**. Học viên cần giải thích, thực hiện tối thiểu 2 thay đổi được kiểm chứng, kiểm tra đầu ra, phân tích hạn chế và demo được trên máy mình. Xem 4 tài liệu Lab Guide và tài liệu Kế hoạch - Rubric.

## Tài liệu nguồn
1. Đề cương PTIT Advanced Data Mining 2026 (user-provided).
2. Apache Spark 3.5.10: https://spark.apache.org/docs/3.5.10/
3. Spark Structured Streaming: https://spark.apache.org/docs/3.5.10/structured-streaming-programming-guide.html
4. UCI Bike Sharing: https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset — Fanaee-T, H., 2013, DOI:10.24432/C5W894, CC BY 4.0.

## Deep Learning mở rộng tùy chọn — PyTorch CPU

Có thể cài riêng PyTorch CPU, không thay đổi requirements.txt bắt buộc:

```powershell
.\.venv\Scripts\python.exe -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe scripts\lab4_torch_optional.py
```

Mô hình minh họa gồm hai hidden layers (32,16), 100 epochs, chạy CPU; kết quả tại `reports/lab4_torch_optional.json`. **Không cần làm phần này để hoàn thành các yêu cầu cốt lõi.**