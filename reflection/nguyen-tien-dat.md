# Reflection — Nguyễn Tiến Đạt

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   - Thành viên phụ trách dữ liệu hóa đơn mẫu, phân tích đối thủ và chạy đánh giá (`TEAMS.md`, `spec.md` §10).
   - Cập nhật phân tích đối thủ (Sổ Thu Chi MISA, Money Lover — điểm đáng học, đáng né và điểm khác biệt của nhóm) ở `spec.md` §3 (`6582fe6`), cùng tham gia thiết kế dữ liệu hóa đơn mẫu và đối chiếu phân tích review công khai (`docs/ai-usage.md`).
   - Viết script `data/extract_mcocr_sample.py` (seed `42`) trích xuất bộ mẫu phân tầng **40 ảnh hóa đơn MC-OCR** (25 ảnh `thuong` quality ≥ 0,7 và 15 ảnh `kho` quality < 0,55) kèm bảng nhãn `data/receipts/mcocr_sample_40.csv` vào `data/receipts/images/` (`60519e7`).
   - Chạy phép đo đường cơ sở Tesseract một mình (`eval/image-check-tesseract.jsonl`: 6/40 đúng, 33 `Cần đọc lại`) và trước cải tiến Tesseract + `gpt-5.4-nano` (`eval/image-check-before.jsonl`: 25/40 đúng, 13 `Cần đọc lại`) cho bước 1 CP4 (`36f909a`).
   - Chạy đánh giá lượt 2 bộ 20 câu thử sau cải tiến ONNX trên commit `c9b9f1d` (`run-2@20261128-051909`, 20/20 chạy không lỗi, xuất `eval/run-2.csv` và `traces/run-2.jsonl` — `93e17a9`).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   - Dùng Codex (`docs/ai-usage.md`) và Antigravity để phác thảo trường chú giải dữ liệu hóa đơn, viết script `data/extract_mcocr_sample.py`, tổng hợp review hai app đối thủ cho `spec.md` §3 và chạy các lệnh đánh giá (`check_ocr.py`, `python run.py eval`).
   - Chỗ phải kiểm và sửa lại output AI: script trích mẫu AI viết chỉ lọc theo `bool(fields["TOTAL_COST"])`, nên vẫn lọt các nhãn gốc bị lỗi trong tập MC-OCR như `hpikq` (khuyết số tiền), `zxdlo` (nhãn dính `UHD510510.760`) và `niqeq` (nhãn CSV ghi `60,500` trong khi ảnh in `60.582`), khiến bước báo cáo ban đầu tính nhầm thành lỗi hệ thống đọc sai.
   - Khi viết `spec.md` §3 và chạy eval, mình đối chiếu từng nhận xét về đối thủ với trích đoạn review có mã cụ thể (Money Lover · 147, 163) và giữ nguyên kết quả chạy thật trong `eval/image-check-*.jsonl`, `eval/run-2.csv`, `traces/run-2.jsonl`, không để AI tự suy đoán số liệu hay sửa đáp án.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   - Bộ 20 câu chữ đạt 20/20 ở cả hai lượt (`eval/run-2.csv`), nhưng trên 40 ảnh MC-OCR đo ở bước trước cải tiến (`eval/image-check-before.jsonl`, `36f909a`), có tới **13/40 ảnh** bị đẩy về `Cần đọc lại`, trong đó có các ảnh rõ như `mcocr_public_145014pevvt.jpg` (quality `0.8424`, tổng `75.500đ`) và `mcocr_public_145013skwtp.jpg` (tổng `139.200đ`).
   - Nguyên nhân: với `pevvt`, Tesseract bỏ sót token `75500` nên lớp kiểm chéo chặn kết quả của model; với `skwtp`, Tesseract đọc đúng `139.200` nhưng model đọc lệch số khác nên bị chặn về `Cần đọc lại`.
   - Bài học: không thể chỉ dựa vào benchmark chữ mà phải có tập ảnh thật phân tầng và số đo đường cơ sở rõ ràng (Tesseract 6/40 → trước cải tiến 25/40 → sau đổi sang ONNX `ppocrv3-viesvtr-v7`: 35/40, giảm `Cần đọc lại` từ 13 xuống 3). Đồng thời, khi tạo tập test từ dữ liệu công khai cần soi ảnh gốc kiểm cả chất lượng nhãn (như ca `niqeq`, `zxdlo`) trước khi kết luận hệ thống sai.
