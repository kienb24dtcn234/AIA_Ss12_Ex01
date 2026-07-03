# BÀI TẬP 01: PHÂN TÍCH NGHIỆP VỤ MỞ TÀI KHOẢN eKYC — ABC BANK

**Sinh viên:** Nguyễn Thế Kiên — PTIT232  
**Vai trò:** Senior Business Analyst (FinTech & Digital Banking)

---

## 1. ACTORS (CÁC TÁC NHÂN THAM GIA HỆ THỐNG)

| Actor | Phân loại | Mô tả vai trò & Trách nhiệm |
|---|---|---|
| **Khách hàng cá nhân (Customer)** | Nhân vật chính (Primary Actor) | Người dùng cuối thực hiện tải app, đăng ký thông tin cá nhân, chụp ảnh CCCD, quét khuôn mặt để tự mở tài khoản thanh toán trực tuyến. |
| **Giao dịch viên (Manual Reviewer / Risk Officer)** | Nhân vật phụ (Secondary Actor) | Nhân viên ngân hàng chịu trách nhiệm xử lý các hồ sơ ngoại lệ (rơi vào vùng nghi ngờ - Grey Zone), thực hiện đối chiếu thủ công để phê duyệt hoặc từ chối nhằm đảm bảo tính an toàn nhưng không làm gián đoạn trải nghiệm khách hàng. |
| **Hệ thống eKYC (eKYC Engine)** | Hệ thống (System Actor) | Hệ thống thông minh tích hợp công nghệ OCR (nhận diện ký tự quang học), Liveness Check (kiểm tra thực thể sống) và Face Matching (đối chiếu khuôn mặt) để tự động hóa khâu xác thực. |
| **Cơ sở dữ liệu Quốc gia (C06 - Bộ Công an)** | Hệ thống bên ngoài (External System) | Cung cấp dịch vụ API đối chiếu thông tin định danh và tính hợp lệ của CCCD gắn chip với cơ sở dữ liệu dân cư quốc gia. |
| **Hệ thống Core Banking** | Hệ thống (System Actor) | Tiếp nhận yêu cầu mở tài khoản từ hệ thống eKYC, tự động tạo hồ sơ khách hàng (CIF), cấp số tài khoản thanh toán và phát hành thẻ phi vật lý ngay lập tức. |

---

## 2. BUSINESS FLOW (LUỒNG NGHIỆP VỤ CHI TIẾT)

### A. Luồng nghiệp vụ chuẩn (Happy Path - Zero Manual Operation)
Luồng này áp dụng khi khách hàng cung cấp giấy tờ chuẩn, khuôn mặt khớp hoàn toàn và hệ thống tự động xử lý từ đầu đến cuối mà không cần con người can thiệp:
1. **Khởi động:** Khách hàng tải ứng dụng ABC Bank từ App Store/Google Play, chọn chức năng "Mở tài khoản trực tuyến".
2. **Xác thực ban đầu:** Khách hàng nhập Số điện thoại và Email cá nhân. Hệ thống gửi mã OTP SMS đến số điện thoại đăng ký. Khách hàng nhập chính xác OTP để kích hoạt tiến trình eKYC.
3. **Chụp ảnh giấy tờ:** Khách hàng thực hiện chụp ảnh mặt trước và mặt sau của CCCD gắn chip (hoặc quét NFC đối với điện thoại hỗ trợ).
4. **Xử lý OCR:** Hệ thống eKYC tự động phân tích hình ảnh, nhận diện tính hợp lệ của giấy tờ và trích xuất thông tin cá nhân (Họ tên, Số CCCD, Ngày sinh, Quê quán, Địa chỉ thường trú, Ngày hết hạn).
5. **Xác thực khuôn mặt (Liveness Check):** Khách hàng đưa camera trước lên quét khuôn mặt theo hướng dẫn động (Passive/Active Liveness Check như mỉm cười, quay đầu sang trái/phải) để chứng minh đang thực hiện trực tiếp.
6. **Đối chiếu chéo (Verification & Matching):**
   - Hệ thống so sánh ảnh chụp khuôn mặt thực tế với ảnh chân dung trên CCCD (Face Matching).
   - Hệ thống gửi truy vấn API sang Cơ sở dữ liệu C06 Bộ Công an để kiểm tra tính hợp pháp của thông tin CCCD.
