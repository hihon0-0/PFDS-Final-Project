# Sử dụng công cụ LLM trong đồ án

Đề yêu cầu mỗi thành viên khai báo trung thực cách dùng LLM. Bảng dưới có sẵn một dòng mô tả bản nháp ban đầu; **mỗi thành viên tự bổ sung các lần dùng của mình** (công cụ, mục đích, đã kiểm chứng gì, đã sửa gì).

| Ngày | Thành viên | Công cụ | Dùng để làm gì | Đã kiểm chứng / chỉnh sửa như thế nào |
|---|---|---|---|---|
| 20/11/2026 | Hoàng Hùng Quân | Claude (Anthropic) | Sinh bản nháp đầu tiên của 3 notebook, module `src/`, README từ đề bài và dataset: đề xuất 6 câu hỏi, code làm sạch/ghép bảng, phân tích, mô hình, biểu đồ, phần kết luận | Không dùng nguyên bản nháp: cả nhóm chạy lại trên máy, đối chiếu con số và sửa nhiều lần sau đó (xem các dòng bên dưới). Thay đổi lớn nhất là bỏ các phương pháp thống kê vượt mức môn học (OLS cluster-robust, bootstrap theo cụm, hiệu ứng cố định công ty) và viết lại nhiều phần giải thích |
| 23/11/2026 | Huỳnh Huy Hoàng | Gemini (Antigravity) | Thảo luận bản chất Nghịch lý Simpson ở Q4, gợi ý biến kiểm soát confounder và thiết kế kiểm tra độ vững (robustness checks) cho Q3 & Q4 | Tự chạy lại code Q3–Q4 và các vòng lặp bootstrap trong Notebook 02 trên máy (từ bản OLS/Cluster Bootstrap ban đầu đến bản so sánh nhóm con cuối cùng), đối chiếu khớp từng con số với output và tự hoàn thiện phần nhận định |
| 23/11/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Rà soát bản nháp theo đề bài. Vì code dùng kỹ thuật vượt mức môn học: viết lại phần thống kê notebook 02 cho đơn giản; theo nguyên tắc `src/` chỉ chứa hàm dùng lại: gộp code chỉ dùng ở một notebook vào notebook đó; sắp xếp lại thư mục dữ liệu; chuyển hướng dẫn cài đặt sang venv; tạo `data/README.md` tra cứu dữ liệu | Chạy lại cả 3 notebook trên máy (0 lỗi); so số liệu trước và sau khi đổi phương pháp: kết luận chính giữ nguyên; dữ liệu làm sạch giống hệt bản cũ; cài thử `requirements.txt` trên một venv mới |
| 25/11/2026 | Đinh Võ Thủy Tiên | Claude | Hướng code và giải thích bootstrap, Cohen's h, Mann–Whitney | Chạy lại notebook 02 trên máy; tính tay và đối chiếu một số phần Q1, Q2 với output; tự viết phần nhận định. |
| 25/11/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Viết `data/HIEU_DU_LIEU.md` giải thích chi tiết bộ dữ liệu Kaggle | Đối chiếu các con số trong file với dữ liệu thật; sửa 3 chỗ nói sai trong `data/README.md` |
| 27/11/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Đưa phần nhóm đã hoàn thiện ở repo (tên/MSSV/phân công, license, notebook Kaggle, phần giải thích Q1–Q2 của Tiên) vào bản đã đơn giản hoá; bỏ đường dẫn máy khỏi output notebook 01; hỏi vì sao Q6 dùng Ridge và HistGradientBoosting; liệt kê các khó khăn có trong code Q5/Q6 để tham khảo khi viết phản tư | So từng ô giữa bản của nhóm và bản nháp trước khi gộp; chỉnh phần giải thích Q1–Q2 cho khớp phương pháp và số liệu mới; chạy lại notebook 01 (chỉ dòng "Đã lưu" thay đổi); chạy thử so sánh mô hình trên dữ liệu của nhóm; phần phản tư tự viết |
| 28–29/11/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Notebook 03: viết lại phần minh hoạ vì sao phải chia theo công ty và thêm nhận xét; thêm phần "Cách đọc" giải thích ý nghĩa các thông số so sánh; đưa phản tư của Hoàng vào notebook | Chỉ sửa markdown, output giữ nguyên; phản tư của Hoàng giữ nguyên lời, chỉ thêm dấu tiếng Việt và sửa câu phương pháp, con số cho khớp notebook 02 hiện tại |
| 29/11/2026 | Đinh Võ Thủy Tiên | Claude | Tạo mẫu canva để làm slide | Đối chiếu số liệu với code gốc, mẫu làm nền tảng để tự chỉnh sửa bố cục và câu chữ. |
<<<<<<< HEAD
| 30/11–02/12/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Sửa lỗi hiển thị dấu `$` trên GitHub; viết lại các đoạn khó hiểu ở cả 3 notebook; thêm vào Q5 phép so sánh "cùng mức lương"; đồng bộ với bản mới nhất trên GitHub (chi tiết ở mục bên dưới) | Tự đọc notebook trên GitHub, chỉ ra các chỗ hiển thị lỗi và các đoạn khó hiểu; đặt câu hỏi phản biện cho Q5 (remote được nộp đơn nhiều hơn có phải chỉ vì lương cao ở Q2?); chạy lại notebook sau mỗi lần sửa code (0 lỗi, số liệu cũ giữ nguyên) và xem lại từng biểu đồ; kiểm tra hiển thị bằng đúng phiên bản nbconvert mà GitHub dùng |
=======
| 02/12/2026 | Huỳnh Huy Hoàng | Gemini (Antigravity) | Giải thích chi tiết đường đi dữ liệu, cơ chế bootstrap (`bootstrap_ratio`, `bootstrap_df`), hàm `compare_within_groups`, thang log ở Q3, cờ staffing ở Q4 và rà soát nhất quán trước buổi bảo vệ | Tự đối chiếu từng bước lọc/ghép bảng với code và output thực tế trong Notebook 01–02, kiểm tra qua ví dụ tính tay và đồng bộ phần phản tư cá nhân ở Notebook 03 |
>>>>>>> 198c267 (docs: add 02/12/2026 LLM_USAGE entry for Huynh Huy Hoang)

