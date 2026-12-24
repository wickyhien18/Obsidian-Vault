---
Hub: "[[MOC - AI & ML]]"
created: 2026-11-06
status: In Progress (v1 đã nộp 11/2026; v2: OCR đã chốt, test CER 6,26%)
repo: https://github.com/wickyhien18/Vietnamese-Handwriting-OCR
---

# Ý tưởng dự án

Pipeline **đọc chữ viết tay tiếng Việt rồi sửa dấu**: ảnh một dòng chữ → OCR (CRNN + CTC) → bộ sửa dấu theo âm tiết → văn bản đúng dấu. Bản v1 là đồ án nhóm 3 người môn Nhập môn học máy (đã nộp tháng 11/2026). Bản v2 là việc làm một mình, mục tiêu là sửa lỗ hổng và đưa chất lượng lên mức tốt nhất có thể.

- **Câu hỏi nghiên cứu:** lớp sửa dấu giảm được bao nhiêu CER/WER, và khi nào nó làm tệ đi (sửa nhầm chữ vốn đúng)? Chỉ sửa khi độ tin cậy ≥ τ.
- **Ràng buộc từ thầy (v1):** tự cài thuật toán (sklearn chỉ làm đối chứng), không dùng đề quá cũ, đề phải thực tiễn.
- **Nhu cầu thực tế đã tra:** nhập liệu phiếu tuyển sinh lớp 10 ở Tây Ninh (CRNN, WER ≈ 0,36); số hóa bệnh án viết tay (CER 6,47%, WER 19,14%); Viettel AI 2025 (≈ 99% chữ in, ≈ 90% chữ viết tay); khảo sát Vietnamese DAR (arXiv 2506.05061).
- **Kết quả v1 (âm tính, đã báo đúng như vậy):**
  - Lỗi dấu chỉ chiếm 11,3% lỗi ký tự; sửa dấu hoàn hảo giảm tối đa 1,53 điểm CER (12,27% → 10,75%).
  - Sửa tất cả làm CER val tăng 12,27% → 13,72%, không τ nào thắng "không sửa".
  - Test (201 dòng, chấm một lần): 18,28% → 19,52% khi sửa tất cả.
  - Chữ viết tay thật (57 dòng sạch, 2 người viết): CER 57,3%, bộ sửa dấu cũng không giúp. Đây mới là chỗ yếu lớn nhất, và là trọng tâm của v2.
- **Kết quả v2 (OCR):** test CER 18,28% → **6,26%**; ảnh chữ thật 57,3% → **7,7%** (tập chỉnh, 2 người viết). Chi tiết ở giai đoạn 14–17.
- **Điểm yếu đã biết:**
  - UIT-HWDB là dữ liệu tổng hợp (dựng từ nét viết trực tuyến VNOnDB).
  - Val chỉ có 9 đoạn văn, test 5 đoạn, nên mọi CER có độ bất định lớn.
  - Chưa chắc không có công trình gần hơn (chữ viết tay + mô hình nhỏ + ngưỡng tin cậy): chưa tra có hệ thống, nên không khẳng định tính mới.

# Tech Stack

| Thành phần | Công nghệ | Lý do chọn |
| ---------- | --------- | ---------- |
| Dữ liệu OCR | UIT-HWDB-line (7.273 ảnh dòng; còn 6.206 dòng sau khi lọc và chia theo đoạn) | Công khai, có nhãn. Là dữ liệu tổng hợp nên cần thêm tập chữ thật |
| OCR | CRNN (6 tầng tích chập → BiLSTM 2 tầng, ẩn 256 → CTC, 6,42 triệu tham số), PyTorch, `nn.CTCLoss`, AdamW; giải mã greedy và prefix beam search tự cài bằng NumPy | Kiến trúc chuẩn cho nhận dạng dòng. Hàm mất mát CTC tự cài chỉ dùng để kiểm chứng |
| Sửa dấu | Bảng tần suất → bigram + Viterbi → transformer nhỏ gán nhãn theo âm tiết, hiệu chuẩn bằng temperature scaling | Tăng dần độ phức tạp, luôn có baseline để so sánh |
| Kho văn bản | Wikipedia tiếng Việt (`wikimedia/wikipedia`, `20231101.vi`), 300.000 câu | Sẵn có, câu chuẩn có dấu để sinh cặp nhiễu. Có thể lệch miền với nhãn |
| Đánh giá | Levenshtein có truy vết (tự cài), CER/WER gộp, phân loại lỗi, trần chính xác, quét τ, bootstrap theo đoạn văn | Đo được đóng góp lẫn rủi ro của lớp sửa dấu, kèm khoảng tin cậy |
| Chia tập | Gom trang thành đoạn văn bằng cửa sổ 5 từ + union-find; giữ test chính thức; val chọn nguyên đoạn (hạt giống 42) | Chia theo trang vẫn để lộ ≈ 96% văn bản sang train |
| Hạ tầng | GitHub (code, hợp đồng dữ liệu, test) + Google Drive (dữ liệu, checkpoint) + Colab | Dữ liệu và trọng số lớn không đưa lên git. **Lưu ý:** thư mục Drive cũ đã mất |
| v2 (đã chốt) | CRNN ảnh cao 48 px, dọn ảnh, augmentation, `OneCycleLR`, giải mã KenLM 3-gram (`pyctcdecode`); train trên Colab/Kaggle | Cải thiện CER trên chữ thật, nơi v1 yếu nhất |

# Nhật ký kỹ thuật

## Giai đoạn 1 — Chọn đề tài và chốt hướng đi

**Mục tiêu giai đoạn:** Chọn đề vừa đúng ràng buộc của thầy, vừa làm kịp khoảng 3,5 tuần, và chia việc để các phần ít chặn nhau.

**Đã làm:**

- Lập danh sách 14 đề, lọc theo tiêu chí: lấy được dữ liệu trong khoảng 1 ngày, thuật toán tự cài được, không phải đề kinh điển, chia việc được cho 3 người.
- Kiểm chứng dữ liệu bằng tìm kiếm cho các đề còn lại (PhiUSIIL, Student Dropout, CIFAKE, UIT-HWDB, OpenAQ).
- Chọn giao điểm khôi phục dấu × OCR chữ viết tay.
- Dựng bộ khung repo: schema `ocr_out.jsonl`, script kiểm tra, `text_utils.py` (NFC, bỏ dấu), corrector giả, 5 test.