7. **Phê duyệt tự động:** Điểm Face Matching đạt chuẩn (≥ 85%), Liveness đạt (Pass), thông tin khớp hoàn toàn với C06.
8. **Cấp tài khoản:** Hệ thống eKYC gọi API sang Core Banking để tạo CIF, cấp số tài khoản và kích hoạt tài khoản thanh toán trực tuyến cho khách hàng.
9. **Thông báo:** Màn hình ứng dụng hiển thị thông báo mở tài khoản thành công kèm thông tin số tài khoản. Hệ thống gửi Email và tin nhắn SMS xác nhận.

### B. Luồng ngoại lệ & Fallback (Exception Flows)
* **Trường hợp 1: Chụp ảnh CCCD bị lỗi (mờ, mất góc, lóa sáng)**
  * *Xử lý:* Hệ thống hiển thị cảnh báo cụ thể (ví dụ: "Ảnh bị lóa sáng, vui lòng chụp lại") và cho phép khách hàng chụp lại tối đa 3 lần. Nếu vẫn không được, hệ thống sẽ từ chối luồng tự động và hướng dẫn khách hàng ra quầy.
* **Trường hợp 2: Liveness Check phát hiện giả mạo (sử dụng ảnh in, video phát lại)**
  * *Xử lý:* Hệ thống lập tức từ chối, khóa luồng đăng ký của số điện thoại và thiết bị đó trong vòng 30 phút, đồng thời ghi nhận vào hệ thống cảnh báo gian lận (Anti-fraud log).
* **Trường hợp 3: Điểm Face Matching nằm trong vùng nghi ngờ (Grey Zone - từ 70% đến dưới 85%)**
  * *Xử lý:* Hệ thống tạm dừng luồng tự động, tạo hồ sơ trạng thái "Chờ duyệt thủ công" (Pending Manual Review) và chuyển hồ sơ vào hàng đợi của Giao dịch viên.
* **Trường hợp 4: Kết nối API C06 hoặc Core Banking bị gián đoạn**
  * *Xử lý:* Hệ thống hiển thị thông báo lỗi hệ thống thân thiện, đề xuất khách hàng thử lại sau hoặc lưu thông tin tạm thời để xử lý hậu kiểm (Batch job) khi kết nối được khôi phục.

---

## 3. FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG)

* **FR-01: Đăng ký & Xác thực OTP**
  * Hệ thống phải cho phép khách hàng nhập số điện thoại và email.
  * Hệ thống phải gửi mã OTP qua SMS/Voice OTP và xác thực trong thời hạn hiệu lực 120 giây.
* **FR-02: Chụp ảnh & Trích xuất thông tin (OCR)**
  * Hệ thống phải tự động nhận diện khung ảnh CCCD và hướng dẫn người dùng chụp đúng góc độ, đủ ánh sáng.
  * Hệ thống phải trích xuất chính xác các trường thông tin trên CCCD bằng công nghệ OCR tiếng Việt.
  * Hệ thống phải cho phép khách hàng sửa đổi một số thông tin trích xuất bị sai lệch (như Địa chỉ thường trú), nhưng **không được phép** chỉnh sửa các thông tin cốt lõi (Số CCCD, Họ tên, Ngày sinh).
* **FR-03: Nhận diện sinh trắc học & Liveness Check**
  * Hệ thống phải hướng dẫn khách hàng di chuyển camera trước để quét khuôn mặt 3D.
  * Hệ thống phải phân tích và phát hiện các hành vi gian lận dạng Presentation Attack (ảnh tĩnh, video phát lại, mặt nạ).
* **FR-04: Đối chiếu chéo dữ liệu**
  * Hệ thống phải tính toán điểm tương đồng (Matching Score) giữa khuôn mặt quét trực tiếp và khuôn mặt trên CCCD.
  * Hệ thống phải gửi thông tin CCCD sang cổng kết nối C06 để xác thực tính chính xác của dữ liệu dân cư.
