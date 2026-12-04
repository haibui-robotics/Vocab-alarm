# Vocab Alarm — hướng dẫn sử dụng đầy đủ

## Có gì mới trong bản này

- **Chế độ ôn Flashcards 3D cho từng chủ đề & tổng hợp tất cả chủ đề**: ngoài báo thức Alarmy và luyện tập trắc nghiệm, bạn có thể bấm **🃏 Flashcards** trên bất kỳ chủ đề nào hoặc bấm **🃏 Ôn Flashcards tất cả chủ đề** để lật thẻ 3D mượt mà (chạm thẻ hoặc `Space`), đổi chiều nhanh (`⇄ 2 chiều` / `Từ → Nghĩa` / `Nghĩa → Từ`), và đánh giá 3 mức kiểu Anki (**Quên** / **Hơi nhớ** / **Đã nhớ** — phím `1–3`) liên thông trực tiếp với lịch lặp lại ngắt quãng SM-2.
- **100% Trắc nghiệm 4 đáp án & Ngẫu nhiên 2 chiều (Anh → Việt / Việt → Anh)**: bỏ hoàn toàn chế độ gõ tay (tránh chấm sai oan với từ đa nghĩa hoặc khác dấu). Mặc định mỗi câu hỏi tự động chọn ngẫu nhiên chiều **Anh → Việt** hoặc **Việt → Anh** (có nhãn màu rõ ràng cho từng câu, vẫn cho chọn riêng 1 chiều nếu muốn). Đáp án nhiễu tự lọc trùng nghĩa và loại bỏ từ đồng nghĩa ở chiều Việt → Anh; hỗ trợ chọn nhanh bằng phím `1–4` trên máy tính.
- **Thay `box 0–3` bằng Lặp lại ngắt quãng (Spaced Repetition SM-2 / Ebbinghaus)**:
  - Trả lời đúng sẽ giãn dần khoảng cách ôn theo đường cong quên lãng: **1 ngày → 3 ngày → 7 ngày → nhân theo hệ số dễ nhớ (`ease`, ví dụ 18 ngày → 47 ngày...)**.
  - Trả lời sai sẽ đặt lại chu kỳ ôn ngay, giảm nhẹ hệ số `ease` (để các lần sau gặp lại dày hơn) và đưa lại vào hàng đợi với chiều hỏi + vị trí đáp án được xáo trộn mới.
  - Dữ liệu cũ dùng `box 0–3` được tự động chuyển đổi sang lịch ngắt quãng mà không mất tiến độ.
- **Chế độ Alarmy (Khắt khe — bật sẵn cho báo thức)**:
  - Khi đến giờ báo thức, **chuông sẽ kêu lớn** (phát bằng WAV `<audio>` + Media Session API để tối ưu chạy nền khi chuyển app/khóa màn hình trên Android PWA).
  - Bấm **"▶ Bắt đầu trả lời"** để **tạm ngừng chuông** và mở thanh đếm ngược **10 giây** (tùy chỉnh 10s / 15s / 20s / 30s hoặc kêu suốt ở màn "Sửa khung giờ"). Mỗi thao tác gõ/chọn đáp án/chuyển câu sẽ tự làm mới bộ đếm; nếu **quá 10 giây không thao tác** (kể cả khi bạn thoát ra khỏi app rồi quay lại), **chuông lập tức kêu lại và đặt lại tiến độ về 0/N — bắt trả lời lại từ đầu!**
  - **Không cho bỏ qua từ sai** (phải trả lời đúng hết 100% mới tắt hẳn), tự khôi phục chuông nếu tải lại trang, chặn nút Quay lại, giữ màn hình sáng (Wake Lock), bật rung và vẫn hỏi ôn tập ngẫu nhiên kể cả khi chủ đề đã thuộc 100%.
- **Tối ưu hiệu năng toàn diện**:
  - Xóa 3 file thư viện trùng lặp (~2.3 MB) ở thư mục gốc và chuyển sang **lazy-load** cho thư viện Excel/PDF (chỉ tải khi thực sự bấm nhập file) → mở app nhanh hơn hẳn.
  - Tối ưu Service Worker (`sw.js`): dùng chiến lược **Network-first** cho `index.html` (nhận bản mới ngay lần mở đầu), không precache 2.3 MB thừa và không chặn API GitHub.
  - Dùng **Event Delegation**, thu gọn chủ đề dạng Accordion, ô tìm kiếm nhanh và phân trang 40 từ/lần trong màn "Quản lý từ vựng" → mượt ngay cả khi có hàng nghìn từ.
  - Tối ưu thuật toán lọc trùng khi nhập Excel/PDF/Text xuống `O(N)` bằng `Map` và dùng `ETag` (`304 Not Modified`) cho đồng bộ GitHub Gist để tiết kiệm băng thông/pin.
