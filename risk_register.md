# Risk Register — EvalMate (Workshop 2 — Thủ công)
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 07/05/2026
**Burn rate:** 61M VND/tháng | **Runway:** 24 tháng | **Break-even:** 305 users | **Team:** 3 người

---

## Risk 1 — Vendor: OpenAI/Anthropic tăng giá hoặc đổi ToS

**Type:** Vendor Risk

**If** OpenAI hoặc Anthropic tăng giá API hơn 40% hoặc cập nhật ToS hạn chế xử lý dữ liệu học sinh (như Replika bị cấm sexual content qua OpenAI),
**Then** COGS/nhận xét tăng vượt mức ARPU 200K VND có thể chịu được; hoặc phải rebuild toàn bộ prompt pipeline để comply ToS mới trong khi vẫn phải maintain service cho paying users,
**Leading to** mất 3–5 tháng runway do buộc tăng giá gấp (churn paying users) hoặc dừng hoạt động tạm thời để migrate vendor.

| Chỉ số | Giá trị |
|--------|---------|
| Likelihood | 3/5 |
| Impact | 5/5 |
| **Score** | **15 — 🔴 KILL ZONE** |

**Mitigation:**
1. Tuần này: Abstract toàn bộ API calls vào `LLMService` class — switch vendor chỉ cần đổi 1 env var. Test Gemini Flash làm fallback. ($0, 1 ngày)
2. Setup cost alert: nếu chi phí/nhận xét vượt 1.000 VND → tạm dừng free trial ngay, không chờ cuối tháng. ($0)
3. Apply OpenAI educational pricing hoặc startup credits ngay tuần này. ($0 để apply, tiết kiệm ~20% cost)

---

## Risk 2 — Customer-facing: AI sinh nhận xét sai, giáo viên không review và nộp thẳng

**Type:** Customer-facing Risk

**If** GPT-4o sinh nhận xét có từ ngữ tiêu cực, sai mức đánh giá theo Thông tư 27, hoặc sai lệch thông tin học sinh — và giáo viên export thẳng không review (bởi vì tin tưởng AI hoặc bận) rồi nộp lên BGH trường,
**Then** phụ huynh hoặc BGH phản ánh, giáo viên bị khiển trách và quy trách nhiệm cho EvalMate; screenshot lan truyền trong group Zalo/Facebook giáo viên tiểu học VN (150K+ thành viên),
**Leading to** mất 6–8 tháng runway: pipeline sales đóng băng hoàn toàn trong thị trường giáo dục chạy bằng word-of-mouth + tiềm ẩn rủi ro kiện tụng (Air Canada precedent áp dụng).

| Chỉ số | Giá trị |
|--------|---------|
| Likelihood | 4/5 |
| Impact | 5/5 |
| **Score** | **20 — 🔴 KILL ZONE** |

**Mitigation:**
1. Code "GV Review Gate": AI output không thể export nếu chưa tick checkbox xác nhận. Log reviewer_id + timestamp → legal paper trail. ($0, 1 ngày code)
2. Thêm disclaimer rõ trên mọi nhận xét được gen: *"Bản nháp AI — Giáo viên đã xem xét và chịu trách nhiệm nội dung."* ($0)
3. Content filter sau generation: block output chứa tên học sinh + từ ngữ tiêu cực mạnh không có hedging. ($0, pure regex)

---

## Risk 3 — Founder-bandwidth: Tech founder duy nhất không available đúng peak season

**Type:** Founder-bandwidth Risk

**If** Tech founder (người duy nhất biết deploy Railway, debug SQL Server, fix Streamlit) ốm hoặc không liên lạc được trong 2+ tuần đúng tháng 12 hoặc tháng 5 — hai đỉnh cao nhất của mùa nộp học bạ,
**Then** bug không được fix, giáo viên không export được file đúng deadline trường, cả cohort trường đó churn đồng loạt và không gia hạn kỳ tiếp,
**Leading to** mất 2–3 tháng runway: cohort tháng 12 là cohort lớn nhất năm, mất cohort này = phải đợi đến tháng 5 năm sau mới có cơ hội recover.

| Chỉ số | Giá trị |
|--------|---------|
| Likelihood | 4/5 |
| Impact | 4/5 |
| **Score** | **16 — 🔴 KILL ZONE** |

**Mitigation:**
1. Viết Notion runbook ngay tuần này: deploy steps, SQL Server backup, OpenAI key rotation, Streamlit restart — ai cũng follow được mà không cần hỏi tech founder. ($0, 1 buổi chiều)
2. Setup auto-deploy Railway từ GitHub main. Không cần SSH thủ công. Cross-train 1 founder non-tech về monitoring + who to call. ($0, 2 tiếng)
3. Better Uptime free tier: alert SMS đến cả 3 số điện thoại khi app down >5 phút. Không phụ thuộc tech founder phát hiện. ($0)

---

## Ma Trận 2×2

```
Impact (tháng runway)
     ^
HIGH |            Risk 2 🔴     Risk 1 🔴
(4-5)|            Score 20       Score 15
     |
MED  |                           Risk 3 🔴
(2-3)|                           Score 16
     |
LOW  |
(<2) |
     +------------------------------------>
          LOW (1-2)         HIGH (3-4+)
                  Likelihood
```

**Tất cả 3 risks đều ở KILL ZONE → cả 3 phải mitigate trong tuần này, không ưu tiên từng cái.**

Input KILL ZONE priority cho Block 3 (Incident Playbook): **Risk 2 — AI hallucination** vì đây là risk duy nhất có thể xảy ra bất kỳ lúc nào, không cần đợi peak season.