* **FR-05: Định tuyến phê duyệt thủ công (Manual Review Route)**
  * Hệ thống phải tự động định tuyến các hồ sơ nghi ngờ (Grey Zone) về màn hình hàng đợi của Giao dịch viên.
  * Cung cấp trang quản trị (Portal) cho Giao dịch viên xem ảnh gốc CCCD, ảnh quét khuôn mặt, điểm số tương đồng và các lý do nghi ngờ để đưa ra quyết định Duyệt hoặc Từ chối hồ sơ một cách nhanh nhất.
* **FR-06: Tự động khởi tạo tài khoản**
  * Hệ thống phải tự động gửi lệnh tạo CIF và mở số tài khoản trên Core Banking đối với các hồ sơ được duyệt tự động hoặc duyệt thủ công.
* **FR-07: Truyền thông & Thông báo**
  * Tự động gửi Email/SMS chào mừng kèm thông tin tài khoản và hướng dẫn đăng nhập lần đầu sau khi kích hoạt tài khoản thành công.

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

### A. Bảo mật (Security & Privacy)
* **NFR-SEC-01:** Tất cả dữ liệu truyền tải trên đường truyền phải được mã hóa bằng giao thức TLS 1.3 hoặc tối thiểu TLS 1.2.
* **NFR-SEC-02:** Dữ liệu cá nhân nhạy cảm (Số định danh, Ảnh chân dung, File ghi hình khuôn mặt) phải được mã hóa trong cơ sở dữ liệu lưu trữ bằng thuật toán AES-256.
* **NFR-SEC-03:** Tuân thủ tuyệt đối Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân của Chính phủ Việt Nam và tiêu chuẩn bảo mật ngân hàng PCI-DSS.
* **NFR-SEC-04:** Ứng dụng di động không được phép lưu trữ hình ảnh CCCD hay khuôn mặt của khách hàng trong bộ nhớ tạm (Cache) hoặc thư viện ảnh của điện thoại sau khi phiên làm việc kết thúc.

### B. Hiệu năng & Khả năng mở rộng (Performance & Scalability)
* **NFR-PER-01:** Thời gian thực hiện OCR trích xuất thông tin giấy tờ phải ≤ 5 giây/hồ sơ.
* **NFR-PER-02:** Tổng thời gian thực hiện luồng eKYC tự động (từ khi đăng ký OTP đến khi cấp số tài khoản) phải ≤ 2 phút đối với luồng Happy Path.
* **NFR-PER-03:** Hệ thống phải hỗ trợ chịu tải đồng thời tối thiểu 5,000 người dùng hoạt động (Active Users) tại một thời điểm và xử lý tối thiểu 100 yêu cầu eKYC/giây (TPS).

### C. Độ chính xác (Accuracy Metrics)
* **NFR-ACC-01:** Tỷ lệ nhận diện sai khuôn mặt (FAR - False Acceptance Rate) phải nhỏ hơn 0.001% (tránh tối đa nhận nhầm người khác).
* **NFR-ACC-02:** Tỷ lệ từ chối sai người dùng thật (FRR - False Rejection Rate) phải nhỏ hơn 1% (đảm bảo trải nghiệm mượt mà cho khách hàng thực).
* **NFR-ACC-03:** Tỷ lệ trích xuất đúng ký tự tiếng Việt của bộ OCR phải đạt từ 98% trở lên đối với ảnh chụp rõ nét.

### D. Khả dụng & Vận hành (Availability & Compliance)
* **NFR-AVL-01:** Hệ thống eKYC phải hoạt động trực tuyến 24/7 với độ sẵn sàng dịch vụ (Uptime SLA) đạt tối thiểu 99.9%.
* **NFR-AVL-02:** Hệ thống phải tuân thủ nghiêm ngặt Thông tư 16/2020/TT-NHNN của Ngân hàng Nhà nước Việt Nam về việc hướng dẫn mở tài khoản thanh toán bằng phương thức điện tử.

---

