---
artifact: 5 — Solution Approach + 6 — Demo/Mockup/Flow (bản nộp phase Solution)
bai-tap: Solution — chốt cách làm + cho stakeholder nhìn thấy
phase: Double Diamond vòng 2 · ◆ siết (chốt 1 cách làm + 1 artifact trực quan)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-find-existing-solutions.md · 00-context.md · templates/demo-examples.md · prompts/05-demo-challenge.md
nop-cuoi: Có — bản nộp của phase Solution (Part B + C · A3 mục Solution Approach + Demo/Mockup/Flow)
---

# 2 — FINAL: Solution Approach + Demo/Mockup/Flow

Mục tiêu: chốt cách làm cho Quick Win (Build / Buy / Boost / Partner), nói rõ data & ai review cần có, và tạo 1 bản vẽ trực quan để stakeholder *nhìn* được. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 và là bản nộp của phase Solution.

Lý do làm bước này: hai cái bẫy. Một, "tự build" cho oai — trong khi 80–90% nhu cầu nội bộ chỉ cần Boost/Buy; tự build là quyết định khó rút lại nhất. Hai, chỉ nói bằng chữ — stakeholder không duyệt một đoạn văn, họ duyệt khi *nhìn thấy* flow. Không có bản vẽ → trượt Gate 4 dù lập luận tốt.

Quy tắc: **bản vẽ trực quan là BẮT BUỘC; demo chạy được chỉ là điểm cộng.** *Demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu.*

## Quy trình 12 phút

```text
4 phút  — Phần A: chốt Build/Buy/Boost/Partner (decision tree + ego check)
3 phút  — Phần B: data & ai review cần có
5 phút  — Phần C: vẽ 1 artifact trực quan + đánh dấu chỗ người review
```

---

## Phần A — Chốt cách làm

Đi decision tree, đừng chọn theo cảm giác:

```text
Bài này có phải LỢI THẾ CẠNH TRANH CỐT LÕI không?
 ├─ CÓ  → đội có AI engineer mạnh? CÓ → Build · KHÔNG → Boost
 └─ KHÔNG (chỉ là productivity layer) → có tool sẵn?
          CÓ → Buy · KHÔNG → Boost (model sẵn + data riêng)
```

Câu hỏi phụ:

- Nhóm chọn cách này vì *cần* hay vì *thích tự build*? Một câu thành thật.
- Hướng nào ở file `1` (đã tìm được người làm rồi) khớp với cách này — "đi từ 5 lên"?

### Trả lời

- **Cách làm chốt**: Boost (Sử dụng API LLM có sẵn kết hợp với bộ Prompt đặc chế cho Rubric).
- **Lý do CẦN (không phải thích), 2–3 câu**: Chúng ta chỉ cần so khớp ngôn ngữ tự nhiên (bài viết) với các tiêu chí (Rubric). Việc này API LLM như GPT-4o làm cực tốt ngay từ đầu mà không cần tốn thời gian train model riêng, rất phù hợp với constraint về budget nhỏ và pilot ngắn (6 tuần).
- **Vì sao KHÔNG "Build từ số 0"**: Xây dựng mô hình phân loại (classification model) riêng cần tối thiểu hàng ngàn bài nộp đã được chấm điểm làm data huấn luyện, điều mà khóa học không có. Hơn nữa, nó rất đắt đỏ và không thể linh hoạt nếu Rubric thay đổi.
- **Tool / API / vendor cần + ước lượng chi phí thô** (budget nhỏ, ưu tiên sẵn có): Dùng OpenAI API (GPT-4o hoặc gpt-4o-mini). Chi phí dự kiến: ~0.005$ cho một lần so khớp. Với 500 bài nộp x 3 lần kiểm tra/bài = 1500 lượt gọi API. Tổng chi phí chưa tới $10 cho toàn khóa. Cực kỳ rẻ.

## Phần B — Data & ai review (cách làm này cần gì để chạy được)

| Cần gì | Có sẵn trong AI20k? | Trong lab dùng (mẫu/giả định) | Privacy? |
|---|---|---|---|
| Data: Rubric các bài Lab | Có (từ hệ thống) | Prompt Rubric của Lab 28 | Không nhạy cảm |
| Data: Bài nộp của sinh viên | Có | 5 bài nộp mẫu giả định | Ẩn danh (Xóa tên thật) |

- **Output nào rủi ro cao** (sai gây hậu quả): LLM báo "thiếu" nhưng sinh viên đã viết (False negative) gây hoang mang, hoặc LLM báo "đủ" nhưng thực ra sinh viên viết rất hời hợt (False positive) khiến sinh viên bị trừ điểm oan sau này.
- **Ai review + bao nhiêu mẫu + pass/fail theo gì**: Học viên tự review kết quả (người duyệt cuối cùng trước khi quyết định có sửa bài không). Coach review ngẫu nhiên 10% kết quả LLM báo để tinh chỉnh (calibrate) prompt.
- **Có cần citation / nói "không biết" khi thiếu nguồn không**: Trả về trích dẫn "Vì sao báo thiếu?" bằng cách trích đoạn Rubric tương ứng.

## Phần C — Bản vẽ trực quan (BẮT BUỘC)

Chọn **1** dạng nhẹ nhất đủ rõ (xem `templates/demo-examples.md`): mockup 2–3 màn hình · user flow trước/sau · prompt flow · agent flow · 1 cặp input–output thật. Vẽ tay / ASCII / bảng đều được.

```mermaid
graph TD
    A[Học viên viết bài nháp] --> B(Gửi bài vào Bot Tiền Kiểm)
    B --> C{LLM Processing}
    C -. "System Prompt: Rubric" .-> C
    C --> D[Bot trả list Checklist thiếu]
    D --> E{Học viên xem xét}
    E -->|Đúng là thiếu| F[Học viên sửa bài]
    E -->|AI báo sai (Human Review)| G[Report lỗi + Bỏ qua]
    F --> A
    G --> H[Nộp bài chính thức lên LMS]
    
    style G fill:#ff9999,stroke:#333,stroke-width:2px
```

Chỗ con người review (output rủi ro cao) nằm ở: Bước Học viên xem xét kết quả của Bot (phần màu đỏ - Report lỗi) trước khi nộp chính thức. Mọi quyết định sửa bài đều nằm ở học viên.

Câu hỏi phụ — một người đóng vai stakeholder nhìn 20 giây: *hiểu user làm gì, nhận lại gì, không cần giải thích thêm không? Có chỗ nào "đẹp nhưng rỗng" không?*

---

## Tổng kiểm tra trước khi sang `../03-pilot-plan/`

| Hạng mục | Xong? |
|---|---|
| Cách làm có lý do CẦN, không phải "mặc định tự build" | / |
| Nói rõ data cần + ai review output rủi ro cao | / |
| Có ≥1 bản vẽ trực quan, người ngoài hiểu trong ~20 giây | / |
| Có đánh dấu chỗ con người review | / |

⚑ Coach kiểm tra ở Mốc 3: *"Stakeholder nhìn vào đâu để hiểu flow? Mockup/sketch/demo đâu?"* Chỉ nói bằng chữ = chưa qua.

Sau bước này, mở `../03-pilot-plan/1-pilot-plan.md`.

*Liên quan: handbook §A5+§A6 · `templates/demo-examples.md` · `prompts/05-demo-challenge.md`*
