# Học TOEIC cùng nhau

Ứng dụng web nhỏ để hai người cùng tự học TOEIC (Listening & Reading, Speaking & Writing). Chỉ có một file `index.html`, không cần cài đặt, không cần máy chủ.

## Tính năng

- **Lộ trình có checkpoint:** 8 chặng Nghe – Đọc (từ làm quen bài thi, Part 1–7 đến luyện đề) và 9 chặng Nói – Viết. Mỗi bài có ghi chú cách làm và mẹo; xong một chặng là đạt checkpoint, có thêm các mốc 10% / 25% / 50% / 75% / 100%.
- **Thẻ từ vựng:** 116 từ TOEIC theo 9 chủ đề (văn phòng, nhân sự, tài chính, marketing, mua sắm, du lịch, sự kiện, sản xuất, từ nối). Lật thẻ, nghe phát âm, đánh dấu “Đã thuộc”.
- **Trắc nghiệm từ vựng:** hai chiều Anh → Việt và Việt → Anh.
- **Ngữ pháp:** 16 chủ điểm Part 5–6, gồm cả 12 thì, mỗi chủ điểm có tóm tắt quy tắc và câu kiểm tra.
- **Luyện tập tổng hợp:** 64 câu kiểu Part 5 có giải thích.
- **Đề mẫu chính thức:** link tới đề mẫu miễn phí của ETS.

Tiến độ được lưu trong trình duyệt (localStorage), nên mỗi người dùng trên máy của mình sẽ có tiến độ riêng.

## Cách dùng

**Mở trực tiếp:** tải `index.html` về và mở bằng trình duyệt.

**Chia sẻ bằng link (GitHub Pages):**

1. Vào **Settings → Pages** của repo này.
2. Ở **Build and deployment**, chọn **Source: Deploy from a branch**, branch `main`, thư mục `/ (root)`, rồi bấm **Save**.
3. Sau khoảng 1 phút, app có ở địa chỉ `https://bnthien199.github.io/AnhVanTuHoc/`.

GitHub Pages miễn phí chỉ dùng được khi repo để **Public**.

## Nội dung

Toàn bộ ghi chú, câu hỏi và danh sách từ vựng được soạn riêng cho dự án này, dựa trên kiến thức chung về bài thi TOEIC. Repo không chứa tài liệu của khoá học có bản quyền nào. Đề mẫu được dẫn link tới trang chính thức của ETS (https://www.ets.org/toeic).

## Sửa nội dung

Dữ liệu nằm trong các thẻ `<script type="application/json">` trong `index.html`:

- `course` – lộ trình (chặng, bài, ghi chú, link)
- `vocab` – từ vựng theo chủ đề: `[từ, loại từ, phiên âm, nghĩa]`
- `gram` – chủ điểm ngữ pháp và câu kiểm tra
