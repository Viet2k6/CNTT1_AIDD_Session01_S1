# Nhật ký làm bài S2: Một việc nhỏ qua ba điểm dừng

## 1. Trước khi giao

- **Việc nhỏ tự chọn:** Thêm hàm searchByTitle(tasks, keyword) vào src/filters.js để tìm việc theo chữ trong tên.
- **Định nghĩa:** Hàm nhận mảng tasks và chuỗi keyword, trả về mảng mới gồm các việc có title chứa keyword (không phân biệt chữ hoa, chữ thường), giữ nguyên thứ tự và không làm đổi mảng gốc. Nếu keyword rỗng hoặc chỉ có khoảng trắng thì trả về bản sao mới của toàn bộ tasks.
- **Tiêu chí "xong":**
  1. Chỉ sửa duy nhất src/filters.js (thêm searchByTitle và xuất trong module.exports), không sửa 3 tệp test cũ (test/filters.test.js, test/render.test.js, test/tasks.test.js) và không đổi các hàm đã có.
  2. Chạy npm test vẫn đạt 4/4 (tests 4, pass 4, fail 0).
  3. Kiểm chứng trực tiếp bằng node -e đúng ở các trường hợp: tìm thường ('họp' -> T2), tìm chữ hoa ('BÁO CÁO' -> T1), không khớp ('không có' -> rỗng), từ khóa khoảng trắng ('   ' -> T1,T2,T3 và là mảng mới), mảng rỗng ([] -> rỗng).
- **Chuẩn bị trước khi mở công cụ:**
  - Chạy npm test kiểm tra bản gốc: tests 4, pass 4, fail 0.
  - Khởi tạo git trong thư mục todo-app và commit bản gốc trước khi giao việc (commit 8ef668c: "Luu ban goc todo-app truoc khi giao viec").
  - Mở Claude Code đúng trong thư mục todo-app, bật plan mode và gửi 1 lượt yêu cầu kèm đúng định nghĩa và tiêu chí ở trên (giữ trong giới hạn tối đa 3 lượt).

## 2. Kế hoạch

- **Đọc thấy:** Kế hoạch gồm 3 bước gọn đúng phạm vi: (1) thêm hàm searchByTitle(tasks, keyword) dùng trim().toLowerCase() và filter/slice trong src/filters.js, (2) xuất thêm searchByTitle ở module.exports, (3) chạy npm test để kiểm tra không lỗi quay lại và chạy lệnh node -e kiểm chứng các trường hợp tìm kiếm. Không động vào 3 tệp test cũ, package.json hay các tệp khác trong src/.
- **Quyết định:** Đồng ý cho thực hiện theo kế hoạch vì đúng định nghĩa, giữ việc nhỏ và không lan sang tệp ngoài phạm vi.

## 3. Diff

- **Đọc thấy:** Diff chỉ có 1 tệp thay đổi là src/filters.js (+6/-1 dòng):
  - Giữ nguyên toàn bộ hàm todayLocal và overdue.
  - Thêm hàm searchByTitle(tasks, keyword): chuẩn hóa query = String(keyword || '').trim().toLowerCase(), nếu query === '' thì trả về tasks.slice(), ngược lại trả về tasks.filter(t => t.title.toLowerCase().includes(query)).
  - Cập nhật module.exports = { todayLocal, overdue, searchByTitle };.
  - Đúng quy ước mã (CommonJS, const, ===, thụt lề 2 khoảng trắng, tên biến/hàm tiếng Anh), không sửa 3 tệp test cũ.
- **Quyết định:** Đồng ý áp dụng diff.

## 4. Lệnh

- **Đọc thấy:**
  - Lệnh 1: npm test (chỉ chạy bộ test sẵn có, không cài thêm gì). Kết quả thực tế: tests 4, pass 4, fail 0 (mã thoát 0).
  - Lệnh 2: node -e kiểm chứng 5 trường hợp của searchByTitle trên danh sách T1-T3. Kết quả thực tế: 'họp' ra T2, 'BÁO CÁO' ra T1, 'không có' ra rỗng, '   ' ra T1,T2,T3 và tạo mảng mới (all !== tasks là true), mảng tasks rỗng ra rỗng.
- **Quyết định:** Đồng ý chạy cả 2 lệnh và xác nhận mọi tiêu chí đều đạt.

### Tóm tắt ba điểm dừng

| Điểm dừng | Đọc thấy | Quyết định |
|---|---|---|
| Kế hoạch | Chỉ thêm searchByTitle trong src/filters.js, không sửa 3 tệp test cũ, chạy npm test và node -e kiểm chứng | Đồng ý triển khai |
| Diff | Chỉ đổi src/filters.js (+6/-1 dòng), giữ nguyên todayLocal và overdue, đúng quy ước mã và không đổi mảng gốc | Đồng ý áp dụng diff |
| Lệnh | npm test (chỉ chạy test có sẵn) và node -e thử 5 trường hợp của searchByTitle | Đồng ý; tests 4, pass 4, fail 0 và 5/5 ca kiểm chứng đúng |

## 5. Sau khi duyệt

- **Số test trước và sau:** Trước khi giao là tests 4, pass 4, fail 0; sau khi duyệt là tests 4, pass 4, fail 0 (ba tệp test cũ giữ nguyên).
- **Commit sau khi duyệt:** Đã commit phần thay đổi src/filters.js với mã commit 5711317 ("Them ham searchByTitle trong src/filters.js"), sau đó lưu nhật ký này vào nhat_ky.md trong repo.
- **Tổng kết:** Hoàn thành trong 1 lượt giao việc ở plan mode, đi qua đủ 3 điểm dừng (Kế hoạch, Diff, Lệnh) và có đủ commit trước và sau khi duyệt.
