# Báo cáo kiểm định v1.1.1 — Đính chính và hoàn thiện

**Kết quả kiểm định biên tập và kỹ thuật: Đạt.** Kiểm định ngày 22/12/2026 trên bộ tài liệu hoàn thiện. Ngày 24/12/2026, kiểm tra lại danh mục tài sản, DOCX, PDF, biểu mẫu, liên kết và mã SHA-256.

Quy ước kết quả gồm **Đạt** (đã kiểm tra và đáp ứng tiêu chí), **Không đạt** (đã kiểm tra và phát hiện lỗi), **Chưa xác minh** (chưa có đủ điều kiện để xác định).

## 1. Đường cơ sở và bảo toàn ấn bản

| Nhánh tại đường cơ sở kiểm định | Commit Git |
|---|---|
| `main`, `v1.1.0-prep` | `c8fc5247e092e5a053bb0caadd395e6b14caf8da` |
| `v1.1.1-prep` | `24c86da3d42b49b084a9bfdcce37272a6cf6c8bf` |
| `drafts` | `c874b297265c74b46792419cc9d694ebd2cc72b7` |

| Thẻ lịch sử | Mã đối tượng thẻ | Commit tương ứng |
|---|---|---|
| v1.0.0 | `ede71561193e4ec256a8c9d8dc2c5b6c620ee234` | `5e65881fc2ee3d73e5bb20cf7b5d1ebf8eae0de0` |
| v1.1.0 | `e93b670306e0bf06daee5bd3f79ac7d4d05dddc8` | `c8fc5247e092e5a053bb0caadd395e6b14caf8da` |

