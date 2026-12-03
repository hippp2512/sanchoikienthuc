# Sân Chơi Kiến Thức — sanchoikienthuc

Bản GitHub Pages của website Sân Chơi Kiến Thức. Trang chính đọc danh mục từ `GAME/index.json` và `VIDEO/index.json`; nội dung HTML được mở trong khung chơi, video MP4/WebM được phát bằng trình phát của trình duyệt.

## Cấu trúc repository

```text
sanchoikienthuc/
├── index.html
├── GAME/
│   ├── index.json
│   └── các-file-game.html
└── VIDEO/
    ├── index.json
    └── các-file-video.mp4 hoặc .html
```

## Đưa website lên GitHub

1. Tạo repository công khai tên **`sanchoikienthuc`** trên GitHub.
2. Giải nén gói này và tải **toàn bộ nội dung bên trong thư mục `sanchoikienthuc`** lên thư mục gốc của repository. Đảm bảo `index.html`, `GAME` và `VIDEO` nằm cùng cấp.
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**, branch `main`, folder `/(root)`, sau đó nhấn **Save**.
5. Sau khi GitHub Pages triển khai xong, website có địa chỉ dạng `https://TEN_TAI_KHOAN.github.io/sanchoikienthuc/`.

## Thêm game mới

1. Tải file game hoàn chỉnh dạng `.html` vào thư mục `GAME`. Nếu game có thư mục ảnh/âm thanh riêng, giữ nguyên cấu trúc tương đối của các file đó.
2. Mở `GAME/index.json`, thêm một phần tử vào mảng `items` theo mẫu:

```json
{
  "id": "game-moi",
  "title": "Tên trò chơi",
  "desc": "Mô tả ngắn nội dung game.",
  "label": "Game ôn tập · Môn học 10",
  "icon": "dice",
  "file": "game-moi.html",
  "mime": "text/html;charset=utf-8"
}
```

## Thêm video mới

1. Tải file `.mp4`, `.webm` hoặc trang video `.html` vào thư mục `VIDEO`.
2. Mở `VIDEO/index.json`, thêm một phần tử vào `items` theo mẫu:

```json
{
  "id": "video-moi",
  "title": "Tên video",
  "desc": "Mô tả ngắn nội dung video.",
  "label": "Video bài giảng · Môn học 10",
  "icon": "film",
  "duration": "60 giây",
  "file": "video-moi.mp4",
  "mime": "video/mp4"
}
```

`file` phải trùng chính xác tên file đã tải lên, kể cả chữ hoa/chữ thường. Với file trong thư mục con, ghi đường dẫn tương đối, ví dụ `assets/game-moi.html`. Sau khi cập nhật JSON và commit/push lên GitHub, trang sẽ tự hiển thị nội dung mới.

## Lưu ý

- Repository nên để **Public** để GitHub Pages có thể tải các nội dung này mà không cần đăng nhập.
- Chỉ dùng đường dẫn tương đối bên trong game/video cho các tài nguyên đi kèm.
- Không đổi tên `GAME/index.json` hoặc `VIDEO/index.json` nếu chưa sửa đường dẫn trong `index.html`.
- Nội dung hiện tại đã được chuyển từ file HTML cũ: **40 game và 10 video**.
