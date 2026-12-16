# Setup cross-review

Đọc file này khi user gõ `/cross-review --setup`, hoặc khi chưa có file cấu hình. Mục tiêu: user chỉ cần
Enter một lần để nhận cấu hình đề xuất. Em tự kiểm tra, tự đề xuất, tự ghi file; không bắt user gõ giá trị.

## 1. Kiểm tra máy (không tốn token)

```bash
bash "<SKILL_DIR>/review.sh" --setup
```

Báo cáo gồm: config cũ (`cũ:`), dòng `OK` / `THIẾU` / `CHƯA_RÕ`, `INFO claude mặc định` (khi đang dùng thư mục Claude
riêng), `DÙNG_ĐƯỢC=`, rồi `ĐỀ_XUẤT:` (mỗi dòng một `KHOÁ=giá trị`) hoặc `DỪNG:`.

- `THIẾU` công cụ (`git`, `gh`, `jq`, `perl`, `timeout`) hoặc `gh chưa đăng nhập` → báo lệnh cài/đăng nhập
  (macOS: `brew install gh jq coreutils`, `gh auth login`), dừng, không ghi gì.
- `CHƯA_RÕ claude` → chưa kết luận được, KHÔNG bảo user đăng nhập ngay. Chạy lại bước này với môi trường sạch:
  `env -i HOME="$HOME" USER="$USER" PATH="$PATH" TERM=xterm bash "<SKILL_DIR>/review.sh" --setup`. Ra `OK` → môi trường
  phiên này làm CLI đọc sai: báo user đó là lỗi của skill, dừng, không ghi gì. Vẫn không `OK` → mới báo đăng nhập lại.
- `DỪNG:` (dưới 2 model dùng được) → báo lệnh đăng nhập cho từng model đang `THIẾU` (`codex login`; agy: mở
  `agy` để đăng nhập; Claude: `claude` rồi `/login`), dừng, không ghi gì. Đăng nhập xong gõ lại `/cross-review --setup`.

## 2. Hỏi đúng một lần

Dùng AskUserQuestion (không có tool đó thì hỏi bằng 1 câu với 3 lựa chọn như dưới). Một câu hỏi, header `Setup`:
"Dùng cấu hình này cho cross-review?". Gắn `preview` cho lựa chọn đầu, tóm tắt `ĐỀ_XUẤT` bằng lời thường:

```
Model: Claude + Codex  (Gemini tắt: agy chưa đăng nhập)
Claude: tài khoản <email trong dòng OK claude>
Effort: Claude medium · Codex medium · bước gộp low
Gemini: <GEMINI_MODEL>   ← chỉ khi có gemini
```

Lựa chọn, theo thứ tự:
1. `Dùng đề xuất (Recommended)`: ghi ngay `ĐỀ_XUẤT`.
2. `Đổi effort`: hỏi tiếp mục 3.
3. `Đổi model hoặc tài khoản Claude`: hỏi tiếp mục 4.

## 3. Đổi effort

Một lần AskUserQuestion, mỗi model đang dùng một câu (header là tên model). Mức hiện tại đứng đầu, kèm `(Recommended)`:
- Claude, Codex: `medium` (mặc định, cân bằng), `high` (kỹ hơn, chậm và tốn hơn), `xhigh` (PR lớn hoặc đụng
  tiền, quyền), `low` (PR nhỏ, cần nhanh).
- Gemini: effort nằm trong tên model. Chỉ hỏi khi dòng `agy: model có:` có từ 2 model cùng dòng trở lên; lựa chọn là
  các model đó (tối đa 4, model đang chọn đứng đầu). Ghi vào `GEMINI_MODEL`.

## 4. Đổi model hoặc tài khoản Claude

Một lần AskUserQuestion:
- Câu `Model`: "Review bằng những model nào?". Đầu tiên là toàn bộ `DÙNG_ĐƯỢC` (Recommended); có 3 model thì
  thêm 3 cặp. Model đang `THIẾU` không đưa vào lựa chọn; nhắc 1 dòng cách đăng nhập để bật lại.
- Câu `Tài khoản` (chỉ khi Claude được dùng): `Giữ <email hiện tại> (Recommended)`, `Tài khoản mặc định
  ~/.claude (<email trong dòng INFO>)` (chỉ khi có dòng INFO). User gõ thư mục khác qua "Other" → chạy lại
  `CLAUDE_HOME="<thư mục>" bash "<SKILL_DIR>/review.sh" --setup` để chắc đã đăng nhập, rồi dùng thư mục đó.
  Chọn tài khoản mặc định → bỏ `CLAUDE_HOME`; bỏ luôn `CLAUDE_EXPECT_EMAIL` nếu email khác.

## 5. Ghi cấu hình

Truyền mọi dòng `ĐỀ_XUẤT` (đã sửa theo lựa chọn), mỗi dòng một tham số trong ngoặc kép:

```bash
bash "<SKILL_DIR>/review.sh" --write-config "CROSS_REVIEW_MODELS=claude codex" "CLAUDE_EFFORT=medium" …
```

Script kiểm giá trị, cất file cũ thành `config.env.bak`, in file mới. Lỗi `LỖI:` → sửa tham số theo thông báo, chạy lại 1 lần.

Báo user 2–3 dòng: lần review tới chạy model nào với effort nào, file ở đâu, model nào đang tắt và cách bật lại
(đăng nhập rồi `/cross-review --setup`). Gọi từ `/cross-review --setup` thì dừng ở đây; gọi từ Bước 0 của
review thì chạy tiếp review.
