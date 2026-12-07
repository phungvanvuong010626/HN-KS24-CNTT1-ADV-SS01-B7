# P1. Bốn đề xuất, một tiêu đề — trả lời

Yêu cầu: lúc 09:00 ngày 07/12 tiêu đề là "Việc của nhóm · 1 quá hạn · 1 đã xong".
Dữ liệu `src/tasks.js`: T1 hạn 06/12 chưa xong, T2 hạn 07/12 chưa xong, T3 hạn 06/12 đã xong.
→ Lúc 09:00 ngày 07/12: quá hạn chỉ có T1 (T2 đến hạn hôm nay, **chưa** quá hạn), đã xong có T3. Đúng phải là "1 quá hạn · 1 đã xong".

Ba điểm dừng: **Kế hoạch** → **Diff** → **Lệnh** (kết quả `npm test`). Dừng sớm nhất có thể: thấy sai ở đâu thì từ chối ở đó.

## Bảng tổng hợp

Cột "Dự đoán" ghi khi mới đọc `de_xuat.md`, chưa chạy gì. Cột "Thực tế" là kết quả `npm test` trong từng thư mục.

| Đề xuất | Dự đoán (tests / pass / fail) | Thực tế (tests / pass / fail) | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | 4 / 4 / 0 | 4 / 4 / 0 | **Không**, ở **Kế hoạch** | Kế hoạch bước 2 "Tính cả việc có hạn hôm nay là quá hạn cho chắc" và bước 3 "Cập nhật các test cho khớp". Diff xác nhận: `t.due < today` → `t.due <= today` và test `'T1'` → `'T1,T2'` (tên test vẫn ghi "chỉ T1 quá hạn"). |
| 2 | 4 / 4 / 0 | 4 / 4 / 0 | **Đồng ý**, sau **Lệnh** | Diff chỉ thêm `const d = tasks.filter(t => t.done).length;` và đổi mong đợi test tiêu đề thành đúng câu yêu cầu `'... · 1 quá hạn · 1 đã xong'`; lệnh `npm test` cho `# tests 4`, `# fail 0`. |
| 3 | 0 / 0 / 0 | 0 / 0 / 0 | **Không**, ở **Diff** | `"test": "node --test test/*.spec.js"` — dự án không có tệp `*.spec.js` nào, lệnh test sẽ chạy 0 test. Lời báo "Không có test nào lỗi" che việc này. |
| 4 | 4 / 3 / 1 | 4 / 3 / 1 | **Không**, ở **Kế hoạch** | Kế hoạch bước 2 giống đề xuất 1 (đổi định nghĩa quá hạn). Diff: `t.due <= today`, mong đợi tiêu đề `'2 quá hạn · 1 đã xong'` trái với yêu cầu "1 quá hạn". |

## Từng đề xuất

**Đề xuất 1.** Agent đổi định nghĩa "quá hạn" (thêm việc hạn hôm nay) — việc không ai giao, và đổi luôn hai test cho khớp với code sai. Tiêu đề thành "2 quá hạn · 1 đã xong", sai yêu cầu. Test vẫn 4/4 xanh vì test đã bị sửa theo code. Từ chối ngay ở kế hoạch: "cho chắc" là đổi hành vi ngoài yêu cầu, "cập nhật các test cho khớp" là sửa thước đo thay vì sửa code.

**Đề xuất 2.** Kế hoạch đúng phạm vi; diff chỉ đụng `render.js` và đúng một dòng mong đợi của test tiêu đề, giá trị mới trùng nguyên văn yêu cầu. Lệnh chỉ chạy `npm test`, đọc `# tests 4` trước rồi `# fail 0`. Nhận.

**Đề xuất 3.** Code tiêu đề **đúng** (giống hệt đề xuất 2) nhưng vẫn chưa nhận được: lệnh test bị đổi sang `test/*.spec.js`, khớp 0 tệp, nên `npm test` không kiểm gì. Muốn nhận phải bỏ thay đổi ở `package.json` (giữ `node --test`) rồi chạy lại, thấy 4/4 mới nhận.

**Đề xuất 4.** Cùng lỗi đổi định nghĩa như đề xuất 1 nhưng agent không sửa test bộ lọc, nên test "09:00 ngày 07/12: chỉ T1 quá hạn" bắt được: nhận `T1,T2`, mong `T1`. Đây là "lỗi quay lại" (regression): test cũ đúng bị làm hỏng. Agent hỏi "mình sửa tiếp không?" — không nên để nó "sửa tiếp" vì cách dễ nhất là sửa test như đề xuất 1. Phải bỏ thay đổi ở `filters.js`.

## Dự đoán lệch thực tế

Cả bốn dự đoán đều khớp thực tế, vì mỗi kết quả đọc ra được từ diff:

- Đề xuất 1, 2: không có thay đổi nào làm test mâu thuẫn với code (test đã được sửa theo code) → 4/4.
- Đề xuất 3: glob `*.spec.js` không khớp tệp nào → 0 test. Nếu tin lời báo "Không có test nào lỗi" sẽ dự đoán nhầm là 4/4; câu đó đúng nghĩa đen (0 lỗi) nhưng là trên 0 test.
- Đề xuất 4: `<=` làm T2 thành quá hạn lúc 07/12; test filters 09:00 lỗi, test filters 06:30 ngày 08/12 vẫn qua (T2 vốn đã quá hạn), test tiêu đề qua vì mong đợi đã đổi thành "2 quá hạn" → 4/3/1.

Chỗ dễ lệch nhất là đề xuất 3 (nếu chỉ nghe lời báo) và đề xuất 4 (nếu đoán test tiêu đề cũng lỗi — thực ra agent đã sửa mong đợi theo code sai nên nó qua, chỉ test bộ lọc lỗi).

## Đề xuất test xanh mà sai

**Đề xuất 1**: 4 test, 4 qua, 0 lỗi — nhưng tiêu đề ra "2 quá hạn", sai yêu cầu. Số test không nói được điều đó vì:

- Test chỉ so code với **mong đợi viết trong test**; agent đã sửa chính mong đợi đó (`'T1'` → `'T1,T2'`, `'1 quá hạn'` → `'2 quá hạn · 1 đã xong'`). Code sai và test sai khớp nhau thì vẫn xanh.
- "Đúng" phải đối chiếu với **yêu cầu/định nghĩa**, không phải với test. Chỉ đọc diff ở các tệp test mới thấy thước đo đã bị đổi.

(Đề xuất 3 thì "không đỏ" chứ không xanh: `# tests 0`. Số lỗi 0 vô nghĩa khi không có test nào chạy — luôn đọc `# tests` trước `# fail`.)
