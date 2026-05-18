---
artifact: 5 — Solution Approach (phần khám phá)
bai-tap: Solution — tìm lời giải đã có sẵn trước khi tự xây
phase: Double Diamond vòng 2 · ◇ giãn (mở hết lựa chọn, chưa chốt)
time: ~8 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 01-frame/3-FINAL-problem-framing.md · 00-context.md · prompts/04-find-solutions.md
nop-cuoi: Không — file trung gian (bản chốt ở 2-FINAL-solution.md)
---

# 1 — Find existing solutions (đừng xây lại từ số 0)

Mục tiêu: trước khi quyết Build / Buy / Boost / Partner, nhóm phải biết bài này đã có ai giải ở chỗ khác chưa, và họ giải bằng cách nào. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 — mở hết các lời giải đang tồn tại, chưa chốt cái nào.

Lý do làm bước này: đây là chỗ nhiều nhóm hỏng mà không biết. Hỏng vì nhảy thẳng vào "tự build" cho oai, trong khi 80–90% nhu cầu nội bộ chỉ cần Boost hoặc Buy. Hỏng vì không hỏi "ai làm rồi" nên đi lại từ số 0. Gần như bài nào cũng đã có người giải ở một ngành khác — không thấy thì phí cả pilot.

Quy tắc: **không có nguồn = giả định.** Mỗi cái AI/web nói ra, hỏi lại "lấy ở đâu?". Không chỉ được nguồn thì đánh dấu 🧮 (giả định để giảng), đừng xài như fact.

## Bước 0 — Bài này thực ra là dạng bài gì? (2 phút)

Bỏ context AI20k sang một bên. Mô tả Quick Win của nhóm như một bài toán chung — không có chữ "học viên / coach / Discord". Vài ví dụ cho dễ hình dung:

- "câu hỏi của user → câu trả lời kèm nguồn" → đây là bài Q&A có citation
- "một đống văn bản lộn xộn → data có cấu trúc" → bài extraction
- "bài nộp → nhận xét theo rubric" → bài rubric grading

Dạng bài (the pattern) đó gần như chắc chắn đã có người làm ở ngành khác. Tìm ra dạng bài → tìm ra người đã giải nó.

- **Quick Win của nhóm, viết lại thành 1 dạng bài chung (không có chữ domain)**: Xác thực văn bản dựa trên một tập luật/checklist định trước (Text validation against predefined rules).
- **Input → output thực chất là gì**: Văn bản đầu vào (Bài làm) + Tập luật (Rubric) → Danh sách các luật chưa được thỏa mãn (Checklist missing).
- **Ràng buộc không bỏ được (lấy từ `00-context.md`)**: Chỉ mang tính chất Formative (cảnh báo, không chấm điểm thật), kinh phí thấp (không tự train model), cần con người (học viên) tự quyết định có sửa hay không.

## Quy trình 8 phút

```text
2 phút  — Bước 0: gọi tên dạng bài
4 phút  — Phần A: deep research 4 tầng "ai giải dạng bài này rồi"
2 phút  — Phần B: rút về 2–3 hướng khả thi, đánh dấu nguồn
```

---

## Phần A — Deep research: ai giải dạng bài này rồi, giải sao?

Không phải gõ 1 câu vào AI rồi chép. Chạy 4 tầng, **tầng sau lấy kết quả tầng trước làm input**. Khung câu lệnh ở `prompts/04-find-solutions.md`.

Câu hỏi phụ (tự trả lời — viết ra cái nhóm *tìm thấy*, không phải cái nhóm *đoán*):

- Dạng bài này giống bài nào ở một ngành hoàn toàn khác?
- Hướng nào AI gợi ý mà nhóm **không kiểm được nguồn** — vậy có nên tin không?
- Một ca thất bại của người đi trước dạy nhóm tránh đúng điều gì?
- Nhóm "đi từ mức mấy" — kế thừa được gì để khỏi bắt đầu từ 0?

### Trả lời — điền theo 4 tầng