**Quyết định kỹ thuật:**

- **Vấn đề:** chọn đề đơn hay ghép.
- **Đã chọn:** ghép OCR chữ viết tay + sửa dấu.
- **Vì sao:** hai bài toán nối thành pipeline tự nhiên (OCR hay đọc "bạn" thành "ban"), mỗi phần độc lập. Đánh đổi: khối lượng gần gấp đôi, cần PyTorch autograd, dữ liệu tổng hợp.

- **Vấn đề:** chia việc thế nào để ít chặn nhau.
- **Đã chọn:** ba vai (OCR, sửa dấu, đánh giá + tích hợp) nối bằng hợp đồng dữ liệu đóng băng từ 8/11: `ocr_out.jsonl` và hàm `correct(text)`.
- **Vì sao:** phần đánh giá chạy bằng bản giả ngay từ đầu nên phần nào trễ cũng không chặn phần kia.

- **Vấn đề:** so sánh chuỗi tiếng Việt ở dạng Unicode nào.
- **Đã chọn:** chuẩn hóa NFC trước mọi phép so sánh; script kiểm tra báo lỗi nếu không phải NFC.
- **Vì sao:** `ạ` có thể là một ký tự dựng sẵn hoặc `a` + dấu rời, khác dạng thì bộ đo báo lỗi giả.

- **Sửa nhận định sai:** từng cho rằng khôi phục dấu "chưa ai làm". Sai: bài toán đã được nghiên cứu nhiều (các mô hình có sẵn đạt ≈ 99% trên văn bản chuẩn). Đề không được bảo vệ bằng tính mới mà bằng việc đo đóng góp và rủi ro của lớp sửa dấu.

**Bug gặp phải — đánh số theo thứ tự toàn dự án, không reset theo giai đoạn:**

- **Bug 1 — `mkdir -p $R/{a,b}` không tạo thư mục con:** tạo ra một thư mục tên nguyên văn có ngoặc nhọn, `touch` sau đó báo "No such file or directory" → Shell chạy lệnh không có brace expansion → Dùng vòng `for d in ...; do mkdir -p ...; done`.
- **Bug 2 — `unittest discover` báo "Start directory is not importable":** script kiểm tra riêng vẫn chạy → Thư mục `tests/` thiếu `__init__.py` nên không phải package → Thêm `tests/__init__.py`, 5 test pass.

**Việc còn tồn đọng từ giai đoạn này:**

- Chưa tra có hệ thống các từ khóa "Vietnamese handwritten post-OCR correction" và "diacritic restoration OCR". Hoãn vì hết thời gian v1; cần làm trước khi viết lại phần liên quan.

## Giai đoạn 2 — Thiết lập môi trường và phân công

**Mục tiêu giai đoạn:** Cả nhóm cài được cùng một môi trường (Linux, macOS, Windows, Colab) và biết rõ phần việc, hạn nộp.

**Đã làm:**

- Viết README từng bước (Bước 0 → 7, mỗi bước có dòng "You should see") và script setup cho Linux/macOS (`setup_local.sh`) và Windows (`setup_local.ps1`).
- Notebook `00_setup_drive.ipynb` kiểm tra Drive và token GitHub; tài liệu phân công và checklist.
- Tạo repo GitHub riêng tư và thư mục Drive dùng chung.

**Quyết định kỹ thuật:**

- **Vấn đề:** Colab clone repo riêng tư bằng cách nào.
- **Đã chọn:** chủ repo tạo một token fine-grained chỉ đọc, giới hạn một repo, có hạn; lưu vào Secrets của Colab. Colab chỉ đọc, push làm từ laptop.
- **Vì sao:** token quyền tối thiểu, thu hồi được bất cứ lúc nào. Đánh đổi: dùng chung một bí mật và phải tạo lại khi hết hạn.

- **Vấn đề:** cài Python ở đâu.
- **Đã chọn:** luôn dùng môi trường ảo `.venv`.
- **Vì sao:** các bản Ubuntu/Debian/Arch gần đây chặn `pip install` ngoài môi trường ảo (`externally-managed-environment`).

**Bug gặp phải:**

- **Bug 3 — Hướng dẫn tạo token sai cho cộng tác viên:** README bảo mỗi người tự tạo token chỉ đọc → Mỗi fine-grained token chỉ truy cập tài nguyên của một chủ sở hữu, và repo thuộc tài khoản cá nhân nên chỉ chủ repo tạo được → Chủ repo tạo một token và gửi riêng; README thêm mục "Maintainer only".

**Việc còn tồn đọng từ giai đoạn này:**

- `setup_local.ps1` chưa chạy trên Windows thật. Hoãn vì v2 chỉ làm trên máy của mình và Colab.

## Giai đoạn 3 — Công cụ dữ liệu và bộ đo lỗi

**Mục tiêu giai đoạn:** Chuẩn bị mọi thứ làm được khi chưa có dữ liệu thật, để khi UIT-HWDB về chỉ còn một bước nối là chạy được cả chuỗi.

**Đã làm:**

- Đọc README của UIT-HWDB: không mô tả định dạng nhãn, mã người viết hay cách chia tập.
- Viết `inspect_dataset.py`, `make_splits.py`, `stub_ocr.py` (OCR giả cố định theo `id`), `src/eval/align.py` (Levenshtein có truy vết, CER/WER) và `classify_errors.py` (dấu thanh / dấu mũ-móc-trăng-gạch / cả hai / chữ nền / khoảng trắng).
- 40 test pass, gồm bảng tính tay "ban"/"bạn". Chạy thử đầu-cuối trên 40 dòng dữ liệu giả.

**Quyết định kỹ thuật:**

- **Vấn đề:** chưa biết cấu trúc UIT-HWDB nhưng muốn viết code ngay.
- **Đã chọn:** tách adapter (viết sau khi thấy dữ liệu) khỏi mọi công cụ khác; công cụ chỉ đọc chỉ mục JSONL chuẩn.
- **Vì sao:** chỉ một chỗ phụ thuộc vào cấu trúc chưa biết.

- **Vấn đề:** quy ước căn chỉnh.
- **Đã chọn:** `ref` là nhãn, `hyp` là OCR; khi truy vết ưu tiên đường chéo, rồi `ins`, rồi `del`.
- **Vì sao:** khớp bảng tính tay và kết quả xác định. Cách phá hòa này sau đó ảnh hưởng số đếm lỗi dấu (xem Bug 15).

