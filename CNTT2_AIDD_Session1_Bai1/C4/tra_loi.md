# Nhật ký thực hiện bài tập C4

## 1. Lệnh dựng repository
Di chuyển vào `C4/starter` và chạy lệnh tạo repository luyện tập `C4/todo-c4`:
```bash
node tao_repo.js
```
Kết quả thực tế:
```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kết quả `git status --short` ban đầu
Chạy trong `C4/todo-c4` để xem danh sách các tệp đang bị chỉnh sửa trong working tree:
```bash
git status --short
```
Kết quả thực tế:
```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 3. Kết quả kiểm tra `git diff`
Chạy để xem chi tiết nội dung thay đổi của từng tệp và phân biệt phần của Nam với phần của agent:
```bash
git diff
```
Kết quả thực tế:
```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

## 4. Danh sách file agent đã chỉnh sửa
Dựa vào `git diff`, agent đã chỉnh sửa 2 tệp gây hỏng chương trình và test:
- `src/tasks.js`: đổi tên trường `due` thành `dueDate` ở các công việc `T1`, `T2`, `T3`.
- `test/filters.test.js`: sửa kết quả mong đợi của test đầu tiên từ `'T1'` thành `''`.

## 5. Những file đã khôi phục và lệnh `git restore` tương ứng
Khôi phục riêng 2 tệp do agent sửa về trạng thái commit gốc, không dùng `git restore .`:
```bash
git restore src/tasks.js test/filters.test.js
```
Kiểm tra lại bằng `git status --short` và `git diff` để xác nhận chỉ còn `src/app.js` thay đổi:
```text
 M src/app.js
```
```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

## 6. Cách giữ lại dòng code của Nam trong `src/app.js`
Kiểm tra `git diff` cho thấy `src/app.js` chỉ chứa duy nhất dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` do Nam thêm vào (không có sửa đổi của agent), nên không chạy `git restore` trên `src/app.js` mà giữ nguyên tệp này để đưa vào commit mới.

## 7. Lệnh tạo commit
Đưa `src/app.js` vào staging và tạo đúng một commit mới để lưu lại dòng code của Nam:
```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```
Kết quả thực tế:
```text
[main 8350f22] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 8. Kết quả `git log --oneline`
Kiểm tra lịch sử commit có đúng 2 dòng, với commit mới nhất nằm trên cùng:
```bash
git log --oneline
```
Kết quả thực tế:
```text
8350f22 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

## 9. Kết quả `git status --short` cuối cùng
Kiểm tra lại để đảm bảo working tree hoàn toàn sạch:
```bash
git status --short
```
Kết quả thực tế: không in gì (working tree sạch).

## 10. Kết quả chạy `npm test`
Chạy bộ test để xác nhận toàn bộ 4 test đều vượt qua sau khi khôi phục phần sửa của agent:
```bash
npm test
```
Kết quả thực tế:
```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.5609ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1278ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.6451ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.5541ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 122.9451
```
