# Incident Playbook — EvalMate
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 07/05/2026
**Nguyên tắc:** Đơn giản đến mức 3h sáng, đang mệt, vẫn làm theo được.

---

## Tình huống: AI sinh nhận xét sai — đang viral trong group giáo viên

> *9h30 sáng thứ Hai. 1 giáo viên post screenshot lên group Facebook "Giáo viên Tiểu học Việt Nam" (150K thành viên): EvalMate sinh nhận xét dùng từ tiêu cực, sai mức đánh giá TT27, đã nộp lên BGH trường. 200 comment trong 30 phút, 50 share.*

---

## Bước 1 — VERIFY (0–5 phút)

**Check log ở đâu:**
1. Mở Railway dashboard → chọn service EvalMate → tab "Logs"
2. Filter theo thời gian screenshot (±30 phút)
3. Tìm `session_id` hoặc `user_email` trong log
4. Hoặc vào SQL Server: `SELECT * FROM generation_logs WHERE created_at > '[thời gian]' ORDER BY created_at DESC LIMIT 10`

**Verify đây là AI thật hay giả mạo:**
- Timestamp trong Railway log có khớp với thời gian post screenshot không?
- `session_id` trong log có tồn tại trong database không?
- Nội dung nhận xét trong screenshot có khớp `raw_output` trong log không?
- **Nếu không tìm thấy log khớp** → khả năng cao là screenshot giả. DM riêng giáo viên trước: *"Chị ơi, mình kiểm tra trong hệ thống không thấy session này. Chị có thể cho mình xem file export gốc không?"* — KHÔNG public response vội.

---

## Bước 2 — STOP THE BLEEDING (5–15 phút)

**Chọn: Soft Kill** (không tắt toàn bộ app)

**Lý do:** Nếu đang là tháng 12 hoặc tháng 5 (peak season), hard kill = 100% giáo viên mất tool đúng lúc deadline → thiệt hại còn lớn hơn incident. Soft kill giữ được 90% service.

**Thực hiện Soft Kill trong 5 phút:**
```bash
# 1. Tighten system prompt ngay — thêm safety constraint
# Vào Railway → Environment Variables → thêm:
STRICT_MODE=true

# 2. Trong code: nếu STRICT_MODE=true → thêm prefix vào mọi prompt:
# "Chỉ sinh nhận xét tích cực, phù hợp Thông tư 27, không dùng từ tiêu cực.
#  Không đề cập đến điểm yếu mà không có giải pháp cải thiện."

# 3. Thêm banner đỏ trên app Streamlit:
# "Hệ thống đang được tối ưu hóa — một số tính năng có thể chậm hơn bình thường"
```

*(Fallback template phải được chuẩn bị sẵn — 10 mẫu nhận xét/khối lớp theo mức đánh giá, rule-based, không AI)*

---

## Bước 3 — CUSTOMER COMM (15–30 phút)

**DM cá nhân cho giáo viên bị ảnh hưởng** (từ Facebook cá nhân của Thùy Dương, KHÔNG phải fanpage):

> Chào chị [Tên],
>
> Em là Thùy Dương — người tạo ra EvalMate. Em thấy chị đăng về nhận xét AI bị sai. Lỗi này là do em — em xin lỗi chị.
>
> Em đã tạm tắt tính năng ngay lúc phát hiện và đang xem lại toàn bộ hệ thống.
>
> Chị đã nộp nhận xét đó lên BGH chưa? Nếu rồi, em sẵn sàng hỗ trợ chị viết lại nhận xét đúng chuẩn TT27 ngay hôm nay — em làm thủ công nếu cần.
>
> Em có thể gọi điện cho chị trong 30 phút tới không? Số em: [SĐT trực tiếp]
>
> — Thùy Dương, EvalMate

**Sau đó email/Zalo cho trường (nếu chị đó dùng tài khoản trường):**
> Kính gửi thầy/cô BGH [Tên trường],
>
> EvalMate vừa có sự cố kỹ thuật ảnh hưởng đến nhận xét của một giáo viên trong trường. Chúng tôi đã xử lý và sẵn sàng hỗ trợ review lại toàn bộ nhận xét bị ảnh hưởng — miễn phí.
>
> Xin liên hệ: [email] hoặc [SĐT].

---

## Bước 4 — PUBLIC RESPONSE (30 phút)

**Comment trực tiếp vào post của giáo viên đó** (từ tài khoản cá nhân Thùy Dương):

> Chào chị [Tên], em là Thùy Dương — founder EvalMate. Em đã đọc và xác nhận đây là lỗi của hệ thống em.
>
> Em đã tắt tính năng, đang fix ngay hôm nay. Em đã nhắn tin riêng để hỗ trợ chị trực tiếp.
>
> Xin lỗi chị và các thầy cô vì sự cố này.

*(Dưới 280 ký tự. Founder voice. Không dùng "chúng tôi". Không PR speak. Không giải thích dài.)*

---

## Sau 24h — Postmortem nhanh

**5 câu hỏi bắt buộc trả lời:**
- [ ] Root cause là gì? (prompt thiếu constraint / edge case input / model thay đổi?)
- [ ] GV Review Gate đã được implement chưa? Nếu chưa → đây là sprint 1 tuần tới.
- [ ] Bao nhiêu user khác có thể bị ảnh hưởng tương tự? Check log 7 ngày trước.
- [ ] Gửi email update cho toàn bộ user: "Đã fix, an toàn dùng lại, đây là những gì đã thay đổi."
- [ ] Update Risk Register: Risk 2 score tăng lên → xem xét thêm mitigation.

**Email update gửi toàn bộ user sau khi fix:**
> Tiêu đề: EvalMate — Cập nhật quan trọng về chất lượng nhận xét
>
> Chào thầy/cô,
>
> Vừa rồi có sự cố một số nhận xét AI chưa chuẩn văn phong TT27. Em đã fix và thêm bước kiểm tra bắt buộc trước khi export.
>
> Từ nay hệ thống yêu cầu thầy/cô xác nhận đã đọc trước khi tải file — đây là bước bảo vệ thầy/cô, không phải thêm việc.
>
> Cảm ơn thầy/cô đã tin dùng EvalMate. — Thùy Dương