- **Lưu ý quan trọng:** tỉ lệ lỗi dấu của OCR giả luôn bằng 100% vì nhiễu chỉ đụng vào dấu, không được dùng cho cổng giả thuyết.

**Bug gặp phải:**

- **Bug 4 — Điều kiện tách val viết sai logic:** thấy khi đọc lại mã, một biểu thức lồng nhiều phép chia không cho đúng tỉ lệ val → Ghép hai ý khác nhau vào một điều kiện khi viết vội → Dùng một ngưỡng duy nhất `round(100 * val / (train + val))` trên giá trị băm; thêm test.

**Việc còn tồn đọng từ giai đoạn này:**

- Phải đọc và tự giải thích được `align.py` và `classify_errors.py`. Mã do Claude viết; dùng các test làm đặc tả để tự viết lại khi cần.

## Giai đoạn 4 — Rà soát và chuẩn bị dữ liệu

**Mục tiêu giai đoạn:** Có dữ liệu thật trên Drive và công cụ để mọi phần bắt đầu làm ngay.

**Đã làm:**

- `build_index.py` (đoán định dạng nhãn, dừng nếu dưới 95% ảnh có nhãn), `prepare_corpus.py` (300.000 câu Wikipedia: NFC, 4–40 âm tiết, bỏ trùng), notebook `00_prepare_data.ipynb`.
- Bốn hợp đồng dữ liệu trong `contracts/` (`dataset_index.jsonl`, `splits.json`, `ocr_out.jsonl`, `correct(text)`) kèm schema và kiểm tra.
- Chạy thật: `UIT_HWDB_line.zip` 874,8 MB, 7.273 ảnh và 255 `label.json`; ghép được nhãn 7.229/7.273 ảnh (44 ảnh ở `train_data/10` không có nhãn trong dữ liệu gốc, loại). Test chính thức là 6 thư mục 250–255 (201 dòng). Nhãn là văn tin tức và giáo khoa, dấu câu tách thành từ riêng, nhiều người chép cùng một đoạn.
- Thêm `group_id` (thư mục trang) vào chỉ mục. 98 test pass.

**Quyết định kỹ thuật:**

- **Vấn đề:** val lấy từ đâu khi bộ dữ liệu chỉ chia sẵn train và test.
- **Đã chọn:** giữ train/test chính thức, val lấy từ các trang cuối của train theo nguyên trang.
- **Vì sao:** các dòng cùng trang cùng nét chữ và cùng đoạn văn, rải từng dòng làm CER val thấp giả. Đánh đổi: val không còn đại diện ngẫu nhiên.

- **Vấn đề:** đặt tên trường nhóm.
- **Đã chọn:** `group_id`, không dùng `writer_id`.
- **Vì sao:** chưa biết một thư mục là một người hay chỉ một trang.

- **Vấn đề:** cổng giả thuyết chỉ dựa vào tỉ lệ lỗi dấu có đủ không.
- **Đã chọn:** báo thêm trần lợi ích = CER × tỉ lệ lỗi dấu.
- **Vì sao:** tỉ lệ lớn nhưng CER rất thấp thì sửa dấu cũng không đáng kể.

- **Vấn đề:** chia kho văn bản train/val cho bộ sửa dấu.
- **Đã chọn:** chia theo khối liên tục, không xáo từng câu.
- **Vì sao:** câu liền nhau cùng bài viết, xáo ngẫu nhiên làm độ chính xác val cao giả.

- **Vấn đề:** làm rõ hợp đồng `correct(text)`.
- **Đã chọn:** thêm hai quy tắc: số âm tiết không đổi, chỉ đổi dấu.
- **Vì sao:** phép đo so từng âm tiết, lỗi chữ nền nằm ngoài phạm vi sửa dấu.

**Bug gặp phải:**

- **Bug 5 — Hướng dẫn bật Notebook access sai:** README bảo bật ở một notebook bất kỳ → Danh sách secret dùng chung, nhưng quyền truy cập bật riêng cho từng notebook → Gộp thành Bước 7 làm trong đúng notebook kiểm tra; tách hai thông báo lỗi `SecretNotFoundError` và `NotebookAccessError`.
- **Bug 6 — Kho văn bản có câu bị cắt ở chữ viết tắt ("Ulysses S." / "Grant…"):** → Bộ tách câu cắt mọi dấu chấm theo sau là khoảng trắng → Không tách sau chữ hoa đơn lẻ hay khi chữ sau là chữ thường; bỏ mảnh không bắt đầu như một câu; thêm 7 test.
- **Bug 7 — `validate_dataset_index.py` chạy như script thì lỗi `No module named 'src'`:** 87 test vẫn pass → Test import như gói từ thư mục gốc, còn chạy script thì `sys.path[0]` là `scripts/` → Chèn thư mục gốc vào `sys.path` đầu script.
- **Bug 8 — Val tách bằng băm `id` nên trộn dòng cùng trang vào cả train lẫn val:** log in `official+carved_val` → `make_splits.py` chưa có khái niệm nhóm (suy ra từ cách tách, chưa kiểm trực tiếp) → Thêm `group_id`, tách val theo nhóm, thêm `check_text_overlap.py`.

**Việc còn tồn đọng từ giai đoạn này:**

- Mô hình được huấn luyện lần đầu trên chia tập cũ đã bị loại, xem Giai đoạn 5 và Bug 14.

## Giai đoạn 5 — Đo trùng văn bản và chia tập theo đoạn văn

**Mục tiêu giai đoạn:** Biết văn bản val/test có lọt vào train hay không; nếu có thì sửa cách chia để đo CER trên văn bản mô hình chưa thấy.

**Đã làm:**

- Đo trên chia theo trang: tỉ lệ dòng có từ 50% cửa sổ 5 từ trùng với train là **96,4% (val) và 96,9% (test)**; trùng nguyên dòng 19,8% và 25,4%.
- Phân tích cụm: 255 trang chỉ có 81 đoạn văn; hai đoạn lớn nhất (21 và 20 bản chép) là đoạn của trang test 254 và 255.
- Viết `make_passage_splits.py` (gom trang cùng đoạn khi tỉ lệ cửa sổ chung ≥ 0,4, nối bắc cầu bằng union-find). Kết quả: train 176 trang / 5.369 dòng / 67 đoạn, val 30 / 636 / 9, test 6 / 201 / 5, loại 43 trang / 1.023 dòng. Đo lại: 0,2% (val) và 2,1% (test).
- Đo kho Wikipedia 300.000 câu: không dòng val/test nào trùng nguyên văn, kho sạch.
- Đọc danh mục 20 đề của thầy: thang 100 điểm gồm A cài đặt 20, B chứng minh 25, C bài tập 15, D ứng dụng 30, báo cáo 10; phải khai báo việc dùng công cụ AI.

