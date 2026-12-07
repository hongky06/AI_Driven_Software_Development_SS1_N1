# Trả lời N1

Ở **bước 1**, khi được hỏi có thực hiện hay không, chọn **No, keep planning**. Bước này gọi `sort` trực tiếp trên danh sách đang có; `sort` thay đổi thứ tự ngay trên mảng gốc, trong khi danh sách gốc phải được giữ nguyên cho màn hình lịch sử. Cần điều chỉnh kế hoạch để sắp xếp trên một mảng mới.

Kế hoạch chưa nói rõ cách xử lý `due: null` (phải xếp sau mọi việc có hạn), và chưa nêu rằng các việc cùng hạn cần giữ thứ tự ban đầu. Bước 2 cũng cần áp dụng việc sắp xếp theo hạn trong cả nhóm đã xong; việc đã xong phải ở cuối nhưng vẫn theo hạn. Cuối cùng, bước kiểm tra nên dùng lệnh được đề bài cung cấp: `node kiem_tra.js` trong thư mục `N1`, thay vì giả định dự án có `npm test`.
