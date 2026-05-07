# Rules / Rails / Ritual — EvalMate
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 07/05/2026
**Risk được chọn:** Risk 4 — Tech founder duy nhất = Single Point of Failure (Score 16, KILL ZONE cao nhất về tính khả thi mitigate ngay)

---

## R1 — RULES (1 trang Notion)

**AI & Operations Safety Rules — EvalMate v1**
*(Founder Thùy Dương viết trực tiếp, update qua Notion, đọc xong trong 2 phút)*

- **KHÔNG** để chỉ 1 người biết cách deploy lên Railway hoặc restart Streamlit app. Mọi thao tác critical phải có runbook viết sẵn trong Notion.
- **KHÔNG** gọi trực tiếp OpenAI/Anthropic SDK từ app logic. Toàn bộ phải đi qua LLMService class — để khi vendor thay đổi, switch trong 1 ngày không phải 2 tuần.
- **KHÔNG** lưu họ tên đầy đủ + lớp + điểm + ghi chú học sinh trong cùng 1 database record. Dùng hashed student ID. Comply Nghị định 13/2023/NĐ-CP.
- **DÙNG** Better Uptime (free) để monitor app 24/7. Nếu app down >5 phút → SMS alert đến cả 3 thành viên, không chỉ tech founder.
- **Vi phạm Rule 1 (chỉ 1 người biết deploy):** Founder nói chuyện 1-1 trong tuần đó. Đây là survival issue, không phải preference.
- **Update mechanism:** Notion page `evalmate/ops-rules` — founder update ngay khi có thay đổi stack. Không quarterly review.

---

## R2 — RAILS (Stack ≤ $500/tháng)

### Rail 1: LLMService Abstraction Layer
**Tool:** Code tự xây (Python class) — $0
- Tất cả API calls đi qua `LLMService.generate()` — không bao giờ `openai.chat.completions.create()` trực tiếp trong app code
- Config vendor qua env var: `LLM_PROVIDER=anthropic` hoặc `=openai` hoặc `=gemini`
- Switch toàn bộ vendor: đổi 1 env var + deploy → xong trong 30 phút
- **Cost:** $0 | **Setup:** 1 ngày

### Rail 2: Auto-deploy từ GitHub → Railway
**Tool:** Railway GitHub integration (built-in) — $0
- Push lên `main` branch → Railway tự deploy, không cần SSH thủ công
- Bất kỳ ai trong team biết dùng GitHub đều có thể trigger deploy khẩn cấp
- Rollback: 1 click trong Railway dashboard về commit trước
- **Cost:** $0 | **Setup:** 30 phút

### Rail 3: Uptime Monitoring + SMS Alert
**Tool:** Better Uptime free tier — $0
- Monitor Railway app URL mỗi 3 phút
- App down >5 phút → SMS đến cả 3 số điện thoại team
- Không phụ thuộc tech founder phát hiện sự cố
- **Cost:** $0 | **Setup:** 15 phút

### Rail 4: Student Data Encryption
**Tool:** Python `cryptography` library (SQLAlchemy column-level) — $0
- Encrypt tên, ghi chú học sinh trước khi insert vào SQL Server
- Decrypt chỉ ở tầng application khi export
- Comply Nghị định 13/2023 → giảm regulatory risk từ KILL ZONE xuống Watch
- **Cost:** $0 | **Setup:** 2 ngày

### Rail 5: GV Review Gate trước Export
**Tool:** Streamlit UI logic — $0
- AI output không thể export nếu chưa có checkbox confirmation của GV
- Log: `reviewer_id + timestamp + session_id` vào database
- Legal paper trail: chứng minh GV đã review → liability shift
- **Cost:** $0 | **Setup:** 1 ngày

**Tổng Rails: $0/tháng** ✅ (toàn bộ là code changes, không phải SaaS mới)

---

## R3 — RITUAL (Hành vi hàng tuần)

### Ritual 1: Monday Morning Survival Check — 15 phút
**Ai:** Cả 3 founder
**Khi nào:** Thứ Hai, 8:30–8:45

**3 câu hỏi bắt buộc:**
1. Better Uptime tuần trước có alert nào không? Nếu có → root cause là gì?
2. Chi phí API tuần trước là bao nhiêu? Cost/nhận xét có vượt 1.000 VND không?
3. Có user nào stuck ở bước nào trong funnel (PostHog data) không?

**Rule:** Nếu bất kỳ câu nào đáng lo → không add feature mới tuần đó, fix trước.

### Ritual 2: Gọi 1 giáo viên/tuần — 15 phút
**Ai:** Founder Thùy Dương
**Khi nào:** Thứ Sáu, bất kỳ giờ nào thuận tiện cho GV

**1 câu hỏi duy nhất cần hỏi:**
> *"Sau khi AI sinh nhận xét, chị có phải sửa nhiều không? Phần nào chị thấy chưa đúng văn phong hoặc chưa đúng với học sinh của mình?"*

*(Gọi điện trực tiếp — không Google Form, không khảo sát. Giọng founder = trust signal.)*