## Nguyên tắc nhóm áp dụng
- Mọi con số trong phần kết luận phải được **chạy lại và đối chiếu** với output notebook.
- Mỗi người phải **giải thích được toàn bộ code** của câu hỏi mình phụ trách (và hiểu các câu khác) – giảng viên có thể hỏi bất kỳ phần nào trong buổi Q&A.
- Phần **phản tư cá nhân** (cuối notebook 03) do từng người tự viết.

## Chi tiết các lần dùng Claude Code – Hoàng Hùng Quân

Mỗi ý ghi: vấn đề em đưa ra → phần đã sửa.

**23/11/2026**
- Rà soát bài theo file yêu cầu của đề, đối chiếu các con số trong kết luận với output.
- Code dùng nhiều kỹ thuật vượt mức môn học → viết lại notebook 02: bỏ hồi quy OLS cluster-robust, bootstrap theo cụm, hiệu ứng cố định công ty; thay bằng so sánh trong từng nhóm con (`groupby`), bootstrap thường và kiểm định của `scipy.stats`.
- Thư mục dữ liệu chưa đúng cấu trúc → dữ liệu gốc để trong `data/raw/`, file tạo ra để trong `data/processed/`.
- Thầy yêu cầu `src/` chỉ chứa hàm dùng lại → gộp code chỉ dùng ở một notebook vào notebook đó (làm sạch dữ liệu → notebook 01, hàm thống kê → notebook 02); `src/` còn `data.py` và `viz.py`.
- Máy không có conda → hướng dẫn cài đặt bằng venv + `requirements.txt`.
- Chưa hiểu rõ dữ liệu tải từ Kaggle → tạo `data/README.md` tra cứu từng file, từng cột.

**25/11/2026**
- Cần hiểu kỹ dữ liệu → tạo `data/HIEU_DU_LIEU.md`: đi theo một tin tuyển dụng có thật qua cả 11 file, giải thích cách ghép bảng, lương, thời gian, ô trống, địa điểm, tin trùng; có câu hỏi tự kiểm tra cho buổi Q&A.

