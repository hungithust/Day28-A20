---
artifact: 1 — Track & Big Ask + 2 — Tool Breakdown
bai-tap: Frame — nghe đúng đề rồi tách nhỏ
phase: Double Diamond vòng 1 · ◇ giãn (nghe rộng, chưa chốt)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 00-context.md · track card · prompts/01-breakdown.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 1 — Intake & Breakdown: nghe đúng đề, tách nhỏ

Mục tiêu: cả nhóm hiểu giống nhau "công cụ lớn stakeholder muốn", rồi tách nó thành 5–8 use case nhỏ làm được riêng. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1 — nghe rộng, tách rộng, chưa chọn.

Lý do làm bước này: hai cái bẫy chết người ở đây. Một, nhận đề literal ("làm con chatbot") rồi nhảy vào build — trong khi yêu cầu mơ hồ thường chỉ là triệu chứng. Hai, ôm cả công cụ lớn đi pitch "build cả platform" → trượt Gate 1 ngay. Tách nhỏ là động tác bắt buộc để từ "một ý tưởng to" sang "danh sách phần làm được".

Quy tắc: **nghe trước, tách trước, chưa chọn.** Bước này không được chốt Quick Win (việc đó ở file `2`).

## Bước 0 — Đọc track card + 00-context (2 phút)

Đọc track card được giao và `00-context.md` (mục 2 đã điền). Đừng lướt.

## Quy trình 12 phút

```text
2 phút  — Bước 0: đọc track card + context
4 phút  — Phần A: phát biểu lại Big Ask bằng lời nhóm
6 phút  — Phần B: tách 5–8 use case + check độc lập
```

---

## Phần A — Phát biểu lại Big Ask bằng lời nhóm

Đừng chép lại đề. Cả nhóm nói lại "công cụ lớn stakeholder muốn" bằng lời mình. Nếu 3 người nói 3 kiểu khác nhau → chưa hiểu giống nhau, bàn thêm.

Câu hỏi phụ (tự trả lời):

- Stakeholder nói họ muốn gì, và họ thực sự *cần* gì — có khác nhau không?
- "Tại sao bây giờ?" — ở quy mô ~500 người, cái gì đang đau khiến phải làm công cụ này lúc này?
- Ai là người dùng đầu tiên thật sự, không phải "cả khóa"?

### Trả lời

- **Big Ask, viết lại bằng lời nhóm (2–3 câu)**: Stakeholder cần một trợ lý AI tích hợp trong quá trình làm lab/bài tập, cung cấp gợi ý, debug và review chất lượng bài nháp dựa trên rubric để giúp học viên tránh bế tắc và sai sót, với điều kiện kiên quyết là bot không được phép giải bài hộ.
- **Tại sao bây giờ**: Với 500 học viên nhưng số lượng coach có hạn, sự quá tải trên kênh Discord khiến thời gian phản hồi bị kéo dài. Học viên làm bài kẹt lâu dễ bị nản, hoặc nộp bài thiếu ý trầm trọng do không ai nhắc trước.
- **Người dùng đầu tiên cụ thể**: Học viên tham gia làm lab thực hành và chuẩn bị nộp bài (như bài Pilot Plan).

## Phần B — Tách công cụ lớn thành 5–8 use case

Nhìn mục **Big Vision Modules** trong track card. Mỗi dòng = 1 use case làm được riêng, viết dạng *"AI làm X cho ai để họ Y"* — không phải tính năng mơ hồ. Cần 5–8 dòng (ít hơn 5 = chưa tách đủ; nhiều hơn 8 = đang liệt kê vụn).

| # | Use case (AI làm gì · cho ai · để họ làm được gì) | Người dùng | Làm được độc lập? |
|---|---|---|---|
| 1 | Tiền kiểm bài nộp theo Rubric (so sánh bài làm nháp với các tiêu chí chấm điểm để báo thiếu sót) | Học viên | Có |
| 2 | Trợ lý Debug/Code (phân tích lỗi kỹ thuật học viên gặp phải và gợi ý cách fix) | Học viên | Có |
| 3 | Hint bot gợi mở hướng giải quyết (đặt câu hỏi Socratic khi học viên tắc ý tưởng) | Học viên | Có |
| 4 | AI Support Log (ghi lại lịch sử chat với AI để minh bạch) | Coach / Instructor | Không - phụ thuộc 1,2,3 |
| 5 | Cảnh báo "Kẹt lab" (báo động khi học viên chat với bot quá lâu mà chưa giải quyết được vấn đề) | Coach | Không - phụ thuộc 2,3 |
| 6 | Gợi ý tài liệu học lại dựa trên lỗi sai thường gặp trong lúc làm bài | Học viên | Có |
| 7 | | | |
| 8 | | | |

Cần ít nhất **4 use case thật sự độc lập** (làm được mà không cần cái khác xong trước). Nếu nhiều cái phụ thuộc nhau → gộp hoặc viết lại cho tách bạch.

---

## Phát hiện ban đầu

## Phát hiện ban đầu

- Việc "không làm hộ bài" là ranh giới rất mong manh đối với tính năng Debug/Code và Hint bot.
- Tính năng Tiền kiểm (Review trước nộp) có vẻ an toàn và dễ kiểm soát rủi ro làm hộ nhất vì học viên phải có nội dung rồi AI mới đối chiếu rubric.

## Câu hỏi mở (mang sang bước chọn Quick Win)

- Dữ liệu rubric đưa cho bot có đủ chuẩn hóa để AI hiểu không?
- Nếu làm review thì review ở mức độ nào (chỉ check xem có làm không hay check cả độ sâu)?

---

## Tổng kiểm tra trước khi sang `2-quick-win.md`

| Hạng mục | Xong? |
|---|---|
| Cả nhóm phát biểu lại Big Ask giống nhau, không cần nhìn card | / |
| Có 5–8 use case dạng "AI làm X cho ai để Y" | / |
| Có ≥4 use case thật sự độc lập | / |
| Nhóm KHÔNG còn ý định pitch "build cả platform" | / |

Sau bước này, mở `2-quick-win.md` — chấm điểm chọn 1 lát cắt làm trước.

*Liên quan: handbook §A1+§A2 · `prompts/01-breakdown.md` · `00-context.md`*