- **Sửa các lỗi logic**: sửa lỗi xóa chủ đề bị hồi sinh & trùng ID khi đồng bộ (dùng ID duy nhất + tombstone), kiểm tra `res.ok` khi đẩy Gist, xóa hẳn token khi bấm Ngắt kết nối, sửa lỗi rò rỉ còi báo thức, sửa báo thức qua nửa đêm `00:00`, reset `lastTriggeredDate` khi đổi giờ báo thức, không phạt khi bấm kiểm tra ô trống, và giữ nguyên từ tiếng Anh có dấu gạch nối (như `well-known`) khi nhập nhanh.

- **Tách hành vi theo chiều học**: chiều **Anh → Việt** ở chế độ thường/luyện tập giữ cơ chế cũ (gõ sai 2 lần đầu nhắc "thử lại", sai lần 3 mới gợi ý đáp án, và sai đủ 3 lần thì bỏ qua từ đó, ưu tiên hỏi lại ở lượt sau). Ở **Chế độ Alarmy** hoặc chiều **Việt → Anh**, không bỏ qua từ sai — phải trả lời đúng lại mới xong.

- **Chuyển câu bằng tay thay vì tự động sau 900ms**: trước đây sau khi trả lời (đúng hoặc sai), app tự chuyển sang từ tiếp theo sau đúng 0.9 giây — quá nhanh để kịp đọc đáp án đúng vừa hiện ra, đặc biệt ở chế độ gõ tay. Giờ sau khi trả lời, app dừng lại và hiện nút **"Tiếp tục →"** — đọc xong đáp án lúc nào thì bấm lúc đó mới chuyển sang từ kế tiếp (hoặc nhấn phím Enter trên bàn phím ngoài nếu có).

- **Sửa lỗi kẹt mãi mãi ở 1 từ nếu cứ trả lời sai**: trước đây từ nào trả lời sai sẽ bị đẩy lùi lại hỏi tiếp trong hàng đợi, và cứ sai mãi thì hàng đợi không bao giờ hết — không thể coi là "hoàn thành" bài tập/tắt được chuông. Giờ nếu 1 từ bị trả lời sai đủ **3 lần** (tính dồn trong cùng lượt, kể cả bị hỏi lại nhiều lần), app sẽ coi như xong lượt này với từ đó (không bắt lặp vô hạn nữa), và đánh dấu để **ưu tiên hỏi lại từ đó đầu tiên** ở lượt chuông/luyện tập kế tiếp của chủ đề này.
- **Gõ tay: chỉ gợi ý đáp án sau khi sai từ 3 lần trở lên**: trước đây ở chế độ gõ tay (box 2+ hoặc chiều Việt → Anh), hễ gõ sai 1 lần là app hiện luôn đáp án đúng — hơi dễ, và cũng không công bằng vì không phải lúc nào gõ cũng khớp chính xác 100% với từ đã nhập. Giờ 2 lần sai đầu chỉ hiện "Sai rồi, thử lại nhé — gõ sai còn X lần nữa sẽ được gợi ý", đến lần sai thứ 3 trở đi mới hiện đáp án đúng. Bộ đếm này tính dồn cho từng từ trong 1 lượt chuông/luyện tập (kể cả khi từ đó bị đẩy lùi lại hỏi sau), và reset về 0 khi bắt đầu lượt mới.

