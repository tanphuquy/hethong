# Deploy tự động lên VPS (GitHub Actions)

Workflow `.github/workflows/deploy-vps.yml` đưa code trên nhánh `main` lên VPS của TPQ.

## Khi nào nó chạy

- Mỗi lần có commit mới trên `main` (gộp PR xong là tự deploy).
- Bấm tay: tab **Actions**, chọn **Deploy VPS**, **Run workflow**. Có thể chọn nhánh, tag hoặc commit, và chế
  độ `auto` / `native` / `docker`.

## Nó làm gì

1. **Kiểm tra nhanh trên máy của GitHub:** cài thư viện, biên dịch server, bật thử server và gọi `/health`.
   Hỏng ở bước này thì dừng, không đụng tới VPS.
2. **SSH vào VPS:** lấy đúng commit vừa kiểm tra từ GitHub, cài thư viện, khởi động lại Javis.
3. **Gọi `/health` trên VPS** trong 90 giây. Không trả lời thì **tự quay về commit trước** và khởi động lại.

An toàn:

- Mỗi lúc chỉ một lượt deploy.
- VPS có file mã bị sửa tay thì dừng, không ghi đè.
- Dữ liệu chạy (`.env`, `brains/`, các file `.db` trong `server/`, volume Docker) không bị đụng tới, vì git không
  theo dõi chúng.
- VPS lấy code bằng token tạm của lượt chạy, chỉ đọc và hết hạn khi job xong, nên không phải cài deploy key.

## Cài đặt một lần

### 1. Trên VPS

Javis phải được cài sẵn **từ chính repo này**, ở một thư mục cố định (ví dụ `/opt/hethong`).

- **Native (khuyến nghị):** clone repo, chạy `bash install.sh` một lần, để tạo `.venv` và dịch vụ systemd `javis`.
- **Docker:** clone repo, tạo `.env`, chạy `docker compose -f docker-compose.build.yml up -d --build` một lần.

Tài khoản SSH dùng để deploy phải là `root`, hoặc có `sudo` không cần mật khẩu cho `systemctl restart javis`
(native) hoặc `docker` (Docker).

### 2. Tạo khóa SSH riêng cho deploy

Chạy trên máy của bạn (không phải VPS):

```bash
ssh-keygen -t ed25519 -N "" -C "github-deploy-hethong" -f deploy_hethong
```

Thêm nội dung `deploy_hethong.pub` vào `~/.ssh/authorized_keys` của tài khoản deploy trên VPS.

Lấy khóa máy chủ của VPS (thay `IP_VPS`), rồi **so vân tay với VPS** trước khi tin:

```bash
ssh-keyscan -t ed25519 IP_VPS
```

### 3. Khai báo trên GitHub

Repo, **Settings**, **Environments**, tạo environment tên `production`, rồi thêm:

| Loại | Tên | Giá trị |
|---|---|---|
| Secret | `VPS_HOST` | IP hoặc tên miền của VPS |
| Secret | `VPS_USER` | tài khoản SSH, ví dụ `root` |
| Secret | `VPS_SSH_KEY` | toàn bộ nội dung file `deploy_hethong` (khóa riêng) |
| Secret | `VPS_KNOWN_HOSTS` | dòng in ra từ `ssh-keyscan` ở bước 2 |
| Secret | `VPS_PORT` | (tùy chọn) cổng SSH nếu khác 22 |
| Variable | `VPS_APP_DIR` | thư mục Javis trên VPS, ví dụ `/opt/hethong` |
| Variable | `DEPLOY_MODE` | (tùy chọn) `native` hoặc `docker`; để trống là tự nhận |
| Variable | `DOCKER_COMPOSE_ARGS` | (tùy chọn, Docker) mặc định `-f docker-compose.build.yml` |

Muốn **duyệt tay trước mỗi lần deploy**: trong environment `production`, bật **Required reviewers**.

Xóa file `deploy_hethong` trên máy sau khi đã dán vào secret.

## Quay về bản trước bằng tay

Mỗi lần deploy thành công, commit cũ được lưu ở `refs/deploy/previous` trên VPS:

```bash
cd /opt/hethong && git reset --hard refs/deploy/previous && sudo systemctl restart javis
```

Hoặc bấm **Run workflow** và nhập commit cũ vào ô `ref`.

## Lưu ý

- **Không bấm nút Update trong ứng dụng Javis trên VPS này.** Nút đó lấy code từ nguồn chính thức của dự án gốc
  (`git.javisos.com/javis-os`, xem `release_source()` trong `server/updater.py`), sẽ thay mất các sửa đổi của TPQ.
  Cập nhật bằng workflow này.
- `./update.sh` chế độ Docker cũng kéo image của dự án gốc. Với Docker, dùng workflow này (build từ mã nguồn của
  repo).