| Tầng | Hỏi AI/web câu gì | Tìm được gì | Nguồn / 🧮 nếu là giả định |
|---|---|---|---|
| 1 · Map | "Dạng bài Text validation against predefined rules thường giải bằng những hướng nào?" | Rule-based keyword matching, Text Classification, Zero-shot/Few-shot LLM Prompting, Automated Essay Scoring (AES). | Bài báo NLP |
| 2 · Tiền lệ | "Đội nào đã làm check checklist văn bản ở quy mô tương tự?" | Hệ thống ATS (Applicant Tracking System) dùng LLM để soi CV xem có khớp Job Description không. Gradescope có AI-assisted grading nhưng cần học máy trên tập data lớn. | Thực tế HR tech |
| 3 · Phản chứng | "Ca nào làm chấm tự động thất bại?" | Scandals chấm thi tự động (vd A-Level IB) khi bot cố gắng chấm "độ sâu tư duy" hoặc thiên vị văn phong thay vì check sự hiện diện của nội dung. | Báo chí giáo dục |
| 4 · Thu hẹp | "Với ràng buộc budget nhỏ, formative, cần nhanh, hướng nào khả thi?" | Sử dụng Few-shot LLM Prompting (Boost): Đưa Rubric vào System Prompt và chỉ yêu cầu AI check "Presence" (có hay không) thay vì "Quality" (hay dở). | Kinh nghiệm AI |

---

## Phần B — Rút về 2–3 hướng khả thi

Câu hỏi phụ:

- Hướng nào *kế thừa được nhiều nhất* từ người đã làm?
- Hướng nào nghe hay nhưng nhóm **không có nguồn** để tin?

### Trả lời

| Hướng giải khả thi | Ai làm rồi (gần bài mình nhất) | Nguồn / 🧮 | Hợp ràng buộc `00-context`? |
|---|---|---|---|
| Few-shot LLM Prompting (Dùng API LLM có sẵn) | Hệ thống ATS lọc CV (match CV với JD) | Thực tế | Có vì chi phí cực rẻ, dễ cài đặt |
| Rule-based keyword matching | Code linter cơ bản | Thực tế | Có, nhưng dễ lọt lưới nếu đổi từ ngữ |
| Train model phân loại riêng | Gradescope | Nghiên cứu | Không vì tốn budget và data lớn |

**"Đi từ 5 lên" — nhóm kế thừa cụ thể cái gì** (1–2 câu):

```text
Chúng ta sẽ kế thừa cách làm của hệ thống ATS lọc CV bằng LLM: coi Rubric như là Job Description và Bài nộp như là CV, yêu cầu LLM (Boost bằng OpenAI API) trả về danh sách các "yêu cầu công việc" (tiêu chí rubric) bị thiếu.
```

---

## Phát hiện ban đầu

Ghi nhanh 2–3 cái đáng chú ý nhất (chưa phải quyết định — quyết định ở file FINAL):

- Dùng LLM API (Boost) là cách khả thi nhất, rẻ và nhanh.
- Chỉ nên prompt LLM tìm "sự hiện diện" (vd: "Có đề cập budget không?") thay vì "chất lượng" (vd: "Budget có hợp lý không?") để tránh hallucination.
- Có thể dùng định dạng JSON output để dễ dàng hiển thị lên giao diện UI cho học viên.

## Câu hỏi mở (mang sang bước chốt)

- Ai sẽ là người viết và test Few-shot prompt cho chuẩn?
- Làm sao để giao diện thân thiện với học viên, không làm họ hoang mang khi AI báo sai?

---

## Tổng kiểm tra trước khi sang `2-FINAL-solution.md`

| Hạng mục | Xong? |
|---|---|
| Gọi được dạng bài trong 1 câu, không còn chữ domain | / |
| Đủ 4 tầng deep research, tầng nào cũng có kết quả | / |
| Mỗi kết quả có nguồn, hoặc đánh dấu 🧮 nếu là giả định | / |
| Rút về 2–3 hướng + nói được "đi từ 5 lên" cái gì | / |

Hàng nào chưa xong → quay lại Phần A, đừng sang bước chốt vội.

Sau bước này, mở `2-FINAL-solution.md` — chốt Build/Buy/Boost/Partner + data & ai review + bản vẽ trực quan (đây là bản nộp của phase này).

*Liên quan: handbook §A5 · `prompts/04-find-solutions.md` · `00-context.md`*