- **Sửa lỗi chuông không kêu đúng giờ**: trước đây app chỉ tự kiểm tra giờ khi bạn đang đứng ở màn hình chính — nếu đúng lúc đó bạn đang ở màn "Quản lý từ vựng" hoặc "Đồng bộ", chuông sẽ bị lỡ. Giờ app kiểm tra giờ dù bạn đang ở màn nào (trừ lúc chuông đang reo), kiểm tra ngay khi mở lại app/quay lại tab, và quét mỗi 10 giây thay vì 15 giây.
- **Sửa lỗi thư viện đọc PDF/Excel không tải được**: các file thư viện giờ đã đúng vị trí trong thư mục `vendor/` khớp với đường dẫn app đang gọi tới.
- **Chuông to và gắt hơn**: đổi từ 1 tông sine nhẹ sang 2 tông sawtooth/square xen kẽ kiểu "tít... TÍT" của đồng hồ báo thức thật, âm lượng tăng đáng kể (có giới hạn để không bị vỡ tiếng).
- **Trộn hình thức câu hỏi theo độ khó**: từ ở box 0-1 vẫn hỏi trắc nghiệm 4 đáp án; từ ở box 2 (sắp thuộc, chỉ còn 1 lần đúng nữa là hoàn thành) chuyển sang **gõ tay** nghĩa của từ — không còn đáp án để đoán, buộc phải nhớ thật.
- **Tách 2 chế độ luyện tập**: 
  - **Báo thức** (như cũ): tự kêu đúng giờ đã đặt, có còi, phải trả lời đúng hết mới tắt được.
  - **Luyện tập tự do** (mới): bấm nút "▶ Luyện tập" trên bất kỳ chủ đề nào ở màn hình chính, làm bài y hệt (cùng cơ chế box, cùng trộn trắc nghiệm/gõ tay) nhưng không có còi, không khoá màn hình — thoát bất cứ lúc nào bằng nút ✕.
- **Tự động ôn lại từ đã thuộc sau 1 tuần**: trước đây từ đạt box 3 bị loại vĩnh viễn khỏi hàng đợi, dễ bị quên theo thời gian vì không bao giờ được hỏi lại. Giờ nếu 1 từ đã thuộc quá 7 ngày mà chưa được ôn, nó tự lùi về box 2 và quay lại hàng đợi ở lượt chuông/luyện tập tiếp theo.
- **Sửa lỗi trắc nghiệm bị trùng đáp án**: trước đây nếu 2 từ khác nhau trong cùng chủ đề có nghĩa trùng hoặc gần trùng nhau, 4 đáp án trắc nghiệm có thể bị lặp (kể cả lặp với đáp án đúng). Giờ đáp án nhiễu được lọc trùng theo nghĩa (không phân biệt hoa/thường, khoảng trắng thừa) trước khi chọn ngẫu nhiên.
- **Tiến độ học thuộc (box/%) không còn đồng bộ giữa các máy**: trước đây mỗi lần trả lời câu hỏi, box và % học thuộc bị đẩy lên kho và ghi đè qua lại giữa các máy, nên các máy luôn hiện cùng 1 tiến độ. Giờ đồng bộ chỉ áp dụng cho **nội dung từ vựng** (tên chủ đề, từ, cách đọc, nghĩa) — mỗi máy tự giữ box/% học thuộc riêng của mình. Xem chi tiết ở mục 3 bên dưới.
- **Thêm chiều hỏi Việt → Anh (luyện nói/phản xạ)**: trước đây app chỉ hỏi 1 chiều — hiện từ tiếng Anh, hỏi nghĩa tiếng Việt. Giờ có thêm chiều ngược lại: app hiện **nghĩa tiếng Việt**, bạn phải **gõ lại đúng cụm tiếng Anh** như đã nhập trong template — phù hợp để luyện phản xạ nói các cụm tiếng Anh thông dụng thay vì chỉ nhận diện nghĩa. Chọn chiều ngay trên nút "▶ Anh → Việt" / "▶ Việt → Anh" ở mỗi chủ đề khi luyện tập tự do, hoặc đặt cố định cho từng khung giờ báo thức ở màn "Sửa khung giờ" (mục "Chiều hỏi").
- **Giới hạn tối đa 20 từ mỗi lượt**: trước đây nếu 1 chủ đề có vài trăm từ, chuông reo sẽ bắt trả lời đúng hết toàn bộ số từ chưa thuộc mới tắt được — rất mất thời gian. Giờ mỗi lượt chuông hoặc luyện tập chỉ chọn ngẫu nhiên tối đa 20 từ trong số từ chưa thuộc; trả lời hết 20 từ đó là xong, không cần đụng tới cả chủ đề trong 1 lần. Các lượt sau sẽ ngẫu nhiên chọn 20 từ khác, nên qua nhiều lượt vẫn xoay vòng ôn hết cả chủ đề.
- **Sửa lỗi từ vựng bị lặp khi nhập Excel/CSV nhiều lần**: trước đây mỗi lần bấm "Xác nhận nhập" đều thêm mới toàn bộ các dòng đọc được, kể cả khi trùng với từ đã có sẵn trong chủ đề — nhập lại cùng 1 file (hoặc file có từ trùng) nhiều lần sẽ khiến từ đó xuất hiện lặp lại nhiều bản trong danh sách. Giờ app so khớp theo cột "Từ" (không phân biệt hoa/thường, khoảng trắng thừa) với từ đã có trong chủ đề — nếu trùng, chỉ cập nhật lại cách đọc/nghĩa (giữ nguyên box/tiến độ đang học), không tạo thêm bản ghi mới. Áp dụng cho cả 2 cách nhập: file Excel/CSV và dán tay "Nhập nhanh nhiều từ".

