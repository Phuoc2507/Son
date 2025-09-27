# A. Điểm mạnh

-   Tách module rõ (SRP), đa luồng đúng chỗ.
-   Flask-SocketIO cho UI realtime; hardware mock.
-   Faiss + DeepFace: phù hợp cho CSDL lớn (có thể mở rộng).

# B. Những điểm cần lưu ý

-   Lưu trữ CSV (metadata.csv, user_data.csv, recycling_log.csv): dễ
    race khi nhiều thread, khó query/aggregate, khó audit/rollback.
-   Face detection (Haar) dễ crop lệch =\> embedding nhiễu, tăng false.
-   Cập nhật Faiss: chưa có quy trình read--write isolation, atomic
    swap, versioning =\> nguy cơ trả kết quả sai khi đang rebuild.
-   Failure Learning: đang thủ công di chuyển ảnh =\> tốn thời gian, dễ
    sai thư mục.
-   Điểm thưởng: thiếu cơ chế chống gian lận (spam phiên, drift cân, cap
    theo thời gian), thiếu ledger.

# C. Đề xuất

## C1. Failure Learning tự động (worker nền, không block)

**Luồng:** unidentified =\> chuẩn hóa Họ Tên + Lớp =\> tra metadata tìm
student_id (exact match) =\> QC (detect 1 mặt, blur, brightness, kích
thước mặt) + pHash loại trùng =\> move vào `DATASET/<student_id>/faces`
=\> embed =\> batch add vào Faiss.

**Trường hợp nhiều match/không match:** - Nếu trùng 1 =\> tiếp tục. -
Nếu nhiều trùng =\> tạo disambiguation task (ghi log + flag), SocketIO
báo lại FE cho chọn 1 hồ sơ (popup). - Nếu không trùng =\> giữ ảnh trong
unresolved để admin duyệt sau (có dashboard).

**Audit:** Ghi audit log (ai/phiên/ảnh nào =\> id nào, QC pass bao
nhiêu).

**Acceptance:** - 1 phiên failure từ nhập tên đến "ảnh được add vào
index" ≤ 60s (với batch delay cho phép). - 100% file di chuyển có audit
entry; có thể rollback theo session_id.

## C2. Cập nhật Faiss an toàn

-   Dùng RWLock: search() dùng read lock; add()/swap() dùng write lock.
-   Batch add (50--200 vector/lần) để tránh phân mảnh.
-   Atomic swap: build `index_new.faiss` + `label_map.new.json` =\>
    fsync =\> os.replace =\> reload in-memory.
-   Versioning: lưu index_version, vector_count, tham số
    (nlist/nprobe/M/ef), checksum label_map.
-   Tombstone: danh sách id xoá =\> lọc khi search; compaction ở
    rebuild.
-   Healthcheck: sanity search trước khi swap; giữ `index.backup.faiss`
    (N bản gần nhất).

**Acceptance:** - Trong lúc rebuild/swap, API nhận diện vẫn đáp ứng (P95
latency không tăng \>20%). - Không ghi đè index hỏng (swap chỉ sau khi
sanity pass). - Có thể rollback về phiên bản N-1 trong ≤ 1 phút.

## C3. DB hoá dữ liệu (bỏ CSV)

**Schema tối thiểu:**

``` sql
students(id, name, class, total_points, created_at, updated_at, is_active)
recycle_sessions(session_id, student_id, start_ts, end_ts, weight_net_g, points_awarded, status, device_id)
points_ledger(id, student_id, delta, reason, session_id, ts)
faces_audit(id, student_id, file_path, qc_pass, phash, source_session, ts) -- optional
```

-   Ưu tiên SQLite hoặc Postgres.
-   Dùng transaction + unique constraints (student_id) + index cho
    student_id, ts.

**Acceptance:** - Truy vấn leaderboard tuần/tháng chạy trong \< 200ms
(10k rows). - Mỗi cộng điểm tạo 2 bản ghi nhất quán: recycle_sessions +
points_ledger.

## C4. Nâng detector & hiệu chỉnh ngưỡng

-   Chuyển MTCNN/RetinaFace + align.
-   Tạo tập validation nội bộ (≥100 HS), vẽ ROC/DET, chọn threshold theo
    FPR mục tiêu (vd 0.1%).
-   Lưu ngưỡng trong config và cho phép override theo điều kiện ánh sáng
    (optional).

**Acceptance:** - Tăng tỷ lệ nhận đúng ≥ +5--10% so với hiện tại (trên
tập thử). - Tỷ lệ miss (FNR) giảm; false accept ≤ ngưỡng đã đặt.

## C5. Tính điểm: minh bạch + chống gian lận

-   Công thức gợi ý:
    `points = floor(weight_net_g / 100) + bonus bậc thang (>2kg/phiên + 10%)`.
-   Giới hạn: cap điểm/ngày/người để tránh "spam cân".
-   Anti-abuse: chặn phiên lặp trong \< 3 phút; drift/tare kiểm soát
    baseline cân; median filter 2 cân.
-   UI hiển thị điểm dự kiến realtime; sau chốt hiển thị điểm cộng +
    tổng.

**Acceptance:** - Không thể tạo \>N phiên/10 phút/người. - Ledger khớp
tổng điểm người dùng (bất biến kiểm toán).

# D. Pitfall cần tránh

-   Thêm ảnh không QC =\> làm bẩn embedding =\> tăng false.
-   Rebuild/swap trên main thread =\> treo server.
-   Match tên/lớp fuzzy tự động =\> gán nhầm người (chỉ cho phép exact
    hoặc disambiguation).
-   Không có ledger/audit =\> khó sửa sai và kiểm toán.
