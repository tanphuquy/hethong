---
bump: minor
title: Deploy to the VPS from GitHub Actions and a Hostinger compose for TPQ's own image
---
## vi
### Thêm mới
- **Deploy tự động lên VPS.** Gộp vào `main` là GitHub Actions kiểm tra nhanh rồi đưa code lên VPS qua SSH, khởi động lại Javis và tự quay về bản trước nếu bản mới không chạy. Cài đặt trong `docs/deploy-vps.md`.
- **Image riêng của TPQ cho Hostinger.** Mỗi commit trên `main` build image `ghcr.io/tanphuquy/hethong`; `docker-compose.hostinger.tpq.yml` chạy image đó. Hướng dẫn trong `docs/hostinger-tpq.md`.

## en
### Added
- **Automatic deploy to the VPS.** A merge into `main` runs a quick check on GitHub Actions, ships the code to the VPS over SSH, restarts Javis and rolls back on its own when the new build does not come up. Setup in `docs/deploy-vps.md`.
- **TPQ's own image for Hostinger.** Every commit on `main` builds `ghcr.io/tanphuquy/hethong`; `docker-compose.hostinger.tpq.yml` runs it. Steps in `docs/hostinger-tpq.md`.