Nhớ làm theo mục "Cập nhật app đã cài" bên dưới để đưa bản này lên GitHub và tải lại trên điện thoại.

## Cập nhật app đã cài (nếu bạn đã upload bản trước lên GitHub)

1. Vào lại repo trên GitHub → bấm dấu "+" cạnh nút "<> Code" → "Upload files".
2. Giải nén file zip mới nếu chưa giải nén. Kéo thả **toàn bộ nội dung bên trong thư mục đã giải nén** (bao gồm cả thư mục con `vendor/` chứa 2 file `pdf.min.js` và `pdf.worker.min.js`) vào ô upload — GitHub sẽ giữ đúng cấu trúc thư mục. Các file trùng tên sẽ tự ghi đè.
3. Bấm "Commit changes".
4. Trên iPhone, tắt hẳn app Vocab Alarm rồi mở lại — app sẽ tự tải bản mới nhờ service worker.

Không mất dữ liệu từ vựng hay khung giờ báo thức đã lưu.

## 1. Thêm / chỉnh bộ từ vựng

Mở app → bấm icon bút **✎** ở góc trên bên phải màn hình chính.

- **Thêm chủ đề mới**: gõ tên vào ô trên cùng → bấm "Tạo".
- **Thêm từng từ**: trong mỗi chủ đề, gõ "từ mới" + "nghĩa" ở ô cuối → bấm "Thêm".
- **Sửa từ có sẵn**: gõ trực tiếp vào ô từ/nghĩa trong danh sách, app tự lưu khi bạn rời khỏi ô đó.
- **Xoá từ**: bấm dấu ✕ cạnh từ đó.
- **Xoá cả chủ đề**: bấm "Xoá chủ đề" ở đầu khối chủ đề đó.

### Nhập nhanh nhiều từ (dán tay)

Bấm **"Nhập nhanh nhiều từ"**, dán danh sách theo định dạng mỗi dòng một từ:
```
apple - quả táo
banana - quả chuối
negotiate - đàm phán
```
rồi bấm "Nhập vào chủ đề".

### Nhập từ file Excel / CSV (khuyên dùng — dễ và chính xác nhất)

Đây là cách đơn giản và đáng tin cậy nhất, thay thế cho việc đọc PDF vốn hay bị lỗi định dạng.

1. Ở đầu màn hình "Quản lý từ vựng", bấm **"Tải template mẫu"** để tải file `vocab-template.xlsx` về máy.
2. Mở bằng Excel, Numbers, hoặc Google Sheets. File có sẵn ví dụ mẫu và 1 sheet "Hướng dẫn" giải thích từng cột. 4 cột gồm:
   - **Chủ đề**: tên chủ đề — có thể trộn nhiều chủ đề khác nhau trong cùng 1 file, kể cả tách riêng theo ngôn ngữ (ví dụ "Tiếng Anh - Công việc" và "Tiếng Nhật - N5").
   - **Từ**: từ vựng (tiếng Anh, tiếng Nhật, hay bất kỳ ngôn ngữ nào).
   - **Cách đọc**: không bắt buộc — hữu ích cho tiếng Nhật (ghi romaji hoặc hiragana để nhớ cách đọc kanji), để trống nếu không cần như với tiếng Anh.
   - **Nghĩa**: nghĩa tiếng Việt — bắt buộc.
