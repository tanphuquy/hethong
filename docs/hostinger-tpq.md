# Chạy Javis của TPQ trên Hostinger (Docker Manager)

File dùng: `docker-compose.hostinger.tpq.yml` ở gốc repo.

Repo `tanphuquy/hethong` để riêng tư, nên Hostinger **không** tải được file qua link
`raw.githubusercontent.com`. Cách làm là dán nội dung file vào ô YAML.

## Image lấy từ đâu

- Mỗi lần có commit mới trên `main`, workflow **TPQ image** build image từ code của repo này và đẩy lên
  `ghcr.io/tanphuquy/hethong` (riêng tư). Workflow này gọi `docker-publish.yml`.
- File compose kéo `ghcr.io/tanphuquy/hethong:latest`, không phải image của dự án gốc
  (`git.javisos.com/javis-os`). Watchtower (nút "Cập nhật" trong app, hoặc `JAVIS_AUTO_UPDATE=true`) kéo bản mới
  nhất của TPQ.
- Biến `JAVIS_OWN_IMAGE` trong file compose báo cho app biết đây là image riêng, để app không gợi ý "chuyển về image
  chính thức".

## Cài lần đầu

### 1. Tạo token đọc GHCR (trên GitHub)

GitHub, Settings, Developer settings, **Personal access tokens (classic)**, Generate new token:

- Quyền: chỉ chọn `read:packages`.
- Đặt hạn dùng và ghi lại ngày hết hạn. Token hết hạn thì VPS không kéo được bản mới.

Fine-grained token chưa dùng được cho GHCR, nên phải là token classic.

### 2. Đăng nhập GHCR trên VPS (một lần)

SSH vào VPS bằng `root`, chạy lệnh sau, nhập token ở bước 1 khi được hỏi mật khẩu:

```bash
docker login ghcr.io -u TEN_TAI_KHOAN_GITHUB
```

Lệnh này tạo `/root/.docker/config.json`. Watchtower đọc file đó để kéo image riêng tư.
**Phải làm bước này trước bước 3.** Nếu chưa có file, Docker sẽ tạo một thư mục trùng tên và Watchtower không
chạy được.

### 3. Dán compose vào Hostinger

hPanel, VPS, **Docker Manager**, **Compose**:

1. Chọn nhập YAML, dán **toàn bộ** nội dung `docker-compose.hostinger.tpq.yml`.
2. Environment:
   - `DOMAIN_NAME`: tên miền, ví dụ `javis.<vps-hostname>.hstgr.cloud`, hoặc tên miền riêng có bản ghi A trỏ về IP
     VPS.
   - `JAVIS_ADMIN_USER`, `JAVIS_ADMIN_PASSWORD`: tài khoản đăng nhập Javis.
   - `JAVIS_AUTO_UPDATE`: `true` nếu muốn tự cập nhật hằng ngày.
3. Deploy, chờ 1-3 phút, mở `https://<DOMAIN_NAME>`.

## Cập nhật

- Gộp code vào `main`, chờ workflow **TPQ image** chạy xanh (tab Actions).
- Trong Javis bấm "Cập nhật", hoặc chờ Watchtower tự kéo nếu bật `JAVIS_AUTO_UPDATE`.
- Hoặc trên VPS: `docker compose pull && docker compose up -d` trong thư mục project của Docker Manager.

Thẻ "có bản mới" trong app so với số phiên bản của dự án gốc, nên có thể báo có bản mới dù TPQ chưa có gì mới.
Bấm cập nhật lúc đó chỉ kéo lại đúng image hiện tại, không có hại.

## Sửa file compose

`docker-compose.hostinger.tpq.yml` chép từ `docker-compose.hostinger.yml` của dự án gốc, chỉ đổi image, đăng nhập
GHCR cho Watchtower và `JAVIS_OWN_IMAGE`. Hostinger từ chối file compose dài hơn 32.768 ký tự, nên giữ chú thích
ngắn.
