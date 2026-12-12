# ila-demos

Bản sao các hình động (demo tương tác) của sách **Interactive Linear Algebra** — Dan Margalit, Joseph Rabinoff (Georgia Tech), lấy nguyên bản đã dựng từ <https://textbooks.math.gatech.edu/ila/demos/> (12/2026), để dùng lâu dài khi giảng dạy và nhúng vào ghi chú Obsidian / lộ trình tự luyện.

Thay đổi duy nhất so với bản gốc: bỏ hậu tố `?vers=…` trong đường dẫn file JS/CSS của các trang HTML; thêm `index.html`, `README.md`, `.nojekyll`.

Xem trực tuyến: https://quangnhat1395.github.io/ila-demos/

## Cách dùng

Mỗi demo nhận ma trận qua tham số địa chỉ, giống trong sách, ví dụ:

```html
<iframe src="https://quangnhat1395.github.io/ila-demos/eigenspace.html?mat=0,-1:-1,0&nospace"
        width="100%" height="450" style="border:none"></iframe>
```

Chạy offline: mở file `.html` trực tiếp bằng trình duyệt.

## Giấy phép

- Nội dung sách và demo: © Dan Margalit, Joseph Rabinoff — GNU Free Documentation License 1.3 (mã nguồn: <https://github.com/QBobWatson/ila>).
- MathBox: © Steven Wittens và cộng sự — giấy phép MIT.
- KaTeX: © Khan Academy — giấy phép MIT.
