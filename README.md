# rol-web-client — Realm of Legends web client

Client web chơi trên server Realm of Legends (`cs.realmoflegends.app:43705`)
từ trình duyệt, giảm tối đa asset 3D nặng. Viết lại từ đầu dựa trên phân tích
protocol của APK (không dùng code/binary của app).

## Trạng thái hiện tại (2026-11-29)

- **Protocol game: đã giải xong.** CS handshake live, GS hello live, crypto
  (XorFilter / Bux / Additive / SimpleModulus với key thật) round-trip pass,
  gói login `C3 F1 01` dựng được. Script probe login sẵn ở
  `feasibility/sm-deep/rol_gs_login_probe2.py` (chạy từ VPS).
- **Đường login (ticket → claim): đã giải xong mẫu link.** Xem
  `feasibility/signin-url/REPORT.md`. Ticket do client tự sinh (32 byte
  ngẫu nhiên → Base64URL 43 ký tự), không có tham số nào do server cấp trước.
- **Còn thiếu duy nhất: mật khẩu game** của tài khoản `wvgcatjfs2` — chỉ có
  khi claim ticket sau khi đăng nhập Google. Trang `index.html` làm đúng
  việc này, chạy hoàn toàn trên máy user.

## Trang login — `index.html`

Mở file này bằng trình duyệt trên máy bạn — cách dễ nhất là kéo thả
`index.html` vào Chrome, hoặc chạy lệnh sau trong thư mục này rồi mở
`http://localhost:8000/`:

```
npx --yes serve -l 8000
```

1. Trang tự sinh ticket (lưu `localStorage`, mỗi phiên 1 ticket mới).
2. Bấm **Mở đăng nhập Google** → đăng nhập Google trong cửa sổ mới.
3. Đăng nhập xong, đóng cửa sổ đó, bấm **Tôi đã đăng nhập xong — lấy mật khẩu**.
   Trang gọi `POST /api/auth/claim` và hiện tài khoản + mật khẩu game.
4. Nếu trình duyệt chặn gọi claim (CORS): copy ticket gửi cho Muse để
   claim từ VPS thay bạn.

Lưu ý an toàn:
- Mật khẩu game chỉ hiện trên trang của bạn — lưu lại ngay, đừng gửi lung tung.
- Ticket là credential tạm dùng 1 lần trong phiên — không chia sẻ, không log.
- Header `X-RoL-Edge` trong trang là hằng số public có sẵn trong APK
  (`assets/keys/edge.txt`), không phải bí mật của user.

## Còn chưa biết (chỉ test live mới rõ)

- Server có chấp nhận login game không-attestation hay không (blocker B1).
- Claim từ IP khác (VPS) có được chấp nhận không, hay phải cùng IP với
  trình duyệt đã login Google.
- Poll claim sớm có làm hỏng ticket không (trang này chỉ claim sau khi
  user báo đã login xong, như chính app làm).
