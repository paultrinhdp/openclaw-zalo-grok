# Trợ lý AI Grok trên Zalo cá nhân với OpenClaw

Hướng dẫn tiếng Việt: chạy [OpenClaw](https://github.com/openclaw/openclaw) (trợ lý AI tự host) với model **Grok** của xAI, trả lời tin nhắn trên **tài khoản Zalo cá nhân** của bạn.

> **English summary.** A Vietnamese step-by-step guide to running OpenClaw with xAI's Grok (`xai/grok-4.7`, signed in with X Premium / SuperGrok OAuth) on a personal Zalo account through the `zalouser` plugin. Tested end to end on 2026-12-06: Grok answered Vietnamese questions over Zalo in about 30 seconds. Includes a safe example config (allowlist only, groups off) and the gotchas found along the way.

![Grok trả lời bằng tiếng Việt qua Zalo](images/grok-tra-loi-tren-zalo.png)

*Chạy thật ngày 06/12/2026: nhắn từ một tài khoản Zalo khác, Grok trả lời bằng tiếng Việt qua tài khoản Zalo cá nhân đang chạy OpenClaw.*

---

## ⚠️ Đọc trước

- Plugin `zalouser` điều khiển **tài khoản Zalo cá nhân** qua thư viện không chính thức `zca-js`. Zalo **có thể khóa tài khoản**. Nên dùng một tài khoản Zalo phụ, không dùng tài khoản chính.
- Trợ lý trả lời **bằng chính tài khoản của bạn**. Người nhắn sẽ thấy tin trả lời như do bạn gửi. Chỉ cho phép những người bạn tin (allowlist), và tắt nhóm cho tới khi bạn chắc chắn.
- Nếu bạn cần bot chính thức cho doanh nghiệp, dùng kênh `zalo` (Zalo Bot API) của OpenClaw thay vì `zalouser`.

## Cần có

| Thứ | Ghi chú |
|---|---|
| Máy chạy Linux / macOS / WSL2 | Máy này giữ phiên Zalo và chạy Gateway |
| Node 24 | Trình cài đặt của OpenClaw tự lo |
| Tài khoản X Premium hoặc SuperGrok | Để đăng nhập Grok bằng OAuth, không cần API key. Hoặc dùng API key từ [console.x.ai](https://console.x.ai) |
| Một tài khoản Zalo phụ + app Zalo trên điện thoại | Để quét mã QR |

## 1. Cài OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Nếu chưa từng cài, chạy onboarding và chọn xAI OAuth ở bước model (hợp với VPS/SSH vì dùng mã thiết bị, không cần mở cổng localhost):

```bash
openclaw onboard --install-daemon --auth-choice xai-oauth
```

## 2. Đăng nhập Grok

Nếu đã có OpenClaw, chỉ cần đăng nhập xAI:

```bash
openclaw models auth login --provider xai --method oauth
openclaw models set xai/grok-4.7
```

Lệnh sẽ in một đường link và một mã. Mở link trên trình duyệt đã đăng nhập X / Grok, nhập mã và xác nhận. Lệnh này cần một terminal thật (TTY).

Dùng API key thay cho OAuth:

```bash
openclaw models auth login --provider xai --method api-key
```

## 3. Cài plugin Zalo cá nhân và quét QR

```bash
openclaw plugins install @openclaw/zalouser
openclaw channels login --channel zalouser
```

Mở app Zalo trên điện thoại của **tài khoản phụ**, quét mã QR. Mã hết hạn nhanh; hết hạn thì chạy lại lệnh.

## 4. Cấu hình an toàn

Lấy ID Zalo của người bạn muốn cho phép nhắn với trợ lý:

```bash
openclaw directory peers list --channel zalouser --query "tên người đó"
```

Rồi sửa `~/.openclaw/openclaw.json` theo mẫu [`openclaw.example.json5`](openclaw.example.json5):

```json5
{
  agents: { defaults: { model: { primary: "xai/grok-4.7" } } },
  channels: {
    zalouser: {
      enabled: true,
      dmPolicy: "allowlist",            // chỉ người trong allowFrom mới được trả lời
      allowFrom: ["<ID Zalo dạng số>"], // dùng ID số, không dùng tên
      groupPolicy: "disabled",          // tắt nhóm lúc đầu
    },
  },
}
```

Muốn để người lạ tự xin quyền thay vì allowlist cố định: `dmPolicy: "pairing"`, rồi duyệt bằng `openclaw pairing list zalouser` và `openclaw pairing approve zalouser <mã>`.

## 5. Chạy và thử

```bash
openclaw gateway
openclaw channels status --probe
```

Từ một tài khoản Zalo khác (có trong `allowFrom`), nhắn cho tài khoản phụ:

> Bạn là model nào? Trả lời ngắn bằng tiếng Việt.

Grok sẽ trả lời sau vài chục giây. Gõ `/new` để bắt đầu phiên chat mới.

## Những điều mình gặp khi chạy thật

1. **Tin bị bỏ qua vẫn bị đánh dấu "đã xem"** (đã sửa, đang chờ merge). Trước đây plugin gửi xác nhận "đã nhận / đã xem" cho *mọi* tin nhắn đến, kể cả tin từ người ngoài allowlist hay nhóm bị tắt. Chủ tài khoản mất dấu chưa đọc của chính mình. Mình đã gửi bản sửa: [openclaw/openclaw#213363](https://github.com/openclaw/openclaw/pull/213363). Sau bản sửa, chỉ tin mà trợ lý xử lý mới được đánh dấu đã xem.
2. **Zalo Web bên người gửi không đáng tin để kiểm tra "đã xem".** Zalo Web có lúc chỉ hiện "Đã nhận" dù điện thoại của chủ tài khoản đã hiện là đã đọc. Muốn kiểm tra, hãy nhìn trên điện thoại của tài khoản chạy OpenClaw.
3. **Log báo lỗi typing** `No saved Zalo session for profile "default"`: chỉ ảnh hưởng hiệu ứng "đang soạn tin", tin trả lời vẫn gửi bình thường.
4. **Trả lời mất 20–30 giây** với `grok-4.7` (model có suy luận). Bình thường, đừng nhắn dồn.
5. **Dùng ID số trong `allowFrom`.** Tên hiển thị trên Zalo có thể trùng hoặc đổi; mặc định OpenClaw bỏ qua tên khi kiểm tra quyền.
6. **Đăng nhập lại Zalo:** `openclaw channels logout --channel zalouser && openclaw channels login --channel zalouser`.

## Tài liệu gốc

- OpenClaw, kênh Zalo cá nhân: https://docs.openclaw.ai/channels/zalouser
- OpenClaw, nhà cung cấp xAI: https://docs.openclaw.ai/providers/xai

## Giấy phép

MIT. Tác giả: Paul (Phuong Trinh Dinh), [@paultrinhdp](https://x.com/paultrinhdp). Góp ý hoặc sửa lỗi: mở issue hoặc PR.
