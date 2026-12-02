# Sử dụng công cụ LLM trong đồ án

Đề yêu cầu mỗi thành viên khai báo trung thực cách dùng LLM. Bảng dưới có sẵn một dòng mô tả bản nháp ban đầu; **mỗi thành viên tự bổ sung các lần dùng của mình** (công cụ, mục đích, đã kiểm chứng gì, đã sửa gì).

| Ngày | Thành viên | Công cụ | Dùng để làm gì | Đã kiểm chứng / chỉnh sửa như thế nào |
|---|---|---|---|---|
| 20/11/2026 | Hoàng Hùng Quân | Claude (Anthropic) | Sinh bản nháp đầu tiên của 3 notebook, module `src/`, README từ đề bài và dataset: đề xuất 6 câu hỏi, code làm sạch/ghép bảng, phân tích, mô hình, biểu đồ, phần kết luận | Không dùng nguyên bản nháp: chạy lại trên máy, đối chiếu con số với output và sửa, viết lại nhiều phần (xem các dòng bên dưới). |
| 23/11/2026 | Huỳnh Huy Hoàng | Gemini (Antigravity) | Thảo luận bản chất Nghịch lý Simpson ở Q4, gợi ý biến kiểm soát confounder và thiết kế kiểm tra độ vững (robustness checks) cho Q3 & Q4 | Tự chạy lại code Q3–Q4 và các vòng lặp bootstrap trong Notebook 02 trên máy (từ bản OLS/Cluster Bootstrap ban đầu đến bản so sánh nhóm con cuối cùng), đối chiếu khớp từng con số với output và tự hoàn thiện phần nhận định |
| 23–27/11/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Rà soát bài theo đề; đơn giản hoá phần thống kê ở notebook 02; gộp code chỉ dùng ở một notebook từ `src/` vào notebook đó; viết file giải thích dữ liệu; hỏi lý do chọn mô hình ở Q6; tham khảo ý cho phần phản tư | Chạy lại cả 3 notebook trên máy, đối chiếu số liệu trước và sau khi sửa (kết luận chính giữ nguyên); chạy thử so sánh các mô hình trên dữ liệu nhóm; tự viết phần phản tư. |
| 25/11/2026 | Đinh Võ Thủy Tiên | Claude | Hướng code và giải thích bootstrap, Cohen's h, Mann–Whitney | Chạy lại notebook 02 trên máy; tính tay và đối chiếu một số phần Q1, Q2 với output; tự viết phần nhận định. |
| 28/11–02/12/2026 | Hoàng Hùng Quân | Claude Code (Anthropic) | Viết lại các đoạn khó hiểu và thêm phần giải thích thông số ở cả 3 notebook; sửa lỗi hiển thị dấu `$` trên GitHub; thêm phép so sánh cùng mức lương cho Q5 | Tự đọc lại notebook, chỉ ra các chỗ khó hiểu và lỗi hiển thị; đặt câu hỏi phản biện cho Q5 (so với kết quả Q2); chạy lại notebook sau mỗi lần sửa và đối chiếu output (số liệu cũ giữ nguyên). |
| 29/11/2026 | Đinh Võ Thủy Tiên | Claude | Tạo mẫu canva để làm slide | Đối chiếu số liệu với code gốc, mẫu làm nền tảng để tự chỉnh sửa bố cục và câu chữ. |
| 02/12/2026 | Huỳnh Huy Hoàng | Gemini (Antigravity) | Giải thích chi tiết đường đi dữ liệu, cơ chế bootstrap (`bootstrap_ratio`, `bootstrap_df`), hàm `compare_within_groups`, thang log ở Q3, cờ staffing ở Q4 và rà soát nhất quán trước buổi bảo vệ | Tự đối chiếu từng bước lọc/ghép bảng với code và output thực tế trong Notebook 01–02, kiểm tra qua ví dụ tính tay và đồng bộ phần phản tư cá nhân ở Notebook 03 |

## Nguyên tắc nhóm áp dụng
- Mọi con số trong phần kết luận phải được **chạy lại và đối chiếu** với output notebook.
- Mỗi người phải **giải thích được toàn bộ code** của câu hỏi mình phụ trách (và hiểu các câu khác) – giảng viên có thể hỏi bất kỳ phần nào trong buổi Q&A.
- Phần **phản tư cá nhân** (cuối notebook 03) do từng người tự viết.
