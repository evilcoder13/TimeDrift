# TimeDrift — Deployment & Production Architecture

Tài liệu này mô tả hiện trạng triển khai thực tế của **TimeDrift** trên hạ tầng multi-VPS kết nối qua **Tailscale Mesh**.

---

## 1. Kiến trúc hạ tầng (Multi-VPS Topology)

| Node | Tailscale IP | Public IP / Domain | Vai trò & Services | Compose File |
| :--- | :--- | :--- | :--- | :--- |
| **`viecnho`** | `100.111.111.77` | `148.135.2.179`<br>`https://timedrift.duckdns.org` | **Web App & Reverse Proxy**:<br>- `timedrift_web` (Next.js 15 + SQLite + Prisma, port `127.0.0.1:3000`)<br>- Nginx + Let's Encrypt SSL (`timedrift.nginx.conf`) | `deploy/docker-compose.viecnho.yml` |
| **`tech42vn`** | `100.100.91.61` | — (qua Tailscale) | **AI Workers**:<br>- `timedrift_llm` (`llama-cpp-python` chạy `Qwen2.5-Coder-1.5B-Instruct-Q4_K_M.gguf`, port `8000`)<br>- `timedrift_music` (MusicGen-small CPU worker, port `8100`) | `deploy/docker-compose.tech42vn.yml` |
| **`tech42`** | — | — (qua Tailscale) | **Secondary Music Worker (tuỳ chọn)**:<br>- `timedrift_music` (dự phòng hoặc chia tải) | `deploy/docker-compose.tech42.yml` |

> **Kết nối liên node:** `timedrift_web` trên `viecnho` gọi trực tiếp tới `http://100.100.91.61:8000/v1` (`LLM_BASE_URL`) và `http://100.100.91.61:8100` (`MUSIC_WORKER_URL`) thông qua mạng riêng Tailscale.

---

## 2. Cấu hình dịch vụ trên `viecnho`

- **Thư mục triển khai:** `/opt/timedrift`
- **Reverse Proxy:** Nginx cấu hình tại `deploy/timedrift.nginx.conf`, proxy `https://timedrift.duckdns.org` $\to$ `http://127.0.0.1:3000`.
- **Volumes:**
  - `timedrift_data` $\to$ `/app/data` (chứa SQLite database `timedrift.db`)
  - `timedrift_storage` $\to$ `/app/storage` (chứa audio `.ogg`, scene source `.ts`, và esbuild bundles `.js`)
- **Biến môi trường chính (`docker-compose.viecnho.yml`):**
  - `AUTH_URL` / `NEXTAUTH_URL`: `https://timedrift.duckdns.org`
  - `AUTH_TRUST_HOST`: `true`
  - `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET`: Google OAuth 2.0 (Redirect URI: `https://timedrift.duckdns.org/api/auth/callback/google`)
  - `ADMIN_EMAILS`: `damneddevil@gmail.com,admin@timedrift.local`
  - `LLM_BASE_URL`: `http://100.100.91.61:8000/v1`
  - `LLM_MODEL` / `LLM_FALLBACK_MODEL`: `default`
  - `MUSIC_WORKER_URL`: `http://100.100.91.61:8100`
  - `PAYMENT_BANK_ID`: `VCB` | `PAYMENT_ACCOUNT_NO`: `0021000279308` | `PAYMENT_AMOUNT`: `199000` (VietQR + Webhook kích hoạt Pro)

---

## 3. Quy trình cập nhật & Deploy

### Cập nhật `timedrift_web` lên `viecnho`
```bash
# 1. Đồng bộ mã nguồn từ máy local lên viecnho
rsync -avz --exclude 'node_modules' --exclude '.next' --exclude '.git' \
  ./ root@148.135.2.179:/opt/timedrift/

# 2. Build lại image và khởi động lại container
ssh root@148.135.2.179 "docker compose -f /opt/timedrift/deploy/docker-compose.viecnho.yml up -d --build web"
```

### Kiểm tra trạng thái & Logs
```bash
# Kiểm tra container đang chạy
ssh root@148.135.2.179 "docker ps"

# Xem log web server
ssh root@148.135.2.179 "docker logs --tail 50 timedrift_web"

# Kiểm tra kết nối tới timedrift_llm trên tech42vn
ssh root@148.135.2.179 "curl -s http://100.100.91.61:8000/v1/models"
```

---

## 4. Ghi chú vận hành & Xử lý sự cố (Troubleshooting)

1. **Scene Studio bị `FAILED`:**
   - Truy cập `/admin/scenes/<id>` để xem trực tiếp **Failed Scene Reason Banner** (lấy từ `GenJob.log` mới nhất).
   - Bấm **Edit & Rebuild with LLM** để chỉnh sửa `name`, `description`, `prompt`, `model`, `tags` và build lại.
   - Đã bổ sung header `Content-Length` trong `src/server/services/scene-generator.ts` để tránh lỗi `UND_ERR_SOCKET: other side closed` khi gọi `uvicorn`/`llama-cpp-python` qua Tailscale.
2. **Google OAuth `redirect_uri_mismatch`:**
   - Đảm bảo Authorized redirect URI trên Google Cloud Console khớp chính xác: `https://timedrift.duckdns.org/api/auth/callback/google`.
3. **Trang pháp lý (OAuth Consent Screen):**
   - Privacy Policy: `https://timedrift.duckdns.org/en/privacy` (và `/vi/privacy`)
   - Terms of Service: `https://timedrift.duckdns.org/en/terms` (và `/vi/terms`)
