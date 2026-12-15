# Học TOEIC cùng nhau

Ứng dụng web nhỏ để hai người cùng tự học TOEIC (Listening & Reading, Speaking & Writing). Chỉ có một file `index.html`, không cần cài đặt, không cần máy chủ.

## Tính năng

- **Lộ trình có bài giảng:** 8 chặng Nghe – Đọc (làm quen bài thi, Part 1–7, luyện đề) và 9 chặng Nói – Viết, tổng 39 bài. Bấm vào chặng để xem các bài, bấm vào bài để học: bài giảng, ví dụ có nút nghe phát âm, bài tập nhanh (Part 1–4 có câu nghe đọc bằng giọng máy). Xong một chặng là đạt checkpoint, có thêm các mốc 10% / 25% / 50% / 75% / 100%.
- **Thẻ từ vựng:** 341 từ TOEIC theo 16 chủ đề (văn phòng, nhân sự, tài chính, marketing, mua sắm, du lịch, nhà hàng – sự kiện, sản xuất, nhà ở, y tế, công nghệ, hợp đồng, email, động từ, tính từ, từ nối). Lật thẻ, nghe phát âm, đánh dấu “Đã thuộc”.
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

- `course` – lộ trình: mỗi bài có `t` (tên), `p` (ý bài giảng), `e` (ví dụ `[tiếng Anh, tiếng Việt]`), `q` (câu hỏi `[đề, đáp án, số thứ tự đúng, giải thích, lời đọc audio]`), `l` (link)
- `vocab` – từ vựng theo chủ đề: `[từ, loại từ, phiên âm, nghĩa]`
- `gram` – chủ điểm ngữ pháp và câu kiểm tra
