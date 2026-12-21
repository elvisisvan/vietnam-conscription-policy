# Báo cáo kiểm định v1.1.1 — Đính chính và hoàn thiện

**Kết quả kiểm định tài liệu: PASS trong phạm vi các phép kiểm đã thực hiện.** Hồ sơ v1.1.1 hoàn thiện ngày 21/12/2026 (giờ Việt Nam). Báo cáo này ghi nhận tính toàn vẹn nội dung, căn cứ đã đối chiếu, cấu trúc tệp, khả năng sử dụng và các giới hạn kiểm định.

Quy ước nghiệm thu dùng **PASS** khi đã kiểm tra và đạt, **FAIL** khi đã kiểm tra và chưa đạt, **NOT VERIFIED** khi chưa có đủ điều kiện để xác minh. Các tệp của ấn bản đạt những phép kiểm kỹ thuật đã thực hiện. Các phép kiểm ngoài phạm vi khả dụng được nêu riêng với kết quả cụ thể.

## 1. Đường cơ sở và bảo toàn phiên bản

Ấn bản v1.1.1 kế thừa v1.1.0 trên commit `c8fc5247e092e5a053bb0caadd395e6b14caf8da` của kho `elvisisvan/vietnam-conscription-policy`. Nội dung, lịch sử và tài sản của các ấn bản trước được bảo toàn.

| Tag lịch sử | Tag object | Commit |
|---|---|---|
| v1.0.0 | `ede71561193e4ec256a8c9d8dc2c5b6c620ee234` | `5e65881fc2ee3d73e5bb20cf7b5d1ebf8eae0de0` |
| v1.1.0 | `e93b670306e0bf06daee5bd3f79ac7d4d05dddc8` | `c8fc5247e092e5a053bb0caadd395e6b14caf8da` |

