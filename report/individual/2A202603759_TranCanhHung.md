# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Trần Cảnh Hưng
- MSSV: 2A202603759
- Lớp: L3B
- Repo bài nộp: https://github.com/danialtranz/K5-L3L4-Track2-DAY19-TranCanhHung-2A202603759-Lakehouse-AI-Data
- Commit được nộp: nhánh `main` — code/bằng chứng `7acd1e3`; báo cáo hoàn thiện (Lớp L3B) trên tip hiện tại
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.15 · Windows 10 (build 26300) · numpy 2.0.2 · pytest 8.4.2

## 2. Tóm tắt cách làm

Hoàn thành CP0–CP5 (core 100 điểm) và Stretch S1 (+5) trong `lab/src/template.py`. Engine lab dùng JSON/JSONL mô phỏng một số khái niệm Iceberg v2/v3 trên filesystem cục bộ; embedder là hash test double (không tải Qwen, không cần API key).

Luồng chính:

1. **Time travel + run manifest:** nạp corpus v1, ghi `run_manifest.json` ghim snapshot/model/dimension/prompt/index, cập nhật v2, đọc lại snapshot cũ từ manifest trên đĩa mà không đổi `current_snapshot_id`.
2. **Direct path vs Catalog:** đọc metadata trực tiếp chỉ được phép đọc; ghi phải đi qua Catalog để commit atomic tạo snapshot mới.
3. **Delete-but-still-there:** logical delete → expire snapshots → remove orphan files; chứng minh file vật lý chỉ biến mất ở bước orphan.
4. **Hash-keyed re-embed:** chỉ gọi embed khi thiếu khóa `(chunk_hash, model_id, dimension)`; giữ hàng vector cũ khi cutover 64→128.
5. **Partition pruning:** tách 4 file theo `depot_id`, dùng `explain_pruning` lọc `HN` + `HN-CG`.
6. **Stretch v2→v3:** `upgrade_to_v3`, logical delete sinh sidecar `puffin/dv-*.json`, time travel 8/7 dòng kèm `_row_id`.

## 3. Kết quả và bằng chứng

