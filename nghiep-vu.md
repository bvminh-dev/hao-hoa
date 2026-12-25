# Khung phân tích nghiệp vụ

**Cách dùng**

- Mỗi ô kết thúc ở một trong ba trạng thái: `[x]` đã phân tích · `N/A – lý do` · `? – chuyển sang mục 9`. Không để trống.
- Tính năng nhỏ: làm mục 0, 1, 2, 4, 8. Đụng dữ liệu cá nhân thì thêm mục 7.
- Chưa rõ thì hỏi; nếu đề xuất thay thì ghi rõ là giả định.

**Khi agent hỏi người dùng**

- File này là sổ tay của agent: không đưa người dùng xem, không nhắc số mục hay thuật ngữ.
- Hỏi **câu mở**, để người dùng kể: bắt đầu bằng "Kể cho tôi…", "Chuyện gì xảy ra khi…", "Bạn làm thế nào…". Tránh câu có/không và câu gợi sẵn đáp án.
- Mỗi lượt **một câu**, ngắn, một ý, bằng lời đời thường.
- Agent nói ngắn: nhắc lại điều vừa hiểu trong 1 câu rồi hỏi tiếp. Không giảng giải, không khen.
- Người dùng trả lời ngắn cũng được. Còn hở thì xin một ví dụ thật: "Lần gần nhất là khi nào, lúc đó ra sao?"
- Tự tìm trước trong tài liệu và hệ thống; chỉ hỏi điều người dùng mới biết.
- Việc kỹ thuật (bảo mật, hiệu năng…): agent tự đề xuất, rồi nhờ người dùng đồng ý hoặc sửa.
- "Không biết" là câu trả lời hợp lệ: ghi vào mục 9, đi tiếp.

| Đừng hỏi                                | Hãy hỏi                                                  |
| --------------------------------------- | -------------------------------------------------------- |
| Luồng ngoại lệ của chức năng này là gì? | Kể một lần việc này bị trục trặc. Lúc đó bạn làm gì?     |
| Có cần phân quyền theo bản ghi không?   | Những ai đụng vào việc này, mỗi người làm gì?            |
| Mục tiêu đo được là gì?                 | Làm xong rồi, bạn nhìn vào đâu để biết là tốt hơn trước? |

## 0. Bối cảnh (làm trước) — _BABOK v3_

- [ ] Vấn đề là gì, ai đang gặp, hiện giờ họ xoay xở thế nào (as-is)?
- [ ] Mục tiêu đo được (vd: thời gian xử lý đơn từ 10 phút còn 2 phút)
- [ ] Không làm gì thì mất gì?
- [ ] Các bên liên quan: người dùng, người duyệt, người vận hành, kế toán, pháp chế, hệ thống ngoài
- [ ] Trong phạm vi / **ngoài** phạm vi
- [ ] Hệ thống đã có gì: màn hình, bảng dữ liệu, role, API dùng lại được hoặc bị ảnh hưởng
- [ ] Giả định và ràng buộc (thời hạn, ngân sách, công nghệ, pháp lý, hợp đồng)
- [ ] Thuật ngữ: mỗi khái niệm một tên duy nhất, có định nghĩa

## 1. Phát biểu bài toán dưới dạng user story dễ hiểu cho 1 đứa trẻ 10 tuổi có thể hiểu được

Mẫu: _Là **[ai]**, tôi muốn **[làm gì]**, để **[được gì]**._

- [ ] Không có thuật ngữ kỹ thuật; đọc một lần là hiểu
- [ ] Mỗi role có story riêng
- [ ] Đạt INVEST: độc lập · thương lượng được · có giá trị · ước lượng được · đủ nhỏ · kiểm thử được
- [ ] Mỗi story có tiêu chí chấp nhận dạng _Cho trước … / Khi … / Thì …_
- [ ] Gắn độ ưu tiên: Must / Should / Could / Won't

## 2. Mở rộng bài toán bằng các trường hợp với ví dụ thực tế

Ghi mỗi trường hợp thành một dòng, dùng dữ liệu cụ thể:

| ID  | Tình huống | Cho trước | Khi | Thì (kết quả + thông báo) | Quy tắc |
| --- | ---------- | --------- | --- | ------------------------- | ------- |

