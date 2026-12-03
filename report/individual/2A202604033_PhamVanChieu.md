# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phạm Văn Chiêu
- MSSV: 2A202604033
- Lớp: L3-Track2-H202
- Repo bài nộp: [GitHub](https://github.com/pvchiu/K5-L3L4-Track2-DAY19-PhamVanChieu-2A202604033-Lakehouse-AI-Data)
- Commit chứa code và minh chứng đã kiểm thử: `9740cff`.
- Môi trường chạy minh chứng: Windows, Python 3.12.10, NumPy 2.0.2, pytest 8.4.2.

## 2. Tóm tắt cách làm

Bài thực hành gồm M1–M5 và phần mở rộng S1. Run manifest ghim bảng, snapshot, model, số chiều, phiên bản prompt và index cho một lượt chạy. Bài kiểm tra xóa theo dõi dữ liệu và file qua ba pha gồm logical delete, expire snapshot và orphan cleanup. Bài kiểm tra embedding dùng khóa `(chunk_hash, model_id, dimension)` để chỉ tạo vector cho khóa chưa có.

Engine của lab lưu metadata và dữ liệu bằng JSON/JSONL. Embedder tạo vector xác định từ hash để kiểm tra logic tái sử dụng và đếm số lần gọi.

## 3. Kết quả và bằng chứng

Mã nguồn: [template.py](../../lab/src/template.py). Kết quả tổng: [Log core](../../lab/results/pytest-core.txt) có 8 test đạt, [log edge/FROZEN](../../lab/results/pytest-edge.txt) có 20 test đạt.

Commit theo milestone: M1 `a30b005`, M2 `5828d12`, M3 `e1af524`, M4 `b299c11`, M5 `0117fc0`, S1 `de8a04e`. Các commit được tách lại từ bản đã hoàn thành và được chạy test tương ứng khi tách.

### M1 — Time Travel và Run Manifest

**Kết quả.** COD là 1.5% ở snapshot đã ghim và 2.0% ở latest. Current snapshot vẫn là v2. Hai test M1 đạt.

**Giải thích.** `read_rows(snapshot_id=...)` đọc phiên bản dữ liệu được ghim trong manifest. Lần đọc lịch sử không ghi lại con trỏ current, nên khi đọc latest bảng vẫn trả v2.

**Minh chứng.** [Log core](../../lab/results/pytest-core.txt) và [run manifest](../../lab/results/run_manifest.json).

### M2 — Direct Path và Catalog

**Kết quả.** Direct path đọc được 8 dòng và lệnh ghi phát sinh `PermissionError`. Sau khi append qua catalog, bảng có 9 dòng và snapshot tiến lên. Một test M2 đạt.

**Giải thích.** `DirectPathTableReader` mở tệp qua `table.metadata_path`. Khi append qua catalog, engine tạo snapshot mới và cập nhật con trỏ metadata của bảng.

**Minh chứng.** [Log core](../../lab/results/pytest-core.txt).

### M3 — Delete-But-Still-There

**Kết quả.** Sau logical delete, `CHUNK-RECALL-01` biến mất khỏi latest nhưng vẫn đọc được từ snapshot cũ và file vẫn còn. Sau expire, snapshot cũ không đọc được qua bảng và file vẫn còn. File bị xóa sau orphan cleanup. Hai test M3 đạt.

**Giải thích.** Lần append riêng đặt chunk thu hồi vào một file có thể theo dõi độc lập. Kiểm tra `recall_file.exists()` sau từng pha cho thấy thời điểm file bị xóa vật lý, sau khi lịch sử không còn tham chiếu tới file.

**Minh chứng.** [Log core](../../lab/results/pytest-core.txt).

### M4 — Hash-Keyed Incremental Re-Embed

**Kết quả.** Embedder được gọi 8 lần cho v1/64d, 2 lần khi cập nhật v2/64d và 8 lần khi chuyển v2 sang 128d. Kết quả có 18 dòng vector gồm cả hai dimension. Hai test M4 đạt.

**Giải thích.** Hai chunk COD đổi nội dung nên có hash mới. Khi chuyển sang 128d, cả 8 khóa đều thay đổi theo dimension. Kết quả vẫn giữ các vector 64d đã có.

**Minh chứng.** [Log core](../../lab/results/pytest-core.txt).

### M5 — Partition Pruning

**Kết quả.** Khi lọc `HN-CG` và `HN`, engine bỏ qua 3 trong 4 file và trả về `CHUNK-COD-01A`, `CHUNK-COD-01B`. Một test M5 đạt.

**Giải thích.** Engine dùng bucket của `depot_id` và tiền tố vùng trong manifest để bỏ qua file có phân vùng không khớp. Với các file được quét, engine kiểm tra `depot_id` và tiền tố vùng trên từng dòng.

**Minh chứng.** [Log core](../../lab/results/pytest-core.txt).

### Stretch S1: v2→v3 (tùy chọn, +5)

Sau khi nâng bảng từ v2 lên v3 và xóa `CHUNK-SLA-04B`, snapshot v2 vẫn đọc được 8 dòng, còn snapshot v3 đọc được 7 dòng. Các dòng ở snapshot v3 có `_row_id` và engine tạo tệp `puffin/dv-*.json` mô phỏng deletion vector.

Khi đọc snapshot v3, engine dùng thông tin xóa trong sidecar để bỏ qua CHUNK-SLA-04B. Snapshot v2 vẫn giữ trạng thái trước thao tác xóa, nên đọc theo ID của snapshot đó vẫn trả về đủ 8 dòng.

Trong file SQL tham khảo, `AT (VERSION => ...)` tương ứng với việc đọc theo snapshot ID bằng `read_rows(snapshot_id=...)`. `MERGE INTO` minh họa cập nhật theo `chunk_id` ở M1, còn `EXPLAIN` cho phép xem kế hoạch lọc ở M5. Kết quả chạy Python được lưu trong [log stretch](../../lab/results/pytest-stretch.txt), với 2 test đạt.

## 4. Quyết định kỹ thuật

**Chọn một khung và xóa khung còn lại.**

- M3 — Append riêng chunk thu hồi. [Nêu file cần theo dõi, lý do chọn commit riêng và cách kiểm tra file sau từng pha.]
- M4 — Khóa `(chunk_hash, model_id, dimension)`. Ở M4, em dùng khóa (chunk_hash, model_id, dimension) để quyết định khi nào có thể dùng lại vector. Khi corpus chuyển từ v1 sang v2 ở 64 chiều, chỉ hai chunk đổi nội dung nên chỉ cần nhúng lại hai chunk. Khi chuyển sang 128 chiều, dimension trong khóa thay đổi nên cả tám chunk cần vector mới. Giữ các vector 64 chiều cho phép hai bộ vector cùng tồn tại trong lúc chuyển đổi. Đổi lại, bảng phải lưu thêm các vector 128 chiều, nên số dòng tăng từ 10 lên 18
## 5. Khó khăn và cách xử lý

Lệnh `python -m pip install` ban đầu chạy bằng Python 3.14 và thử build NumPy 2.0.2 từ mã nguồn. Quá trình dừng ở lỗi thiếu compiler. Khi tạo lại `.venv` bằng Python 3.12 và gọi trực tiếp interpreter trong môi trường đó, pip cài được bản wheel. Lệnh `& $py --version` trả `Python 3.12.10`. Lệnh `& $py -c "import numpy, pytest; print(numpy.__version__, pytest.__version__)"` trả `2.0.2 8.4.2`.

## 6. Tự đánh giá và sử dụng AI

Kết quả tự kiểm gồm 8 test core, 20 test edge/FROZEN và 2 test stretch đạt. Ở M3, em có thể giải thích vì sao cần ghi `CHUNK-RECALL-01` vào file riêng và kiểm tra file sau từng thao tác. Logical delete làm chunk biến mất khỏi kết quả đọc mới nhất. Expire làm snapshot cũ không còn đọc được qua bảng. File vật lý chỉ bị xóa khi dọn orphan.

Em dùng Codex để xử lý lỗi môi trường, đưa ra một vài hướng triển khai các TODO trong `template.py` và chuẩn bị khung báo cáo. Em trực tiếp tạo môi trường Python 3.12, chạy các bộ test, lưu log và tạo `run_manifest.json` bằng lệnh đã hướng dẫn. Em cũng chỉnh sửa phần giải thích S1 về hai snapshot trước và sau khi xóa. Lệnh `& $py lab/tools/check_frozen.py` xác nhận 17/17 tệp khóa khớp.

## 7. Tài liệu tham khảo

- [Student Guide](../../docs/student_guide.md) — hướng dẫn các milestone và lưu minh chứng.
- [Rubric](../../docs/RUBRIC.md) — tiêu chí tự đánh giá.
- [DuckDB SQL tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql) — đối chiếu `AT (VERSION => ...)`, `MERGE INTO` và `EXPLAIN`.