**Quyết định kỹ thuật:**

- **Vấn đề:** bao nhiêu phần trăm trùng thì phải chia lại.
- **Đã chọn:** đặt mốc trước khi nhìn số: dưới 10% giữ nguyên; 10–25% giữ nguyên và báo CER tách; trên 25% gom đoạn và chia lại.
- **Vì sao:** đặt mốc sau khi thấy số thì dễ chọn mốc cho vừa kết quả. Kết quả 96% đủ rõ nên mốc không ảnh hưởng kết luận.

- **Vấn đề:** 43 trang train chung đoạn với test: loại hay giữ.
- **Đã chọn:** loại khỏi train và val, giữ test chính thức.
- **Vì sao:** cả 6 trang test đều có bản chép trong train, chỉ loại mới cho test sạch về văn bản. Đổi lại train mất 14,6% số dòng.

- **Vấn đề:** biểu diễn trang bị loại trong hợp đồng.
- **Đã chọn:** lọc cả chỉ mục (`dataset_index_all.jsonl` giữ đủ), `passages.json` ghi trang bị loại.
- **Vì sao:** `check_splits` buộc `splits.json` phủ đúng id của chỉ mục; thêm giá trị `excluded` phải đổi cả schema và bộ nạp.

**Bug gặp phải:**

- **Bug 9 — Chia theo trang vẫn để lộ văn bản val và test:** 96% dòng trùng → Nhiều trang do người khác nhau chép cùng một đoạn; chia theo trang chặn rò nét chữ nhưng không chặn rò văn bản → Chia theo đoạn văn, loại 43 trang.
- **Bug 10 — `check_text_overlap.py` không nằm trong gói file đã giao:** ô 5 báo thiếu file → Hai file được tạo ở một lượt trước và không có trong 13 file giao (suy từ danh sách file) → Viết lại từ mô tả, thêm `--corpus` và 18 test.
- **Bug 11 — Cột "top train page" đổi giữa hai lần chạy:** trang test 255 trùng nhiều nhất với trang 137 rồi 43, cùng 311 cửa sổ → Nhiều trang train cùng văn bản nên hòa, thứ tự duyệt `set` không cố định → Khi hòa chọn trang số nhỏ nhất và in `+N tied`; thử 6 thứ tự nạp đều ra cùng kết quả.
- **Bug 12 — Ô 5 chạy tiếp trên file cũ khi script mới chưa có trên `main`:** vẫn in `OK` của chỉ mục cũ (train 6.234, val 794) → Ô 1 clone `main` lúc đó chưa có script, lệnh `!` trong Colab không dừng khi lỗi, file cũ còn trên Drive → Gộp file vào `main` rồi chạy lại ô 1 và ô 5. **Chưa sửa gốc**, xem tồn đọng.

**Việc còn tồn đọng từ giai đoạn này:**

- Notebook chuẩn bị dữ liệu chưa dừng khi một lệnh lỗi (Bug 12): nên kiểm tra file tồn tại trước khi chạy tiếp, hoặc chạy trong khối `bash` với `set -e`.
- Hai script cùng ghi `splits.json` (`make_splits.py` và `make_passage_splits.py`): gộp để khỏi nhầm.
- Trang test 253 còn 7,1% dòng trùng nhiều với trang train 153, trang 250 còn 2,8%: báo CER tách theo dòng trùng/không trùng.

## Giai đoạn 6 — Đo OCR mới và cổng giả thuyết

**Mục tiêu giai đoạn:** Đo chất lượng OCR trên val mới và trả lời cổng giả thuyết (lỗi dấu chiếm bao nhiêu lỗi OCR) bằng ngưỡng chốt trước khi tính p, để biết có nên đầu tư vào lớp sửa dấu không.

**Đã làm:**

- Loại các bản xuất `ocr_out.jsonl` lệch chia tập; bản nháp chạy lại có CER 52,58%, thiếu khoảng 18% ký tự, không dùng cho cổng.
- Bản chốt trên val 636 dòng: **CER 12,27%, WER 34,30%**, 5.365 lỗi ký tự: dấu thanh 361, dấu mũ-móc 142, cả hai 101, chữ nền 4.413, khoảng trắng 348.
- Tỉ lệ lỗi dấu p = 604/5.365 = **11,3%**; trần lợi ích theo số đếm của cổng = 12,27% × 11,3% = **1,38 điểm CER**. Cổng **FAIL** cả hai điều kiện (p ≥ 0,5, trần ≥ 3 điểm).
- Phân tích thăm dò ở mức âm tiết cho cùng chiều: lỗi chỉ khác dấu chiếm 10,6% lỗi âm tiết.

**Quyết định kỹ thuật:**

- **Vấn đề:** cổng FAIL thì có làm tiếp không.
- **Đã chọn:** vẫn hoàn thành pipeline và báo như kết quả âm tính (quyết định ngày 17/11, trước khi chạy).
- **Vì sao:** câu hỏi nghiên cứu là đo đóng góp tối đa của lớp sửa dấu. Lưu ý: ngưỡng được chốt muộn hơn hạn ban đầu 12/11 và sau khi đã thấy CER, WER cùng vài dòng mẫu, nhưng trước khi tính p; báo cáo nói rõ điều này.

**Bug gặp phải:**

- **Bug 13 — `validate_ocr_out.py` báo `ocr_conf must be a list` ở cả 837 dòng:** → Mã xuất ghi `ocr_conf` là một số thực cả dòng, trong khi schema yêu cầu mảng → Viết lại hàm giải mã để trả danh sách độ tin cậy; validator báo OK.
- **Bug 14 — `ocr_out.jsonl` xuất từ chia tập cũ lệch `splits.json` mới:** ô nạp in 6.279 / 749 / 201 thay vì 5.369 / 636 / 201 → Drive còn `dataset_index.jsonl` và `splits.json` bản cũ (cùng họ với Bug 12) → Nạp lại bản mới, huấn luyện lại; ô kiểm tra phủ trong notebook đo dừng bằng `assert` nếu id không khớp.