### 2.1 Luồng

- [ ] Luồng chính thành công
- [ ] Luồng thay thế (cách khác vẫn đạt mục tiêu)
- [ ] Luồng ngoại lệ (thất bại: báo gì, dữ liệu còn lại ra sao, làm tiếp thế nào)
- [ ] Bỏ dở giữa chừng, quay lại, đóng trình duyệt, hết phiên
- [ ] Huỷ · hoàn tác · sửa sau khi đã gửi/duyệt · khôi phục sau khi xoá

### 2.2 Dữ liệu đầu vào — _ISTQB: phân vùng tương đương, giá trị biên_

- [ ] Mỗi trường: bắt buộc?, kiểu, định dạng, min/max, duy nhất?, giá trị mặc định
- [ ] Thử tại biên và sát biên: min-1, min, max, max+1
- [ ] Rỗng, null, 0, số âm, toàn khoảng trắng, quá dài, tiếng Việt có dấu, emoji, mã độc (`<script>`, SQL)
- [ ] Trùng lặp: nhập hai lần cùng một thứ
- [ ] Danh sách: 0 phần tử, 1 phần tử, rất nhiều (phân trang, tìm, lọc, sắp xếp)
- [ ] File: sai loại, quá dung lượng, hỏng, trùng tên
- [ ] Tiền và số: đơn vị, làm tròn, thuế, giảm giá chồng nhau, tổng lệch 1 đồng

### 2.3 Quy tắc và trạng thái — _ISTQB: bảng quyết định, chuyển trạng thái_

- [ ] Quy tắc nhiều điều kiện → lập **bảng quyết định**, đủ mọi tổ hợp khả thi
- [ ] Đối tượng có trạng thái → lập **bảng trạng thái × hành động**, gồm cả ô _không được phép_
- [ ] Mỗi trạng thái có đường vào và đường ra (trừ trạng thái kết thúc), không bị kẹt
- [ ] Quy tắc đổi (giá, chính sách) thì dữ liệu cũ áp theo quy tắc nào?

### 2.4 Đồng thời và thời gian

- [ ] Hai người cùng sửa một bản ghi
- [ ] Bấm nút hai lần / gửi lại request → có bị tạo hai lần, trừ tiền hai lần?
- [ ] Tranh nhau tài nguyên có hạn (chỗ cuối, món cuối)
- [ ] Đang thao tác thì dữ liệu bị người khác xoá, khoá, đổi trạng thái
- [ ] Hết hạn, quá hạn, giữ chỗ tạm: ai xử lý, khi nào?
- [ ] Múi giờ, qua nửa đêm, cuối tháng, ngày 29/2, ngày lễ

### 2.5 Tích hợp và sự cố

- [ ] Hệ thống ngoài chậm, lỗi, trả sai, trả trùng, trả trễ
- [ ] Thành công một nửa (đã trừ tiền nhưng chưa tạo đơn): bù trừ, đối soát thế nào?
- [ ] Mất mạng, thử lại mấy lần, sau đó ai được báo?
- [ ] Thông báo: gửi cho ai, kênh nào, khi nào, gửi lỗi thì sao?

### 2.6 Vòng đời và vận hành

- [ ] Đối chiếu CRUD cho từng entity: ai tạo, xem, sửa, xoá
- [ ] Xoá thứ đang được nơi khác dùng
- [ ] Nhân sự nghỉ việc, chuyển phòng: việc dang dở giao cho ai?
- [ ] Dữ liệu cũ: chuyển đổi, nhập hàng loạt, giá trị thiếu
- [ ] Báo cáo, xuất file, tra cứu lịch sử
- [ ] Admin sửa sai dữ liệu bằng cách nào, có ghi vết không?
- [ ] Gian lận: người dùng có thể lợi dụng luồng này thế nào?

## 3. Nêu lên top 5 khái niệm sai lầm dễ mắc phải

| Hiểu sai | Hiểu đúng | Ví dụ | Hậu quả nếu nhầm |
| -------- | --------- | ----- | ---------------- |