## 5. ASSUMPTIONS & BUSINESS RULES (GIẢ ĐỊNH & QUY TẮC NGHIỆP VỤ)

### A. Giả định (Assumptions)
* **AS-01:** Khách hàng là công dân Việt Nam từ đủ 18 tuổi trở lên, có đầy đủ năng lực hành vi dân sự.
* **AS-02:** Điện thoại di động của khách hàng có camera hoạt động tốt với độ phân giải tối thiểu 5.0 Megapixels và có kết nối Internet ổn định (3G/4G/5G/Wifi).
* **AS-03:** Hệ thống dịch vụ đối chiếu thông tin định danh C06 của Bộ Công an hoạt động ổn định và có thời gian phản hồi (Response Time) ≤ 3 giây/giao dịch.

### B. Quy tắc nghiệp vụ (Business Rules)
* **BR-01 (Mỗi CCCD một tài khoản):** Mỗi số CCCD chỉ được phép đăng ký duy nhất 1 mã khách hàng (CIF) và liên kết với 1 tài khoản thanh toán mặc định tại ABC Bank.
* **BR-02 (Quy tắc ngưỡng điểm đối chiếu khuôn mặt):**
  * **Duyệt tự động (Auto-Approve):** Matching Score ≥ 85% và kết quả đối chiếu C06 hoàn toàn trùng khớp.
  * **Duyệt thủ công (Manual Review):** 70% ≤ Matching Score < 85%. Chuyển hồ sơ sang hàng đợi phê duyệt của Giao dịch viên.
  * **Từ chối tự động (Auto-Reject):** Matching Score < 70% hoặc kết quả Liveness Check báo Fake (giả mạo).
* **BR-03 (Quy tắc giới hạn số lần thử):** Một số điện thoại hoặc thiết bị chỉ được phép thực hiện quy trình eKYC tối đa 3 lần trong vòng 24 giờ. Nếu vượt quá, chức năng eKYC của số điện thoại/thiết bị đó sẽ bị khóa tạm thời trong 24 giờ tiếp theo và yêu cầu khách hàng ra quầy để được hỗ trợ.
* **BR-04 (Quy tắc phòng chống gian lận):** Bất kỳ phát hiện nào về việc dùng ảnh chụp màn hình, ảnh in giấy hoặc video giả lập tại bước Liveness check sẽ ngay lập tức đưa thông tin khách hàng vào Danh sách nghi ngờ gian lận (Blacklist) và từ chối cung cấp dịch vụ.
* **BR-05 (Quy tắc hạn mức giao dịch eKYC):** Tất cả tài khoản thanh toán mở qua luồng eKYC tự động sẽ bị áp dụng hạn mức giao dịch ban đầu không quá 100 triệu VNĐ/tháng (theo Thông tư 16/2020/TT-NHNN). Khách hàng muốn nâng hạn mức phải thực hiện cuộc gọi định danh Video Call nâng cao hoặc ra quầy ký hồ sơ trực tiếp.

---

## 6. USER STORIES (DANH SÁCH USER STORY THEO TÁC NHÂN)

### A. Nhóm tác nhân: Khách hàng cá nhân (Customer)
* **US-01:** As a khách hàng cá nhân, I want to đăng ký thông tin bằng số điện thoại và xác thực qua mã OTP, so that tôi có thể bảo vệ tài khoản của mình ngay từ bước đăng ký đầu tiên.
* **US-02:** As a khách hàng cá nhân, I want to tự động điền thông tin cá nhân bằng cách chụp ảnh CCCD, so that tôi không cần mất thời gian nhập liệu thủ công và tránh lỗi chính tả.
* **US-03:** As a khách hàng cá nhân, I want to quét khuôn mặt thông qua camera trước theo chỉ dẫn trực quan, so that tôi có thể xác minh danh tính của mình một cách an toàn và nhanh chóng.
* **US-04:** As a khách hàng cá nhân, I want to nhận được thông báo rõ ràng về số tài khoản thanh toán mới lập ngay sau khi hoàn tất eKYC thành công, so that tôi có thể nạp tiền và bắt đầu sử dụng dịch vụ ngay lập tức.
* **US-05:** As a khách hàng cá nhân, I want to nhận được thông báo lỗi chi tiết khi chụp ảnh CCCD bị lỗi hoặc khuôn mặt không khớp, so that tôi biết lý do và thực hiện lại đúng cách mà không phải bối rối.

