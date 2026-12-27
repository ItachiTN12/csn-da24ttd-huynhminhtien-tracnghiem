# Trắc nghiệm: website ôn tập và kiểm tra trực tuyến

Đồ án cơ sở ngành. Đề tài: **Tìm hiểu và ứng dụng JavaScript trong xây dựng ứng dụng trắc nghiệm trực tuyến**.

| | |
|---|---|
| Sinh viên | Huỳnh Minh Tiến |
| MSSV | 110124186 |
| Lớp | DA24TTD |
| Giảng viên hướng dẫn | TS. Đoàn Phước Miền |
| Đơn vị | Khoa Công nghệ Thông tin, Trường Kỹ thuật và Công nghệ, Đại học Trà Vinh |
| Thời gian thực hiện | 12/10/2026 – 20/12/2026 |

## Giới thiệu

Website trắc nghiệm viết bằng HTML, CSS và JavaScript thuần, chạy hoàn toàn trên trình duyệt. Không cần máy chủ, cơ sở dữ liệu, thư viện hay framework bên ngoài.

## Chức năng

- 13 môn học, ngân hàng 1.043 câu hỏi có lời giải thích (tệp `Src/questions.js`).
- **Ôn tập**: hiện đáp án đúng ngay sau mỗi câu, cuối bài giải thích các câu làm sai.
- **Kiểm tra**: 40 câu trong 50 phút, đồng hồ đếm ngược, tự nộp bài khi hết giờ, chấm điểm thang 10 và xếp loại (từ 8,0 là Giỏi, từ 6,5 là Khá, từ 5,0 là Đạt).
- Mỗi lần làm bài là một đề khác: câu hỏi được rút ngẫu nhiên và thứ tự đáp án được xáo trộn (thuật toán Fisher–Yates).
- Tìm môn học không dấu, lọc theo nhóm môn.
- Đăng ký, đăng nhập giả lập (lưu bằng `localStorage`, mật khẩu băm SHA-256 kèm muối): khi đăng nhập được chọn 20, 40 hoặc 60 câu lúc ôn tập, lưu lịch sử làm bài và điểm cao nhất. Khách chưa đăng nhập làm bản 10 câu và không lưu lịch sử.
- Phím tắt khi làm bài: A, B, C, D để chọn đáp án; mũi tên trái, phải để chuyển câu.

## Công nghệ

HTML5, CSS3, JavaScript (DOM, sự kiện, `localStorage`, `hashchange`, `Date.now()`, Web Crypto API).

## Cách chạy

1. Tải repo về máy (nút **Code**, chọn **Download ZIP**, rồi giải nén) hoặc dùng `git clone`.
2. Mở tệp `Src/index.html` bằng Chrome, Edge hoặc Firefox. Không cần cài đặt thêm.

Nếu muốn chạy qua máy chủ cục bộ, mở terminal trong thư mục `Src` và chạy `python -m http.server 8000`, rồi vào `http://localhost:8000`.

## Hướng dẫn sử dụng

1. Vào trang **Môn học**, tìm theo tên hoặc lọc theo nhóm, rồi bấm nút ở môn muốn làm.
2. Chọn hình thức **Ôn tập** hoặc **Kiểm tra**.
3. Chọn đáp án và chuyển câu bằng chuột hoặc bàn phím; có thể đánh dấu câu để xem lại.
4. Bấm **Nộp bài** để xem điểm, xếp loại và các câu cần xem lại, sau đó làm lại với đề mới.

## Cấu trúc thư mục

```
csn-da24ttd-huynhminhtien-tracnghiem/
├── .github/workflows/   đăng thư mục Src lên GitHub Pages
├── Src/       mã nguồn website (index.html, style.css, app.js, questions.js)
├── Progress-report/  báo cáo tiến độ
├── Slide/     slide báo cáo
├── Poster/    poster
├── Thesis/    báo cáo (Word và PDF)
└── README.md  hướng dẫn sử dụng
```

## Lưu ý

- Tài khoản chỉ là giả lập, dữ liệu lưu trong trình duyệt đang dùng. Xóa dữ liệu trình duyệt sẽ mất lịch sử làm bài.
- Đáp án nằm trong mã nguồn phía trình duyệt nên website chỉ phù hợp để ôn tập, không dùng cho kỳ thi chính thức.
- Kết quả kiểm thử và phân tích chi tiết được trình bày trong báo cáo (thư mục `Thesis`).