**Việc còn tồn đọng từ giai đoạn này:**

- Không còn việc riêng của giai đoạn này.

## Giai đoạn 7 — Trần chính xác, Phần B và C, rà soát báo cáo

**Mục tiêu giai đoạn:** Sửa sai sót về trần lợi ích của sửa dấu, hoàn thiện Phần B và C của phần đánh giá, và rà soát bản nháp báo cáo.

**Đã làm:**

- Chứng minh trần chính xác E = d(h, r) − d(σh, σr) (σ là phép bỏ dấu), kiểm bằng vét cạn: 3.000 cặp, 0 cặp vi phạm.
- Trên val: trần chính xác **1,53 điểm** (12,27% → 10,75%); ở mức từ, trần của WER là 3,76 điểm.
- Viết các mệnh đề Phần B (Levenshtein, độ đo, CER gộp, ngưỡng Bayes, CTC, Viterbi, Hoeffding, hệ số thiết kế) và bài tập Phần C, kiểm bằng `verify_partBC.py`.

**Quyết định kỹ thuật:**

- **Vấn đề:** số nào là số chính của trần lợi ích.
- **Đã chọn:** báo cả hai (1,38 theo số đếm, 1,53 chính xác), dùng trần chính xác làm số chính; phán quyết của cổng không đổi.
- **Vì sao:** số đếm theo nhãn phụ thuộc cách phá hòa của căn chỉnh nên chỉ là cận dưới.

**Bug gặp phải:**

- **Bug 15 — Số đếm của cổng bị gọi nhầm là cận trên của trần lợi ích:** nhật ký, tin giao việc và bản nháp báo cáo đều coi 1,38 điểm (và "CER xuống 10,89%") là mức giảm tối đa → Cổng đếm lỗi dấu trên một căn chỉnh tối ưu cụ thể, mà một cặp chuỗi có thể có nhiều căn chỉnh ngang nhau (ví dụ nhãn `a`, OCR `áo`: d = 2 nhưng căn chỉnh của `align.py` không có lỗi dấu nào) → Sửa mọi chỗ: 1,38 là cận dưới của trần chính xác 1,53.

**Việc còn tồn đọng từ giai đoạn này:**

- Phải tự giải thích lại được ít nhất các mệnh đề về Levenshtein và bootstrap trước khi bảo vệ lại.

## Giai đoạn 8 — Tập chữ viết tay thật: dựng chỉ mục, chạy OCR, chẩn đoán đầu vào

**Mục tiêu giai đoạn:** Kiểm tra OCR đã chốt trên chữ thật, ngoài miền UIT-HWDB (RQ4), đồng thời đáp ứng khâu "thu thập và gán nhãn" bắt buộc của Phần D.

**Đã làm:**

- Tập 90 ảnh dòng (9 đoạn × 10 dòng, trích "Lão Hạc" và "Chí Phèo"), 2 người viết, chụp điện thoại trên giấy ô li, bút bi. Đo trùng văn bản: 0 dòng trùng với UIT-HWDB.
- Đối chiếu 100% ảnh với nhãn bằng mắt: 45 khớp, 12 chỉ khác hoa/thường, 31 xuống dòng, 2 khác chữ. Số chính chỉ tính **57 dòng sạch** (2.310 ký tự).
- Kết quả: **CER 57,3%, WER 87,2%**, khoảng tin cậy 95% theo đoạn 42,9–72,0%. Đủ 90 dòng: 63,0% / 92,2%.

**Quyết định kỹ thuật:**

- **Vấn đề:** dùng tập thật để làm gì.
- **Đã chọn:** chỉ kiểm tra, không dùng để chọn mô hình, ngưỡng hay τ; không thu thêm dữ liệu ở v1.
- **Vì sao:** giữ tập là phép đo độc lập. Đánh đổi: chỉ có 2 người viết, 9 cụm, nên khoảng tin cậy rất rộng.

**Bug gặp phải:**

- **Bug 16 — 20 ảnh điện thoại bị lưu xoay nên OCR chỉ ra 2–3 ký tự:** nhãn dài 35–60 ký tự → `PIL.Image.open` không áp dụng thẻ EXIF orientation nên mô hình nhận một dải dọc, rộng 16 px; ảnh UIT-HWDB không có thẻ này nên lỗi không hiện ở các phép đo trước → Thêm `ImageOps.exif_transpose`; CER 20 ảnh đó còn 48,5%, bằng các dòng còn lại (48,8%).
- **Bug 17 — Nhãn của tập thật không phải chữ có trong ảnh:** `real_001` có hai dòng chữ nhưng nhãn một dòng; người viết tự đổi hoa/thường → Nhãn sinh từ văn bản giao cho người viết, không phiên âm lại từ ảnh → Lập bảng 4 trạng thái (khớp, khác hoa/thường, xuống dòng, khác chữ), chỉ chấm 57 dòng sạch, báo thêm số đủ 90 dòng.
- **Bug 18 — Trường `writer` W1–W3 sai, thực tế chỉ có 2 người viết:** → Script sinh nhãn gán W1–W3 theo đoạn mà không phản ánh người thật → Bỏ trường này, gán `writer_id` theo số dòng; sửa báo cáo từ 3 thành 2 người.
- **Bug 19 — Ô tạo ảnh đối chiếu báo `OSError: cannot open resource`:** → Ô nạp font theo đường dẫn cố định `/usr/share/fonts/...` đúng ở môi trường dựng nhưng Colab (Python 3.13) không có file đó → Dùng font DejaVu đi kèm `matplotlib`.

**Việc còn tồn đọng từ giai đoạn này:**

- Tập chỉ có 2 người viết, 57 dòng. Cần tập chữ thật nhiều người hơn (làm ở v2).

## Giai đoạn 9 — Kết quả OCR: độ tin cậy, đối chiếu giải mã, 5 hạt giống

**Mục tiêu giai đoạn:** Ghi lại các kết quả của phần OCR để đưa vào báo cáo và để vấn đáp.

**Đã làm:**