### B. Nhóm tác nhân: Giao dịch viên (Manual Reviewer)
* **US-06:** As a giao dịch viên, I want to nhận các hồ sơ eKYC nằm trong vùng nghi ngờ (Grey Zone) vào hàng đợi phê duyệt, so that tôi có thể tiến hành kiểm tra thủ công kỹ lưỡng nhằm tránh bỏ sót gian lận.
* **US-07:** As a giao dịch viên, I want to xem chi tiết so sánh ảnh chụp thực tế và ảnh CCCD cùng điểm số tương đồng của hệ thống, so that tôi có đủ cơ sở đưa ra quyết định Duyệt hoặc Từ chối hồ sơ một cách nhanh nhất.
* **US-08:** As a giao dịch viên, I want to ghi lại lý do từ chối hồ sơ eKYC (ví dụ: ảnh CCCD bị tẩy xóa, nghi ngờ người chụp không phải chủ thẻ), so that hệ thống lưu trữ lịch sử kiểm duyệt phục vụ công tác tra soát sau này.

### C. Nhóm tác nhân: Hệ thống eKYC (System Actor)
* **US-09:** As a hệ thống eKYC, I want to gửi dữ liệu định danh của khách hàng đến cổng API C06 của Bộ Công an để đối chiếu chéo thông tin, so that đảm bảo giấy tờ tùy thân của khách hàng là thật và thông tin hợp pháp.
* **US-10:** As a hệ thống eKYC, I want to kiểm tra sinh trắc học khuôn mặt của khách hàng qua thuật toán Liveness check, so that ngăn chặn các cuộc tấn công giả mạo sử dụng ảnh in hoặc video phát lại.

---

## 7. USE CASES (DANH SÁCH USE CASE TƯƠNG ỨNG)

| Mã UC | Tên Use Case | Actor chính | Mô tả ngắn gọn |
|---|---|---|---|
| **UC-01** | Xác thực số điện thoại qua OTP | Khách hàng | Khách hàng nhập số điện thoại cá nhân, hệ thống gửi mã OTP SMS, khách hàng nhập lại OTP để xác minh quyền sở hữu số điện thoại. |
| **UC-02** | Chụp & Trích xuất dữ liệu CCCD | Khách hàng, Hệ thống eKYC | Khách hàng chụp ảnh 2 mặt CCCD, hệ thống thực hiện OCR trích xuất thông tin cá nhân và điền tự động vào tờ khai đăng ký. |
| **UC-03** | Xác thực thực thể sống (Liveness) | Khách hàng, Hệ thống eKYC | Khách hàng tương tác với camera trước để hệ thống phân tích và xác thực xem khuôn mặt có phải là người thật đang trực tiếp thao tác hay không. |
| **UC-04** | So khớp khuôn mặt (Face Match) | Hệ thống eKYC | Hệ thống thực hiện thuật toán so so sánh độ tương đồng giữa ảnh chụp khuôn mặt thực tế của khách hàng với ảnh chân dung lấy từ thẻ CCCD. |
| **UC-05** | Đối chiếu dữ liệu C06 | Hệ thống eKYC, C06 | Hệ thống gửi thông tin định danh của khách hàng lên C06 để xác thực tính hợp pháp và trùng khớp của dữ liệu CCCD. |
| **UC-06** | Cấp tài khoản tự động | Hệ thống Core Banking | Hệ thống tự động tạo mã CIF, cấp số tài khoản thanh toán và thông báo kết quả cho khách hàng khi hồ sơ hợp lệ 100%. |
| **UC-07** | Phê duyệt hồ sơ nghi ngờ | Giao dịch viên | Giao dịch viên truy cập hàng đợi, xem xét hình ảnh sinh trắc học và thông tin trích xuất của các hồ sơ nằm trong vùng nghi ngờ để đưa ra quyết định thủ công. |