- Code: [`lab/src/template.py`](../../lab/src/template.py)
- Log core: [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) — `8 passed, 2 deselected`
- Log edge/frozen: [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) — `20 passed`
- Log stretch: [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) — `2 passed, 8 deselected`
- Manifest M1: [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest (25đ)

Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`

Hành vi quan sát được:

- `build_run_manifest` trả đủ hợp đồng: `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`.
- Sau cập nhật v2: historical `CHUNK-COD-01A` chứa `1.5%`; latest chứa `2.0%`.
- `current_snapshot_after_time_travel == snap_v2` và `read_did_not_rollback=True` (đọc lịch sử không rollback bảng).
- `historical_chunk_hashes` có 8 phần tử.
- File `lab/results/run_manifest.json` ghim `snapshot_id=1001`, model `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension `64`.

### M2 — Direct Path và Catalog (10đ)

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`

- `DirectPathTableReader` đọc được 8 dòng (`direct_read_count=8`).
- Gọi `write_rows` trực tiếp bị `PermissionError` → `direct_write_blocked=True`.
- Qua Catalog: append 1 chunk → `catalog_count_after_write=9`, `catalog_snapshot_advanced=True`.

### M3 — Delete-But-Still-There (25đ)

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`

Ba pha quan sát trên `CHUNK-RECALL-01` (file data riêng):

| Pha | Latest có chunk? | Snapshot cũ đọc được? | File vật lý? |
|-----|------------------|------------------------|--------------|
| Sau logical delete | Không | Có | Còn |
| Sau `expire_snapshots(keep_last=1)` | Không | Không (`KeyError`) | Còn |
| Sau `remove_orphan_files()` | Không | Không | Mất |

`removed_orphan_files` có ít nhất 1 phần tử. Smoke in: `exists_after_delete=True | exists_after_purge=False`.

### M4 — Hash-Keyed Incremental Re-Embed (25đ)

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`

- Lượt 1 (v1, 64d): `initial_embed_calls=8`
- Lượt 2 (v2, 64d): chỉ 2 chunk đổi hash → `incremental_embed_calls=2`
- Lượt 3 (cutover 128d): `cutover_dim128_calls=8`
- `total_embedding_rows=18`; `has_both_dim64_and_dim128=True`

### M5 — Partition Pruning (15đ)

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`

- Bảng `logix.policy_chunks_partitioned` với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`.
- Append theo 4 depot: `HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC` → `total_files=4`.
- `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_pruned=3`, `files_scanned < total_files`.
- `matched_chunk_ids == ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1 — Iceberg v2→v3 (+5, ngoài 100đ core)

Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q`

- `format_version_after_upgrade=3`
- Snapshot v2: 8 dòng; snapshot v3 sau delete `CHUNK-SLA-04B`: 7 dòng
- Có sidecar `puffin/dv-*.json` (mô phỏng Puffin DV, không phải binary Puffin chuẩn)
- Các dòng ở snapshot v3 mang `_row_id`
- Hiệu `v2_snapshot_count - v3_snapshot_count == 1`

### Kiểm tra FROZEN / biên

- `python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match`
- Không sửa `lakehouse_engine.py`, raw-data, test, hay `FROZEN.sha256`

## 4. Quyết định kỹ thuật

Quyết định then chốt ở M4: khóa vector bằng `(chunk_hash, model_id, dimension)` và **sao chép toàn bộ `existing_embeddings` trước khi thêm hàng mới**.

- Đầu vào: danh sách chunk + embedding đã có + embedder + cấu hình model/dimension.
- Đầu ra: tập embedding tích lũy; chỉ gọi `embedder.embed` khi khóa chưa tồn tại.
- Đánh đổi: tốn dung lượng hơn (64d và 128d cùng tồn tại) nhưng tránh re-embed thừa, giữ khả năng phục vụ cả hai chiều trong giai đoạn cutover.
- Phân biệt production: lab dùng hash-vector và JSON warehouse; hệ thật thường có vector store, compaction và retention policy riêng.

## 5. Khó khăn và cách xử lý

1. **Môi trường:** Python mặc định 3.13 không cài được `numpy==2.0.2` (thiếu wheel, build C++ fail). Tạo `.venv` bằng Python 3.12.15, cài đúng `lab/config/requirements.txt`, chạy lại FROZEN + test.
2. **Contract M1:** trường bảng trong manifest là `table` (không phải `table_name`) theo student guide.
3. **M3:** phải append chunk thu hồi ở commit riêng để còn `recall_file` quan sát ba pha xóa.

Cách tự kiểm lại: smoke `python lab/src/template.py`, rồi full autograder / edge / stretch như mục 3.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu `docs/RUBRIC.md`:

| Tiêu chí | Điểm | Tự đánh giá |
|----------|-----:|-------------|
| CP1 / M1 Time Travel & Manifest | 25 | Đạt đủ tiêu chí |
| CP2 / M2 Direct vs Catalog | 10 | Đạt đủ tiêu chí |
| CP3 / M3 Delete-But-Still-There | 25 | Đạt đủ tiêu chí |
| CP4 / M4 Incremental Re-Embed | 25 | Đạt đủ tiêu chí |
| CP5 / M5 Partition Pruning | 15 | Đạt đủ tiêu chí |
| **Tổng core** | **100** | M1/M3/M4 bắt buộc đều đạt |
| Stretch S1 | +5 | 2/2 test stretch đạt |

Điều kiện đạt bài (≥75 và M1+M3+M4): đạt theo kết quả test local.

**AI:** Cursor Composer hỗ trợ đọc đề, triển khai TODO trong `template.py`, xử lý venv Python 3.12, chạy/lưu log và khung báo cáo. Không sửa test/engine/FROZEN; không bịa log. Đã tự chạy lại pytest và đối chiếu output trong `lab/results`. Phần vấn đáp TA sẽ giải thích trực tiếp từ code và log này.

## 7. Tài liệu tham khảo

- `docs/student_guide.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`
- `docs/RUBRIC.md`, `docs/SUBMISSION.md`, `docs/RULES.md`
- `docs/references/README.md` (phạm vi mô phỏng Iceberg / embedder)
- Không dùng lời giải supporter bên ngoài repo đề