3. Xoá các dòng ví dụ, điền bộ từ của bạn, giữ nguyên dòng tiêu đề. Lưu file dạng `.xlsx`, hoặc "Save As" sang `.csv` nếu muốn.
4. Quay lại app, bấm **"Chọn file để nhập"**, chọn file vừa lưu.
5. App hiện danh sách xem trước (bao nhiêu từ, chủ đề nào là mới) — kiểm tra rồi bấm **"Xác nhận nhập"**. Nếu chủ đề đã tồn tại, các từ mới sẽ được thêm vào chủ đề đó; nếu chưa có, app tự tạo chủ đề mới. Từ nào trùng với từ đã có sẵn (so theo cột "Từ") sẽ được cập nhật cách đọc/nghĩa thay vì tạo thêm bản ghi mới — nên nhập lại cùng 1 file để cập nhật hoặc bổ sung thêm từ là an toàn, không lo bị nhân đôi.

Cách đọc (romaji/hiragana) sẽ hiện nhỏ bên dưới từ khi làm quiz và trong danh sách quản lý, tiện cho việc học tiếng Nhật.

### Nạp từ vựng từ file PDF (dự phòng, khi không có sẵn file Excel/CSV)

Bấm **"Nạp từ file PDF"** trong khối chủ đề tương ứng, chọn file PDF trên máy (hoặc từ iCloud/Files app). App sẽ tự đọc toàn bộ văn bản trong PDF ngay trên máy bạn (không gửi lên server nào, không cần mạng sau khi đã cài) và cố gắng tách mỗi dòng thành "từ - nghĩa" nếu PDF có định dạng kiểu bảng hoặc danh sách rõ ràng (ví dụ: `apple - quả táo`, `apple: quả táo`, hoặc hai cột cách nhau bằng tab/nhiều khoảng trắng).

Sau khi đọc xong, nội dung sẽ tự điền vào ô văn bản để bạn **xem lại và sửa tay trước khi nhập** — việc trích xuất tự động từ PDF không phải lúc nào cũng chính xác 100% (đặc biệt với PDF ảnh/scan không có lớp văn bản, hoặc bảng nhiều cột phức tạp), nên hãy kiểm tra kỹ từng dòng, xoá dòng thừa hoặc gõ lại nếu bị tách sai, rồi mới bấm "Nhập vào chủ đề".

Lưu ý: PDF dạng ảnh scan (không chọn/copy được chữ) sẽ không đọc được chữ, vì tính năng này chỉ trích xuất văn bản có sẵn, không có OCR nhận diện chữ trong ảnh.

## 2. Thiết lập nhiều khung giờ báo thức

Ở màn hình chính, mục "Các khung giờ báo thức":
- Bấm **"+ Thêm khung giờ"** để tạo một khung giờ mới — sẽ mở giao diện chọn giờ kiểu bánh xe cuộn quen thuộc của iPhone (chạm vào ô giờ), chọn chủ đề từ vựng áp dụng cho khung giờ đó, chọn **Chiều hỏi** (Anh → Việt hoặc Việt → Anh), rồi bấm "Lưu khung giờ".
- Mỗi khung giờ hiển thị thành 1 thẻ riêng: giờ, tên chủ đề, nút bật/tắt (switch cam), nút "Sửa", nút "Xoá", và nút "Thử chuông này" để mô phỏng ngay không cần chờ đúng giờ.
- Tắt switch để tạm dừng một khung giờ mà không cần xoá hẳn.
- Có thể tạo bao nhiêu khung giờ tuỳ ý — sáng, trưa, tối... mỗi khung giờ gắn với một chủ đề từ vựng khác nhau nếu muốn.
- Bấm **"Bật thông báo nhắc giờ báo thức"** một lần để cho phép app gửi thông báo — Safari sẽ hỏi xin quyền, bấm Allow.

App tự kiểm tra giờ mỗi 10 giây khi đang mở, dù bạn đang ở màn hình nào — đến đúng giờ của bất kỳ khung giờ nào đang bật, chuông sẽ tự kêu (có âm thanh còi thật) và hiện câu hỏi từ vựng của chủ đề gắn với khung giờ đó theo đúng chiều hỏi đã chọn. Mỗi lượt chỉ hỏi tối đa 20 từ (ngẫu nhiên trong số từ chưa thuộc, dù chủ đề có nhiều hơn) — chuông không tắt được cho đến khi trả lời đúng hết 20 từ đó.

## 3. Đồng bộ dữ liệu giữa nhiều thiết bị

App dùng chính tài khoản GitHub của bạn để lưu 1 kho dữ liệu riêng tư (gọi là Gist) làm nơi trung chuyển — không cần Firebase hay server nào khác.

