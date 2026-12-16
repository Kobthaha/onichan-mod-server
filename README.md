# 𝑂𝑁𝐼𝐶𝐻𝐴𝑁 𝑀𝑂𝐷 — Patch Server

Server tĩnh trên GitHub Pages cho app **𝑂𝑁𝐼𝐶𝐻𝐴𝑁 𝑀𝑂𝐷** (iOS). Cho phép đổi tên patch, đổi tên/icon app đích, ẩn app và phát hành patch `.3105` mới mà **không cần build lại IPA**.

## Đường dẫn

- Manifest: `https://kobthaha.github.io/onichan-mod-server/manifest.json`
- Fallback: `https://raw.githubusercontent.com/Kobthaha/onichan-mod-server/main/manifest.json`
- Trang quản trị: `https://kobthaha.github.io/onichan-mod-server/`

## Cấu trúc manifest

```json
{
  "version": 1,
  "updated_at": "2026-12-17T00:00:00Z",
  "apps": [
    {
      "id": "system-ffth",
      "name": "FFTH",
      "bundle_id": "com.dts.freefireth",
      "icon_url": "https://...",
      "hidden": false,
      "patches": [
        {
          "id": "patch-id",
          "name": "Tên patch hiển thị trong IPA",
          "url": "https://raw.githubusercontent.com/Kobthaha/onichan-mod-server/main/patches/file.3105",
          "sha256": "mã sha256 hex",
          "password": "mật khẩu patch nếu có",
          "type": "aim"
        }
      ]
    }
  ]
}
```

- `apps[].id`: dùng `system-ffm`, `system-ffth`, `system-capcut`, `system-pubg`, `system-lienquan`, `system-locket` để khớp các app đích có sẵn, hoặc id bất kỳ cho app mới.
- `apps[].name`: tên app hiển thị trên thẻ app trong IPA.
- `apps[].icon_url`: icon app hiển thị trong IPA (URL ảnh https).
- `apps[].hidden`: `true` sẽ ẩn app đó khỏi giao diện IPA.
- `patches[].name`: tên patch hiển thị trong danh sách patch của IPA.
- `patches[].url`: link tải trực tiếp file `.3105`.
- `patches[].sha256`: mã SHA-256 của file `.3105` để app kiểm tra toàn vẹn.
- `patches[].password`: mật khẩu mở khóa patch (nếu có).
- `patches[].type`: `aim` / `holo` / `mod` (dùng cho phân loại FFM/FFTH).

## Cách dùng trang quản trị

1. Tạo GitHub **fine-grained PAT** chỉ cho repo `Kobthaha/onichan-mod-server`, quyền **Contents: Read and write** (Settings → Developer settings → Personal access tokens → Fine-grained tokens).
2. Mở `https://kobthaha.github.io/onichan-mod-server/`.
3. Dán PAT vào ô **GitHub Personal Access Token** → bấm **LƯU PAT & TẢI MANIFEST**.
4. Sửa thông tin app đích:
   - **Tên hiển thị app**: đổi tên app trong IPA.
   - **Icon URL**: đổi icon app.
   - **Ẩn app khỏi IPA**: tick để ẩn app.
5. Thêm/sửa patch:
   - Bấm **+ THÊM PATCH** trong app tương ứng.
   - Nhập **Tên patch hiển thị trong IPA**, loại (`aim`/`holo`/`mod`), mật khẩu (nếu có).
   - Bấm **TẢI FILE .3105 LÊN** → chọn file. Trang tự upload vào thư mục `patches/`, tự tính SHA-256 và điền URL.
   - Hoặc tự dán URL + SHA-256 nếu file đã có sẵn trên mạng.
6. Bấm **LƯU MANIFEST LÊN GITHUB**. Manifest trên GitHub Pages cập nhật sau khoảng 1–2 phút.
7. Trong app 𝑂𝑁𝐼𝐶𝐻𝐴𝑁 𝑀𝑂𝐷: mở tab **Chức năng** (app tự đồng bộ khi mở tab, tối đa mỗi 45 giây một lần). Patch mới sẽ tự tải, kiểm tra SHA-256 và xuất hiện với tên/app/icon mới. Không cần build lại IPA.

## Lưu ý

- PAT chỉ lưu trong `localStorage` của trình duyệt đang dùng, không lưu lên repo.
- File `.3105` tải lên qua GitHub Contents API nên giới hạn khoảng 100 MB mỗi file; với file lớn hơn hãy upload thủ công vào thư mục `patches/` rồi dán URL + SHA-256.
- App kiểm tra SHA-256 trước khi import; nếu sai mã sẽ bỏ qua patch và ghi lỗi vào log.
- Manifest có thể sửa trực tiếp trong khung **JSON nâng cao** rồi bấm **ÁP DỤNG JSON** trước khi lưu.
