# Bài tập 35 – 35a – 35b

- **Họ tên:** Nguyễn Hoà Ngọc Nhiên
- **MSSV:** 231A010265
- **Môn:** Lập trình Web cơ bản (INT326)

Repo gồm 3 bài, mỗi bài một thư mục. Trên mỗi trang có **thanh tab** ở trên cùng để chuyển qua lại giữa các bài. Mở link gốc sẽ tự chuyển tới Bài 35.

| Bài | Nội dung | Thư mục |
|---|---|---|
| 35 | Form đăng ký: validate, lưu LocalStorage | [`bai35/`](bai35/) |
| 35a | Game lật thẻ tìm cặp (8 cặp, lật 3D) | [`bai35a/`](bai35a/) |
| 35b | Đồng hồ đếm ngược 10 phút | [`bai35b/`](bai35b/) |

Phần giải thích logic tư duy của từng bài nằm trong file `README.md` của thư mục đó.

```
bt35/
├── index.html    # tự chuyển tới bai35/
├── tabs.css      # style thanh tab dùng chung
├── bai35/        # form đăng ký
├── bai35a/       # game lật thẻ
└── bai35b/       # đồng hồ đếm ngược
```

## Deploy lên Netlify
1. https://app.netlify.com → **Add new site → Import an existing project → GitHub** → chọn repo `bt35`.
2. **Build command:** để trống · **Publish directory:** `/`
3. **Deploy** → link `ten-site.netlify.app`. Từng bài:
   - `ten-site.netlify.app/bai35/`
   - `ten-site.netlify.app/bai35a/`
   - `ten-site.netlify.app/bai35b/`