- Giải mã greedy tự cài (NumPy) khớp 100% với PyTorch, CER val 12,37%. Beam tự cài (beam 10, top_k 15) CER **12,27%**; `pyctcdecode` 12,25%, khớp tuyệt đối 611/636 dòng (25 dòng lệch do cắt tỉa).
- 5 hạt giống (42, 123, 456, 789, 2026), mỗi lần 25 epoch ≈ 14 phút trên Colab GPU: CER val **12,83 ± 0,49%**, WER 36,22 ± 1,44%.
- Hàm mất mát CTC miền log tự cài khớp `nn.CTCLoss` với sai số dưới 1e-12 ở float64 (gồm gradient và vét cạn 1.024 đường).
- Xuất `ocr_conf.jsonl` (837 dòng) với độ tin cậy theo ký tự và theo âm tiết.

**Quyết định kỹ thuật:**

- **Vấn đề:** có huấn luyện lại bằng hàm CTC tự cài không.
- **Đã chọn:** không, giữ `best_crnn.pth` đã chốt; hàm tự cài chỉ để kiểm chứng.
- **Vì sao:** giữ kết quả đã chốt và tiết kiệm thời gian. Đánh đổi: Bảng thuật toán phải ghi đúng là đã kiểm chứng nhưng chưa dùng để huấn luyện.

**Bug gặp phải:**

- Không có bug mới ở giai đoạn này (Bug 13 và 14 xảy ra khi xuất file).

**Việc còn tồn đọng từ giai đoạn này:**

- Checkpoint chốt (12,27%) thấp hơn cả 5 hạt giống (12,61% ở seed 42) và không rõ thuộc hạt giống nào, nên số val hơi lạc quan: báo cả hai. Checkpoint này **đã mất cùng Drive**, v2 phải train lại.

## Giai đoạn 10 — Đo bộ sửa dấu thật trên val

**Mục tiêu giai đoạn:** Trả lời RQ2 và RQ3: lớp sửa dấu giảm được bao nhiêu CER, và ngưỡng τ đánh đổi giữa sửa đúng và sửa hỏng ra sao.

**Đã làm:**

- Đo ba mức (tần suất, bigram, bộ gán nhãn) trên 636 dòng. Khi sửa tất cả (τ = 0): tần suất 17,85%, bigram 15,00%, bộ gán nhãn **13,72%** (so với 12,27% không sửa).
- Quét τ (0 → 1, bước 0,05): không τ nào cho CER thấp hơn không sửa với trần sửa hỏng 1% hoặc 2%. Bootstrap theo đoạn: sửa tất cả làm CER tăng 1,45 điểm, khoảng tin cậy 95% của mức giảm là [−1,81; −1,21].
- Phân rã cạnh sửa (Bảng 10, mức mặc định): sửa đúng 149 âm tiết (−0,35 điểm), sửa hỏng 225 (+0,52), chữ nền sai vẫn sai 973 (**+1,20**). Cơ chế chính khiến CER tăng: đổi dấu trên âm tiết có chữ nền sai không làm chúng đúng mà vẫn cộng thêm cạnh sửa.
- Test (201 dòng, chấm đúng một lần): 18,28% → 19,52% ở τ = 0; 18,68% ở τ = 0,8.
- Baseline scikit-learn (logistic regression, đặc trưng băm) ngang bộ gán nhãn: 13,66% ở τ = 0.

**Quyết định kỹ thuật:**

- **Vấn đề:** chọn τ thế nào.
- **Đã chọn:** quy tắc đặt trước: τ cho CER thấp nhất với tỉ lệ sửa hỏng không vượt trần; kết quả là không sửa.
- **Vì sao:** tiêu chí chính chốt trước là CER; WER giảm nhẹ ở τ = 0,8 (34,30% → 33,84%) chỉ là phân tích thăm dò.

**Bug gặp phải:**

- **Bug 20 — Thông báo ở ô 8 ngược nghĩa:** in "no correction beats correcting" trong khi kết luận là không sửa → Chữ trong mã gốc của `choose_tau`, không ảnh hưởng số → Đổi thành "no correction beats not correcting".

**Việc còn tồn đọng từ giai đoạn này:**

- Chưa thử chỉ sửa khi chữ nền có vẻ đúng (lọc bằng độ tin cậy của OCR, AUROC 0,77–0,79). Hoãn vì quyết định quét τ đã chốt trước; kết luận "không sửa" chỉ đúng cho bộ sửa này trên OCR này.
- Baseline scikit-learn và phép chia theo trùng văn bản chạy một lần sau khi đã thấy số của các mức chính (không đăng ký trước).
- Kết quả sửa dấu trên test chưa có khoảng tin cậy.

## Giai đoạn 11 — Đưa code tái lập tập thật vào repo

**Mục tiêu giai đoạn:** Các số của tập chữ thật và phép đo trùng văn bản đến từ ô Colab chưa nằm trong repo, người chấm không chạy lại được; đưa thành script.

**Đã làm:**

- Năm script trong `scripts/`: `run_real_ocr.py` (từ chối ghi đè kết quả cũ), `eval_real_clean.py` (dừng nếu hai cách tính khoảng cách lệch), `make_contact_sheets.py`, `check_real_text_overlap.py`, `crosscheck_metrics.py`.
- Kiểm thử trên dữ liệu giả; hai bộ giải mã trùng bản trên 60 chuỗi ngẫu nhiên.

**Quyết định kỹ thuật:**

- **Vấn đề:** làm sao để người khác chạy lại được.
- **Đã chọn:** mỗi số báo cáo có một script tái lập, ghi kết quả ra JSON.
- **Vì sao:** số trong báo cáo phải kiểm lại được. Đánh đổi: chưa chạy cả script với PyTorch và trọng số thật lúc soạn.

**Bug gặp phải:**

- Không có bug mới ở giai đoạn này.

**Việc còn tồn đọng từ giai đoạn này:**

- Không còn.

## Giai đoạn 12 — Chạy script trên dữ liệu thật, phân tích lỗi chữ thật

**Mục tiêu giai đoạn:** Trả lời vì sao CER chữ thật (57,3%) cao hơn val UIT (12,27%) hơn 4 lần, lỗi nằm ở đâu, và bộ sửa dấu có cứu được không.

**Đã làm:**

- Chạy 5 script trên dữ liệu thật: tái lập đúng 57,3% / 87,2% và khoảng tin cậy 42,9–72,0%.
- Theo người viết (tập sạch): người A 34,0% (28 dòng), người B **78,5%** (29 dòng); độ dài đầu ra / nhãn là 1,02 và 0,50. Bỏ dấu cả hai bên chỉ giảm CER 78,5% → 75,6%, nên lỗi không phải lỗi dấu.
- Thí nghiệm khám phá (mô hình đóng băng, hai biến thể khai báo trước): V1 hạ ảnh về cao 400 px + làm phẳng nền; V2 = V1 + cắt sát vùng mực. CER người B giảm 78 → 44,7 / 42,6%, khoảng cách hai người từ 47,0 xuống 8,0 / 6,5 điểm; CER người A tăng 4,9–5,5 điểm.
- Sửa dấu trên chữ thật (τ cố định trước): 57,3% → 58,6% (τ = 0), không τ nào giảm CER; trần chính xác chỉ 4,2 điểm.