- [ ] Đủ 5, xếp theo hậu quả từ nặng đến nhẹ
- [ ] Đã rà các cặp dễ lẫn: huỷ / xoá / vô hiệu hoá · role / chức danh · tạo / duyệt · ngày tạo / ngày hiệu lực

## 4. Khái quát hoá, đưa lên các entity, phân quyền dữ liệu như:

- Có bao nhiêu role, role đấy đã có trong hệ thống chưa
- Từng role đấy được làm gì
- Từng role đấy được xem những trường thông tin gì

### 4.1 Entity

- [ ] Danh sách entity, thuộc tính, khoá, quan hệ (1-1, 1-n, n-n) — vẽ `erDiagram`
- [ ] Chủ sở hữu của mỗi bản ghi (người / phòng ban / công ty)
- [ ] Phân loại từng trường: công khai · nội bộ · cá nhân · cá nhân nhạy cảm · bí mật

### 4.2 Role và quyền — _OWASP ASVS 5.0, chương V8_

| Role | Đã có? | Tạo | Xem | Sửa | Xoá | Duyệt | Xuất | Phạm vi bản ghi |
| ---- | ------ | --- | --- | --- | --- | ----- | ---- | --------------- |

| Trường                       | Role A | Role B | Role C |
| ---------------------------- | ------ | ------ | ------ |
| _(ghi Sửa / Xem / Che / Ẩn)_ |        |        |        |

- [ ] Gồm cả khách chưa đăng nhập, admin, hệ thống / job tự động
- [ ] Mặc định từ chối; chỉ cho phép điều được ghi rõ
- [ ] Quyền theo **chức năng**, theo **bản ghi** (đổi ID trên URL có xem được của người khác?) và theo **trường**
- [ ] Quyền đổi theo trạng thái (đã duyệt thì không sửa)
- [ ] Kiểm ở server, không chỉ ẩn nút; áp dụng cả API, file xuất, tìm kiếm, thông báo
- [ ] Người tạo có được tự duyệt không? (tách nhiệm)
- [ ] Một người nhiều role; uỷ quyền tạm thời; thu hồi quyền có hiệu lực ngay?
- [ ] Ai cấp quyền; nhật ký ghi ai làm gì, lúc nào, giá trị trước/sau

## 5. Vẽ flowchart bằng mermaid

- [ ] Luồng nghiệp vụ, chia `subgraph` theo role / hệ thống
- [ ] Mọi nút quyết định đủ nhánh và có nhãn
- [ ] Mọi nhánh đều đi tới điểm kết thúc, kể cả nhánh lỗi
- [ ] Thêm `stateDiagram-v2` cho đối tượng có trạng thái
- [ ] Thêm `sequenceDiagram` nếu có hệ thống ngoài
- [ ] Khớp với bảng ở mục 2 và 4

## 6. Yêu cầu phi chức năng — _ISO/IEC 25010:2023_

Ghi con số đo được, không ghi "nhanh", "dễ dùng".

- [ ] **Phù hợp chức năng:** làm đủ, đúng, và đúng việc người dùng cần?
- [ ] **Hiệu năng:** thời gian phản hồi, số người cùng lúc, lượng dữ liệu sau 3 năm
- [ ] **Tương thích:** trình duyệt, thiết bị, hệ thống phải kết nối
- [ ] **Khả năng tương tác (dễ dùng):** người mới tự làm được? chặn lỗi bấm nhầm? tiếp cận cho người khuyết tật (WCAG 2.2 AA)
- [ ] **Tin cậy:** thời gian được phép ngừng, sao lưu, khôi phục (RPO/RTO)
- [ ] **Bảo mật:** xác thực, mã hoá, nhật ký, chống lạm dụng
- [ ] **Bảo trì:** cái gì phải cấu hình được mà không sửa code?
- [ ] **Linh hoạt:** mở rộng quy mô, thêm chi nhánh, ngôn ngữ, loại tiền
- [ ] **An toàn:** hệ thống sai thì có gây hại người / tài sản? khi lỗi có dừng ở trạng thái an toàn?

## 7. Dữ liệu cá nhân — _Luật 91/2025/QH15, Nghị định 356/2025 (sửa bởi 392/2026)_