Đối chiếu Git, GitHub API và mã SHA-256 trước và sau kiểm định. v1.0.0 (ID 486869428) công bố lúc 18:54:30 UTC ngày 17/12/2026, v1.1.0 (ID 487780793) lúc 11:17:37 UTC ngày 18/12/2026. Cả hai thuộc ngày 18/12/2026 theo giờ Việt Nam. Sáu mã tài sản công bố và 22 tệp cục bộ của hai ấn bản đều trùng khớp trước/sau. Thông tin công bố được ghi tại [trang phát hành của GitHub](https://github.com/elvisisvan/vietnam-conscription-policy/releases). v1.1.1 ghi ngày hoàn thiện 22/12/2026.

## 2. Tài sản và thống kê ấn bản

| Tệp hoặc nhóm tệp | Nội dung |
|---|---|
| [Hồ sơ PDF](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf) | 45 trang A4, kết xuất từ Word |
| [Hồ sơ DOCX](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx) | Bản nguồn có thể biên tập và kết xuất |
| [D01–D14](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/) | 14 mẫu độc lập, mỗi mẫu 1 trang A4 |
| [E01](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/E01_Phieu_khao_sat_an_danh.docx), [F01](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/F01_Phieu_khai_bao_nguyen_vong.docx) | Phiếu khảo sát 4 trang, phiếu khai báo 3 trang |
| [README tài nguyên](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/README.md) | Danh mục 16 biểu mẫu và hướng dẫn chung |
| [ZIP tài nguyên](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip) | 16 DOCX và 1 README |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Ba mã SHA-256 |
| [README chính](../README.md), [CHANGELOG](../CHANGELOG.md), [CITATION](../CITATION.cff) | Thông tin ấn bản, đường dẫn, lịch sử và trích dẫn |
| Báo cáo kiểm định | Kiểm tra sau hiệu chỉnh và ghi chú ấn bản |

Ấn bản v1.1.1 gồm 22 tệp trong thư mục phiên bản. Tên công trình cơ sở `Ho_so_kien_nghi_chinh_sach_NVQS_2026` được áp dụng nhất quán.

| Chỉ tiêu | v1.0.0 | v1.1.0 | Đường cơ sở v1.1.1 | v1.1.1 hoàn thiện |
|---|---:|---:|---:|---:|
| Trang PDF A4 | 32 | 41 | 45 | 45 |
| Chương | 13 | 13 | 13 | 13 |
| Hình và sơ đồ | 15 | 17 | 17 | 17 |
| Bảng phân tích đánh số | 22 | 31 | 31 | 31 |
| Bảng Word (gồm sơ đồ trình bày bằng bảng) | 22 | 33 | 33 | 33 |
| Tài liệu tham chiếu | 27 | 28 | 38 | 38 |
| Phụ lục | A–D | A–G | A–G | A–G |
| Mẫu D | — | 13 | 14 | 14 |
| Biểu mẫu nghiên cứu độc lập | — | 2 | 2 | 2 |
| Đoạn thân tài liệu có nội dung, gồm đề mục và danh mục | 347 | 443 | 489 | 478 |

**Đạt.** Đủ các thành phần. Số trang cuối được xác định bằng phân trang thực tế của Word và kiểm tra PDF.

## 3. Đối chiếu nội dung nghiên cứu

So sánh từng đoạn theo chương, từng hàng và ô bảng theo số hiệu, từng tài nguyên hình nhúng và tài liệu tham chiếu. Đối chiếu văn bản bằng chuẩn hóa khoảng trắng, số trang động trong danh mục và các cặp thuật ngữ Việt hóa.

- Trong 13 chương, cả 191 đoạn của v1.0.0 đều có đoạn tương ứng sau chuẩn hóa thuật ngữ. So với v1.1.0, 228/230 đoạn tương ứng theo phép kiểm này, hai đoạn còn lại là đính chính mục 6.5 thành 6.6 và diễn đạt thống nhất đoạn kết về năng lực, nguyện vọng và nhu cầu.
- Đường cơ sở v1.1.1 có 240 đoạn thuộc 13 chương. 218 đoạn trùng nguyên văn, 21 đoạn thay đổi theo cặp thuật ngữ, một đoạn kết được biên tập và chuyển ghi chú lịch sử về G. Cả 240 đoạn được bảo toàn về nội dung nghiên cứu. Tổng số 489 → 478 đoạn của hồ sơ chính phản ánh việc bỏ 11 đoạn thể thức hành chính ở phần mở đầu.
- 17 hình và 31 bảng phân tích giữ số hiệu và nội dung thực chất. 33 bảng Word gồm hai sơ đồ dùng bảng có ô gộp. Trong 31 tài nguyên hình nhúng, 29 có SHA-256 trùng cả hai ấn bản trước. Hai tài nguyên cập nhật là SVG và PNG tương thích của Hình 4.1, Việt hóa ba nhãn và giữ hình học, nội dung diễn giải.
- Bảng 22 giữ đủ hàng và đổi tiêu đề cột để tra cứu chủ đề. Bảng 29 mở rộng từ 14 lên 21 hàng so với v1.1.0. Bảng 30 có 15 hàng kể cả tiêu đề, bổ sung D14 so với v1.1.0 và thống nhất điều kiện dự phòng. Bảng 31 có 14 hàng, cập nhật vị trí và thông tin hiệu chỉnh. Các ô bảng phân tích thay đổi thuật ngữ giữ nguyên số liệu và định nghĩa.
- 38 tài liệu tham chiếu trong bản hoàn thiện trùng toàn bộ nội dung và số thứ tự của đường cơ sở v1.1.1. Giữ tên nguyên gốc của tài liệu nước ngoài, các hiệu chỉnh [1]–[3], [11], [28] so với các ấn bản trước và nguồn [29]–[38].

| Chương | v1.0.0 | v1.1.0 | Đường cơ sở v1.1.1 | Hoàn thiện | Đối chiếu nội dung |
|---|---:|---:|---:|---:|---|
| 1. Tổng quan | 13 | 16 | 22 | 22 | Điều kiện, kết quả tuyển chọn, thẩm quyền, sức khỏe, CAND |
| 2. Ưu, nhược điểm quốc gia | 12 | 12 | 12 | 12 | Ưu điểm, nhược điểm, chi phí xã hội |
| 3. Tác động công dân | 21 | 21 | 21 | 21 | Hai lộ trình tuổi 22, chi phí cơ hội, công thức, kịch bản thu nhập |
| 4. Tâm lý học | 17 | 34 | 34 | 34 | Tám cơ chế tâm lý, LTTQ, sáu dạng động lực, bốn nhóm, tám tình huống, tự nguyện có điều kiện |
| 5. Công bằng | 22 | 24 | 27 | 27 | Bốn phương diện công bằng và giới hạn pháp lý |
| 6. Góc nhìn xã hội | 19 | 21 | 21 | 21 | Toàn dân và nhóm chịu tác động, đề mục 6.6 |
| 7. Bối cảnh Việt Nam | 14 | 14 | 14 | 14 | Dân số, chuyển đổi xã hội và nhu cầu năng lực mới |
| 8. So sánh quốc tế | 10 | 10 | 10 | 10 | Các mô hình, thời hạn và phạm vi phục vụ |
| 9. Cải cách và phát triển | 36 | 46 | 47 | 47 | Bốn lĩnh vực, khung năng lực – nguyện vọng – nhu cầu quốc gia, năm phương án và quy trình kết hợp |
| 10. Các trường phái tư tưởng | 3 | 3 | 3 | 3 | Tám trường phái, tên được Việt hóa |
| 11. Hệ thống chỉ số | 6 | 10 | 10 | 10 | Chỉ số, mẫu số, công thức và giới hạn đo lường |
| 12. Triển vọng | 11 | 11 | 11 | 11 | Kịch bản và lộ trình có điều kiện |
| 13. Tổng kết | 7 | 8 | 8 | 8 | Luận điểm tương thích năng lực, nguyện vọng, nhu cầu được tích hợp vào kết luận |

Phụ lục A–G giữ căn cứ, phương pháp chi phí cơ hội, thiết kế khảo sát, bảng đối chiếu, bộ câu hỏi, biểu mẫu và lịch sử ấn bản. Dẫn chứng Hải Phòng ở Mục 6.3 giữ ghi chú giới hạn. **Đạt.**

## 4. Cấu trúc mở đầu và vị trí lịch sử

| Nội dung trước hiệu chỉnh | Vị trí hoặc cách thể hiện hoàn thiện | Lý do |
|---|---|---|
| Trang 2 có quốc hiệu, tiêu ngữ, lời kính gửi, các dòng họ tên, địa chỉ, điện thoại, lời cảm ơn, ngày và khối chữ ký đơn độc lập. | Bỏ 11 đoạn thể thức. Tiêu đề “Mở đầu và định hướng kiến nghị chính sách”. Bìa có người kiến nghị và cơ quan hướng đến. | Thống nhất với công trình nghiên cứu, giữ D11 có thể điền thông tin và ký. |
| Sáu nhóm kiến nghị trong thân đơn. | Giữ đủ sáu nhóm tại trang 2, cùng bối cảnh, mục đích, phạm vi, cơ quan và định hướng. | Duy trì nội dung chính sách. |
| Mục lục dẫn đến “Đơn kiến nghị nghiên cứu chính sách”. | Dẫn tới tiêu đề mở đầu mới ở trang 2. | Đồng bộ liên kết và dấu trang. |
| Tóm tắt “Ấn bản v1.1.0 bổ sung…” và “Bản v1.1.1 đính chính…”. | Tóm tắt trình bày khung điều kiện – nguyện vọng – kết quả, phổ động lực, phân bổ và 16 biểu mẫu như nội dung thống nhất. G ghi các lần bổ sung, đính chính. | Hợp nhất luận điểm, tập trung lịch sử. |
| Quy ước đọc “Các mục 1–13 bảo lưu cấu trúc…” | Hướng dẫn đọc các chương và phụ lục. G ghi cách bổ sung đề mục và cấu trúc kế thừa. | Tra cứu trực tiếp công trình. |
| Kết luận “Ấn bản mở rộng bổ sung câu hỏi…” | Khả năng tương thích giữa năng lực, nguyện vọng và nhu cầu là hướng nghiên cứu trọng tâm. Lịch sử bổ sung nằm tại G. | Kết luận thống nhất với luận điểm. |
| Phụ lục D “Bản này bảo toàn các luận điểm…” và ghi chú công cụ tính, định dạng hình. | D giữ bảng đối chiếu, giới hạn Hải Phòng, hướng dẫn tra cứu. G ghi lịch sử kế thừa, biên tập giả thuyết, công cụ tính và định dạng. | Duy trì luận điểm và lịch sử. |
| Phụ lục D hướng dẫn điền, ký hồ sơ chính. | D hướng dẫn sử dụng D11 hoặc văn bản kiến nghị phù hợp, giữ kênh tiếp nhận, lưu xác nhận, hồ sơ cá nhân NVQS. | Áp dụng phù hợp cấu trúc mới. |
| Phụ lục F.3 “Bảo toàn các tài sản v1.0.0 và v1.1.0.” | G ghi bảo toàn các ấn bản, F.3 giữ danh mục bộ tài nguyên và URL phát hành. | Tập trung thông tin lịch sử. |

Trang mở đầu vừa một trang A4, giữ sáu nhóm kiến nghị theo các nội dung sau.

1. Rà soát tiêu chuẩn, tuyển chọn, minh bạch, cơ chế phản ánh và bốn phương diện công bằng.
2. Đánh giá tác động kinh tế, nghề nghiệp, tâm lý, gia đình, xã hội và ý kiến nhóm chịu tác động.
3. Nghiên cứu bố trí theo chuyên môn, an toàn, nhân phẩm, hỗ trợ thân nhân, đào tạo, tái hòa nhập, thời hạn và lực lượng.
4. Kiểm chứng mô hình nghĩa vụ quốc gia đa lĩnh vực, điều kiện pháp lý, chi phí, hiệu quả và giới hạn.
5. Nghiên cứu sự tương thích điều kiện tuyển chọn, nguyện vọng, động lực, bảo mật dữ liệu và công cụ ở E–F.
6. Phối hợp liên ngành, chuyển nội dung đến cơ quan có thẩm quyền và thông tin về tiếp nhận, xử lý.

**Đạt.** Mở đầu, tóm tắt, 13 chương và kết luận đọc thống nhất. Các ghi chú bổ sung, đính chính và kế thừa nằm tại G. Mốc đối chiếu pháp lý tại A, số phiên bản, ngày hoàn thiện, tên tệp và tài liệu tham chiếu giữ chức năng định danh.

## 5. Bảng đối chiếu lời tự thừa nhận và diễn giải hiệu lực

Cột “Trước hiệu chỉnh” ghi đoạn hoặc mệnh đề từ đường cơ sở để truy vết biên tập. Các đoạn nhiều chức năng được sửa theo ngữ nghĩa.

| Vị trí | Trước hiệu chỉnh | Sau hiệu chỉnh và lý do |
|---|---|---|
| Bìa | “Tài liệu góp ý của công dân, chưa phải đề án đã được phê duyệt hoặc công trình nghiên cứu thực địa.” | “Công trình nghiên cứu tài liệu và kiến nghị chính sách độc lập của công dân.” Giữ giới hạn thực địa trong tóm tắt. |
| README chính | “chưa qua phản biện học thuật chính thức và không phải ấn phẩm nhà nước”. | Giới thiệu trực tiếp công trình nghiên cứu tài liệu và kiến nghị chính sách độc lập của công dân. Giới hạn phản biện và kiểm chứng khoa học được ghi tại Mục 9–10 của báo cáo kiểm định. |
| Trang 2 | “Tôi hiểu rằng các phương án nêu trong báo cáo là đề xuất nghiên cứu, không phải chế độ đã được ban hành. Hồ sơ không nhằm yêu cầu miễn, hoãn nghĩa vụ cho một cá nhân, không thay thế thủ tục khiếu nại, tố cáo và không khẳng định đại diện cho quan điểm toàn dân.” | Diễn đạt phạm vi thiết kế, đánh giá chính sách cấp hệ thống và kiểm chứng thực địa. Giữ giới hạn bằng chứng, tính đại diện tại tóm tắt, Chương 6, C và hướng dẫn thủ tục cá nhân tại D, F.1. |
| Tóm tắt | “…không thay đổi chuẩn an toàn hay tự động tạo căn cứ miễn, hoãn.” | Nghiên cứu phân bổ trên cơ sở chuẩn an toàn và quy định pháp luật. Giữ phân định thẩm quyền tại tóm tắt, Chương 1, 5, 9. |
| E.1 | “không phải thủ tục tuyển chọn hoặc công cụ sàng lọc sức khỏe”; “Các lựa chọn này là tình huống giả định và không biểu thị quyền lựa chọn theo luật hiện hành.” | Phản hồi phục vụ nghiên cứu tổng hợp, tách khỏi quyết định cá nhân và sàng lọc sức khỏe. Lựa chọn thuộc kịch bản nghiên cứu. Giữ tự nguyện, quyền dừng, bảo mật. |
| F.1 | Các câu lặp về đơn tự soạn, mẫu pháp định, hiệu lực đình chỉ, căn cứ hoãn/miễn và thẩm quyền. | Hướng dẫn chung khách quan về mẫu, trình tự, tiêu chuẩn, hiệu lực quyết định gọi, căn cứ Điều 41 và thẩm quyền Điều 42. Nguyện vọng chưa được đáp ứng không làm phát sinh căn cứ hoãn/miễn. |
| F.2, hai đoạn giới thiệu | “Không phải biểu mẫu tuyển quân hiện hành”; “không phải biểu mẫu tuyển quân hoặc hồ sơ hành chính bắt buộc”. | F01 phục vụ nghiên cứu giả định hoặc tư vấn ghi nhận nguyện vọng. Giữ căn cứ xử lý, mục đích, truy cập, thời hạn lưu, sửa/xóa thông tin. |
| F.2, xác nhận | “Tôi hiểu phiếu không tạo quyền miễn, hoãn hoặc lựa chọn vị trí; thông tin phải được sử dụng đúng mục đích và được bảo vệ. Người ghi nhận cần giải thích phạm vi sử dụng và cơ chế đính chính.” | “Người ghi nhận cần giải thích phạm vi sử dụng, bảo vệ thông tin đúng mục đích và hướng dẫn cơ chế đính chính.” Giữ xác nhận thông tin tự nguyện và đồng ý nghiên cứu riêng. |
| D01–D14, ghi chú chung | Ghi chú lặp ở cuối mỗi đơn về tính tham khảo, mẫu pháp định, kênh nộp và bảo mật. | Bỏ ghi chú cuối đơn. Các hướng dẫn thủ tục và bảo vệ dữ liệu nằm ở F.1 và README tài nguyên. |
| D01–D14, thông tin cá nhân | Trường mã hồ sơ hoặc số CCCD. | Khôi phục dòng số CCCD, ngày cấp và nơi cấp theo bố cục ban đầu. Các trường đều để trống. |
| D02 | “Tôi hiểu nguyện vọng cá nhân không ràng buộc quyết định tuyển chọn hoặc phân công nhiệm vụ.” | Bỏ câu tự thừa nhận, giữ đề nghị xem xét theo nhu cầu đơn vị, tiêu chuẩn vị trí và quy định. |
| D03 | “Tôi hiểu việc không có nguyện vọng không tự thân là căn cứ tạm hoãn hoặc miễn gọi nhập ngũ. Đơn này không thay thế việc chấp hành quyết định hợp pháp của cơ quan có thẩm quyền.” | Bỏ đoạn tự thừa nhận, giữ trách nhiệm công dân, nguyện vọng, lý do và đề nghị ghi nhận. |
| D04 | “…và chấp hành quyết định hợp pháp cho đến khi có quyết định tạm hoãn của cấp có thẩm quyền.” | Giữ cam kết tài liệu, thông tin trung thực, căn cứ khoản 1 Điều 41 và đề nghị trình cấp có thẩm quyền. |
| D05 | “…và chấp hành quyết định hợp pháp cho đến khi có quyết định miễn của cấp có thẩm quyền.” | Giữ cam kết thông tin trung thực, căn cứ khoản 2 Điều 41 và đề nghị trình cấp có thẩm quyền. |
| D06 | “Tôi không đề nghị bỏ qua tiêu chuẩn tuyển chọn. Việc gửi đơn không tự động đình chỉ hiệu lực của quyết định đã ban hành.” | Bỏ đoạn phòng thủ, giữ đề nghị kiểm tra, giải thích, chuyển đúng thẩm quyền và hướng dẫn khiếu nại. |
| D08 | “Tôi hiểu hình thức phục vụ thay thế giả định không phải quyền lựa chọn để miễn nghĩa vụ theo pháp luật hiện hành.” | Bỏ câu tự thừa nhận, giữ nguyện vọng theo năng lực, lĩnh vực mong muốn và đề nghị hướng dẫn hình thức pháp luật cho phép. |
| D09 | “Tôi hiểu việc chưa đáp ứng tiêu chuẩn trong một đợt tuyển quân không mặc nhiên đồng nghĩa với miễn gọi nhập ngũ lâu dài.” | Bỏ câu tự thừa nhận, giữ đề nghị xác minh, cập nhật, hướng dẫn đăng ký Điều 15, 17. |
| D11 | “Đây là kiến nghị chính sách, không phải yêu cầu miễn hoặc tạm hoãn gọi nhập ngũ.” | Bỏ câu phòng thủ, giữ mục đích, vấn đề, kiến nghị, lý do, lợi ích và đề nghị tiếp nhận. |
| D12 | “Tôi hiểu hoàn cảnh khó khăn không mặc nhiên tạo quyền tạm hoãn và vẫn chấp hành quyết định hợp pháp khi chưa có quyết định khác.” | Bỏ câu tự thừa nhận, giữ hoàn cảnh, ảnh hưởng, tài liệu, hướng dẫn khi có căn cứ Điều 41 và thẩm quyền Điều 42. |
| D13 | “Tôi hiểu các điều kiện nêu trên chỉ là nguyện vọng hoặc kiến nghị, không phải quyền tự chọn thời hạn phục vụ hay căn cứ miễn, hoãn gọi nhập ngũ.” | Bỏ câu tự thừa nhận, giữ nguyện vọng có điều kiện, năng lực, lý do và đề nghị ghi nhận. |
| D14, cuối đơn | “Tôi hiểu việc không được đáp ứng nguyện vọng không mặc nhiên là căn cứ tạm hoãn hoặc miễn. Tôi cam kết khai báo trung thực, chấp hành quyết định hợp pháp trong khi chờ giải quyết và kính đề nghị được thông báo kết quả.” | “Tôi cam kết khai báo trung thực và kính đề nghị được thông báo kết quả.” Giữ hai chức năng thực chất. Thông tin hiệu lực ở F.1 và hướng dẫn chung. |
| E01, giới thiệu và W03 | “không phải thủ tục tuyển chọn hoặc thang sàng lọc sức khỏe”; “Các tình huống này không phải quyền lựa chọn hình thức nghĩa vụ thay thế.” | Câu trả lời dùng cho nghiên cứu tổng hợp, tách khỏi sàng lọc, quyết định tuyển chọn và đánh giá phẩm chất. W03 xác định kịch bản giả định. Giữ chỉ dẫn, đồng ý tự nguyện, giới hạn thang đo. |
| F01, giới thiệu | “không phải biểu mẫu tuyển quân hoặc hồ sơ hành chính bắt buộc”; “Phiếu không tạo quyền miễn, tạm hoãn hoặc tự chọn vị trí phục vụ. Không đánh đồng việc tham gia nghiên cứu với nghĩa vụ khai báo hành chính theo pháp luật.” | Mục đích nghiên cứu giả định hoặc tư vấn, bảo mật dữ liệu, tách tham gia nghiên cứu tự nguyện khỏi quy trình hành chính. |
| F01, xác nhận | “tôi đã đọc mục đích và giới hạn của phiếu”; “Tôi hiểu các nội dung nguyện vọng không ràng buộc cơ quan tuyển chọn hoặc tạo căn cứ miễn/hoãn.” | Xác nhận thông tin tự nguyện cung cấp trung thực và đã được thông báo mục đích sử dụng. Giữ chữ ký, xác nhận, quyền đồng ý nghiên cứu riêng. |
| README tài nguyên | Lặp về mẫu pháp định, hiệu lực đơn, D12 “không đồng nghĩa có căn cứ tạm hoãn”, F01 “không tạo quyền miễn, hoãn hoặc tự chọn vị trí phục vụ”. | Hướng dẫn chung tập trung căn cứ, thẩm quyền, hiệu lực quyết định, thủ tục và bảo mật. D12 trình bày hoàn cảnh và tài liệu. F01 hướng dẫn dữ liệu, đồng ý riêng. |

Cam kết trung thực tại D01, D04, D05, D07, D10, D14, F01 và sự đồng ý tự nguyện của E01 được giữ. Các đoạn về giới hạn bằng chứng, tình huống giả định, an toàn, công bằng, khiếu nại, dữ liệu nhạy cảm và đính chính được rà soát theo chức năng. Toàn bộ trường trống, ô lựa chọn và bảng câu hỏi của 16 mẫu được đối chiếu trước/sau.

**Đạt.** Các lời tự thừa nhận hiệu lực được xử lý theo đối chiếu trên. Quét lại toàn bộ văn bản sử dụng và kiểm tra kết xuất không phát hiện các câu tự thừa nhận đã xác định. Trích đoạn cũ tại bảng này lưu dấu vết biên tập.

## 6. D14 và các biểu mẫu độc lập

D14 giữ ba đề nghị theo thứ tự.

1. Nguyện vọng đóng góp theo năng lực, lý do, chuyên môn, kinh nghiệm, lĩnh vực mong muốn và hướng dẫn hình thức đóng góp hợp pháp.
2. Đề nghị xem xét kết luận khám, giải thích và hướng dẫn giám định khi có khiếu nại sức khỏe, theo Điều 10 Thông tư 105/2023/TT-BQP đã được sửa đổi.
3. Đề nghị dự phòng xem xét tạm hoãn hoặc miễn gọi nhập ngũ nếu các đề nghị tại mục 1 và 2 không được đáp ứng và có căn cứ luật định tương ứng.

So với đường cơ sở, mục 3 đã khôi phục quan hệ dự phòng với hai mục trước và ghi rõ cả hai điều kiện cùng tồn tại. Khoản 1 Điều 41 quy định căn cứ tạm hoãn, gồm trường hợp chưa đủ sức khỏe theo kết luận của Hội đồng khám sức khỏe. Khoản 2 Điều 41 quy định căn cứ miễn. Chủ tịch UBND cấp tỉnh quyết định theo Điều 42. Hướng dẫn về căn cứ luật định độc lập nằm tại F.1 và README tài nguyên. Thủ tục và Mẫu 8 Phụ lục V trong mục 2 được bảo toàn. [Luật NVQS hợp nhất](https://vanban.chinhphu.vn/?docid=219575&pageid=27160) · [Văn bản hợp nhất 88/VBHN-BQP](https://congbao.chinhphu.vn/van-ban/van-ban-hop-nhat-so-88-vbhn-bqp-46656.htm).

D14 có các khoảng điền lý do, chuyên môn, kết quả và ngày khám, căn cứ, tài liệu chứng minh, tài liệu kèm theo và chữ ký. Tên tệp và bố cục một trang A4 được giữ. Phụ lục F.1, Bảng 30, README và ZIP diễn đạt cùng trình tự và điều kiện dự phòng.

Cả 14 mẫu D01–D14 có dòng số CCCD, ngày cấp và nơi cấp, giữ đủ trường thông tin, nội dung đề nghị và chữ ký. Phần kính gửi để trống cấp hành chính. Mục tài liệu kèm theo được bố trí trước lời đề nghị cuối, địa điểm và ngày tháng đặt ngay trên dòng người làm đơn. Đã bỏ đoạn ghi chú hướng dẫn lặp ở cuối mỗi đơn và kiểm tra lại bố cục một trang A4. D01–D13 dùng cỡ chữ nội dung 14 pt, D14 dùng 12,5 pt. Khoảng cách dòng và đoạn được tăng phù hợp với lượng nội dung để tạo thêm chỗ điền tay và ký tên.

| Mẫu | Nội dung được đối chiếu | Trang A4 | Kết quả |
|---|---|---:|---|
| D01 | Nguyện vọng tình nguyện, điều kiện khoản 3 Điều 41 và cam kết trung thực. | 1 | Đạt |
| D02 | Nguyện vọng phục vụ theo chuyên môn và căn cứ bố trí. | 1 | Đạt |
| D03 | Nguyện vọng không nhập ngũ, lý do, đề nghị ghi nhận. | 1 | Đạt |
| D04 | Tạm hoãn theo khoản 1 Điều 41, thẩm quyền Điều 42. | 1 | Đạt |
| D05 | Miễn theo khoản 2 Điều 41, thẩm quyền Điều 42. | 1 | Đạt |
| D06 | Xem xét kết quả và hướng dẫn khiếu nại đúng thẩm quyền. | 1 | Đạt |
| D07 | Hướng dẫn giám định theo Điều 10, Mẫu 8 và đúng đầu mối. | 1 | Đạt |
| D08 | Đóng góp theo năng lực qua hình thức hợp pháp. | 1 | Đạt |
| D09 | Ghi nhận điều kiện tuyển chọn, cập nhật theo Điều 15, 17. | 1 | Đạt |
| D10 | Cập nhật hồ sơ, đăng ký bổ sung/chuyển đăng ký, cam kết trung thực. | 1 | Đạt |
| D11 | Kiến nghị chính sách độc lập, thông tin và đề nghị tiếp nhận. | 1 | Đạt |
| D12 | Hoàn cảnh gia đình, căn cứ và thẩm quyền tạm hoãn. | 1 | Đạt |
| D13 | Nguyện vọng tự nguyện có điều kiện. | 1 | Đạt |
| D14 | Trình tự ba đề nghị, điều kiện dự phòng, giám định, căn cứ và thẩm quyền. | 1 | Đạt |
| E01 | Khảo sát ẩn danh, tự nguyện, nhóm G01–G02, mã E01–E03, W01–W04a–j, M01–M04, J01–J04, S01–S02, O01, mã 97–99. Giữ 220 ô lựa chọn và ba bảng câu hỏi. | 4 | Đạt |
| F01 | Tư vấn/ghi nhận nguyện vọng, điều kiện, pháp lý, kết quả tuyển chọn, năng lực, hoàn cảnh, đồng ý riêng, tiếp nhận, xác nhận, bảo mật. Giữ 33 ô lựa chọn. | 3 | Đạt |

Tất cả 16 biểu mẫu đã được mở và kết xuất thử thành 21 trang A4. Đã kiểm tra trực quan từng trang, thử điền trên bản sao, lưu và mở lại từng biểu mẫu. Toàn bộ trường mẫu để trống khi phân phối. Chưa triển khai khảo sát hoặc tiếp nhận hồ sơ hành chính thực tế.

## 7. Chuẩn hóa thuật ngữ tiếng Việt

| Phạm vi | Thuật ngữ trước hiệu chỉnh | Thuật ngữ hoàn thiện |
|---|---|---|
| Lý thuyết | Self-Determination Theory (SDT) | Lý thuyết tự quyết (LTTQ) |
| Chỉ số | KPI | Chỉ số đánh giá kết quả |
| Chuyên môn | IT | Công nghệ thông tin (CNTT) |
| Mục 4.4 | Eligibility–Willingness Alignment | Sự tương thích giữa điều kiện tuyển chọn và nguyện vọng |
| Mục 9.2.7 | Capability–Willingness–National Demand | Năng lực – nguyện vọng – nhu cầu quốc gia |
| Mục 4.5.1 | Conditional Willingness | Tự nguyện có điều kiện |
| Bảng 27 | Eligibility-first, Volunteer-first, Competency-based, Preference-based, Hybrid selection | Ưu tiên điều kiện tuyển chọn, ưu tiên tình nguyện, tuyển chọn theo năng lực, phân bổ theo nguyện vọng, tuyển chọn kết hợp |
| Bảng 07 | Loss of autonomy, Psychological reactance, Anticipatory anxiety, Fear of missing out, Identity disruption, Institutional dependency, Learned helplessness, Post-service adjustment | Mất quyền tự chủ, phản kháng tâm lý, lo âu dự báo, sợ bỏ lỡ, gián đoạn bản sắc, phụ thuộc môi trường tổ chức, bất lực học được, thích nghi sau xuất ngũ |
| Bảng 25 | Amotivation, External regulation, Introjected regulation, Identified regulation, Integrated regulation, Intrinsic motivation | Thiếu động lực, điều chỉnh bên ngoài, áp lực nội tâm hóa, công nhận giá trị, tích hợp giá trị, động lực nội tại |
| Bảng 28 | Eligibility rate, Willingness rate, Volunteer fulfillment rate, Unwilling conscription rate, Blocked volunteer rate | Tỷ lệ đủ tiêu chuẩn, tỷ lệ chủ động muốn phục vụ, tỷ lệ đáp ứng nguyện vọng tình nguyện, tỷ lệ nhập ngũ ngoài nguyện vọng ban đầu, tỷ lệ người có nguyện vọng chưa đủ tiêu chuẩn |
| Bảng 28 | Conditional willingness rate, Competency matching rate, Motivation change, Perceived fairness, Post-service satisfaction | Tỷ lệ chuyển sang sẵn sàng có điều kiện, tỷ lệ bố trí phù hợp năng lực, thay đổi động lực, cảm nhận công bằng, mức hài lòng sau xuất ngũ |
| Chương 10 | Realism, Communitarianism, Liberalism, Utilitarianism, Egalitarianism, Social Contract, Human Capital, Capability Approach | Chủ nghĩa hiện thực, chủ nghĩa cộng đồng, chủ nghĩa tự do, chủ nghĩa vị lợi, chủ nghĩa bình đẳng, khế ước xã hội, lý thuyết vốn con người, tiếp cận năng lực |
| Hình 4.1 | Autonomy, Competence, Relatedness | Tự chủ, năng lực, gắn kết |
| Các mục liên quan | Opportunity Cost, implicit tax of conscription, Multidisciplinary National Service, National Service, Military Service, role-based eligibility, tên bốn phương diện công bằng và ba cấp độ cải cách bằng tiếng Anh | Chi phí cơ hội, thuế hiện vật bằng thời gian và sức lao động, nghĩa vụ quốc gia đa lĩnh vực, nghĩa vụ phục vụ quốc gia, nghĩa vụ quân sự, đánh giá theo vị trí, bốn phương diện công bằng và ba cấp độ nghiên cứu cải cách bằng tiếng Việt |

Kiểm tra các đoạn/ô văn bản, mô tả hình và nhãn SVG của hồ sơ và biểu mẫu, cùng PDF, tài nguyên đóng gói, README, CHANGELOG và thông tin trích dẫn. Tên tiếng Anh ở cột truy vết là thuật ngữ nguồn cần đối chiếu. Tiếng Việt được thống nhất ở đề mục, văn bản, bảng, chỉ số, chú thích và văn bản thay thế. Tên tài liệu và tác giả nước ngoài, DOI, URL, định danh kỹ thuật, tên chuẩn và định dạng, mã biểu mẫu và mã biến khảo sát giữ nguyên chức năng.

Hình 4.1 được kết xuất lại ảnh tương thích 2.400 × 432 điểm ảnh từ SVG đã sửa, với phông DejaVu Sans, giữ vị trí văn bản, kích thước và màu của sơ đồ. SVG và PNG tương thích được nhúng trong DOCX. PDF và PNG tương thích hiển thị đúng ba nhãn tiếng Việt.

**Đạt.** Quét lại các thuật ngữ được yêu cầu, các biến thể tiếng Anh trong phần nghiên cứu và nhãn hình. Không phát hiện thuật ngữ thuộc danh sách cần Việt hóa còn sót trong nội dung sử dụng.

## 8. Đối chiếu căn cứ pháp lý

Mốc rà soát trước là 19/12/2026. Ngày 22/12/2026 kiểm tra lại đường dẫn văn bản, nội dung sử dụng trong D14, thẩm quyền, hồ sơ giám định, căn cứ tạm hoãn/miễn và hướng dẫn chung. Các bản hợp nhất được đối chiếu cùng văn bản sửa đổi, bản ký hoặc Công báo.

| Tham chiếu | Nội dung đối chiếu | Vị trí sử dụng |
|---|---|---|
| [1] | Văn bản hợp nhất 133/2026/VBHN-LQ-VPQH ngày 18/9/2026. Điều 15–17, 30–31, 34–42, đặc biệt căn cứ Điều 41 và thẩm quyền Điều 42 trên bản ký. [Nguồn Quốc hội](https://vanban.chinhphu.vn/?docid=219575&pageid=27160) · [Bản PDF có chữ ký](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/9/133-vbhn-vpqh.signed.pdf) | 1.1–1.3, 5.1, 5.5, D, F, D04–D10, D12, D14 |
| [29–31] | Thông tư 148/2018/TT-BQP và các sửa đổi 68/2025, 173/2026. Thông tư 173 hiệu lực 28/10/2026. Điều 6 cập nhật dẫn chiếu tiêu chuẩn chính trị, sức khỏe; Điều 7 liên quan giới hạn số gọi khám và dự phòng. [TT 148](https://vanban.chinhphu.vn/?docid=195396&pageid=27160) · [TT 68](https://vanban.chinhphu.vn/?docid=214707&pageid=27160) · [TT 173](https://congbao.chinhphu.vn/van-ban/thong-tu-so-173-2026-tt-bqp-470892/70030.htm) | 1.1–1.3, 5.5 |
| [32–33, 38] | Thông tư 105/2023/TT-BQP, sửa đổi tại Thông tư 106/2025 (hiệu lực 30/9/2025) và văn bản hợp nhất 88/VBHN-BQP ngày 17/11/2025. Đối chiếu Điều 10 và hồ sơ, Mẫu 8 Phụ lục V. [TT 105](https://vanban.chinhphu.vn/?docid=209184&pageid=27160) · [TT 106](https://vanban.chinhphu.vn/?docid=215514&pageid=27160) · [Công báo](https://congbao.chinhphu.vn/van-ban/van-ban-hop-nhat-so-88-vbhn-bqp-46656.htm) | 1.1–1.3, 5.1, F, D07, D14 |
| [2–4, 36] | Luật CAND hợp nhất 84/VBHN-VPQH, NĐ 70/2019/NĐ-CP sửa theo Điều 11 NĐ 184/2025 (hiệu lực 01/7/2025), TT 101/2025/TT-BCA (hiệu lực 03/11/2025, trang Bộ Công an ghi còn hiệu lực). [Luật CAND](https://vanban.chinhphu.vn/?docid=217372&pageid=27160) · [NĐ 70](https://vanban.chinhphu.vn/?docid=197707&pageid=27160) · [NĐ 184](https://vanban.chinhphu.vn/?docid=214457&pageid=27160) · [TT 101](https://vanban.bocongan.gov.vn/co-so-du-lieu-van-ban/thong-tu-quy-dinh-ve-tuyen-chon-va-thuc-hien-che-do-chinh-sach-doi-voi-cong-dan-thuc-hien-nghia-vu-tham-gia-cong-an-nhan-dan-1763108913?tab=fulltext) | 1.1–1.3, D, F |
| [34–35] | Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và NĐ 356/2025/NĐ-CP (hiệu lực 01/01/2026). Quyền chủ thể, căn cứ, mục đích xử lý và dữ liệu sức khỏe nhạy cảm được giữ ở hồ sơ, E01 và F01. [Luật](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [Nghị định](https://vanban.chinhphu.vn/?docid=216387&pageid=27160) | 5.1, 9.2.3, C, E, F |
| [37] | Luật Khiếu nại hợp nhất 28/VBHN-VPQH ngày 13/3/2026. Điều 7, 9, 12, 35 về trình tự, thời hiệu, quyền/nghĩa vụ và tạm đình chỉ riêng. [Nguồn Quốc hội](https://vanban.chinhphu.vn/?docid=217201&pageid=27160) | 5.1, F, D06 |
| [5–6, 27] | Chế độ trợ cấp xuất ngũ, mức lương cơ sở và phạm vi tiếp nhận phản ánh quy định hành chính. [Nguồn chế độ](https://xaydungchinhsach.chinhphu.vn/che-do-tro-cap-xuat-ngu-mot-lan-tro-cap-tao-viec-lam-voi-ha-si-quan-binh-si-xuat-ngu-119250829165920676.htm) · [Mức lương cơ sở](https://vanban.chinhphu.vn/?docid=218107&pageid=27160) · [TT 57/2023/TT-BCA](https://baochinhphu.vn/tiep-nhan-xu-ly-phan-anh-kien-nghi-ve-quy-dinh-hanh-chinh-cua-bo-cong-an-102231221142737418.htm) | 3.2, B, D |

Kết quả trọng tâm trong phạm vi nội dung đã đối chiếu.

- Điều 34 và 40 Luật NVQS phân định thẩm quyền gọi, tổ chức khám và giao quyết định. Điều 41 quy định từng nhóm căn cứ và Điều 42 xác định thẩm quyền tạm hoãn, miễn của Chủ tịch UBND cấp tỉnh. Điều 39 quy định nhiệm vụ tổng hợp, báo cáo của Hội đồng NVQS cấp xã.
- Khi có khiếu nại liên quan sức khỏe, Hội đồng NVQS cấp xã hoặc Ban Chỉ huy phòng thủ khu vực đề nghị Hội đồng giám định y khoa cấp tỉnh thực hiện giám định. Hồ sơ theo Điều 10 Thông tư 105/106 gồm đơn cá nhân Mẫu 8 Phụ lục V, văn bản đề nghị và bản sao hợp lệ phiếu sức khỏe tương ứng. Thời hạn kết luận 15 ngày kể từ khi nhận đủ hồ sơ hợp lệ. D07 và D14 đề nghị hướng dẫn đúng thủ tục.
- Điều 6 Thông tư 173 dẫn chiếu tuyển công dân sức khỏe loại 1–3 theo Điều 5–6 Thông tư 105 đã sửa bởi Thông tư 106. Tiêu chí riêng và điều kiện loại trừ của Thông tư 148/68 vẫn cần được đối chiếu. Điều 7 quy định giới hạn gọi khám bốn lần chỉ tiêu gọi nhập ngũ, dự phòng không quá 5% chỉ tiêu giao quân.
- Điều 15, 17 Luật NVQS điều chỉnh đăng ký và cập nhật khi có thay đổi. D09, D10, D và F dùng đầu mối tương ứng. Quy trình nghĩa vụ CAND được đối chiếu theo văn bản riêng.
- E01 giữ thiết kế ẩn danh và tự nguyện, F01 giữ yêu cầu thông báo mục đích, căn cứ, phạm vi truy cập, thời hạn lưu, quyền đính chính và đồng ý nghiên cứu riêng. Phụ lục C đề cập giao thức giả danh khi theo dõi dọc.
- Mô hình đa lĩnh vực, phương thức tuyển chọn và các thang đo được trình bày như kịch bản, công cụ nghiên cứu. Hồ sơ phân định luật hiện hành và phương án chính sách tại phần phân tích và hướng dẫn chung.

**Đạt** đối với nội dung pháp lý đã đối chiếu. Bản TT 68 có chữ ký và cổng văn bản Chính phủ ghi ngày hiệu lực 03/7/2025, trong khi mục thuộc tính Công báo ghi 01/7/2025. Hồ sơ dùng ngày ban hành 03/7/2025. Trường hợp áp dụng riêng trong ngày 01–02/7/2025 cần xác minh thêm. Dẫn chiếu TTLT 50/2016/TTLT-BQP-BCA sau sửa đổi TT 97/2025/TT-BQP được xác nhận trong Điều 6 TT 173. Rà soát toàn bộ chi tiết tiêu chuẩn chính trị và tài liệu hướng dẫn áp dụng còn **Chưa xác minh**. [TT 68, Cổng Chính phủ](https://vanban.chinhphu.vn/?classid=1&docid=214707&orggroupid=4&pageid=27160) · [TT 68, Công báo](https://congbao.chinhphu.vn/van-ban/thong-tu-so-68-2025-tt-bqp-45432.htm).

## 9. Kiểm định số liệu, nguồn học thuật và đường dẫn

| Nội dung | Phép kiểm | Kết quả |
|---|---|---|
| Bảng 04, [5–6] | Mức cơ sở 2.530.000 đồng/tháng từ 01/7/2026, trợ cấp 2 tháng mức cơ sở mỗi năm phục vụ và 6 tháng tạo việc làm khi đủ điều kiện. Tính lại 10,12 + 15,18 = 25,30 triệu đồng. | Đạt |
| Bảng 05, Bảng 20, Phụ lục B, Hình 3.1–3.2 | Tính lại theo thu nhập tháng 7/10/15/25 triệu, tăng lương năm hai 0/5/10/10%. Thu nhập 24 tháng 168/246/378/630 triệu, chênh lệch gộp 142,7/220,7/352,7/604,7 triệu. Các trường hợp 12 và 18 tháng đúng, kịch bản 80% có việc cho 302,4 và 277,1 triệu. Hai lộ trình tuổi 22 có 60 tháng và 24 + 36 tháng. | Đạt |
| [8–9], Mục 7.2, Hình 7.1 | Dân số trung bình 2025 là 102,3 triệu, mức sinh 1,93, nhóm 0–14 tuổi từ 23,5% xuống 22,8%, nhóm 15–59 khoảng 62,7%. Mốc 2036 được trình bày theo điều kiện dự báo. [Cục Thống kê](https://www.nso.gov.vn/du-lieu-va-so-lieu-thong-ke/2026/01/thong-cao-bao-chi-tinh-hinh-kinh-te-xa-hoi-quy-iv-va-nam-2025/) · [Cục Dân số](https://vnpa.moh.gov.vn/mot-so-thong-tin-ve-tinh-hinh-dan-so-nam-2025-d5112.html). | Đạt ở mức số liệu, diễn giải |
| [10–12] | Kiểm tra tên, tác giả, tạp chí, DOI, tóm tắt nghiên cứu Đan Mạch/Thụy Điển và giới hạn khái quát. [10, tạp chí](https://www.journals.uchicago.edu/doi/abs/10.1086/704495) · [10, chỉ mục](https://econpapers.repec.org/article/ucpjlabec/doi_3a10.1086_2f704495.htm) · [11](https://ideas.repec.org/a/eee/poleco/v93y2026ics0176268025001533.html) · [12](https://ideas.repec.org/a/ucp/jhucap/doi10.1086-719950.html) | Đạt ở mức thư mục, tóm tắt |
| [13–15] | Giữ LTTQ, cơ chế tâm lý và giới hạn đo lường. Đối chiếu lại công trình gốc của [Ryan–Deci](https://selfdeterminationtheory.org/SDT/documents/2000_RyanDeci_SDT.pdf) và [Maier–Seligman](https://pmc.ncbi.nlm.nih.gov/articles/PMC4920136/). Nguồn về phản kháng tâm lý còn truy cập được. | Đạt ở mức khái niệm, truy vết |
| [16–18, 26] | Kiểm tra đường dẫn các bài về kiến nghị cử tri, sự việc năm 2021, Đề án 1496. Giữ vai trò của các nguồn bối cảnh, giới hạn chứng cứ. | Đạt ở mức đường dẫn, bảo toàn diễn giải |
| [19–23] | Kiểm tra nguồn chính thức. Singapore 24 tháng, Hàn Quốc có thời hạn theo quân chủng, Phần Lan 165/255/347 ngày, phục vụ phi quân sự 347 ngày, Na Uy áp dụng cho cả hai giới từ 2015. [Singapore](https://www.cmpb.gov.sg/about-us/discover-ns/) · [Phần Lan](https://valtioneuvosto.fi/en/-/1950813/new-conscripts-to-begin-service-at-the-army) · [Phi quân sự](https://siviilipalveluskeskus.fi/en/frontpage/non-military-service/before-your-non-military-service-starts/applying-for-non-military-service/) | Đạt ở mức thời hạn, nguồn tham chiếu |
| [7, 24–25, 27] | Kiểm tra đường dẫn về sách trắng và chính sách bốn không, tài liệu bối cảnh sửa luật và tiếp nhận phản ánh. Giữ phân định quy định hiện hành và đề xuất nghiên cứu. | Đạt ở mức đường dẫn, bảo toàn diễn giải |
| [28] | Đối chiếu Mario Lementa, Ülle Säälik, Aivar Ots, Inga Karton, số 19 (2022), đăng trực tuyến 28/5/2024. DOI và trang tạp chí trả HTTP 200. Giữ giới hạn nghiên cứu tại một đơn vị Estonia. [Trang tạp chí](https://ojs.utlib.ee/index.php/st/article/view/24129) · [DOI](https://doi.org/10.15157/st.vi19.24129) | Đạt |

Công thức, giả định, phân nhóm, mẫu số, yêu cầu bảo mật và giới hạn suy rộng được bảo toàn. Công trình chưa có dữ liệu khảo sát đại diện toàn quốc, chưa được kiểm định thực địa và chưa qua phản biện học thuật chính thức. Việc tái phân tích dữ liệu gốc và thẩm định sâu toàn bộ công trình quốc tế ở cấp phương pháp thống kê là **Chưa xác minh**.

### Kết quả kiểm tra URL ngày 22/12/2026

Gọi HTTP GET theo chuyển hướng và đối chiếu nguồn cho 53 URL duy nhất trong hồ sơ chính, README gốc và README tài nguyên. Có 46 đích trong hồ sơ, 47 phản hồi HTTP 200, năm phản hồi 403 và một phản hồi 203. Không ghi nhận đường dẫn trả 404. Các URL văn bản pháp lý trong ba tài liệu trên trả HTTP 200. DOI [28] và trang tạp chí đều tải được trong phạm vi phép thử.

Kiểm tra thêm 11 URL chỉ xuất hiện trong báo cáo kiểm định. Mười URL trả HTTP 200, trang tạp chí của [10] trả 403 khi gọi trực tiếp nhưng có thông tin thư mục và tóm tắt trên chỉ mục EconPapers trả 200.

| Nguồn | Kết quả trực tiếp | Kiểm tra bổ sung |
|---|---|---|
| [10], [12] | DOI chuyển đến trang tạp chí, đích trả 403. | DOI và thông tin thư mục khớp với trang tạp chí qua công cụ web và các chỉ mục EconPapers, IDEAS. |
| [13] | DOI chuyển đến trang APA, trả 403. | Kiểm tra bản Ryan–Deci và thông tin thư mục, DOI khớp. |
| [11] | ScienceDirect trả 403, DOI trả 200. | DOI và thư mục được đối chiếu tại RePEc. |
| [15] | PubMed trả 203. | Tra cứu thông tin PubMed và bản lưu tại PubMed Central. |
| [21] | Trang Chính phủ Phần Lan trả 403 khi gọi trực tiếp. | Nội dung nguồn được xác minh qua công cụ tra cứu web. |
| [28] | DOI và trang tạp chí đều trả 200. | Tác giả, số, ngày công bố và DOI khớp. |

Các trường hợp 403/203 được phân loại **Chưa xác minh** về khả năng tải trực tiếp từ môi trường gọi HTTP này. Thông tin nguồn, đích DOI và nội dung liên quan có phương thức đối chiếu bổ sung như trên. Khả năng truy cập từ từng mạng người đọc và đọc toàn văn mọi công trình có giới hạn truy cập cần xác minh riêng.

## 10. Kiểm định kỹ thuật và bố cục sau hiệu chỉnh

| Tiêu chí | Kết quả | Bằng chứng lần kiểm định này |
|---|---|---|
| Nội dung so với hai ấn bản trước và đường cơ sở | Đạt | Mục 3, đối chiếu từng chương, hình, bảng và nguồn. |
| Thành phần hồ sơ | Đạt | 13 chương, 17 hình, 31 bảng đánh số, 38 nguồn, phụ lục A–G. |
| Đủ 16 biểu mẫu | Đạt | D01–D14, E01, F01. Các trường điền để trống, 14 mẫu đơn có dòng số CCCD, ngày cấp, nơi cấp, đủ 21 trang PDF thử. |
| Cấu trúc mở đầu, lịch sử và tự thừa nhận | Đạt | Trang 2, G, đối chiếu Mục 4–5, kiểm tra toàn văn và bộ mẫu. |
| Thuật ngữ | Đạt | Mục 7. Văn bản, bảng, SVG/PNG và văn bản thay thế được kiểm tra. |
| D14 | Đạt | 3 mục theo thứ tự, điều kiện dự phòng đồng thời, căn cứ luật định, 1 trang A4. Mô tả trong F, Bảng 30, README và ZIP khớp. |
| DOCX mở, sửa, lưu và mở lại | Đạt | Cả 17 tệp mở và kết xuất bằng Microsoft Word. Thử biên tập trên bản sao, lưu và mở lại thành công 17/17. Mã SHA-256 tệp nguồn khớp với tệp dùng để kết xuất. |
| Tính toàn vẹn OOXML | Đạt | 17 DOCX kiểm tra CRC, tổng 320 phần ZIP, 272 phần XML/RELS phân tích hợp lệ. Kiểm tra quan hệ, đích tài nguyên, mã quan hệ và mở bằng thư viện DOCX. |
| Tài nguyên E01/F01 | Đạt | E01 43.226 byte, F01 39.741 byte, mỗi tệp có 0 ảnh nhúng dư thừa và 0 phần XML tùy chỉnh. Bảng câu hỏi và trường điều tra giữ nội dung. |
| PDF từ DOCX | Đạt | Microsoft Word kết xuất ổn định 45 trang A4 (xấp xỉ 595,32 × 841,92 pt), kiểm tra 478/478 đoạn và 698/698 ô bảng trích xuất sau chuẩn hóa khoảng trắng. |
| Mục lục, danh mục hình/bảng và dấu trang | Đạt | 22 dòng mục lục, 17 dòng danh mục hình, 31 dòng danh mục bảng. 70/70 số trang và đích điều hướng khớp, 98/98 dấu trang PDF khớp đề mục Word và trang đích. Mục 6.5 và 6.6 duy nhất. |
| Liên kết ngoài trong DOCX và PDF | Đạt về cấu trúc | 53 chú thích URL trong PDF, 46 đích duy nhất khớp quan hệ DOCX. Kiểm tra HTTP và giới hạn ở Mục 9. |
| Đường dẫn nội bộ kho | Đạt | 17 liên kết cục bộ README tài nguyên, 8 liên kết README gốc, 1 liên kết CHANGELOG và 11 đích tương đối của báo cáo kiểm định đều tồn tại. |
| Bố cục trực quan hồ sơ | Đạt | Kiểm tra toàn bộ 45 trang kết xuất, xem riêng phần mở đầu, Hình 4.1, Bảng 30/F.2 và G. Sửa chân trang, ngắt trang trường F.2 và đoạn giấy phép G từng tràn trang. Vùng chữ, hình, bảng hiển thị đầy đủ trong bản cuối. |
| Bố cục trực quan biểu mẫu | Đạt | Kiểm tra toàn bộ 21 trang của 16 mẫu. 14 mẫu D đều đơn trang, E01 4 trang, F01 3 trang, các dòng điền đầy đủ. Mục tài liệu kèm theo, ngày tháng và khối chữ ký đúng vị trí. Cỡ chữ và khoảng cách dòng được tăng, các trường điền và vùng ký tên được kiểm tra lại. |
| Phông chữ và khổ in | Đạt | Giữ khổ A4, lề, kiểu văn bản, bảng phông và chủ đề DOCX chính. Kết xuất với Liberation Sans/Serif và DejaVu Sans cho hình. PDF còn dùng Arial, Calibri Bold và Symbol cho ký hiệu, định dạng có sẵn. |
| Mã QR | Đạt | Giải mã PNG nhúng và ảnh trang bìa PDF bằng zxing-cpp, trả đúng URL trang phát hành GitHub. URL trả HTTP 200. |
| ZIP | Đạt | Giải nén 17 tệp trong thư mục thử. CRC, danh sách và từng byte của 16 DOCX và README khớp thư mục nguồn. |
| SHA-256 | Đạt | 3/3 tài sản có mã khớp, tính bằng Python và PowerShell độc lập. Xem Mục 11. |
| Thông tin ấn bản, giấy phép | Đạt | Ngày hoàn thiện 22/12/2026, 45 trang, 16 biểu mẫu, tên tệp và phiên bản đồng bộ README, CHANGELOG, CFF. 17 Word có siêu dữ liệu phiên bản 1.1.1, ngôn ngữ vi-VN, số trang đúng. Sửa giá trị phiên bản cũ và ngày tạo mặc định không phản ánh thời điểm thực. CFF hợp lệ theo [lược đồ CFF 1.2.0](https://citation-file-format.github.io/1.2.0/schema.json). CC BY 4.0 và giấy phép bên thứ ba được giữ. |
| Dữ liệu cá nhân và mã nhúng | Đạt | Kiểm tra nội dung, siêu dữ liệu, quan hệ và cấu trúc ZIP. Không phát hiện mẫu đã điền, macro, chú thích biên tập, thay đổi theo dõi hoặc đường dẫn máy cá nhân trong tài liệu giao. |
| Bảo toàn tệp lịch sử | Đạt | 22/22 SHA-256 của tệp v1.0.0, v1.1.0 giữ nguyên. Đối chiếu hai thẻ và sáu mã tài sản công bố qua GitHub API. |
| In và quét mã QR trên giấy | Chưa xác minh | Phân trang A4, kết xuất và giải mã QR số đạt. Chưa in giấy vật lý. |
| Kiểm định thực nghiệm, phản biện học thuật | Chưa xác minh | Chưa thực hiện khảo sát, thí điểm, chuẩn hóa thang đo hoặc đánh giá thực địa, phản biện chính thức. |
| Khả năng mở toàn bộ URL trực tiếp | Chưa xác minh | Có 53 URL đã thử, ngoại lệ HTTP ở Mục 9. Căn cứ và DOI được kiểm tra trong phạm vi nêu trên. |

Các lỗi định dạng và đồng bộ được phát hiện trong kiểm định đã sửa và xác minh lại. Kiểm định kỹ thuật tập trung vào chất lượng sản phẩm tài liệu. Việc áp dụng pháp luật đối với tình trạng công dân, sức khỏe, điều kiện tuyển chọn cụ thể phụ thuộc hồ sơ và thời điểm áp dụng.

## 11. SHA-256 của tài sản ấn bản và bảo toàn lịch sử

| Tài sản | Byte | SHA-256 |
|---|---:|---|
| [PDF](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf) | 1.128.527 | `b0ac57c83b53bd4beaf2a5a9c8489c941ebcd26e13c26ba3db4132d3c20b66e1` |
| [DOCX](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx) | 1.103.891 | `9adddbb6bd1b6bfca06ea2c729bc80d9c05d2fe2a364a9894f42ce61b8c3da44` |
| [ZIP bổ trợ](Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip) | 584.086 | `0f5c4da8f7a8b1f528e38d34abdef1ab5a91be3aac43ebcc5600a4390cdc4415` |

Mã SHA-256 của [SHA256SUMS.txt](SHA256SUMS.txt) là `3c545d09d22bf5d2f4a6fc883f009c5ff797242ada1636d65e39f243c44a3aeb`. Ba dòng được kiểm tra độc lập sau khi đồng bộ toàn bộ tài sản.

### Tài sản đã công bố (GitHub API)

| Ấn bản/tài sản | SHA-256 trước = sau |
|---|---|
| v1.0.0 PDF | `5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152` |
| v1.0.0 DOCX | `abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0` |
| v1.1.0 PDF | `bbeaf88b144262a7deaa822b94d93cd1f1a8d46136f6ccad11191f10993351f7` |
| v1.1.0 DOCX | `18ebbff5e8858454cc89eb1f3c008cfc57f0531f4e32cf6074d35d24ba1cf4ed` |
| v1.1.0 ZIP | `fd601532ef8ec7684c5590c20158c20fc62506d411255e388bfe18a02a6b83db` |
| v1.1.0 SHA256SUMS.txt | `c56075e89f3966831e711edda5e35aab428651df295876d05e2331e31418e11f` |

Bảo toàn 22 tệp lịch sử, đối chiếu chi tiết tại phụ lục kiểm định cuối báo cáo. LICENSE giữ SHA-256 `9ba9550ad48438d0836ddab3da480b3b69ffa0aac7b7878b5a0039e7ab429411`, giấy phép CC BY 4.0 và thông báo giấy phép plugin Obsidian giữ nguyên.

## 12. Ghi chú ấn bản v1.1.1 — Đính chính và hoàn thiện

Hoàn thiện ngày 22/12/2026 (giờ Việt Nam).

- Đính chính số mục 6.6, các tham chiếu, DOI [11] và [28], đồng bộ thông tin ấn bản. Cập nhật căn cứ pháp lý về tuyển chọn quân đội, sức khỏe, giám định, tạm hoãn, miễn, khiếu nại, nghĩa vụ CAND và bảo vệ dữ liệu cá nhân.
- Hợp nhất phần mở đầu và sáu nhóm kiến nghị với công trình, tập trung lịch sử ấn bản tại Phụ lục G. Thống nhất tiếng Việt của lý thuyết, mô hình, phương án tuyển chọn, chỉ số, bảng biểu, Hình 4.1 và văn bản thay thế.
- Hoàn thiện E01, F01, 14 mẫu đơn D01–D14. Tập trung hướng dẫn hiệu lực pháp lý ở phần dùng chung. Khôi phục trường số CCCD, ngày cấp, nơi cấp, bỏ ghi chú lặp cuối các mẫu đơn và thống nhất vị trí tài liệu kèm theo, ngày ký, chữ ký. Phần kính gửi để trống cấp hành chính. Tăng cỡ chữ và khoảng cách dòng của 14 mẫu đơn, mỗi mẫu vẫn vừa một trang A4. D14 trình bày nguyện vọng theo năng lực, đề nghị xem xét kết luận khám và giám định, phương án dự phòng xem xét tạm hoãn hoặc miễn nếu các đề nghị trước không được đáp ứng và có căn cứ tương ứng.
- Kết xuất 45 trang A4, giữ 13 chương, 17 hình, 31 bảng phân tích, 38 nguồn và phụ lục A–G. Bộ ZIP độc lập và bảng mã SHA-256 được đồng bộ với DOCX và PDF.
- Bảo toàn tệp, số hiệu và lịch sử hai ấn bản trước. Mã QR trên bìa dẫn đến trang phát hành của GitHub.

### Tài sản của ấn bản

- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf`
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx`
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip`
- `SHA256SUMS.txt`

Công trình dựa trên nghiên cứu tài liệu, xây dựng giả thuyết và kiến nghị chính sách của công dân. Các biểu mẫu thuộc thiết kế nghiên cứu thử nghiệm, phương án chính sách có giới hạn được nêu trong công trình. Giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) áp dụng trong phạm vi quyền cấp phép. Thông tin và tài sản công bố được tra cứu tại [trang phát hành của GitHub](https://github.com/elvisisvan/vietnam-conscription-policy/releases).

## Phụ lục kiểm định — SHA-256 của toàn bộ tệp lịch sử

Mã SHA-256 được đối chiếu với bản lưu trước khi hiệu chỉnh ngày 22/12/2026 và tính lại trên tệp sau hiệu chỉnh.

| Tệp lịch sử | SHA-256 trước = sau | Kết quả |
|---|---|---|
| `v1.0.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026.docx` | `abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0` | Đạt |
| `v1.0.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026.pdf` | `5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152` | Đạt |
| `v1.0.0/SHA256SUMS.txt` | `458025962bbe33937418b17c351a2ae72abb94980d7aeb63bef57c590acd4bdc` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.docx` | `18ebbff5e8858454cc89eb1f3c008cfc57f0531f4e32cf6074d35d24ba1cf4ed` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.pdf` | `bbeaf88b144262a7deaa822b94d93cd1f1a8d46136f6ccad11191f10993351f7` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/E01_Phieu_khao_sat_an_danh.docx` | `0219c399b0b3634d8edc560124037651965c52dc44e1bf32f5523e9378b2e624` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/F01_Phieu_khai_bao_nguyen_vong.docx` | `1bb30240d4daa687b9e1aaa44b08eadf2bfd2821a35e68afef48cad47e6a8cc3` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D01_Don_tinh_nguyen_nhap_ngu.docx` | `25303f5adc81bd71a6b171937089c67a0b968666830280111c5f895c3eaa166d` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D02_Don_nguyen_vong_phuc_vu_theo_chuyen_mon.docx` | `2fb2fce9cac50ec7c3db68a7665e72d648b71db42f6dee13780d78868d4c7d1a` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D03_Don_trinh_bay_nguyen_vong_khong_nhap_ngu.docx` | `ec8fb0b5abc6de001f74767996e3dc32b291e16b9e2c52939a1d57d98d43f9aa` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D04_Don_de_nghi_tam_hoan_goi_nhap_ngu.docx` | `c56ff0b9a05ff9e645dae06645f8af064cd00f7f5ad65f018020ad078f6116ae` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D05_Don_de_nghi_mien_goi_nhap_ngu.docx` | `4d2d9c724410ea348182f0d98849a30feeb0fcc8aa10332617af4fa94306a659` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D06_Don_de_nghi_xem_xet_lai_ket_qua_tuyen_chon.docx` | `e5bb90dae123169d062c309efced516596c7463b9182f33d9ed9b325b05946a2` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D07_Don_de_nghi_huong_dan_giam_dinh_suc_khoe.docx` | `e44b78979ae3b768798cee40833902ca37c4e97dcb867bc7dd765989547e5f30` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D08_Don_tinh_nguyen_dong_gop_theo_nang_luc.docx` | `a7d0b45147b2c971769250f8a7750a386e62292716b0692e1c999c83c8941d1b` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D09_Don_de_nghi_ghi_nhan_dieu_kien_tuyen_chon.docx` | `61486782ad5c6331a2f12d9d765b500331c27baf43be55a787d90b64daf76d10` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D10_Don_de_nghi_cap_nhat_ho_so_NVQS.docx` | `91b690143e1a2878b6eb8cef4f3d87698e90e8e86af903a7dac71f3c409eeec8` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D11_Don_kien_nghi_hoan_thien_chinh_sach.docx` | `ee36879b9c3c16faf85ca97b04db579a5f60e0195ed0cc246c6566cecfd18ba8` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D12_Don_trinh_bay_hoan_canh_gia_dinh.docx` | `4813eb6a0c37ede1240494628c09cb92fbe9a49cabf5af07d08888bc37b99b16` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/Mau_don_NVQS_DOCX/D13_Don_trinh_bay_nguyen_vong_tu_nguyen_co_dieu_kien.docx` | `32b1d2d9bec612d480ec4ce1cd62fec3ea49ef14d8126adc0f7708d89a5c7136` | Đạt |
| `v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/README.md` | `a5e501bd5764731385b30f1323bf45768c0f1dcf976280e2985604c2a716fe40` | Đạt |
| `v1.1.0/SHA256SUMS.txt` | `c56075e89f3966831e711edda5e35aab428651df295876d05e2331e31418e11f` | Đạt |
