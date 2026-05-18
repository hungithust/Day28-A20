---
artifact: 3 — Quick Win Selection
bai-tap: Frame — chọn lát cắt làm trước
phase: Double Diamond vòng 1 · ◆ siết (hội tụ về 1 lựa chọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-intake-breakdown.md · prompts/02-quick-win-challenge.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 2 — Quick Win: chọn lát cắt làm trước

Mục tiêu: từ 5–8 use case ở file `1`, chấm điểm nhanh và chốt **1 Quick Win** để pilot đầu tiên — kèm lý do chọn và lý do *không* chọn các phần khác. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1.

Lý do làm bước này: đây là quyết định quan trọng nhất của phase Frame. Quick Win **không phải** phần dễ nhất hay nghe hay nhất — là phần *chứng minh được giá trị nhanh và có người ủng hộ*. Chọn sai → pilot fail → mất uy tín → khó xin pilot tiếp. Nhóm phải chọn được *và bảo vệ được bằng lý do*, không bằng cảm tính.

Quy tắc: **điểm số chỉ là gợi ý, không phải đáp án.** Đừng để con số quyết thay nhóm — nó chỉ giúp so sánh.

## Bước 0 — Lấy 4–6 use case mạnh nhất từ file `1` (1 phút)

## Quy trình 10 phút

```text
1 phút  — Bước 0: chọn 4–6 ứng viên
5 phút  — Phần A: chấm điểm 4 trục
3 phút  — Phần B: 1 lý do nên / 1 lý do không cho top 2
1 phút  — Phần C: chốt + ai ủng hộ + cái KHÔNG chọn
```

---

## Phần A — Chấm điểm 4 trục (1–5 mỗi trục)

Câu hỏi phụ (tự trả lời):

- "Risk" ở đây là *sai thì mất gì* — chọn đúng việc chính của user (task centrality) thì sai cũng đỡ đau; chọn việc lớn nhất thì sai rất đắt. Use case nào risk thấp thật?
- Use case nào có sẵn data + có người trong AI20k thật sự muốn dùng?

| Use case | Impact | Feasibility | Evidence nhanh | Risk (cao = an toàn) | Tổng |
|---|:--:|:--:|:--:|:--:|:--:|
| Tiền kiểm bài nộp theo Rubric | 4 | 5 | 5 | 4 | 18 |
| Trợ lý Debug/Code | 4 | 4 | 4 | 3 | 15 |
| Hint bot gợi mở hướng giải quyết | 5 | 3 | 3 | 3 | 14 |
| Gợi ý tài liệu học lại dựa trên lỗi sai | 3 | 4 | 2 | 4 | 13 |

(Thang điểm chi tiết: `templates/quick-win-scoring.md`.)

## Phần B — 1 lý do nên / 1 lý do không, cho top 2

**Ứng viên A — Tiền kiểm bài nộp theo Rubric**

```text
Nên chọn vì: Dễ thực hiện nhất vì đã có sẵn text (bài nộp nháp của sinh viên) và text (rubric), chỉ so khớp 2 văn bản. Rủi ro sinh viên ỷ lại thấp nhất vì sinh viên đã phải viết bài nháp thì AI mới có cái để check. Evidence (ví dụ sinh viên sửa bài ngay sau khi được báo thiếu) thu thập được rất nhanh trong chính lab 28.
Không nên vì: Dễ bị sinh viên tận dụng để chỉ đáp ứng mức "tối thiểu" của rubric (tính đối phó).
```

**Ứng viên B — Trợ lý Debug/Code**

```text
Nên chọn vì: Đánh trực tiếp vào nỗi đau lớn nhất của việc code là kẹt lỗi không biết hỏi ai, ảnh hưởng trực tiếp đến kết quả lab.
Không nên vì: Ranh giới giữa "gợi ý debug" và "sửa hộ code" trên các mô hình LLM hiện tại là rất mong manh, khó đảm bảo AI tuân thủ luật "không làm hộ bài" nếu prompt không cực tốt.
```

## Phần C — Chốt Quick Win

- **Quick Win nhóm chọn**: Tiền kiểm bài nộp theo Rubric
- **Vì sao chọn cái này trước** (2–4 câu, bám điểm + impact + evidence nhanh): Có tính khả thi cao nhất (chỉ cần prompt đưa rubric và bài nộp), và chứng minh giá trị được ngay lập tức ở lần nộp bài đầu tiên. Tính rủi ro rất thấp vì nó đóng vai trò "cảnh báo checklist" chứ không "làm hộ".
- **Ai trong AI20k sẽ ủng hộ pilot này** (và vì sao họ care — "có người ủng hộ" thường quan trọng hơn "impact cao"): Coach (bớt phải tốn thời gian trừ điểm cho những lỗi sơ đẳng như "quên chèn link", "quên ghi nguồn" để tập trung feedback tư duy) và Học viên (hỗ trợ soát lỗi trước để tránh mất điểm lãng xẹt).
- **Nhóm KHÔNG chọn gì + vì sao** (≥2 use case bị loại): 1. Trợ lý Debug/Code (Rủi ro làm hộ bài quá lớn, khó kiểm soát).  2. Hint bot gợi mở (Rất khó để định lượng và chứng minh "sự gợi mở" giúp ích trong pilot ngắn, cần lượng prompt tinh chỉnh khổng lồ để bot thành thạo đặt câu hỏi Socratic).

---

## Phát hiện ban đầu

- Việc giới hạn chức năng lại ở mức "Tiền kiểm checklist" giảm hẳn kỳ vọng về một AI quá thông minh, biến AI thành một công cụ kiểm định chất lượng (QA) rẻ tiền và hiệu quả.

## Câu hỏi mở (mang sang Problem Framing)

- Nếu học viên đưa toàn rác vào bài nộp, AI tiền kiểm báo đủ checklist thì sao? Cần phải làm rõ baseline hiện tại.

---

## Tổng kiểm tra trước khi sang `3-FINAL-problem-framing.md`

| Hạng mục | Xong? |
|---|---|
| Có bảng chấm 4 trục cho ≥4 use case | / |
| Chốt 1 Quick Win, lý do bám số/impact (không "nghe hay") | / |
| Nêu rõ ai ủng hộ pilot này | / |
| Ghi rõ ≥2 phần KHÔNG chọn + lý do | / |

⚑ Đây là phần coach kiểm tra ở Mốc 1: *"Vì sao không làm full tool? Vì sao chọn lát cắt này trước?"*

Sau bước này, mở `3-FINAL-problem-framing.md` — đóng khung vấn đề thật (bản nộp của phase Frame).

*Liên quan: handbook §A3 · `templates/quick-win-scoring.md` · `prompts/02-quick-win-challenge.md`*