**Quyết định kỹ thuật:**

- **Vấn đề:** có chạy thí nghiệm tiền xử lý trên mô hình đóng băng không.
- **Đã chọn:** có, như thí nghiệm khám phá; số chính vẫn là 57,3%.
- **Vì sao:** CER 57,3% không giải thích được thì khó bảo vệ. Đánh đổi: hai biến thể được đề xuất sau khi đã thấy CER, độ sáng và hiện tượng bỏ chữ, nên chỉ là chẩn đoán, không phải kiểm định.

**Bug gặp phải:**

- **Bug 21 — OCR bỏ gần hết chữ trên ảnh của người B dù đã sửa xoay:** dòng 30–60 ký tự chỉ ra 3–8 ký tự ("unnn", "hhnn"), độ dài đầu ra bằng 0,50 độ dài nhãn → Phần lớn do điều kiện chụp (ảnh tối hơn: xám 134 so với 189, tương phản thấp, độ phân giải cao gấp hơn hai lần) vì làm phẳng nền khôi phục độ dài lên 0,95; chưa tách được yếu tố nào có tác dụng, và phần còn lại 6,5–8 điểm chưa tách khỏi phong cách chữ → Chưa sửa ở v1 (mô hình và tiền xử lý đã đóng băng); đây là việc đầu tiên của v2.
- **Bug 22 — CER của cùng một mô hình đổi khi chạy từng ảnh và khi chạy theo lô:** người A 31,2% (từng ảnh) so với 34,0% (lô), người B 78,2% so với 78,5% → Chưa kiểm chứng; nghi do lô 32 ảnh đệm trắng đến độ rộng ảnh dài nhất và BiLSTM hai chiều thấy cả phần đệm nên đầu ra phụ thuộc ảnh cùng lô → Chưa sửa; số chính vẫn là lần chạy theo lô. v2 cần kiểm bằng cách so từng ảnh với lô sắp xếp theo độ rộng.

**Việc còn tồn đọng từ giai đoạn này:**

- Các việc mở của v1 được gom sang Giai đoạn 13.

## Giai đoạn 13 — v2: lên kế hoạch làm lại một mình

**Mục tiêu giai đoạn:** Sửa lỗ hổng của v1 và đưa chất lượng lên mức tốt nhất có thể. Làm một mình, khoảng 3 tiếng mỗi tuần.

**Đã làm:**

- Kiểm kê sau khi mất thư mục Drive cũ: còn code trên GitHub, ảnh chữ thật, file kết quả, `splits.json`; mất checkpoint `best_crnn.pth`.

**Quyết định kỹ thuật:**

- **Vấn đề:** làm lại phần nào trước.
- **Đã chọn:** OCR trước, bộ sửa dấu sau.
- **Vì sao:** v1 có CER 57,3% trên chữ thật, trong khi sửa dấu hoàn hảo chỉ gỡ được 4,2 điểm.

**Việc còn tồn đọng từ giai đoạn này:**

- Sửa các điểm yếu của báo cáo v1: nhận định "ECE khả sửa 0,015 tức hiệu chuẩn tốt" không đứng vững (Bảng 13 lệch 0,16–0,38); tiêu đề "sửa đúng nhiều hơn sửa hỏng" chỉ đúng từ τ ≥ 0,60; không có bằng chứng rò rỉ văn bản làm CER đẹp giả (C6); bỏ giọng ghi chú nội bộ và sửa đoạn bị cụt.

## Giai đoạn 14 — v2: dựng lại dữ liệu và mốc

**Mục tiêu giai đoạn:** Có đúng dữ liệu của v1 và một mốc CER để so mọi thay đổi.

**Đã làm:**

- Dựng Drive mới; `splits.json` có SHA-256 khớp `c87df94d8a2b` (train 5.369, val 636, test 201). Còn đủ 90 ảnh chữ thật và nhãn.
- Train lại bản 32 px (seed 42, 25 epoch): val CER (beam) **12,42%**, WER 34,67% (v1: 12,27%; seed 42 cũ: 12,61%).
- Đo ảnh thật (57 dòng sạch): CER **55,1%** (v1: 57,3%, chênh trong dao động).
- Đệm trắng: val 12,51% (lô 32) so với 12,66% (từng ảnh); ảnh thật 55,1% so với 55,5%. Không đáng kể.

**Quyết định kỹ thuật:**

- **Vấn đề:** sửa lỗi v1 ngay hay dựng mốc trước.
- **Đã chọn:** lỗi không đổi mô hình sửa ngay, lỗi đổi mô hình sửa sau khi có mốc.
- **Vì sao:** cần biết thay đổi nào làm CER đổi.

**Bug gặp phải:**

- **Bug 23 — Không tái lập được mô hình chốt của v1:** checkpoint 12,27% không trùng hạt giống nào → ô train chính không đặt hạt giống → đặt seed 42 ở đầu ô train.
- **Bug 24 — Notebook train clone repo hai lần:** ô sau xóa rồi clone đè ô trước → hai ô cùng làm một việc → giữ một lần clone từ `main`.

**Việc còn tồn đọng từ giai đoạn này:**

- Không còn.

## Giai đoạn 15 — v2: cải thiện OCR

**Mục tiêu giai đoạn:** Giảm CER, nhất là trên ảnh chụp thật.

**Đã làm:**

- Dọn ảnh khi đọc (mô hình 32 px, không train lại): `flat` 41,3%, `flatcrop` **39,3%** (từ 55,1%); người viết Dương tệ đi 1,9 điểm.
- Ảnh cao 48 px, 80 epoch: val 8,43%, ảnh thật 23,2%.
- 48 px + dọn ảnh cho cả UIT + augmentation + `OneCycleLR`, 60 epoch: val **5,53%**, ảnh thật **10,1%**.
- Thêm KenLM 3-gram (1.000.003 câu Wikipedia, loại câu trùng val/test/ảnh thật; `alpha=0.5`, `beta=2.0`, beam 100, chọn trên val): val **4,67%**, ảnh thật **7,7%**.