- [ ] Thu thập trường nào, **mục đích** gì, có trường nào thừa?
- [ ] Có dữ liệu nhạy cảm? (sức khoẻ, sinh trắc học, vị trí, tài chính – ngân hàng, ảnh căn cước, thông tin đăng nhập…)
- [ ] Đồng ý: không tick sẵn, lưu được bằng chứng ai – lúc nào – đồng ý gì; dữ liệu nhạy cảm phải báo rõ là nhạy cảm
- [ ] Chủ thể thực hiện được quyền: được biết, đồng ý/rút đồng ý, xem, sửa, được cung cấp, xoá, hạn chế, phản đối, yêu cầu bảo vệ, khiếu nại
- [ ] Hạn xử lý: phản hồi trong 2 ngày làm việc; thực hiện trong 10–20 ngày tuỳ loại (lâu hơn khi có bên thứ ba)
- [ ] Lưu bao lâu, sau đó xoá hay ẩn danh (cả bản sao lưu, log, file xuất)
- [ ] Chia sẻ cho bên thứ ba, chuyển ra nước ngoài (cloud, API ngoài)?
- [ ] Hồ sơ đánh giá tác động (thời hạn nộp 60 ngày)
- [ ] Sự cố lộ dữ liệu: ai phát hiện, ai báo, mốc 72 giờ
- [ ] Không dùng dữ liệu thật trong môi trường test

> Đây là danh sách gợi ý để phân tích, không thay cho tư vấn pháp lý. Ngành đặc thù (y tế, ngân hàng, thanh toán thẻ) có quy định riêng.

## 8. Kiểm tra chất lượng trước khi chốt — _IREB CPRE, ISO/IEC/IEEE 29148_

Từng yêu cầu:

- [ ] Đúng nhu cầu đã thống nhất · cần thiết · chỉ một nghĩa · đầy đủ · dễ hiểu · kiểm chứng được
- [ ] Mỗi câu một yêu cầu, khả thi

Cả bộ:

- [ ] Nhất quán · không trùng · không thiếu · dễ sửa · truy vết được · đúng mẫu
- [ ] Truy vết: mục tiêu → story → trường hợp → test case
- [ ] Người nghiệp vụ đã xác nhận bằng ví dụ thật

## 9. Câu hỏi mở

| #   | Câu hỏi | Hỏi ai | Hạn | Trả lời |
| --- | ------- | ------ | --- | ------- |

## Phụ lục: chuẩn và chứng chỉ tham khảo (tra ngày 25/12/2026)

| Chuẩn / chứng chỉ                                                                                                                                                                                                    | Dùng ở mục | Ghi chú                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | -------------------------------------------------- |
| [BABOK Guide v3](https://bacentric.com/babok-guide-explained/) — IIBA: ECBA, CCBA, CBAP                                                                                                                              | 0, 2       | Bản hiện hành                                      |
| [IREB CPRE Foundation 3.3.0](https://hub.ireb.org/media/pages/resources/cpre-foundation-level-syllabus/9c084b1cfd-1787039954/cpre_foundationlevel_syllabus_en_v.3.3.0.pdf)                                           | 8          | Tiêu chí chất lượng ở §3.8                         |
| [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/94091.html)                                                                                                                                                   | 8          | Đang có dự thảo bản mới                            |
| [ISTQB CTFL v4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)                                                                                                                     | 2          | Kỹ thuật thiết kế test, dùng để tìm trường hợp sót |
| [ISO/IEC 25010:2023](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf)                                                                                            | 6          | 9 đặc tính chất lượng                              |
| [OWASP ASVS 5.0](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x17-V8-Authorization.md)                                                                                                                          | 4          | Phân quyền                                         |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/)                                                                                                                                                                            | 6          | Tiếp cận                                           |
| [Luật 91/2025/QH15](https://thuvienphapluat.vn/van-ban/Bo-may-hanh-chinh/Luat-Bao-ve-du-lieu-ca-nhan-2025-so-91-2025-QH15-625628.aspx), [Nghị định 356/2025](https://yplawfirm.vn/van-ban/nghi-dinh-356-2025-nd-cp/) | 7          | Hiệu lực từ 01/01/2026                             |