**Đồng bộ chỉ áp dụng cho nội dung từ vựng** (tên chủ đề, từ, cách đọc, nghĩa) — thêm/sửa/xoá từ hoặc chủ đề trên máy này sẽ xuất hiện trên các máy khác. **Box (0-3) và % học thuộc của từng từ là riêng của từng máy, không đồng bộ** — vì mỗi máy phản ánh việc bạn thực sự đã ôn tập bao nhiêu lần trên chính máy đó; tự đồng bộ tiến độ dễ gây nhầm lẫn (trả lời đúng trên điện thoại lại làm "thuộc" luôn trên máy tính bảng dù chưa từng làm bài ở đó). Báo thức (khung giờ) cũng luôn là riêng của từng máy, không đồng bộ, như trước.

Khi 2 máy có cùng 1 từ (khớp theo id nội bộ của từ), sửa nghĩa/cách đọc trên máy A sẽ cập nhật sang máy B nhưng **giữ nguyên box đang có trên máy B**. Nếu máy khác thêm từ mới, từ đó xuất hiện trên máy này ở box 0 (vì máy này chưa từng học nó).

Bấm icon đám mây **☁** ở góc trên bên phải màn hình chính (bên cạnh icon bút ✎) để vào màn hình "Đồng bộ thiết bị".

**Trên máy đầu tiên (máy có dữ liệu gốc):**
1. Vào GitHub → bấm ảnh đại diện góc trên phải → **Settings** → **Developer settings** (cuối menu bên trái) → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
2. Đặt tên tuỳ ý, tick vào ô quyền **gist**, bấm **Generate token**.
3. Copy chuỗi bắt đầu bằng `ghp_` (chỉ hiện 1 lần, nhớ copy ngay).
4. Dán vào ô Token trong app → bấm **"Tạo kho dữ liệu mới"**. App sẽ tạo 1 Gist riêng tư chứa dữ liệu hiện tại và hiện ra **Gist ID**.
5. Copy Gist ID này để dùng ở bước tiếp theo trên máy khác.

**Trên các máy tiếp theo:**
1. Làm bước 1-3 ở trên để lấy Token (có thể dùng chung 1 token cho nhiều máy, hoặc tạo token riêng — đều được).
2. Dán Token + dán Gist ID đã copy từ máy đầu tiên → bấm **"Kết nối vào kho có sẵn"**. Nội dung từ vựng từ máy đầu sẽ được tải về và gộp vào máy này; box/% học thuộc đang có sẵn trên máy này (nếu có) được giữ nguyên, không bị ghi đè.

Sau khi kết nối, app tự động:
- Đẩy nội dung từ vựng lên kho mỗi khi bạn thêm/sửa/xoá từ hoặc chủ đề (không đẩy box/% học thuộc, không đẩy báo thức).
- Kiểm tra kho mỗi 30 giây trong lúc app đang mở, tự gộp về nếu máy khác vừa cập nhật nội dung mới hơn.

Vì chỉ nội dung (tên chủ đề/từ/nghĩa) mới đồng bộ và được gộp theo từng từ, việc sửa từ vựng gần như cùng lúc trên 2 máy hiếm khi mất dữ liệu của nhau — trừ trường hợp cùng 1 từ bị sửa khác nhau trên 2 máy cùng lúc thì bản cập nhật sau sẽ thắng cho riêng từ đó.

Token này chỉ có quyền với Gist, không đụng được vào các repo/code khác của bạn — an toàn để lưu trong app trên máy cá nhân.

## 4. Giới hạn quan trọng cần biết

iOS chỉ cho app **đang mở, đang ở màn hình trước mặt** tự kiểm tra giờ và kêu chuông — ngay khi bạn chuyển sang app khác (Facebook, nhắn tin...) hoặc tắt màn hình, iOS **tạm dừng hoàn toàn** việc chạy code của app, nên bộ đếm giờ bên trong ngừng chạy cho đến khi bạn mở lại app. Đây là giới hạn của Apple áp dụng cho **mọi** web app, không có cách nào bật app chạy ngầm thật sự nếu không viết app native. Bản cập nhật này đã nới khung kiểm tra giờ rộng hơn (trong vòng 20 phút sau giờ hẹn, thay vì phải đúng chính xác từng phút) và tự kiểm tra ngay khi bạn mở lại app, để giảm khả năng bị lỡ mất giờ báo do app bị tạm dừng đúng lúc đó — nhưng không loại bỏ được hoàn toàn giới hạn nền tảng này.

