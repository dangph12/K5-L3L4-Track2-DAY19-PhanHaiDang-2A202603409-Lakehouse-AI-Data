# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phan Hải Đăng
- MSSV: 2A202603409
- Lớp: L3, Track 2
- Repo bài nộp: https://github.com/dangph12/K5-L3L4-Track2-DAY19-PhanHaiDang-2A202603409-Lakehouse-AI-Data
- Commit được nộp: CP1: 6f5e077 · CP2: 1b287b1 · CP3: ebb2eed · CP4: 40e80a7 · CP5: 9993493 · S1: 1b7275f · Results: 1952eb1 · Report & Logs: 9a61c9a
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.13.14 · Windows 10 (10.0.19045) · numpy 2.5.5 · pytest 8.4.2

## 2. Tóm tắt cách làm

Hoàn thành đủ CP1–CP5 (core) và Stretch S1 (v2→v3) trong lab/src/template.py.

Giới hạn mô phỏng cần nêu rõ:
- Engine dùng JSON/JSONL cục bộ + khóa file + os.replace để mô phỏng Catalog CAS (không phải Parquet/Avro + REST Catalog phân tán).
- Embedder tạo vector xác định từ token hash để đếm số lần gọi (không tải model Qwen hay tạo embedding ngữ nghĩa).
- Bucket dùng MD5 % N (không phải Murmur3 của Iceberg production); S1 dùng sidecar JSON (puffin/dv-*.json) mô phỏng Deletion Vector (không phải file Puffin nhị phân chuẩn).

## 3. Kết quả và bằng chứng

- Code: lab/src/template.py
- Logs: lab/results/pytest-core.txt (8 passed), lab/results/pytest-stretch.txt (2 passed), lab/results/pytest-edge.txt (20 passed), lab/results/run_manifest.json (FROZEN OK: 17/17).

### M1 — Time Travel và Run Manifest

- Commit: 6f5e077 · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` · Log: lab/results/pytest-core.txt, lab/results/run_manifest.json
- Hành vi: snap_v1=1001 đọc ra 1.5%, snap_v2=1002 đọc ra 2.0%; sau Time Travel từ run_manifest.json, current_snapshot_id vẫn là 1002 (read_did_not_rollback=True), đủ 8 chunk_hash.

### M2 — Direct Path và Catalog

- Commit: 1b287b1 · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` · Log: lab/results/pytest-core.txt
- Hành vi: DirectPathTableReader đọc 8 dòng và ném PermissionError khi ghi; mở qua LocalIcebergCatalog append được dòng thứ 9 và snapshot tăng.

### M3 — Delete-But-Still-There

- Commit: ebb2eed · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` · Log: lab/results/pytest-core.txt
- Hành vi: Sau logical_delete: latest không còn CHUNK-RECALL-01, snapshot cũ và file vật lý vẫn còn. Sau expire_snapshots(keep_last=1): đọc snapshot cũ lỗi KeyError, file vẫn còn. Sau remove_orphan_files(): file vật lý bị xóa (exists=False).

### M4 — Hash-Keyed Incremental Re-Embed

- Commit: 40e80a7 · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` · Log: lab/results/pytest-core.txt
- Hành vi: Số lần gọi embed lần lượt 8 -> 2 -> 8; tổng 18 hàng, tồn tại song song cả 64d và 128d.

### M5 — Partition Pruning

- Commit: 9993493 · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` · Log: lab/results/pytest-core.txt
- Hành vi: Chia 4 file theo 4 depot_id; query region_prefix="HN", depot_id="HN-CG" -> total_files=4, files_scanned=1, files_pruned=3, trả đúng ["CHUNK-COD-01A", "CHUNK-COD-01B"].

### Stretch S1: v2→v3 (tùy chọn, +5)

- Commit: 1b7275f · Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` · Log: lab/results/pytest-stretch.txt (2 passed)
- Hành vi: Nâng format_version từ 2 -> 3, xóa CHUNK-SLA-04B sinh sidecar puffin/dv-*.json, đọc snap_v2 được 8 dòng, snap_v3 được 7 dòng (đều có _row_id).

## 4. Quyết định kỹ thuật

- Chọn khóa ghép (chunk_hash, model_id, dimension) và giữ nguyên danh sách existing_embeddings trong reembed_incremental (M4) thay vì khóa theo chunk_id hay ghi đè bảng vector khi đổi chiều 64d → 128d.
- Đầu vào gồm chunks, existing_embeddings, embedder, model_id, dimension; đầu ra là danh sách vector gộp gồm bản ghi cũ và các bản ghi mới chưa có trong seen_keys.
- Kết quả: lượt cập nhật v2 chỉ gọi embed 2/8 chunks đổi nội dung (số lần gọi 8 -> 2 -> 8, tổng 18 hàng có cả 64d và 128d).
- Đánh đổi: tiết kiệm lượt embed và hỗ trợ cutover/rollback giữa 64d và 128d không gián đoạn, đổi lại tốn thêm dung lượng lưu song song và cần dọn vector cũ sau cutover.
- Khác biệt production vs mô phỏng: production chạy model embedding thật lưu trên Parquet/vector DB đồng bộ theo snapshot; engine của lab chỉ tạo vector xác định từ token hash bằng numpy để đếm số lần gọi.

## 5. Khó khăn và cách xử lý

- Lỗi cài đặt numpy: phiên bản numpy không support trên phiên bản python 3.13

## 6. Tự đánh giá và sử dụng AI

- Đối chiếu rubric: CP1/M1 (25/25), CP2/M2 (10/10), CP3/M3 (25/25), CP4/M4 (25/25), CP5/M5 (15/15) → ước lượng 100/100 core, đạt điều kiện bắt buộc M1/M3/M4 và FROZEN OK; Stretch S1 ước lượng +5/5 tách riêng.
- Phần chưa đạt: hiện không có test tự động nào chưa đạt.
- Sử dụng AI: dùng Antigravity/Gemini để chạy test, kiểm tra log, giải thích khái niệm và rà soát cấu trúc báo cáo.
- Tự kiểm chứng: toàn bộ log trong lab/results và run_manifest.json đều sinh từ lệnh chạy thật trên lab/src/template.py, không sửa tay output; đã tự rà soát lại code và kết quả từng milestone để giải thích khi vấn đáp.

## 7. Tài liệu tham khảo

- Không dùng nguồn ngoài; chỉ tham khảo các tài liệu có sẵn trong repo bài lab (student_guide.md, exercises.md, CHECKPOINTS.md, RUBRIC.md, SUBMISSION.md, iceberg_duckdb_reference.sql và lakehouse_engine.py).
