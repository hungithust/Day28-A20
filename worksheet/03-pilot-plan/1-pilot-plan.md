---
artifact: 7 — AI Pilot Plan core
bai-tap: Pilot Plan — cam kết hai chiều: xin – hứa – đo – dừng
phase: Double Diamond vòng 2 · ◇ giãn → ◆ siết (liệt kê hết rồi chốt gọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 02-solution/2-FINAL-solution.md · 00-context.md · prompts/06-pilot-plan-challenge.md
nop-cuoi: Không — file trung gian (bản nộp ở 2-FINAL-pitch.md)
---

# 1 — AI Pilot Plan core

Mục tiêu: viết phần kế hoạch xin pilot — scope, người, data, budget, timeline, metric, exit criteria, adoption, lời hứa, lời xin. Bước này giãn ra (liệt kê hết những thứ cần) rồi siết lại (chốt bản gọn đủ để stakeholder quyết).

Lý do làm bước này: đây là thứ stakeholder dùng để **quyết approve hay dừng**. AI Pilot Plan **không phải proposal xin tiền** — là *cam kết hai chiều*: nhóm xin nguồn lực, đổi lại hứa giao evidence + chấp nhận dừng nếu metric fail. Demo đẹp mà không nói được "xin gì, hứa gì, đo gì, dừng khi nào" → trượt Gate 5.

Quy tắc: **budget tách từng hạng mục, không gộp 1 cục; không có mục "miscellaneous".** Exit criteria phải có người có quyền thực thi, không chỉ trên giấy.

## Quy trình 10 phút

```text
6 phút  — Điền 10 mục core (kéo nguyên liệu từ 00 + 01-frame + 02-solution)
3 phút  — Phần exit criteria + adoption (chỗ nhóm hay bỏ quên)
1 phút  — Tự phản biện
```

---

## 10 mục core

Câu hỏi phụ (tự trả lời):

- Nếu tóm vấn đề không gọn trong 1 câu → nhóm chưa hiểu vấn đề.
- Exit criteria của nhóm có ai DÁM thực thi khi sếp vẫn thích pilot không?
- Adoption: ai dùng đầu tiên — không phải "cả khóa ~500 người"?

### Trả lời

1. **Tóm vấn đề** (1 câu, từ Problem Framing): Hệ thống AI đóng vai trò làm màng lọc QA, đối chiếu bài nháp với Rubric để cảnh báo thiếu sót, giảm tải 16 tiếng chấm lỗi lặt vặt mỗi tuần cho coach.
2. **Cách làm + lý do** (từ 02-solution, 1 câu): Dùng API LLM (GPT-4o) kết hợp Prompt Rubric vì đây là bài toán NLU thuần túy, có thể dùng ngay với chi phí cực rẻ (<$10) mà không cần train model.
3. **Scope pilot**: phục vụ ai · bao nhiêu người · bao lâu · mấy phase: Phục vụ 30 học viên (Track 3) và 2 Coach trong Lab 28, kéo dài 1 tuần, chạy duy nhất 1 phase thử nghiệm.
4. **Người**: nhóm làm · ai review output rủi ro cao · ai có quyền quyết approve/dừng: Nhóm Day28-2A202600240 thực hiện. Học viên tự soát lỗi, Coach soát ngẫu nhiên 10%. Quyền dừng: Instructor khóa học.
5. **Data**: dùng data gì (mẫu/giả định) · cơ chế privacy/citation: Bài nộp của sinh viên Track 3 Lab 28 (xóa thông tin định danh) + Rubric Lab 28. Citation bằng cách trích dẫn dòng rubric bị thiếu.
6. **Budget** (tách hạng mục): API/tool: $10 cho OpenAI API (ước tính dư dả cho 30 bài x 3 lần check) · thời gian người: 2 tiếng coach kiểm duyệt prompt, 1 tiếng review log hàng tuần · hạng mục ẩn (training, maintenance): 0 (thử nghiệm bằng giao diện Discord có sẵn).
7. **Timeline + cổng giữa phase**: Phase 1 (1 tuần) Khởi động -> Triển khai -> Cổng Review (Coach đánh giá độ chính xác của bot) -> Kết thúc.
8. **Metrics** (SMART + baseline + ngưỡng + ai đo):

| Metric | Đo bằng gì · ai đo | Baseline | Ngưỡng đạt |
|---|---|---|---|
| Thời gian coach bắt lỗi checklist lặt vặt | Khảo sát Coach trước/sau | 3-5 phút/bài | < 1 phút/bài |
| Tỷ lệ bài nộp thiếu phần cứng trong Rubric | Thống kê từ hệ thống (LMS) | 30-40% | < 10% |

   Leading indicator (biết kết quả sớm trong 1–2 tuần): Tỷ lệ phần trăm học viên track 3 có sử dụng bot (nhắn tin lên bot) trước khi ấn nút nộp bài chính thức. Nếu dưới 50% sử dụng, Tool này vô giá trị.

9. **Exit criteria** (định trước, ≥2 mức):

| Mức | Điều kiện | Hành động | Ai có quyền dừng |
|---|---|---|---|
| Cảnh báo | AI báo ảo giác (False Positive) > 10% | Coach tinh chỉnh lại System Prompt | Coach trưởng |
| Nghiêm trọng | AI "sáng tác" tiêu chí ngoài Rubric hoặc "làm hộ" bài học viên | Dừng toàn bộ pilot ngay lập tức | Instructor chính |

   *Liên hệ 2 Red Flag ở `00-context.md`: exit criteria có chặn được chúng không? Có, chặn ngay rủi ro làm hộ bài ở mức Nghiêm trọng.*

10. **Adoption** (tool không ai dùng = $0): ai dùng đầu tiên · workflow đổi ở đâu · ai train/support · nếu không ai dùng thì sao: 30 học viên Track 3 Lab 28 dùng đầu tiên. Workflow: Viết nháp -> Dán vào Discord bot Tiền kiểm -> Sửa -> Nộp LMS. Nhóm dự án sẽ post bài hướng dẫn (1 trang) lên Discord. Nếu không ai dùng thì tool dừng.

---

## Tự phản biện

- Budget thiếu hạng mục ẩn nào không?
- Exit criteria đủ mạnh để THẬT SỰ dừng, hay chỉ trên giấy?
- Giả định quan trọng nhất sai → plan gì?

---

## Tổng kiểm tra trước khi sang `2-FINAL-pitch.md`

| Hạng mục | Xong? |
|---|---|
| Tóm vấn đề trong 1 câu | / |
| Budget tách hạng mục, không "miscellaneous" | / |
| Metric có baseline + ngưỡng + ai đo | / |
| Exit criteria có người có quyền thực thi (≥2 mức) | / |
| Adoption: chỉ rõ ai dùng đầu tiên (không "cả khóa") | / |

⚑ Coach kiểm tra ở Mốc 4: *"Xin gì? Hứa gì? Đo gì? Dừng khi nào?"*

Sau bước này, mở `2-FINAL-pitch.md` — dồn tất cả thành 5-slide pitch + AI Support Log.

*Liên quan: handbook §A7+§A8 · `templates/ai-pilot-plan-core.md` · `prompts/06-pilot-plan-challenge.md`*