Đối chiếu GitHub API ngày 19/12/2026 cho thấy release v1.0.0 (ID `486869428`) công bố lúc 18:54:30 UTC ngày 17/12/2026 và release v1.1.0 (ID `487780793`) công bố lúc 11:17:37 UTC ngày 18/12/2026. Cả hai thuộc ngày 18/12/2026 theo giờ Việt Nam. Sáu digest tài sản release trùng với đường cơ sở. Kiểm tra lại 22 tệp lịch sử ngày 21/12/2026 cho kết quả checksum giữ nguyên. [GitHub Releases](https://github.com/elvisisvan/vietnam-conscription-policy/releases).

## 2. Tài sản của ấn bản

| Tệp hoặc nhóm tệp | Kết quả |
|---|---|
| [Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf) | Hồ sơ in A4, gồm đơn kiến nghị, báo cáo và phụ lục |
| [Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx) | Bản Word có thể biên tập, kết xuất trực tiếp ra PDF |
| [Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.md](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.md) | Bản nguồn nội dung đầy đủ, UTF-8, với liên kết tương đối và neo nội bộ |
| [hinh/](hinh/) | 15 SVG gốc và 1 PNG mã QR, tất cả giữ nguyên byte của tài nguyên nhúng tương ứng |
| [E01](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/E01_Phieu_khao_sat_an_danh.docx), [F01](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/F01_Phieu_khai_bao_nguyen_vong.docx) | Hai biểu mẫu nghiên cứu độc lập |
| [Mau_don_NVQS_DOCX/](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/) | 14 mẫu D01–D14, giữ mã và tên D01–D13 từ phiên bản trước, bổ sung D14 |
| [README tài nguyên](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/README.md) | Danh mục đầy đủ và hướng dẫn pháp lý, sử dụng, bảo mật |
| [Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip) | ZIP bổ trợ nén 16 mẫu và 1 hướng dẫn |
| [SHA256SUMS.txt](SHA256SUMS.txt) | SHA-256 của PDF, DOCX, Markdown và ZIP |
| [CHANGELOG.md](../CHANGELOG.md) | Mục `[v1.1.1] — Đính chính và hoàn thiện` và các mục lịch sử |
| Báo cáo này | Kết quả kiểm định và ghi chú ấn bản |

Ấn bản gồm 39 tệp trong `v1.1.1/`. README gốc dẫn tới các tài sản v1.1.1 bằng đường dẫn tương đối và trang Releases để tra cứu thông tin công bố. CITATION.cff dùng phiên bản v1.1.1 và URL kho tài liệu. LICENSE giữ nguyên CC BY 4.0. Git loại trừ tệp khóa tạm của Word. Công cụ kiểm định và bản kết xuất thử được lưu ngoài cây sản phẩm.

## 3. Đính chính và đối chiếu tính toàn vẹn

- Mục 6.5 về an toàn, nhân phẩm và lòng tin được giữ nguyên. Mục trùng số về khoảng cách nguyện vọng đã thành 6.6. Bảng 31 ở Phụ lục G, danh mục bảng và bookmark tương ứng đã cập nhật. Mục lục hiện hữu trình bày đến cấp chương, nên không có hai dòng đề mục 6.5 trong mục lục ban đầu. Đã kiểm tra tính duy nhất của các đề mục đánh số.
- Thống nhất tên gói ZIP chính xác ở Phụ lục F.3, README tài nguyên và tệp cục bộ. Giữ tên lịch sử trong các ấn bản cũ.
- Cập nhật bìa, footer, tóm tắt và Phụ lục G về ngày hoàn thiện, thông tin phiên bản và lịch sử v1.1.0 đã phát hành. Bổ sung digest của ba tài sản v1.1.0 và thông tin giấy phép.
- Tài liệu [28] có DOI bấm trực tiếp và liên kết bổ sung tới trang tạp chí. Tài liệu [11] bổ sung tên tác giả và DOI. [1]–[28] vẫn mang số gốc, nguồn mới tiếp nối [29]–[38].
- Khôi phục bố cục liền mạch của Hình 9.3, tránh hàng bảng bị cắt và tiêu đề bảng lẻ cuối trang. Kiểm tra lại số trang danh mục sau khi kết xuất Word.

### Số liệu đếm thực tế

| Chỉ tiêu | v1.1.0 | v1.1.1 | Kết quả |
|---|---:|---:|---|
| Trang PDF A4 | 41 | 45 | PASS |
| Chương nghiên cứu | 13 | 13 | PASS |
| Hình và sơ đồ có chú thích | 17 | 17 | PASS |
| Bảng phân tích đánh số | 31 | 31 | PASS |
| Bảng Word, gồm 2 sơ đồ trình bày bằng bảng | 33 | 33 | PASS |
| Tài liệu tham chiếu | 28 | 38 | PASS |
| Phụ lục | A–G | A–G | PASS |
| Mẫu D | 13 | 14 | PASS |
| Biểu mẫu nghiên cứu | 2 | 2 | PASS |
| Bookmark PDF (Heading) | 98 | 98 | PASS |
| Liên kết điều hướng mục lục và danh mục | 70 | 70 | PASS |
| Đích hyperlink ngoài PDF khác nhau | 29 | 46 | PASS (đích được bảo toàn hoặc bổ sung) |

Vị trí và tiêu đề của cả 17 hình được bảo toàn. 31 tài nguyên hình nhúng trong Word, gồm 15 SVG, 15 ảnh PNG tương thích và mã QR PNG, có SHA-256 trùng v1.1.0. Trong 33 bảng Word, 30 bảng giữ nguyên từng ô nội dung, ba bảng được bổ sung hoặc cập nhật. Bảng 29 tăng từ 14 lên 21 hàng, Bảng 30 từ 14 lên 15 hàng với D14 và Bảng 31 từ 11 lên 14 hàng, tính cả hàng tiêu đề. Thứ tự số hiệu bảng kế thừa cách chèn Bảng 23–31 từ v1.1.0. Số hiệu 01–31 xuất hiện đầy đủ, duy nhất.

### Đối chiếu theo từng chương và phụ lục

So sánh riêng các đoạn thân tài liệu khác rỗng, bỏ qua sự thay đổi số trang trong các dòng danh mục và định dạng khoảng trắng ở ngắt dòng. Có 443 đoạn trong bản trước, 489 đoạn trong bản mới. Trong số đó 422 đoạn cũ trùng nội dung, 21 đoạn cũ được thay thế hoặc mở rộng có lý do. Bản mới tăng thêm ròng 46 đoạn. Các bảng và hình được kiểm tra riêng như trên.

| Phần | Đoạn v1.1.0 → v1.1.1 | Đoạn giữ nguyên | Nội dung hiệu chỉnh |
|---|---:|---:|---|
| Mở đầu, đơn, tóm tắt, các danh mục | 123 → 124 | 119 | Phiên bản/trạng thái, dẫn căn cứ mới, bổ sung đoạn tóm tắt và cập nhật tên Bảng 31 |
| 1. Tổng quan | 16 → 22 | 16 | Thêm 6 đoạn về căn cứ tuyển chọn, thẩm quyền, sức khỏe và CAND |
| 2. Ưu/nhược điểm quốc gia | 12 → 12 | 12 | Bảo toàn |
| 3. Tác động lên công dân | 21 → 21 | 21 | Bảo toàn, kiểm tra lại số liệu và công thức |
| 4. Tâm lý học | 34 → 34 | 34 | Bảo toàn khung tâm lý, ma trận và các tình huống |
| 5. Công bằng | 24 → 27 | 24 | Thêm căn cứ phản ánh, giám định và giới hạn pháp lý về nguyện vọng |
| 6. Cảm nhận xã hội | 21 → 21 | 20 | Đổi số đề mục thứ hai từ 6.5 thành 6.6, giữ toàn bộ nội dung |
| 7. Phù hợp bối cảnh Việt Nam | 14 → 14 | 14 | Bảo toàn, kiểm tra lại số liệu dân số |
| 8. So sánh quốc tế | 10 → 10 | 10 | Bảo toàn, kiểm tra nguồn thời hạn tham chiếu |
| 9. Cải cách và phát triển | 46 → 47 | 46 | Thêm bảo vệ dữ liệu khi đánh giá năng lực và nguyện vọng |
| 10. Các trường phái tư tưởng | 3 → 3 | 3 | Bảo toàn |
| 11. Hệ thống chỉ số | 10 → 10 | 10 | Bảo toàn, thêm hướng dẫn sử dụng chỉ số ở Phụ lục E |
| 12. Triển vọng 2026–2040 | 11 → 11 | 11 | Bảo toàn |
| 13. Tổng kết | 8 → 8 | 8 | Bảo toàn |
| A. Căn cứ và tham chiếu | 30 → 40 | 24 | Mốc đối chiếu, [1]–[3], [11], [28] và 10 nguồn mới |
| B. Chi phí cơ hội | 8 → 8 | 8 | Bảo toàn, kiểm tra phép tính |
| C. Thiết kế khảo sát | 10 → 13 | 10 | Căn cứ bảo vệ dữ liệu, ẩn danh và theo dõi dọc |
| D. Đối chiếu và nộp hồ sơ | 4 → 5 | 3 | Bổ sung cơ quan đăng ký và hướng dẫn thủ tục, cập nhật cách ghi nhận tiếp nhận |
| E. Khảo sát | 8 → 13 | 7 | Mở rộng mục đích, mã hóa, điều kiện sử dụng và Bảng 29 |
| F. Biểu mẫu | 24 → 35 | 18 | Đầu mối tiếp nhận, D14, mở rộng trường và lựa chọn F01, tên ZIP |
| G. Nhật ký | 6 → 11 | 4 | Đính chính Bảng 31, thêm lịch sử checksum và trạng thái |
| **Tổng** | **443 → 489** | **422** | **PASS** |

Các đoạn được chỉnh sửa tập trung vào metadata, dẫn chiếu, mô tả công cụ khảo sát và nguồn tham chiếu. Ba bảng đã sửa vẫn giữ nội dung nghiên cứu ban đầu, mở rộng khả năng trả lời và đối chiếu, bổ sung D14. Toàn bộ các đoạn phân tích của Chương 2–4, 7–8, 10–13 và Phụ lục B được bảo toàn.

### Kiểm tra các nội dung trọng yếu

- Mục 4.1–4.5, Bảng 07, 08, 23–26 và Hình 4.1–4.3 giữ đầy đủ lợi ích/rủi ro tâm lý, SDT, Psychological Reactance, Anticipatory Anxiety, Fear of Missing Out, Identity Disruption, Institutional Dependency, Learned Helplessness, Post-Service Adjustment, phổ động lực và tự nguyện có điều kiện.
- Mục 5, 6.6 và 9.2.4 giữ bốn phương diện công bằng, giới tính, tầng lớp, vùng miền, nhóm nguyện vọng và công bằng giữa lĩnh vực. Các thang J01–J04 của E01 đánh giá riêng bốn phương diện.
- Mục 1.3 và 4.4 giữ biến E, L, W, S, ma trận bốn nhóm, tám tình huống Bảng 24, trạng thái chuyển tiếp và giới hạn phân loại nhị nguyên.
- Mục 9.2 và Hình 9.2, 9.3 giữ bốn lĩnh vực quốc phòng quân sự, quốc phòng công nghệ, y tế/cứu hộ, phục vụ dân sự, khung Capability–Willingness–National Demand, điều kiện pháp lý, an toàn, chuyên môn và năm phương án tuyển chọn kết hợp tại Mục 9.5.
- Mục 3, Hình 3.1, 3.2, Bảng 04–06 và Phụ lục B giữ phân tích chi phí cơ hội, giả định và giới hạn của phép tính.

## 4. Rà soát pháp lý

Mốc rà soát 19/12/2026, đối chiếu bổ sung căn cứ sử dụng D14 ngày 21/12/2026. Đối chiếu cổng văn bản Chính phủ, Công báo, văn bản hợp nhất của Quốc hội/Bộ Quốc phòng, thông tin của Bộ Công an và các bản văn đính kèm chính thức. Các văn bản sửa đổi được đọc cùng văn bản gốc. Phạm vi rà soát tập trung vào các quy định được diễn giải và sử dụng trong hồ sơ.

| Tham chiếu | Văn bản và kết quả đối chiếu | Tích hợp |
|---|---|---|
| [1] | Luật NVQS 78/2015/QH13, hợp nhất tại 133/2026/VBHN-LQ-VPQH ngày 18/9/2026, gồm các sửa đổi 2019, 2025, 2026. Luật 14/2026/QH16 áp dụng từ 01/9/2026. Đọc Điều 15–17, 30–31, 34–42. [Nguồn Quốc hội](https://vanban.chinhphu.vn/?docid=219575&pageid=27160) | 1.1–1.3, 5.1, 5.5, D, F và D04–D10, D12 |
| [29] | TT 148/2018/TT-BQP có hiệu lực 20/11/2018, áp dụng theo nội dung đã được sửa tại [30] và [31]. [Văn bản gốc](https://vanban.chinhphu.vn/?docid=195396&pageid=27160) | 1.1–1.3, 5.5 |
| [30] | TT 68/2025/TT-BQP sửa tiêu chuẩn sức khỏe, tạm hoãn/miễn và tổ chức tuyển quân. Bản ký ghi ngày hiệu lực 03/7/2025, có khác biệt metadata được ghi bên dưới. [Cổng Chính phủ](https://vanban.chinhphu.vn/?classid=1&docid=214707&orggroupid=4&pageid=27160) | 1.1–1.3, 5.5 |
| [31] | TT 173/2026/TT-BQP có hiệu lực 28/10/2026. Chương III, Điều 6–8 cập nhật dẫn chiếu tiêu chuẩn chính trị, sức khỏe, tổ chức tuyển và phúc tra. [Công báo](https://congbao.chinhphu.vn/van-ban/thong-tu-so-173-2026-tt-bqp-470892/70030.htm) | 1.1–1.3, 5.5 |
| [32] | TT 105/2023/TT-BQP có hiệu lực 01/01/2024, một phần nội dung được sửa đổi. Đọc cùng TT 106 và văn bản hợp nhất 88. Điều 4–10 và phụ lục về nguyên tắc, phân loại, khám, giám định. [Văn bản gốc](https://vanban.chinhphu.vn/?docid=209184&pageid=27160) | 1.1–1.3, 5.1, F, D07 |
| [33] | TT 106/2025/TT-BQP có hiệu lực 30/9/2025. Cập nhật tổ chức sơ tuyển, Hội đồng khám sức khỏe khu vực, đầu mối, giám định và phụ lục. [Văn bản sửa đổi](https://vanban.chinhphu.vn/?docid=215514&pageid=27160) | 1.1–1.3, 5.1, F, D07 |
| [38] | VBHN 88/VBHN-BQP ngày 17/11/2025 hợp nhất TT 105 sau TT 106. Điều 10 và Mẫu 8 Phụ lục V được đối chiếu trực tiếp. [Công báo](https://congbao.chinhphu.vn/van-ban/van-ban-hop-nhat-so-88-vbhn-bqp-46656.htm) | 1.1–1.3, 5.1, F, D07 |
| [2–4], [36] | Luật CAND hợp nhất 84/VBHN-VPQH, NĐ 70/2019/NĐ-CP sau sửa đổi theo Điều 11 NĐ 184/2025 (hiệu lực 01/7/2025), TT 101/2025/TT-BCA (hiệu lực 03/11/2025, còn hiệu lực theo Bộ Công an). [Luật CAND](https://vanban.chinhphu.vn/?docid=217372&pageid=27160), [NĐ 70](https://vanban.chinhphu.vn/?docid=197707&pageid=27160), [NĐ 184](https://vanban.chinhphu.vn/?docid=214457&pageid=27160), [TT 101](https://vanban.bocongan.gov.vn/co-so-du-lieu-van-ban/thong-tu-quy-dinh-ve-tuyen-chon-va-thuc-hien-che-do-chinh-sach-doi-voi-cong-dan-thuc-hien-nghia-vu-tham-gia-cong-an-nhan-dan-1763108913?tab=fulltext) | 1.1–1.3, D, F |
| [34] | Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 có hiệu lực 01/01/2026. Đối chiếu Điều 2–4, 9–11, 19 về dữ liệu, nguyên tắc xử lý, quyền của chủ thể và căn cứ xử lý. [Luật](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) | 5.1, 9.2.3, C, E, F, các mẫu |
| [35] | NĐ 356/2025/NĐ-CP có hiệu lực 01/01/2026. Điều 3–5, đặc biệt khoản 1 Điều 4 về dữ liệu sức khỏe nhạy cảm. [Nghị định](https://vanban.chinhphu.vn/?docid=216387&pageid=27160) | 5.1, 9.2.3, C, E, F, các mẫu |
| [37] | Luật Khiếu nại hợp nhất số 28/VBHN-VPQH ngày 13/3/2026, gồm sửa đổi có hiệu lực 01/7/2026. Đối chiếu Điều 7, 9, 12, 35. [Nguồn Quốc hội](https://vanban.chinhphu.vn/?docid=217201&pageid=27160) | 5.1, F, D06 |

Kết quả nội dung chính (PASS trong phạm vi đã đối chiếu).

- Tuyển chọn quân đội theo Điều 4 TT 148 đã sửa đổi. Điều 6 TT 173 cập nhật dẫn chiếu tuyển công dân sức khỏe loại 1–3 theo Điều 5–6 TT 105 đã được sửa bởi TT 106. Cần đồng thời xem tiêu chí riêng và các điều kiện loại trừ tại TT 148/68.
- Điều 7 TT 173 quy định giới hạn gọi khám không vượt bốn lần chỉ tiêu gọi nhập ngũ và tỷ lệ dự phòng không vượt 5% chỉ tiêu giao quân trong phạm vi điều khoản. Các con số là giới hạn tổ chức, được diễn giải theo đúng phạm vi trong báo cáo.
- Điều 34 và 40 Luật NVQS phân định vai trò cấp tỉnh, cấp xã và Hội đồng khám khu vực. Chủ tịch UBND cấp xã ra quyết định gọi từng công dân. Đối với gọi nhập ngũ/gọi thực hiện nghĩa vụ CAND, quyết định phải giao trước thời gian ghi trong quyết định 15 ngày. Chủ tịch UBND cấp tỉnh quyết định tạm hoãn hoặc miễn gọi nhập ngũ theo Điều 42. D04/05/12 đã làm rõ thẩm quyền này.
- Luật NVQS quy định điều kiện, thủ tục công khai và phản ánh. Khiếu nại thực hiện theo thủ tục, thời hiệu và thẩm quyền riêng. Khiếu nại sức khỏe NVQS có cơ chế giám định chuyên môn ở cấp tỉnh theo đề nghị của Hội đồng NVQS cấp xã hoặc Ban Chỉ huy phòng thủ khu vực. Hồ sơ gồm đơn Mẫu 8 Phụ lục V, văn bản đề nghị và bản sao phiếu sức khỏe thích hợp. Điều 10 quy định thời hạn kết luận 15 ngày từ khi đủ hồ sơ hợp lệ. D07 là đơn đề nghị hướng dẫn trước khi thực hiện thủ tục tương ứng.
- Luật NVQS Điều 15 và 17 xác định cơ quan đăng ký và trách nhiệm cập nhật khi có thay đổi. Các đơn cá nhân phân biệt nguyện vọng và tình trạng pháp lý. Quy định CAND có đầu mối, tiêu chuẩn và quy trình tuyển chọn riêng, được đối chiếu theo NĐ 70 sau sửa đổi và TT 101.
- Việc ghi nhận nguyện vọng được phân biệt với căn cứ hoãn, miễn và quyết định tuyển chọn. Mô hình nghĩa vụ quốc gia đa lĩnh vực, các phương thức tuyển chọn kết hợp và thang khảo sát giữ vị trí là các đề xuất nghiên cứu giả định. Điều kiện pháp lý, sức khỏe, an toàn, chuyên môn và nhu cầu thực tế vẫn là căn cứ khi nghiên cứu khả năng áp dụng.
- Bảo vệ dữ liệu được cụ thể hóa ở Phụ lục C, E, F và bộ biểu mẫu. E01 dùng cho khảo sát cắt ngang ẩn danh. Theo dõi dọc có giao thức giả danh riêng. F01 xác định mục đích, người tiếp cận, thời hạn lưu, cách sửa dữ liệu và đồng ý nghiên cứu riêng biệt.

**Điểm cần lưu hồ sơ kiểm định.** Điều 2 bản TT 68 có chữ ký, trang 6, và metadata tại [Cổng thông tin văn bản Chính phủ](https://vanban.chinhphu.vn/?classid=1&docid=214707&orggroupid=4&pageid=27160) ghi ngày hiệu lực 03/7/2025. Mục thuộc tính của [Công báo](https://congbao.chinhphu.vn/van-ban/thong-tu-so-68-2025-tt-bqp-45432.htm) lại ghi 01/7/2025. Hồ sơ sử dụng ngày ban hành 03/7/2025 và căn cứ đã có hiệu lực tại mốc kiểm tra. Thời điểm áp dụng cho trường hợp trong ngày 01–02/7/2025 cần xác minh riêng nếu có nhu cầu.

Điểm a khoản 2 Điều 4 TT 148 sau TT 173 dẫn tới TTLT 50/2016/TTLT-BQP-BCA đã sửa tại TT 97/2025/TT-BQP. Dẫn chiếu này được xác nhận từ Điều 6 TT 173 và danh mục văn bản hết hiệu lực một phần của Bộ Quốc phòng. Việc kiểm định chi tiết toàn bộ tiêu chuẩn chính trị của TTLT 50 và TT 97 chưa có đủ toàn văn chính thức đối chiếu độc lập, hồ sơ dừng ở nguyên tắc và dẫn chiếu. [Quyết định 6691/QĐ-BQP, bản đăng trên cổng cơ quan nhà nước](https://tiengiang.dms.gov.vn/documents/20182/22561/_VB_1767062487750_VB_Quy%E1%BA%BFt-%C4%91%E1%BB%8Bnh-6691-Q%C4%90-BQP%2B27.12.2025%2B-%2BVB%2BHET%2BHIEU%2BLUC%2B-%2BHET%2B1%2BPHAN.pdf/8b38e718-0bc9-1b58-57c8-2bfafb7e9ca9?t=1767062487762&version=1.0#page=57).

## 5. Kiểm định học thuật và số liệu

| Nội dung | Phép kiểm và kết quả |
|---|---|
| Hai khoản trợ cấp (Bảng 04, [5–6]) | Mức cơ sở 2.530.000 đồng/tháng từ 01/7/2026 theo NĐ 161/2026. Kiểm tra nguồn về 2 tháng mức lương cơ sở cho mỗi năm phục vụ và 6 tháng trợ cấp tạo việc làm khi đủ điều kiện. 24 tháng cho 10,12 + 15,18 = 25,30 triệu đồng. [Nguồn chế độ](https://xaydungchinhsach.chinhphu.vn/che-do-tro-cap-xuat-ngu-mot-lan-tro-cap-tao-viec-lam-voi-ha-si-quan-binh-si-xuat-ngu-119250829165920676.htm), [mức cơ sở chính thức](https://xaydungchinhsach.chinhphu.vn/tu-01-7-chinh-phu-tang-luong-co-so-119260517100243881.htm) |
| Bảng 05, 20, Phụ lục B | Tính lại bằng số thập phân. Với S lần lượt 7/10/15/25 triệu đồng và g 0/5/10/10%, thu nhập 24 tháng là 168/246/378/630 và chênh lệch gộp 142,7/220,7/352,7/604,7 triệu đồng. Minh họa S=15, g=10%, xác suất có việc 80% cho 302,4 triệu đồng và chênh lệch 277,1 triệu đồng. Các hàng 12, 18 tháng và Hình 3.1 (60−24=36 tháng) đúng phép tính. PASS. |
| Dân số (Mục 7.2, Hình 7.1, [8–9]) | Đối chiếu dân số trung bình 2025 là 102,3 triệu, mức sinh 1,93, nhóm tuổi 0–14 từ 23,5% xuống 22,8%, nhóm 15–59 khoảng 62,7%. Mốc 2036 là dự báo có điều kiện mức sinh thấp. [Cục Thống kê](https://www.nso.gov.vn/tin-tuc-thong-ke/2026/01/thong-cao-bao-chi-ve-tinh-hinh-dan-so-lao-dong-viec-lam-quy-iv-va-nam-2025/), [Cục Dân số](https://vnpa.moh.gov.vn/mot-so-thong-tin-ve-tinh-hinh-dan-so-nam-2025-d5112.html), [Báo Chính phủ](https://baochinhphu.vn/dan-so-viet-nam-dung-3-dong-nam-a-thu-16-the-gioi-102260122233119324.htm). PASS. |
| [10–12] | Đối chiếu tên, tác giả, tạp chí, DOI và nội dung tóm tắt nghiên cứu ở Đan Mạch/Thụy Điển. Báo cáo trình bày tác động theo nhóm, độ tuổi và điều kiện nghiên cứu, giữ giới hạn suy luận cho Việt Nam. [10](https://www.journals.uchicago.edu/doi/abs/10.1086/704495), [11](https://ideas.repec.org/a/eee/poleco/v93y2026ics0176268025001533.html), [12](https://ideas.repec.org/a/ucp/jhucap/doi10.1086-719950.html). PASS ở mức thông tin thư mục và tóm tắt. |
| [13–15] | Xác minh SDT, lý thuyết phản kháng, nghiên cứu về bất lực học được. Các khái niệm được dùng để hình thành giả thuyết và câu hỏi nghiên cứu ở Mục 4, có giới hạn khái quát. [Ryan–Deci](https://pubmed.ncbi.nlm.nih.gov/11392867/), [Steindl và cộng sự](https://pubmed.ncbi.nlm.nih.gov/27453805/?app=true), [Maier–Seligman](https://ppc.sas.upenn.edu/sites/default/files/learnedhelplessnessat50.pdf). PASS ở mức phù hợp khái niệm. |
| [16–17, 26] | Xác minh các bài về kiến nghị của cử tri Thái Bình năm 2023, Hà Tĩnh năm 2025 và Đề án 1496 năm 2026. Đây là tài liệu bối cảnh và ví dụ thực tiễn. [16](https://www.qdnd.vn/phap-luat/pho-bien-giao-duc-phap-luat/bo-quoc-phong-tra-loi-ve-quy-dinh-thuc-hien-nghia-vu-quan-su-truoc-khi-hoc-dai-hoc-717843), [17](https://www.qdnd.vn/quoc-phong-an-ninh/tin-tuc/bo-quoc-phong-tra-loi-kien-nghi-sua-luat-nghia-vu-quan-su-816508), [26](https://www.qdnd.vn/ban-doc/thu-ban-doc/giai-quyet-viec-lam-cho-thanh-nien-hoan-thanh-nghia-vu-quan-su-tang-cuong-trach-nhiem-thuc-hien-dong-bo-cac-giai-phap-1048868). PASS theo nội dung được tra cứu. |
| [19–23] | Đối chiếu tài liệu cơ quan chính thức về thời hạn Singapore 24 tháng, Hàn Quốc 18 tháng lục quân, Phần Lan 165/255/347 ngày, phục vụ phi quân sự Phần Lan 347 ngày và nghĩa vụ cả hai giới Na Uy từ 2015. [Singapore](https://www.cmpb.gov.sg/about-us/discover-ns/), [Hàn Quốc](https://www.mma.go.kr/eng/contents.do?mc=mma0003718), [Phần Lan](https://valtioneuvosto.fi/en/-/1950813/new-conscripts-to-begin-service-at-the-army), [phi quân sự](https://siviilipalveluskeskus.fi/en/frontpage/non-military-service/before-your-non-military-service-starts/applying-for-non-military-service/), [Na Uy](https://www.forsvaret.no/en/news/archive/universal-conscription?q=conscription). PASS. |
| [7], [18], [24–25], [27] | Xác minh nguồn về Sách trắng Quốc phòng 2019 và chính sách bốn không, công bố trả lời cử tri năm 2024 về vụ việc năm 2021, thông tin giải trình sửa luật năm 2026 chưa đưa chính sách đóng góp tài chính thay nhập ngũ. Kiểm tra phạm vi tiếp nhận phản ánh quy định hành chính theo TT 57/2023/TT-BCA, tiếp tục được dẫn trong kế hoạch kiểm soát thủ tục hành chính của Bộ Công an cuối năm 2026. [7](https://baochinhphu.vn/bon-quan-diem-cua-viet-nam-trong-xay-dung-phat-trien-quan-doi-bon-khong-102267494.htm), [18](https://hdnd.tayninh.gov.vn/vi/news/dai-bieu-voi-cu-tri/bo-quoc-phong-tra-loi-cu-tri-lien-quan-den-cai-chet-cua-quan-nhan-tran-duc-do-10740.html), [24](https://moj.gov.vn/portal/tin-tuc/chi-tiet/quoc-hoi-thong-qua-2-luat-lien-quan-en-quan-su-quoc-phong-tkazxrc91d.html), [25](https://vnexpress.net/bo-quoc-phong-chua-de-xuat-dong-gop-tai-chinh-thay-nhap-ngu-5109649.html), [27](https://baochinhphu.vn/tiep-nhan-xu-ly-phan-anh-kien-nghi-ve-quy-dinh-hanh-chinh-cua-bo-cong-an-102231221142737418.htm), [kế hoạch của Bộ Công an](https://bocongan.gov.vn/media/bca-media/library-20261127143034-57f954fe-38e3-4e7e-9fa2-0572c1220fa4-q-7504-2026.pdf#page=7). PASS theo nội dung tài liệu đã tra cứu, giữ phân định giữa bối cảnh, kiến nghị và quy định hiện hành. |
| [28] | Xác minh Mario Lementa, Ülle Säälik, Aivar Ots, Inga Karton, số 19 (2022), đăng trực tuyến 28/5/2024. DOI chuyển đúng địa chỉ tạp chí. Nguồn nghiên cứu tại một đơn vị Estonia, giới hạn khái quát được ghi trong báo cáo. [Trang tạp chí](https://ojs.utlib.ee/index.php/st/article/view/24129), [DOI](https://doi.org/10.15157/st.vi19.24129). PASS trong phạm vi nguồn được xác minh. |

Các bảng và hình giữ nguyên ghi chú về giả định, như phân tích chi phí cơ hội, sơ đồ quan hệ tâm lý, mô hình đa lĩnh vực, kịch bản 2026–2040. Không có tỷ lệ nhập ngũ/dư luận, dữ liệu khảo sát hoặc kết quả đánh giá cá nhân nào được tạo mới trong lần đính chính. Thiết kế khảo sát nêu cách đo, mẫu số và điều kiện kiểm chứng. Việc tái phân tích dữ liệu gốc của các công trình quốc tế, thẩm định toàn bộ các nguồn lịch sử ở cấp phương pháp thống kê chuyên sâu và xác thực dữ liệu thực địa Việt Nam là NOT VERIFIED.

## 6. Tài nguyên nghiên cứu và mẫu đơn

### E01 — Phiếu khảo sát ẩn danh

4 trang A4. Có phần giải thích mục đích, tham gia tự nguyện, ngừng hoặc bỏ câu, hướng dẫn đánh dấu và bộ câu hỏi có mã. G01 phân nhóm công chúng, độ tuổi tuyển, người chưa đánh giá, người được/không được gọi, đang tại ngũ, xuất ngũ, thân nhân và nhóm liên quan. G02 là nhóm tuổi rộng ở người trưởng thành. E01–E03 phân biệt điều kiện, pháp lý và kết quả. W01–W03 đo nguyện vọng, mức sẵn sàng và lĩnh vực, W04 gồm 10 thay đổi giả định riêng biệt. W04a–j bao quát năm cặp điều kiện của Bảng 26.

J01–J04 là bốn câu riêng về công bằng, M01–M04 là các câu động lực, S01–S02 ghi nhận sự hài lòng sau xuất ngũ và thời điểm, O01 là lý do/điều kiện mở. Các thang 1–5, lựa chọn thiếu dữ liệu 97/98/99, hướng dẫn mẫu số hợp lệ và so sánh cặp W02–W04 thể hiện trực tiếp trên phiếu. Phiếu không đòi hỏi người trả lời mở báo cáo chính. Tuyển mẫu, bảo mật, mã giả danh cho theo dõi dọc và điều kiện sử dụng được nêu ở trang 4. E01 giữ vị trí là công cụ thử nghiệm chưa chuẩn hóa, chưa kiểm định khoa học.

### F01 — Phiếu khai báo nguyện vọng

3 trang A4. Họ tên hoặc mã hồ sơ được yêu cầu theo mục đích phù hợp, có ngày khai báo. Điều kiện E, tình trạng L, kết quả S, nguyện vọng W và lĩnh vực mong muốn là các trường riêng. Có không gian cho năng lực/chuyên môn, hoàn cảnh, điều kiện ảnh hưởng và xác nhận trung thực. Phần đồng ý nghiên cứu riêng có loại dữ liệu, phạm vi, đầu mối và thời hạn thông báo, ô đồng ý/không đồng ý/chưa quyết định. Người tiếp nhận xác định căn cứ xử lý, người được truy cập, cơ chế sửa/rút đồng ý, thời hạn lưu và cách xóa. Mục đích và giới hạn quyền pháp lý của mẫu được ghi ở trang 1.

### D01–D14

Rà soát từng tệp. Sửa cách gọi cơ quan ở cấp xã và trường CCCD theo nhu cầu thực tế, bỏ ngày cấp/nơi cấp CCCD khỏi các mẫu tham khảo, thêm ghi chú dùng biểu mẫu pháp định và giữ bí mật bản đã điền. Các mẫu đều có phần ký tên và nội dung đặc thù. D14 bổ sung một đơn tổng hợp, làm rõ căn cứ độc lập của từng đề nghị.

| Mẫu | Hiệu chỉnh riêng ngoài các điểm chung | Kết quả |
|---|---|---|
| D01 — Tình nguyện nhập ngũ | Làm rõ đề nghị hướng dẫn và xem xét tuyển chọn, bảo lưu khoản 3 Điều 41 | PASS |
| D02 — Phục vụ theo chuyên môn | Giữ đề đạt và điều kiện phân công hợp pháp | PASS |
| D03 — Không có nguyện vọng nhập ngũ | Giữ cam kết chấp hành và giới hạn pháp lý | PASS |
| D04 — Tạm hoãn | Khoản 1 Điều 41, quyết định của Chủ tịch UBND cấp tỉnh theo Điều 42 | PASS |
| D05 — Miễn | Khoản 2 Điều 41, quyết định của Chủ tịch UBND cấp tỉnh theo Điều 42 | PASS |
| D06 — Xem xét lại kết quả | Giải thích/chuyển đúng người có thẩm quyền và hướng dẫn khiếu nại khi có căn cứ | PASS |
| D07 — Giám định sức khỏe | Đầu mối Hội đồng NVQS cấp xã/Ban Chỉ huy phòng thủ khu vực theo TT 105/106 và Mẫu 8 | PASS |
| D08 — Đóng góp theo năng lực | Giữ nguyện vọng tham gia hình thức hợp pháp và giới hạn mô hình giả định | PASS |
| D09 — Ghi nhận điều kiện tuyển chọn | Làm rõ cơ quan đăng ký và Điều 15, 17 | PASS |
| D10 — Cập nhật hồ sơ | Cơ quan đăng ký phù hợp, hướng dẫn thủ tục bổ sung/chuyển đăng ký theo Điều 15, 17 | PASS |
| D11 — Kiến nghị chính sách | Giữ mục đích kiến nghị. README nêu đầu mối theo thẩm quyền | PASS |
| D12 — Hoàn cảnh gia đình | Ghi nhận, hướng dẫn khi có căn cứ khoản 1 Điều 41 và thẩm quyền theo Điều 42 | PASS |
| D13 — Tự nguyện có điều kiện | Giữ nội dung nguyện vọng, điều kiện và giới hạn hiệu lực | PASS |
| D14 — Trình bày nguyện vọng về NVQS | Kết hợp đề đạt theo năng lực, đề nghị hướng dẫn giám định và xem xét tạm hoãn/miễn. Tách các căn cứ, đầu mối giám định và thẩm quyền Điều 42. | PASS |

D14 kế thừa nội dung đơn tổng hợp được bổ sung vào bộ tài nguyên. Đối chiếu Điều 10 TT 105/2023 sau sửa đổi TT 106/2025, Mẫu 8 Phụ lục V và Điều 41–42 Luật NVQS ngày 21/12/2026. Các mục được dùng theo tình huống thực tế. Thẩm quyền giám định thuộc Hội đồng giám định y khoa cấp tỉnh theo đề nghị của cơ quan luật định, còn quyết định hoãn/miễn thuộc Chủ tịch UBND cấp tỉnh. [Luật NVQS](https://vanban.chinhphu.vn/?docid=219575&pageid=27160), [VBHN 88/VBHN-BQP](https://congbao.chinhphu.vn/van-ban/van-ban-hop-nhat-so-88-vbhn-bqp-46656.htm).

Cả 16 tệp được mở và kết xuất thử bằng Microsoft Word. 14 mẫu D mỗi mẫu 1 trang, E01 4 trang, F01 3 trang, tổng 21 trang A4. Đã thử sửa, lưu và mở lại mỗi mẫu trên bản sao tạm, thành công 16/16. Ô điền thông tin trong các mẫu và ZIP để trống. Kiểm định khả năng điền và in ở mức cấu trúc, hiển thị và sự rõ ràng của hướng dẫn. Khảo sát thử với người tham gia hoặc việc tiếp nhận hành chính thực tế chưa được thực hiện.

## 7. Kiểm định kỹ thuật và trình bày

| Tiêu chí | Kết quả | Bằng chứng |
|---|---|---|
| DOCX chính kế thừa phiên bản trước | PASS | Giữ khổ trang, lề, font table, theme, stylesheet, 31 tài nguyên hình nhúng. Word mở và kết xuất thành công. |
| Tính toàn vẹn OOXML | PASS | 17 DOCX vượt kiểm tra CRC, tổng 320 phần ZIP, 272 XML/RELS phân tích hợp lệ. Kiểm tra quan hệ nội bộ, ID được tham chiếu, mở bằng Word và thư viện DOCX. |
| E01/F01 tối ưu | PASS | E01 từ 1.063.509 xuống 43.143 byte, F01 từ 1.062.010 xuống 39.748 byte. Mỗi tệp giảm từ 31 tài nguyên hình và 3 mục customXml xuống 0, quan hệ và cấu trúc mở hợp lệ, thuộc tính số trang đã đồng bộ với kết xuất Word. |
| Khả năng chỉnh sửa 16 biểu mẫu | PASS | Chỉnh sửa, lưu, mở lại bản sao của từng mẫu trong Microsoft Word, 16/16. |
| PDF từ DOCX cuối | PASS | Microsoft Word kết xuất 45 trang A4 (595,32 × 841,92 pt), kết quả phân trang ổn định sau cập nhật chỉ mục. |
| Bố cục in | PASS | Kiểm tra trực quan toàn bộ 45 trang báo cáo và 21 trang biểu mẫu. Không phát hiện trang trắng ngoài dự kiến, tràn/cắt hình, chồng chữ. Bảng dài ngắt theo hàng và lặp tiêu đề. Hình 3.1 ở trang 11, 9.2 trang 25, 9.3 trọn trang 28. |
| Tiếng Việt và phông chữ | PASS | Word dùng Liberation Sans/Serif gốc cho nội dung chủ đạo sau khi nạp phông tạm thời. Các phông khác trong PDF (Arial, Calibri Bold, Symbol) phục vụ nội dung hình, ký hiệu hoặc định dạng có sẵn. Đã giữ nguyên các phần font/style của DOCX. Kiểm tra hiển thị và trích xuất UTF-8. |
| Danh mục và bookmark | PASS | 22 dòng mục lục, 17 dòng danh mục hình, 31 dòng danh mục bảng = 70/70 số trang và đích đến khớp nội dung PDF. 98/98 bookmark khớp Heading. |
| DOI [28] và liên kết | PASS | DOI và trang tạp chí có annotation bấm được thật trong PDF và relationship trong DOCX, cũng có trong Markdown. 53 annotation URL ngoài, 46 đích riêng biệt trong PDF, khớp DOCX (bỏ sự khác biệt dấu `/` ở cuối URL gốc miền). |
| Mã QR | PASS | Giải mã PNG nhúng Word và trang bìa PDF bằng công cụ zxing-cpp, cả hai trả đúng `https://github.com/elvisisvan/vietnam-conscription-policy/releases`. |
| Nội dung PDF–DOCX | PASS | Tìm được đủ 489/489 đoạn và 698/698 ô bảng sau chuẩn hóa khoảng trắng và dấu ngắt dòng trong văn bản trích xuất PDF. Hình được kiểm tra trực quan và đối chiếu byte nguồn. |
| Nội dung Markdown–DOCX | PASS | Kết xuất Markdown bằng trình phân tích CommonMark có bảng, đối chiếu thứ tự và nội dung 489 đoạn, 698 ô bảng, 33 bảng, 71 neo, 117 liên kết và 16 tài nguyên tương đối. Sơ đồ Hình 9.3 dùng bảng HTML có ô gộp, các bảng còn lại dùng cú pháp bảng Markdown. |
| Liên kết nội bộ trong repository | PASS | 86 liên kết neo/hình của Markdown chính, 17 mục nội bộ README tài nguyên, 9 liên kết cục bộ README gốc và liên kết CHANGELOG đều có đích tồn tại. |
| ZIP | PASS | Giải nén thành công trong thư mục kiểm định riêng. 17 tệp, 16 DOCX và 1 README, không thừa tệp, CRC và nội dung từng byte khớp thư mục nguồn. |
| SHA-256 | PASS | Bốn mã tài sản được tính độc lập bằng Python và đối chiếu lại bằng PowerShell. Xem mục 8. |
| Metadata và giấy phép | PASS | YAML/CFF hợp lệ theo [schema CFF 1.2.0](https://citation-file-format.github.io/1.2.0/schema.json), metadata phiên bản v1.1.1, dẫn tới kho và thông tin phát hành. CC BY 4.0, phân định plugin Obsidian và nguồn bên thứ ba giữ nguyên. |
| Dữ liệu cá nhân, mã nhúng | PASS | Rà soát văn bản, metadata, quan hệ, cấu trúc ZIP và mẫu trống. Không thấy trường cá nhân đã điền, macro, chú thích biên tập, lịch sử chỉnh sửa hoặc đường dẫn máy cá nhân trong tài liệu giao. |
| Bảo toàn hai ấn bản trước | PASS | 22/22 tệp cục bộ trong `v1.0.0/`, `v1.1.0/` giữ SHA-256 trước/sau. Sáu digest release từ xa không đổi. Tag lịch sử và commit tương ứng giữ nguyên. |
| Kiểm tra công bố/được tiếp nhận | PASS | Thông tin v1.1.1 ghi ngày hoàn thiện, dẫn tới Releases để tra cứu ngày công bố. Tài liệu phản ánh đúng tính chất nghiên cứu độc lập và giới hạn pháp lý. |
| Trình bày Markdown trong ứng dụng thực tế | NOT VERIFIED | Phân tích CommonMark/bảng và đích tương đối đã đạt. Chưa xem qua giao diện GitHub trực tuyến hoặc Obsidian Reading View thực tế. |
| In và quét trên giấy | NOT VERIFIED | PDF A4 và QR số đã đạt, chưa in giấy vật lý để đánh giá thiết bị cụ thể. |
| Tiếp cận mọi URL qua HTTP trực tiếp | NOT VERIFIED | Đã thực hiện phép thử HTTP và kiểm tra nguồn thay thế, một số máy chủ từ chối hoặc gây chuyển hướng/lỗi chờ. Chi tiết bên dưới. |
| Kiểm chứng thực địa và chuẩn hóa thang đo | NOT VERIFIED | Biểu mẫu, phương pháp và nguyên tắc mã hóa dành cho nghiên cứu thử nghiệm. Chưa có nghiên cứu thực nghiệm. |

### Kết quả kiểm tra URL ngoài

Ngày 19/12/2026 đã gọi HTTP GET theo chuyển hướng đối với 55 URL khác nhau, gồm 46 đích trong DOCX chính và các URL ở README tại thời điểm kiểm tra. Liên kết tương đối của ấn bản được kiểm định lại ngày 21/12/2026. Có 44 phản hồi HTTP 200, 5 phản hồi 403, 3 trường hợp QĐND chuyển hướng lặp (HTTP 302), một DOI chuyển đúng địa chỉ nhưng hết thời gian tải (302), một PubMed 203, một trang tạp chí hết thời gian tải (000 khi gọi trực tiếp). Không ghi nhận URL trả 404. Tại lần kiểm tra này, liên kết tải PDF, DOCX, ZIP của v1.1.0 trả 200 và `releases/latest` dẫn tới v1.1.0.

| Nguồn | Kết quả HTTP trực tiếp | Kiểm tra bổ sung |
|---|---|---|
| [10], [12], [13] | 403 tại trang xuất bản sau chuyển hướng DOI | Đã tra cứu đích, thông tin thư mục và tóm tắt ở nguồn xuất bản, RePEc hoặc PubMed. |
| [11] | 403 ScienceDirect, DOI bổ sung trả 200 | Đối chiếu DOI và tóm tắt RePEc. |
| [15] | 203 PubMed, có kiểm tra trình duyệt | Bài và DOI được xác minh qua chỉ mục PubMed và [PDF của University of Pennsylvania](https://ppc.sas.upenn.edu/sites/default/files/learnedhelplessnessat50.pdf). |
| [16], [17], [26] | 302 lặp tại QĐND | Tra cứu được bài hoặc trích yếu từ nguồn gốc. Các URL được giữ để truy vết. |
| [21] | 403 khi gọi trực tiếp | Trang Chính phủ Phần Lan được truy cập qua công cụ tra cứu web và xác nhận các thời hạn. |
| [28] DOI và trang tạp chí | DOI chuyển hướng đúng `https://ojs.utlib.ee/index.php/st/article/view/24129`, hết thời gian tải từ máy đang kiểm định. Gọi riêng trang đích cũng hết thời gian | [Trang tạp chí](https://ojs.utlib.ee/index.php/st/article/view/24129) đã mở và đọc được qua công cụ web. Cả DOI và trang tạp chí được nhúng trực tiếp vào hồ sơ. |

Các phản hồi ngoài HTTP 200 được ghi là giới hạn kiểm định khả năng truy cập trực tiếp. Đích trích dẫn, nội dung chính của các nguồn liên quan và URL đúng đã được đối chiếu qua các phương thức khác trong phạm vi nêu trên. Khả năng mở tất cả URL từ từng mạng người đọc chưa xác minh được.

## 8. SHA-256 và bảo toàn tài sản cũ

Tài sản v1.1.1, đối chiếu ngày 21/12/2026. Khi sửa nội dung hoặc metadata của tài sản, cập nhật checksum tương ứng.

| Tệp | Byte | SHA-256 |
|---|---:|---|
| PDF | 1.209.357 | `212da074fba55b194afba274ec90a6d29bf2fc742fe887dac39e4a739d24889e` |
| DOCX | 1.123.551 | `fe60f1e27356772e58ae92d91d48f09b74b64330fc5fa96d45f48f01a83a44b4` |
| Markdown | 161.393 | `4744f47021ae850ca0d3595110447e496c2ef778efd1f6210d607f548c02be79` |
| ZIP bổ trợ | 584.567 | `315fff1f2fc86ad771f55db27126d4896b33b7843ebcd419d2da623884efc8b5` |

Tệp kiểm tra [SHA256SUMS.txt](SHA256SUMS.txt) có SHA-256 `5eae540975bb0cce00c542cd278bb09433d85708361b940b659b1b907a0c081c`. Bảng mã có đủ tên tệp chuẩn và bốn dòng kiểm tra. Markdown cùng hình phục vụ cây nguồn của phiên bản.

Các tài sản đã công bố, đối chiếu digest GitHub API trước và sau công việc.

| Ấn bản/tài sản | SHA-256 không đổi |
|---|---|
| v1.0.0 PDF | `5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152` |
| v1.0.0 DOCX | `abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0` |
| v1.1.0 PDF | `bbeaf88b144262a7deaa822b94d93cd1f1a8d46136f6ccad11191f10993351f7` |
| v1.1.0 DOCX | `18ebbff5e8858454cc89eb1f3c008cfc57f0531f4e32cf6074d35d24ba1cf4ed` |
| v1.1.0 ZIP | `fd601532ef8ec7684c5590c20158c20fc62506d411255e388bfe18a02a6b83db` |
| v1.1.0 SHA256SUMS.txt | `c56075e89f3966831e711edda5e35aab428651df295876d05e2331e31418e11f` |

Đã so sánh SHA-256 của cả 22 tệp hai thư mục phiên bản trước. Chi tiết từng tệp nằm ở cuối báo cáo. LICENSE giữ nguyên SHA-256 `9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411`. README, CHANGELOG và CITATION.cff được cập nhật cho ấn bản v1.1.1.

## 9. Giới hạn kiểm định và điều kiện sử dụng

- Căn cứ pháp lý được đối chiếu trong phạm vi đã nêu. Trường hợp vận dụng hành chính cụ thể cần xác định cơ quan xử lý và văn bản tại thời điểm áp dụng. Chênh lệch metadata ngày hiệu lực TT 68/2025 và phạm vi xác minh TTLT 50/TT 97 được ghi ở Mục 4.
- Một số URL hạn chế truy cập trực tiếp hoặc hết thời gian chờ. Nội dung nguồn tương ứng được đối chiếu bằng các phương thức khác trong phạm vi nêu ở Mục 7.
- E01, F01 và các quy ước mã hóa phục vụ nghiên cứu thử nghiệm. Độ tin cậy, giá trị đo lường, khả năng đại diện và kết quả thực địa chưa được kiểm định.
- Khổ A4, QR số, bố cục và khả năng biên tập Word đã qua kiểm định. In giấy, quét mã trên bản giấy và giao diện đọc Markdown trong các ứng dụng thực tế chưa được thử trực tiếp.

Các giới hạn thuộc công cụ hoặc điều kiện áp dụng thực tế được ghi NOT VERIFIED. Các kiểm tra tính toàn vẹn và sử dụng tài liệu đều đạt trong phạm vi trên.

## 10. Thông tin trích dẫn

Người kiến nghị. (2026). *Hồ sơ kiến nghị chính sách nghĩa vụ quân sự và nghĩa vụ tham gia Công an nhân dân* (v1.1.1 — Đính chính và hoàn thiện). Hoàn thiện ngày 21/12/2026. [Kho tài liệu](https://github.com/elvisisvan/vietnam-conscription-policy).

CITATION.cff ghi tác giả công khai “Người kiến nghị”, phiên bản v1.1.1, loại trích dẫn đề xuất là `report` và giấy phép `CC-BY-4.0`. Ngày công bố và tài sản phát hành được tra cứu tại [GitHub Releases](https://github.com/elvisisvan/vietnam-conscription-policy/releases).

## 11. Ghi chú ấn bản

### v1.1.1 — Đính chính và hoàn thiện

Ấn bản đính chính và hoàn thiện hồ sơ nghiên cứu độc lập của công dân về tuyển chọn, nguyện vọng, động lực và công bằng trong thực hiện nghĩa vụ quân sự và nghĩa vụ tham gia Công an nhân dân tại Việt Nam.

- Đính chính đề mục trùng số 6.5 thành 6.6, thống nhất tên gói tài nguyên và cập nhật thông tin truy vết, DOI, mục lục, danh mục hình/bảng.
- Rà soát căn cứ tuyển quân, sức khỏe, thẩm quyền, giám định, khiếu nại, nghĩa vụ CAND và bảo vệ dữ liệu cá nhân ngày 19/12/2026, đối chiếu bổ sung D14 ngày 21/12/2026. Bổ sung 10 nguồn pháp lý theo số [29–38].
- Hoàn thiện E01 thành phiếu khảo sát có thể sử dụng độc lập, thêm nhóm đối tượng, các câu điều kiện, bốn phương diện công bằng và hướng dẫn mã hóa. Hoàn thiện F01 và đồng ý nghiên cứu riêng. Rà soát 14 mẫu D01–D14, gồm D14 tổng hợp nguyện vọng năng lực, hướng dẫn giám định và xem xét hoãn/miễn theo căn cứ luật định.
- Kết xuất 45 trang A4, giữ đầy đủ 13 chương, 17 hình, 31 bảng phân tích và phụ lục A–G và thêm bản nguồn Markdown với hình tương đối.
- Bảo toàn tệp, checksum, tag và tài sản của v1.0.0, v1.1.0. Mã QR tiếp tục dẫn đến trang Releases.

**Tài sản của ấn bản**

- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf`
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx`
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip`
- `SHA256SUMS.txt`
- Bản nguồn `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.md` và thư mục `hinh/` trong cây nguồn theo phiên bản.

Giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) áp dụng trong phạm vi quyền cấp phép. Công trình ở giai đoạn nghiên cứu tài liệu và kiến nghị chính sách của công dân. Các biểu mẫu nghiên cứu chưa kiểm định thực địa và các mô hình đề xuất chưa được công nhận thành chính sách. Mốc hiệu lực cần kiểm tra tại thời điểm sử dụng. Một số cổng nguồn có thể hạn chế truy cập trực tiếp. Các ấn bản trước tiếp tục có tại [Releases](https://github.com/elvisisvan/vietnam-conscription-policy/releases).

## 12. Phân phối và quản lý ấn bản

PDF và DOCX là hai định dạng của hồ sơ, ZIP chứa bộ tài nguyên độc lập. Markdown cùng thư mục hình nguồn phục vụ tra cứu và tái sử dụng. Các tệp và mã SHA-256 được lưu theo phiên bản trong repository. Trang Releases lưu thông tin công bố thực tế và các tài sản tương ứng. Khi có thay đổi trong tài liệu nguồn, đồng bộ các bản kết xuất, tài nguyên và checksum trước khi phân phối.

## Phụ lục kiểm định — SHA-256 của tệp lịch sử

Rà soát cục bộ trước và sau khi thực hiện v1.1.1, giá trị dưới đây là mã trùng khớp ở cả hai lần kiểm tra.

| Tệp lịch sử | SHA-256 trước = sau | Kết quả |
|---|---|---|
| `v1.0.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026.docx` | `abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0` | PASS |
| `v1.0.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026.pdf` | `5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152` | PASS |
| `v1.0.0/SHA256SUMS.txt` | `458025962bbe33937418b17c351a2ae72abb94980d7aeb63bef57c590acd4bdc` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.docx` | `18ebbff5e8858454cc89eb1f3c008cfc57f0531f4e32cf6074d35d24ba1cf4ed` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.pdf` | `bbeaf88b144262a7deaa822b94d93cd1f1a8d46136f6ccad11191f10993351f7` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/E01_Phieu_khao_sat_an_danh.docx` | `0219c399b0b3634d8edc560124037651965c52dc44e1bf32f5523e9378b2e624` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/F01_Phieu_khai_bao_nguyen_vong.docx` | `1bb30240d4daa687b9e1aaa44b08eadf2bfd2821a35e68afef48cad47e6a8cc3` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D01_Don_tinh_nguyen_nhap_ngu.docx` | `25303f5adc81bd71a6b171937089c67a0b968666830280111c5f895c3eaa166d` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D02_Don_nguyen_vong_phuc_vu_theo_chuyen_mon.docx` | `2fb2fce9cac50ec7c3db68a7665e72d648b71db42f6dee13780d78868d4c7d1a` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D03_Don_trinh_bay_nguyen_vong_khong_nhap_ngu.docx` | `ec8fb0b5abc6de001f74767996e3dc32b291e16b9e2c52939a1d57d98d43f9aa` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D04_Don_de_nghi_tam_hoan_goi_nhap_ngu.docx` | `c56ff0b9a05ff9e645dae06645f8af064cd00f7f5ad65f018020ad078f6116ae` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D05_Don_de_nghi_mien_goi_nhap_ngu.docx` | `4d2d9c724410ea348182f0d98849a30feeb0fcc8aa10332617af4fa94306a659` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D06_Don_de_nghi_xem_xet_lai_ket_qua_tuyen_chon.docx` | `e5bb90dae123169d062c309efced516596c7463b9182f33d9ed9b325b05946a2` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D07_Don_de_nghi_huong_dan_giam_dinh_suc_khoe.docx` | `e44b78979ae3b768798cee40833902ca37c4e97dcb867bc7dd765989547e5f30` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D08_Don_tinh_nguyen_dong_gop_theo_nang_luc.docx` | `a7d0b45147b2c971769250f8a7750a386e62292716b0692e1c999c83c8941d1b` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D09_Don_de_nghi_ghi_nhan_dieu_kien_tuyen_chon.docx` | `61486782ad5c6331a2f12d9d765b500331c27baf43be55a787d90b64daf76d10` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D10_Don_de_nghi_cap_nhat_ho_so_NVQS.docx` | `91b690143e1a2878b6eb8cef4f3d87698e90e8e86af903a7dac71f3c409eeec8` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D11_Don_kien_nghi_hoan_thien_chinh_sach.docx` | `ee36879b9c3c16faf85ca97b04db579a5f60e0195ed0cc246c6566cecfd18ba8` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D12_Don_trinh_bay_hoan_canh_gia_dinh.docx` | `4813eb6a0c37ede1240494628c09cb92fbe9a49cabf5af07d08888bc37b99b16` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D13_Don_trinh_bay_nguyen_vong_tu_nguyen_co_dieu_kien.docx` | `32b1d2d9bec612d480ec4ce1cd62fec3ea49ef14d8126adc0f7708d89a5c7136` | PASS |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/README.md` | `a5e501bd5764731385b30f1323bf45768c0f1dcf976280e2985604c2a716fe40` | PASS |
| `v1.1.0/SHA256SUMS.txt` | `c56075e89f3966831e711edda5e35aab428651df295876d05e2331e31418e11f` | PASS |