**27/11/2026**
- Đưa phần nhóm đã hoàn thiện trên repo vào bản đã đơn giản hoá: tên, MSSV, phân công, license CC BY-SA 4.0, 2 notebook Kaggle liên quan, phần giải thích Q1–Q2 do Tiên viết lại.
- Output notebook 01 in đường dẫn máy cá nhân → chỉ in `data/processed/postings_clean.parquet`.
- Hỏi vì sao dùng Ridge thay LinearRegression, HistGradientBoosting thay GradientBoosting → chạy thử trên dữ liệu nhóm: LinearRegression bị overfit (MAE test 27,636 USD so với 25,082 USD của Ridge); GradientBoosting chạy 797 giây, HistGradientBoosting 30 giây, MAE gần như bằng nhau.
- Liệt kê các khó khăn có trong code Q5/Q6 để tham khảo; phần phản tư tự viết.

**28–29/11/2026**
- Notebook 03: đổi phần minh hoạ thành "Minh hoạ nếu không chia theo công ty" và thêm nhận xét (chia ngẫu nhiên cho sai số 22,738 USD so với 24,308 USD khi chia theo công ty, tức lạc quan hơn 6%).
- Các bảng so sánh trong notebook 03 chưa giải thích thông số → thêm "Cách đọc" cho bảng tuning, kết quả test (MAE, MedAE, MdAPE, R²…), phân tích lỗi, permutation importance.
- Đưa phản tư của Hoàng vào notebook 03; sửa con số và câu phương pháp cho khớp notebook 02 hiện tại.

**30/11–02/12/2026**
- **Lỗi hiển thị dấu `$` trên GitHub** (chữ giữa hai dấu `$` bị hiện thành công thức toán): cách sửa đầu tiên bằng `\$` vẫn lỗi ở chỗ khác → đổi hẳn các số tiền sang dạng "24,308 USD" ở cả 3 notebook; kiểm tra bằng đúng phiên bản nbconvert mà GitHub dùng: không còn chỗ lỗi.
- **Viết lại các đoạn khó hiểu** (em chỉ ra từng chỗ):
  - Notebook 02, Q5: cách xử lý `applies` bị thiếu; Phân tích 2 (so sánh trong nhóm con, kèm ví dụ); Phân tích 3 (kiểm tra độ vững, thêm Nhận xét); đổi tên các phép so sánh ("Tỷ lệ chuyển đổi thô", "So sánh thô" → "Tỉ lệ nộp đơn", "So trực tiếp (chưa chia nhóm)").
  - Notebook 02, Q4: Phân tích 3 (kiểm tra độ vững), thêm Nhận xét.
  - Notebook 02: đoạn "Ba công cụ dùng xuyên suốt" (bootstrap, so sánh trong nhóm con, kiểm định) viết lại kèm ví dụ.
  - Notebook 02: nhóm bang "Chỉ khi được hỏi" dễ hiểu nhầm là một kiểu công khai lương → đổi thành "Chỉ báo lương khi ứng viên hỏi"; bỏ từ "thô", thay bằng "so trực tiếp"; viết hoa "+ Cùng mức lượt xem".
  - Notebook 03: "cờ chức năng", "pivot dạng dài → dạng rộng" → "Các cột biểu diễn nhóm chức năng nghề nghiệp", kèm ví dụ một tin thuộc 3 nhóm.
  - Notebook 01: bỏ dòng ghi chú nằm trong ảnh biểu đồ lương theo `pay_period`, thay bằng ô "Cách đọc biểu đồ" và "Nhận xét".
- **Câu hỏi phản biện cho Q5:** Q2 cho thấy việc remote trả lương cao hơn, vậy remote được nộp đơn nhiều hơn có phải chỉ vì lương cao? → thêm vào Phân tích 2 phép so sánh trong cùng mức lương (chia lương thành 5 mức): remote vẫn cao hơn +5.84 điểm % (CI +4.19 … +7.11), gần bằng khi chưa chia theo lương (+6.37). Kết luận: remote hút người nộp đơn chủ yếu vì được làm từ xa, không phải vì lương cao. Thêm Nhận xét và một ý vào Kết luận Q5.
- Hỏi để hiểu bootstrap và khoảng tin cậy đo được gì, không đo được gì; cân nhắc có nên bỏ bootstrap (giữ lại).
- `pip install -r requirements.txt` bị lỗi trên Windows tiếng Việt → thêm dòng `# -*- coding: utf-8 -*-` đầu file.
- Đồng bộ 3 notebook và file này với bản mới nhất trên GitHub trước khi sửa, để không ghi đè chỉnh sửa của Tiên và Hoàng.