Về **âm thanh**: bản cập nhật này đã "mở khoá" quyền phát âm thanh ngay từ lần đầu bạn chạm vào app (do trình duyệt chặn phát âm thanh tự động nếu không có thao tác chạm trước đó), nên chuông tự kích hoạt giờ sẽ phát ra tiếng bình thường miễn là bạn đã từng chạm vào app ít nhất 1 lần sau khi mở nó trong phiên đó.

Cách khắc phục thực tế tối ưu nhất cho **iPhone**, kết hợp 2 lớp (không cần Mac, không hết hạn):
1. Vào Vocab Alarm bằng **Safari** → mở màn **Sửa** của khung giờ báo thức → bấm **Copy link** ở mục *"Link mở thẳng chuông cho iPhone Shortcuts"* (có dạng `https://.../index.html?ring=1`).
2. Đặt báo thức bằng app **Đồng hồ (Clock)** có sẵn của iPhone (nên đặt thêm 1 báo thức dự phòng cách 5 phút để chống ngủ tiếp).
3. Mở app **Phím tắt (Shortcuts)** → tab **Tự động hóa (Automation)** → `+` → **Báo thức (Alarm)** → chọn **Khi bị dừng (Is Stopped)** → chọn đúng báo thức đó → **Chạy ngay lập tức (Run Immediately)**.
4. Thêm 2 hành động:
   - **Đặt âm lượng (Set Volume)** → `85%`.
   - **Mở URL (Open URLs)** → dán link `?ring=1` vừa copy.
5. Khi tắt chuông Đồng hồ iPhone xong, Shortcuts lập tức bật loa và đẩy thẳng sang màn hình **Alarmy 10 giây** của Vocab Alarm (nhớ lưu bộ từ trên **Safari** hoặc bật đồng bộ GitHub Gist vì Safari và icon PWA lưu dữ liệu tách biệt trên iOS).

Cách này không hoàn hảo 100% như app native, nhưng đủ dùng chắc chắn cho mục đích cá nhân.

Lưu ý về bản cập nhật chuông to hơn: âm lượng thực tế phát ra vẫn bị giới hạn bởi **nút chỉnh âm lượng vật lý của máy** và chế độ rung/im lặng — app chỉ có thể tăng âm lượng tối đa trong giới hạn mà hệ điều hành cho phép trình duyệt, không thể vượt qua nút gạt im lặng của iPhone.

Về việc app tự kiểm tra giờ ở mọi màn hình: điều này giảm khả năng bị lỡ chuông khi bạn đang thao tác trong app (sửa từ vựng, vào màn đồng bộ...), nhưng **không** loại bỏ giới hạn nền tảng đã nêu ở trên — nếu bạn rời hẳn sang app khác hoặc tắt màn hình, iOS vẫn tạm dừng code của app như cũ.

## 5. Cơ chế ghi nhớ — Lặp lại ngắt quãng (Spaced Repetition)

Thay vì chia cố định theo `box 0–3`, mỗi từ được quản lý bằng lịch **lặp lại ngắt quãng (SM-2 / Ebbinghaus)**:
- **Trả lời đúng**: khoảng cách đến lần ôn tiếp theo tự động giãn dần: **1 ngày → 3 ngày → 7 ngày → `interval × ease`** (18 ngày, 47 ngày... tối đa 365 ngày) để củng cố trí nhớ dài hạn đúng lúc sắp quên.
- **Trả lời sai**: chu kỳ đặt lại từ đầu, hệ số dễ nhớ (`ease`) giảm nhẹ để từ khó được lặp lại dày hơn, đồng thời từ đó bị đẩy lại vào hàng đợi trong cùng lượt với chiều hỏi và vị trí đáp án được xáo trộn mới.
- **Thứ tự ưu tiên khi tạo bài**: từ quá hạn ôn lâu nhất → từ mới / từ vừa quên → nếu chưa có từ nào đến hạn mà đến giờ báo thức (hoặc bạn bấm luyện tập thêm), app tự chọn các từ sắp đến hạn nhất để ôn sớm (không làm lệch lịch gốc).
- **Hình thức câu hỏi**: 100% **trắc nghiệm 4 đáp án**, mặc định **ngẫu nhiên 2 chiều Anh → Việt và Việt → Anh** (tự lọc bỏ đáp án trùng nghĩa và từ đồng nghĩa).