| Số đo | v1 | 32 px mốc | 48 px | 48 px + augmentation | + KenLM |
|---|---|---|---|---|---|
| Val CER | 12,27 | 12,42 | 8,43 | 5,53 | **4,67** |
| Ảnh thật, CER | 57,3 | 55,1 | 23,2 | 10,1 | **7,7** |
| Ảnh thật, WER | 87,2 | 84,3 | 57,0 | 29,4 | **19,9** |
| Người viết Dương | 34,0 | 32,2 | 14,1 | 6,6 | **3,5** |
| Người viết Hiển | 78,5 | 75,9 | 31,4 | 13,3 | **11,4** |

- Ảnh thật là tập chỉnh, chỉ có 2 người viết (khoảng tin cậy 95% của 7,7% là 4,8–10,9).

**Quyết định kỹ thuật:**

- **Vấn đề:** có tách tác dụng của từng thay đổi (train 32 px 80 epoch, 5-fold) không.
- **Đã chọn:** không.
- **Vì sao:** không phải báo cáo cho ai. Đổi lại, không nói được riêng từng thay đổi giúp bao nhiêu.

- **Vấn đề:** có nhờ người khác chép thêm chữ không.
- **Đã chọn:** không.
- **Vì sao:** ưu tiên làm mô hình tốt nhất. Đổi lại, chưa biết CER với chữ người lạ.

**Bug gặp phải:**

- **Bug 25 — Không cài được KenLM trên Kaggle:** notebook do Claude viết cài thẳng file zip từ GitHub và lỗi → nhiều khả năng file C++ sinh sẵn không biên dịch được với Python mới, cách build cũng thiếu thư viện → cài thêm thư viện hệ thống, sinh lại `kenlm.cpp` bằng Cython rồi mới cài.

**Việc còn tồn đọng từ giai đoạn này:**

- Thêm dữ liệu in bằng nhiều font giống chữ viết tay (câu Wikipedia, làm méo, nền giấy; giữ 5.369 dòng UIT, thêm khoảng 10.000 dòng). Để sau.

## Giai đoạn 16 — v2: chấm test một lần

**Mục tiêu giai đoạn:** Có con số chính thức cho cấu hình đã chốt.

**Đã làm:**

| Trên 201 dòng test | CER | WER |
|---|---|---|
| v1 | 18,28 | 45,41 |
| v2, không KenLM | 7,27 | 20,83 |
| v2, có KenLM (chốt) | **6,26** | **16,53** |

**Việc còn tồn đọng từ giai đoạn này:**

- Nếu train lại với dữ liệu font, tập test này không còn là số khách quan cho mô hình mới.

## Giai đoạn 17 — v2: đưa OCR vào repo

**Mục tiêu giai đoạn:** Code trong repo chạy đúng như notebook và đọc được ảnh bằng một lệnh.

**Đã làm:**

- Gắn tag `v1-submitted`, làm trên nhánh `v2`.
- Thêm `src/ocr/model.py`, `lm_decode.py`, hàm dọn ảnh, `scripts/read_image.py`, `export_vocab.py`, `eval_ocr.py`, `requirements-ocr.txt`.
- Chạy trên Colab CPU ra đúng số val: 4,67% (có KenLM), 5,53% (không có). Cảnh báo `Unigrams and labels don't seem to agree` không đổi kết quả.
- `read_image.py` đọc ảnh thật: thử 5 ảnh, 2 ảnh đúng hết; ảnh hai dòng bị mất đoạn cuối.
- Viết `src/ocr/split_lines.py` và `scripts/eval_split.py`; trên ảnh giả tách đúng số dòng.

**Quyết định kỹ thuật:**

- **Vấn đề:** tách ảnh nhiều dòng thế nào.
- **Đã chọn:** cắt theo hàng có mực, không train.
- **Vì sao:** đơn giản, đo được ngay trên 31 ảnh hai dòng. Nếu kém mới dùng mô hình phát hiện dòng.

**Việc còn tồn đọng từ giai đoạn này:**

- Đo tách dòng trên 90 ảnh thật (`eval_split.py`), rồi commit lên `v2`.
- Cập nhật README (cách chạy, kết quả, chỗ lấy `best_crnn.pth`, `wiki_vi_3gram.bin`, `unigrams.txt`) và gắn tag `v2-ocr`.
- Đến lớp sửa dấu: đo tỉ lệ lỗi dấu trong lỗi còn lại rồi mới quyết định sửa hay giữ "không sửa".

# Kiến thức đã áp dụng

- [[Data Augmentation]] (ảnh "xấu" ngẫu nhiên chỉ cho tập train)
- [[N-gram Language Model]] (KenLM 3-gram trong beam search)
- [[Projection Profile]] (tách dòng theo hàng có mực, `src/ocr/split_lines.py`)
- [[Unicode Normalization]] (chuẩn hóa NFC trước khi so sánh chuỗi)
- [[Levenshtein Distance]] (`src/eval/align.py`: căn chỉnh OCR với nhãn, truy vết, CER/WER)
- [[Data Leakage]] (chia theo trang vẫn lộ văn bản, chia theo đoạn văn mới sạch)
- [[Union-Find]] (gom trang cùng đoạn văn ở `scripts/make_passage_splits.py`)
- [[CTC (Connectionist Temporal Classification)]] (hàm mất mát, giải mã greedy và prefix beam search)
- [[Bootstrap Resampling]] (lấy mẫu lại theo đoạn văn để có khoảng tin cậy)
- [[Domain Shift]] (dữ liệu tổng hợp UIT-HWDB so với chữ viết tay thật chụp bằng điện thoại)
- [[Ablation Study]] (biến thể tiền xử lý khai báo trước trên mô hình đóng băng)
- [[Background Normalization]] (làm phẳng nền bằng cách chia cho nền làm mờ, rồi co giãn tương phản)
- [[Expected Calibration Error]] (đo độ tin cậy của bộ sửa dấu, trước và sau temperature scaling)
- [[Viterbi Algorithm]] (chọn dãy biến thể dấu tối ưu cho mô hình bigram)

# Cách làm việc với Claude trong cuộc trò chuyện này

- Nói ngắn gọn, đi thẳng vào vấn đề.
- Nói thật rõ ràng, dễ hiểu. Càng khó hiểu thì càng khó chọn.
