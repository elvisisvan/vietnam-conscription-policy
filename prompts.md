## v1.0.0 - tích hợp thông tin bản quyền vào câu lệnh cho codex đảm bản readme.md đơn giản ngắn gọn trực quan cho người xem
```
# Vietnam Conscription Policy — Publication Finalization

## 1. Context and objective

- Repository: `elvisisvan/vietnam-conscription-policy`
- Default branch: `main`
- Current publication: `v1.0.0`
- License: `CC-BY-4.0`
- Primary language: Vietnamese

Finalize this repository as a professional, minimalist, publicly accessible, version-controlled archive for an independent public policy research publication.

The repository primarily serves readers accessing the electronic report through the QR code printed on the physical document submitted to government authorities.

This is a research publication repository, not a software development project.

## 2. Non-negotiable constraints

- Preserve the existing PDF and DOCX files byte-for-byte.
- Do not modify, regenerate, rename, or delete either document.
- Preserve release `v1.0.0` and all its published assets.
- Preserve the existing QR code destination:
  https://github.com/elvisisvan/vietnam-conscription-policy/releases
- Do not rewrite Git history or force-push.
- Do not invent author information, academic affiliations, research findings, or institutional endorsements.
- Do not expose private personal information.
- Do not introduce unnecessary dependencies, directories, automation, or software-project conventions.
- Use standard Markdown, UTF-8, and concise Vietnamese for reader-facing documentation.
- Inspect the current repository before making changes and preserve existing work that already meets these requirements.

## 3. README.md

Rewrite README.md as a minimalist, reader-friendly publication landing page.

Prioritize immediate document access over lengthy explanations.

Target approximately 200–300 Vietnamese words or fewer. Avoid excessive headings, badges, tables, decorative elements, repetitive descriptions, and detailed research summaries.

Use the following structure:

1. Research title.
2. A concise introductory paragraph describing the research scope and independent publication status.
3. Prominent PDF and DOCX download links.
4. Brief publication metadata.
5. Recommended citation.
6. Feedback and corrections link.
7. CC BY 4.0 licensing notice.

Use direct download links through GitHub Releases:

- Latest PDF.
- Latest DOCX.
- Original publication v1.0.0.
- All releases.

Verify exact asset filenames before constructing URLs.

Use stable URLs where appropriate:

- https://github.com/elvisisvan/vietnam-conscription-policy/releases/latest
- https://github.com/elvisisvan/vietnam-conscription-policy/releases
- https://github.com/elvisisvan/vietnam-conscription-policy/releases/tag/v1.0.0

Replace all placeholder URLs, including `USERNAME`.

Publication metadata should include:

- Verified author or public author identifier.
- Initial publication date.
- Current document version.
- Language.
- Page count.

Distinguish the document preparation date from the GitHub publication date.

Briefly explain that the printed QR code directs readers to GitHub Releases, where they can access the original publication and subsequent revisions.

State concisely that the report is independent research, not an official government publication or formally peer-reviewed academic work.

Link feedback and corrections to:

https://github.com/elvisisvan/vietnam-conscription-policy/issues

Do not reproduce the report's table of contents or extensive analytical frameworks in README.md. The report itself remains the authoritative source.

Keep the README visually clean on both desktop and mobile.

## 4. Copyright and licensing — approved

The author explicitly approves Creative Commons Attribution 4.0 International (CC BY 4.0), to the extent that the author holds the relevant rights.

No further license selection or approval is required.

- SPDX identifier: `CC-BY-4.0`
- License: https://creativecommons.org/licenses/by/4.0/
- Official legal text: https://creativecommons.org/licenses/by/4.0/legalcode.en

Create a root-level `LICENSE` file containing the complete, unmodified official CC BY 4.0 legal text.

Add one concise licensing section to README.md and optionally one CC BY 4.0 badge.

Explicitly state that the license permits sharing, redistribution, translation, adaptation, and commercial use, subject to its attribution requirements.

Clarify that:

- The license applies to original research content, analytical frameworks, illustrations, and documentation for which the licensor holds the necessary rights.
- Third-party references and materials remain subject to their respective rights.
- Reusers must provide appropriate attribution, link to the license, and indicate modifications.
- Reuse must not imply author endorsement.
- No additional restrictions incompatible with CC BY 4.0 may be imposed.

Apply this licensing decision to the existing publication through repository documentation without modifying the existing PDF or DOCX files.

Do not create a new document release solely to introduce licensing metadata.

## 5. CITATION.cff

Create a valid Citation File Format document using CFF 1.2.0.

Include the appropriate fields:

- `cff-version`
- `message`
- `title`
- `authors`
- `version`
- `date-released`
- `repository-code`
- `url`
- `type`
- `abstract`
- `keywords`
- `license: CC-BY-4.0`

Use valid schema values appropriate for a research publication.

Verify the author identifier and publication title against available evidence.

Do not fabricate names, institutions, DOI, ORCID, publishers, or academic credentials.

If authorship information cannot be verified, request only the necessary confirmation while completing all other independent tasks.

Ensure the recommended citation in README.md is consistent with CITATION.cff.

Validate the file against the official CFF 1.2.0 schema.

## 6. CHANGELOG.md

Create a concise publication history using standard Markdown.

Record:

- `v1.0.0` as the initial public release.
- Its verified publication date.
- Subsequent repository documentation and metadata improvements under an appropriate Unreleased or repository-maintenance section.
- Adoption of CC BY 4.0.

Distinguish document revisions from repository maintenance.

Do not fabricate historical releases or create unnecessary version increments.

## 7. SHA256SUMS.txt

Independently calculate SHA-256 checksums for the existing PDF and DOCX.

Compare them against GitHub Release asset digests.

Expected values from the previous audit:

PDF:

`5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152`

DOCX:

`abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0`

Use the standard checksum format:

`<sha256>  <filename>`

Treat the expected values as verification references, not substitutes for independently calculating checksums.

If discrepancies are detected, investigate and report them. Do not automatically replace the affected documents.

Keep checksum verification instructions outside the main README narrative, or behind a concise collapsible details section if necessary.

## 8. GitHub repository metadata

Configure a concise Vietnamese repository description reflecting the actual research scope.

Suggested description:

"Nghiên cứu độc lập và kiến nghị hoàn thiện chính sách nghĩa vụ quân sự, nghĩa vụ tham gia Công an nhân dân tại Việt Nam."

Configure relevant GitHub topics:

- vietnam
- conscription
- national-service
- public-policy
- policy-research
- national-defense
- social-justice
- vietnamese

Verify that GitHub Issues are enabled.

Verify that GitHub recognizes the CC BY 4.0 license and citation metadata where possible.

Preserve public visibility and unrelated repository settings.

## 9. Accessibility and verification

Verify:

- Public repository accessibility.
- All README hyperlinks.
- GitHub Releases accessibility.
- Direct PDF and DOCX download links.
- Latest release redirect.
- Original v1.0.0 release accessibility.
- PDF and DOCX integrity.
- Embedded document hyperlinks.
- QR code destination, if decoding tools are available.
- CITATION.cff schema validity.
- LICENSE completeness and authenticity.
- Markdown rendering and readability.

Test unauthenticated public access wherever technically possible.

Do not claim that physical QR scanning, government submission, or physical document inspection has occurred unless actually verified.

## 10. Expected repository structure

Maintain a flat, minimal repository structure:

    vietnam-conscription-policy/
    ├── README.md
    ├── LICENSE
    ├── CITATION.cff
    ├── CHANGELOG.md
    ├── SHA256SUMS.txt
    ├── Ho_so_kien_nghi_chinh_sach_NVQS_2026.docx
    └── Ho_so_kien_nghi_chinh_sach_NVQS_2026.pdf

Do not add GitHub Pages, CI/CD workflows, issue templates, additional documentation directories, or other optional infrastructure without explicit approval.

## 11. Git workflow

Complete all authorized tasks directly.

Inspect the final Git diff and independently verify that neither binary research document has changed.

Validate all newly created or modified files.

Commit using:

`docs: finalize research publication under CC BY 4.0`

Push validated changes to `main`.

Do not create a new release or modify release v1.0.0 solely for repository documentation, licensing, or metadata changes.

## 12. Final acceptance report

Provide a concise report covering:

- Completed tasks.
- Created and modified files.
- Public download link verification.
- SHA-256 verification results.
- CC BY 4.0 implementation.
- Citation metadata validation.
- Repository settings.
- Commit and push status.
- Outstanding decisions or verification limitations.

Clearly distinguish verified results from assumptions.

## Final acceptance criteria

A reader holding the printed report must be able to scan its QR code, access the public repository releases, immediately identify and download the corresponding electronic publication, understand its licensing conditions, and cite the original work.

The repository should remain minimalist, academically credible, accessible to non-technical readers, and maintainable over time.

Preserve the intellectual integrity of the published research. Prioritize simplicity, accuracy, accessibility, and traceability over unnecessary features.
```


## v1.1.0 - đọc toàn bộ kho vietnam-conscription-policy bao gồm tất cả nhánh phiên bản ra mắt thẻ gắn v.v và thẩm định xem mọi thứ đã như yêu cầu cho v1.1.0 chưa nếu chưa rà soát toàn bộ còn thiếu bộ phận nào thì cung cấp câu lệnh đưa vào codex để hoàn thiện nếu rồi cung cấp câu lệnh đưa vào codex để thực hiện hoàn tất các nội dung còn lại, thông nhất tên cố định cho bộ tài liệu là "Ho_so_kien_nghi_chinh_sach_NVQS_2026" sau mới thêm hậu tố như "_v1.1.0"
```
# Vietnam Conscription Policy — v1.1.0 Publication Finalization

## 1. Context

Repository: `elvisisvan/vietnam-conscription-policy`

Prepare, validate, integrate, and officially publish version `v1.1.0`.

The repository already contains the expanded research documents and supplementary resources in branch `2nd-pub`.

This is a publication finalization task. Do not regenerate the research documents or rebuild the repository from scratch.

## 2. Verified repository baseline

The latest external audit identified:

- `main`: `11d082ba10a05a7965687bc831acb35a1c447dca`
    
- `2nd-pub`: `8348fef645b7b7a45f85cef3589a14017e7eb467`
    
- `drafts`: `d275296cb5ed3b875102060b682c4f5c0e2fd9f5`
    

At the time of the audit:

- `2nd-pub` is one commit ahead of `main`, with no commits behind.
    
- `drafts` is one commit ahead of `main`, with no commits behind.
    
- The only published release and Git tag is `v1.0.0`.
    
- Repository visibility is public.
    
- GitHub Issues are enabled.
    
- Repository description and eight topics are configured.
    
- CC BY 4.0 is recognized by GitHub.
    
- Obsidian vault configuration is intentionally integrated.
    
- All 13 application templates and both research forms exist on `2nd-pub`.
    

Refresh remote references and independently verify the current state before proceeding. Do not assume the baseline is still unchanged.

## 3. Non-negotiable preservation requirements

- Preserve all published v1.0.0 assets byte-for-byte.
    
- Preserve the existing v1.0.0 annotated tag and its target.
    
- Preserve historical release URLs.
    
- Do not rename, replace, delete, or re-upload v1.0.0 release assets.
    
- Do not rewrite history, force-push, or move existing tags.
    
- Preserve the `drafts` branch and its research materials.
    
- Do not merge drafts or prompts into the publication branch.
    
- Preserve intentional Obsidian integration.
    
- Do not modify unrelated repository settings.
    
- Preserve the research content, formatting, pagination, figures, tables, references, and embedded hyperlinks of the prepared v1.1.0 documents.
    
- Do not invent author information, research findings, legal claims, or institutional endorsements.
    
- Do not publish completed forms containing personal information.
    
- If substantive research corrections are necessary, report them before altering the documents.
    

## 4. Canonical filename convention

The permanent base filename is:

`Ho_so_kien_nghi_chinh_sach_NVQS_2026`

All future publications must follow:

`<BaseName>_v<Major>.<Minor>.<Patch>[_<ResourceType>].<Extension>`

Required v1.1.0 filenames:

- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.pdf`
    
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.docx`
    
- `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro.zip`
    

Preserve the original v1.0.0 filenames as historical exceptions.

Keep the year 2026 in the permanent base filename, including future versions released in subsequent years, unless explicitly instructed otherwise.

Document the naming convention concisely in an appropriate existing documentation file. Do not create unnecessary documentation solely for this rule.

## 5. Audit every branch and publication reference

Inspect:

- All local and remote branches.
    
- All tags, including annotated tag targets.
    
- All GitHub releases and their assets.
    
- Commit history and branch differences.
    
- Current working-tree changes.
    
- Repository metadata.
    
- Existing issues, labels, and pull requests.
    

Identify any unexpected changes before proceeding.

Use the existing `2nd-pub` branch as the publication preparation branch.

Do not delete branches automatically.

## 6. Verify research content and document integrity

Inspect the prepared v1.1.0 PDF and DOCX.

Expected content:

- Approximately 41 A4 pages in the prepared PDF.
    
- 13 main chapters.
    
- 17 figures and diagrams.
    
- 31 numbered analytical tables.
    
- 28 references.
    
- Appendices A–G.
    

Verify actual counts rather than blindly repeating these expectations.

Confirm the integration of:

- Eligibility–Willingness Matrix.
    
- Four citizen groups and eight extended selection scenarios.
    
- Distinction between eligibility, legal status, willingness, and selection outcome.
    
- Self-Determination Theory motivational continuum.
    
- Conditional willingness.
    
- Four dimensions of justice.
    
- Capability–Willingness–National Demand framework.
    
- Role-based eligibility.
    
- Hybrid recruitment and allocation models.
    
- Research indicators and survey methodology.
    
- Appendices E–G.
    
- Independent supplementary resources.
    

Compare against v1.0.0 and confirm that substantive original content has not been removed.

Verify PDF and DOCX consistency, document navigation, figure readability, page numbering, and appendix references.

Check that the QR code and embedded hyperlinks continue to direct readers to:

[https://github.com/elvisisvan/vietnam-conscription-policy/releases](https://github.com/elvisisvan/vietnam-conscription-policy/releases)

Do not replace the permanent QR destination with a version-specific URL.

If reference copies of the prepared v1.1.0 files are available locally, compare their hashes against the repository files.

If they are unavailable, report that limitation instead of claiming byte-for-byte equivalence.

## 7. Preserve and verify v1.0.0

Expected SHA-256 values:

PDF:

`5cfc9711a12b286cd9eb663e409dc369966075e57d65d8fd2d744af2d7c2b152`

DOCX:

`abed85066223a291bc92605a4060dc484cd480cff3b20cf11d6f0bc78126ccb0`

Independently calculate and compare the local archived files and the published GitHub Release assets.

Verify that moving the files into `v1.0.0/` has not changed their contents.

Preserve the existing `v1.0.0/SHA256SUMS.txt`.

If discrepancies are detected, investigate and report them without replacing historical assets.

## 8. Finalize supplementary resources

Inspect:

`v1.1.0/Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro/`

Confirm that the directory contains:

- `README.md`
    
- `E01_Phieu_khao_sat_an_danh.docx`
    
- `F01_Phieu_khai_bao_nguyen_vong.docx`
    
- `Mau_don_NVQS_DOCX/`
    
- All 13 distinct templates D01–D13.
    

Correct the supplementary README's outdated reference to `templates/`, because the actual directory is `Mau_don_NVQS_DOCX/`.

Ensure that all relative links, filenames, descriptions, and template classifications correspond to actual files.

Preserve the distinction between:

- Anonymous research surveys.
    
- Identifiable citizen declarations.
    
- Voluntary statements.
    
- Requests requiring statutory legal grounds.
    
- Hypothetical national service mechanisms.
    

Retain the legal disclaimers, data protection guidance, and CC BY 4.0 notice.

Verify that no personal data has been filled into the templates.

Package the complete supplementary directory into:

`Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro.zip`

Test archive extraction and verify every packaged file against its source.

Do not include `.obsidian`, `.git`, temporary files, private notes, or unrelated material in the archive.

The ZIP should be uploaded as a release asset. Avoid committing redundant ZIP files if the extracted source directory is already tracked.

## 9. Generate v1.1.0 checksums

Create:

`v1.1.0/SHA256SUMS.txt`

Include independently calculated SHA-256 hashes for:

- The canonical PDF.
    
- The canonical DOCX.
    
- The supplementary ZIP.
    

Use standard checksum syntax:

`<sha256> <filename>`

Use deterministic packaging where practical, without altering the document bytes.

Document that the ZIP is distributed through GitHub Releases if it is not tracked in the repository.

Upload the checksum manifest as a fourth release asset.

Optionally provide concise verification commands inside a collapsible README section, but keep the main landing page minimal.

## 10. Update README.md

Keep the Vietnamese README short, visually clean, and accessible to non-technical readers.

Target approximately 200 Vietnamese words or fewer.

Prioritize immediate access to the documents.

Required content:

- Research title.
    
- One concise introductory paragraph.
    
- Latest PDF download.
    
- Latest DOCX download.
    
- Supplementary resources download.
    
- Original v1.0.0 publication link.
    
- All releases link.
    
- Concise publication metadata.
    
- Citation information.
    
- Feedback link.
    
- CC BY 4.0 notice.
    

Update all outdated v1.0.0 metadata.

Important: the existing `/releases/latest/download/` URLs contain the historical filenames without version suffixes. They will no longer match the assets of v1.1.0.

Use the exact canonical v1.1.0 filenames for the direct download links.

Prefer explicit version-specific direct download URLs for the current edition, together with a permanent `/releases/latest` navigation link.

This prevents ambiguity about which edition readers download.

Keep the permanent QR destination unchanged.

Do not reproduce the report's table of contents or extensive analytical frameworks in README.md.

Retain the existing public author identifier `Người kiến nghị`, unless explicitly instructed otherwise.

Distinguish the original preparation date, first publication date, and current edition publication date.

Use the actual release date in Vietnam time.

State that this is independent citizen-led research, not an official government publication or formally peer-reviewed research.

## 11. Update CITATION.cff

Preserve CFF 1.2.0 and the existing verified author identifier.

Update:

- `version`
    
- `date-released`
    
- `url`
    
- `abstract`
    
- Relevant keywords.
    
- `preferred-citation`.
    

The preferred citation should continue to identify the publication as a report.

Retain:

`license: CC-BY-4.0`

Validate the complete CFF file against the official schema.

Do not fabricate DOI, ORCID, institutional affiliation, or personal identity.

## 12. Update CHANGELOG.md

Preserve the existing v1.0.0 publication history.

Add a verified v1.1.0 entry describing:

- Eligibility–Willingness Alignment specialization.
    
- Four-group matrix and extended scenarios.
    
- Motivational continuum and conditional willingness.
    
- Fairness and preference recognition.
    
- Capability–Willingness–National Demand model.
    
- Hybrid selection framework.
    
- Additional research indicators.
    
- Appendices E–G.
    
- Supplementary resources containing 13 templates and 2 research forms.
    
- Version-specific directories and standardized filenames.
    
- Document licensing information.
    

Distinguish research revisions from repository-only maintenance.

Record only actual publication dates and confirmed changes.

## 13. Licensing and Obsidian privacy audit

CC BY 4.0 has already been approved.

Preserve the existing LICENSE file and confirm its authenticity.

Do not apply the report's CC BY 4.0 license to third-party Obsidian plugin code or other third-party materials without authorization.

Inspect tracked Obsidian configuration and plugin files for:

- Credentials.
    
- Access tokens.
    
- Personal information.
    
- Sensitive local paths.
    
- Private workspace state.
    
- Missing third-party license notices.
    

Preserve intentionally tracked configuration.

Make only necessary, non-destructive privacy and licensing improvements.

Do not expose discovered secrets in terminal output, commit messages, release notes, or the final report.

If sensitive data is found in public Git history, stop and report the issue without rewriting history automatically.

## 14. Repository settings

Preserve existing:

- Public visibility.
    
- Default branch `main`.
    
- Repository description.
    
- Topics.
    
- Enabled Issues.
    
- CC BY 4.0 license recognition.
    

Existing GitHub issue labels are sufficient.

Do not introduce unnecessary labels, issue templates, GitHub Pages, CI/CD workflows, or additional dependencies.

Evaluate the availability of immutable releases for future publication integrity.

Do not change repository-wide immutable-release settings without explicit approval.

## 15. Git integration workflow

Complete all publication preparation changes on `2nd-pub`.

Inspect the complete diff and independently verify preservation of all historical assets.

Use an appropriate commit message, for example:

`docs: finalize v1.1.0 research publication`

Push the validated `2nd-pub` branch.

Refresh remote references again before integrating into `main`.

If `main` remains an ancestor of `2nd-pub`, integrate using a fast-forward-only merge.

If the branches have diverged, investigate and use a non-destructive integration method that preserves all valid work.

Do not force-push or automatically discard unrelated changes.

Preserve `drafts` and `2nd-pub` after integration.

## 16. Create the v1.1.0 publication

Create an annotated Git tag:

`v1.1.0`

Point it to the final validated publication commit on `main`.

Do not create the tag prematurely.

Prepare a GitHub Release with:

Tag: `v1.1.0`

Title:

`v1.1.0 — Điều kiện tuyển chọn, nguyện vọng và động lực thực hiện nghĩa vụ`

Write concise Vietnamese release notes based on the verified document changes.

Upload exactly these publication assets:

1. `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.pdf`
    
2. `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0.docx`
    
3. `Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.0_tai_nguyen_bo_tro.zip`
    
4. `SHA256SUMS.txt`
    

Prepare the release as a draft first if supported by the available GitHub workflow.

Verify all uploaded assets, filenames, sizes, and digests.

Publish as a stable release, not a prerelease, and mark it as the latest release only after validation succeeds.

If any required asset is missing, corrupt, or inconsistent, do not publish an incomplete release.

Preserve v1.0.0 unchanged.

## 17. Post-publication verification

Verify independently:

- `main` contains the intended publication commit.
    
- Both historical and current tags resolve correctly.
    
- Both releases remain accessible.
    
- Latest release resolves to v1.1.0.
    
- All four new release assets are downloadable.
    
- Release asset SHA-256 digests match the local manifest.
    
- All README download links resolve.
    
- All supplementary documentation paths are correct.
    
- CFF metadata corresponds to the published edition.
    
- QR destination remains publicly accessible.
    
- GitHub recognizes CC BY 4.0.
    
- All 13 templates and both research forms are included.
    
- No original v1.0.0 document bytes or published assets have changed.
    

Test unauthenticated public access where technically possible.

If an operation requires unavailable permissions, tools, authentication, or author decisions, report it explicitly. Do not claim success without verification.

## 18. Final acceptance report

Provide a concise Vietnamese report containing:

- Initial audit findings.
    
- Completed changes.
    
- Final repository structure.
    
- Branch and tag status.
    
- Final commit SHA.
    
- Release URL.
    
- Four asset download URLs.
    
- SHA-256 verification.
    
- v1.0.0 preservation verification.
    
- Research content verification.
    
- Licensing and privacy findings.
    
- Outstanding limitations.
    

Do not claim physical printing, scanning, government submission, or scientific peer review has been performed.

## Final acceptance criteria

Version v1.1.0 is officially published and independently verifiable.

Readers can immediately access the latest research report, historical publications, and supplementary resources through the permanent GitHub Releases URL printed on the physical report.

The repository remains concise, version-controlled, accessible, compatible with Obsidian, and licensed under CC BY 4.0 for eligible original materials.

Preserve research integrity, historical traceability, and simplicity above unnecessary infrastructure.
```

## v1.1.1 - cung cấp câu lệnh đưa vào codex để hoàn thiện bắt đầu triển khai bản v1.1.1 đính chính và hoàn thiện những lỗi vặt và hoàn thiện những phần mục được đề xuất, đảm bảo mọi nội dung hiện có toàn vẹn và rà soát toàn bộ sau khi đã soạn, không tự động đẩy và phát hành

```
# Vietnam Conscription Policy — v1.1.1 Revision and Quality Assurance

## 1. Bối cảnh và mục tiêu

- Repository: `elvisisvan/vietnam-conscription-policy`
- Nhánh chính: `main`
- Phiên bản chính thức hiện hành: `v1.1.0`
- Phiên bản cần chuẩn bị: `v1.1.1`
- Tên phiên bản: Đính chính và hoàn thiện
- Giấy phép: CC BY 4.0
- Ngôn ngữ chính: Tiếng Việt
- Tên cơ sở cố định: `Ho_so_kien_nghi_chinh_sach_NVQS_2026`

Công trình là hồ sơ nghiên cứu và kiến nghị chính sách độc lập của công dân về nghĩa vụ quân sự và nghĩa vụ tham gia Công an nhân dân tại Việt Nam, được xây dựng để công bố công khai và có thể in, ký tên, nộp trực tiếp cho cơ quan có thẩm quyền.

Triển khai v1.1.1 như một bản đính chính và hoàn thiện chất lượng của v1.1.0, không phải một công trình nghiên cứu mới hoặc bản viết lại theo hướng tối giản hóa nội dung.

## 2. Các ràng buộc không được vi phạm

- Đọc và kiểm tra toàn bộ repository trước khi thực hiện thay đổi.
- Kiểm tra các nhánh, commit, tag, release, tài liệu nguồn và tài nguyên bổ trợ hiện có.
- Bảo toàn nguyên trạng nội dung, checksum, tài sản phát hành, tag và lịch sử Git của v1.0.0 và v1.1.0.
- Không sửa đổi hoặc ghi đè bất kỳ tệp đã phát hành của hai phiên bản trước.
- Không loại bỏ, rút gọn hoặc làm suy giảm nội dung phân tích hiện có.
- Không thay thế các luận điểm có chiều sâu bằng những đoạn tóm tắt chung chung.
- Không tự ý thay đổi lập trường, mục tiêu hoặc phạm vi nghiên cứu của công trình.
- Không tạo dữ liệu khảo sát, kết quả thực nghiệm, nguồn trích dẫn hoặc thông tin pháp lý giả định dưới dạng sự thật.
- Không tuyên bố công trình đã được cơ quan nhà nước tiếp nhận, phê duyệt, phản biện hoặc công nhận khi chưa có bằng chứng.
- Không công khai dữ liệu cá nhân, dữ liệu sức khỏe hoặc nội dung định danh nhạy cảm.
- Không xóa các nhánh bản nháp hoặc cấu hình Obsidian hiện hữu.
- Không bổ sung các dependency, framework hoặc quy trình tự động hóa không cần thiết.

### Ràng buộc về Git và phát hành

Chỉ thực hiện thay đổi cục bộ trong working tree.

Nếu phù hợp với trạng thái repository, tạo nhánh làm việc cục bộ `v1.1.1-prep`.

Nếu working tree có thay đổi chưa lưu của người dùng, không ghi đè hoặc hủy bỏ; thông báo và bảo toàn toàn bộ thay đổi.

Tuyệt đối không thực hiện:

- `git commit`
- `git push`
- `git merge` vào `main`
- Force push
- Rebase hoặc viết lại lịch sử
- Tạo hoặc thay đổi Git tag
- Tạo pull request
- Tạo GitHub Release, kể cả draft release
- Thay đổi GitHub repository settings
- Tải tài sản phát hành lên GitHub
- Tự động công bố v1.1.1

Dừng lại sau khi hoàn thành soạn thảo, kiểm định và báo cáo kết quả để tác giả xem xét.

## 3. Thiết lập đường cơ sở kiểm định

Trước khi chỉnh sửa, lập danh mục nội dung của v1.1.0 để sử dụng làm đường cơ sở.

Các thông số đã ghi nhận:

- 41 trang PDF khổ A4.
- 13 chương nghiên cứu.
- 17 hình minh họa và sơ đồ.
- 31 bảng phân tích được đánh số.
- 28 tài liệu tham chiếu.
- Phụ lục A–G.
- 13 mẫu đơn D01–D13.
- Hai biểu mẫu nghiên cứu E01 và F01.

Không xem số trang của phiên bản trước là giới hạn cứng. Số trang có thể tăng nếu cần thiết để hoàn thiện nội dung, nhưng không kéo dài tài liệu một cách không cần thiết.

Xác minh các thông số trên bằng nội dung thực tế, không chỉ dựa trên README hoặc Release Notes.

Tính checksum của các tệp cũ trước và sau quá trình thực hiện để chứng minh chúng không bị thay đổi.

## 4. Đính chính các lỗi biên tập

### 4.1. Trùng số đề mục

Trong v1.1.0 tồn tại hai mục 6.5:

- 6.5. An toàn, nhân phẩm và lòng tin.
- 6.5. Khoảng cách nguyện vọng giữa các nhóm chịu tác động.

Giữ nguyên mục thứ nhất.

Đổi mục thứ hai thành:

**6.6. Khoảng cách nguyện vọng giữa các nhóm chịu tác động.**

Cập nhật mọi tham chiếu liên quan trong nội dung, mục lục, bảng đối chiếu, Phụ lục G và bookmark PDF.

Rà soát toàn bộ hệ thống đánh số để phát hiện các lỗi tương tự.

### 4.2. Tên tệp tài nguyên bổ trợ

Thống nhất tên tệp theo quy ước:

`Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip`

Không sử dụng tên rút gọn cũ trong các tham chiếu tới tài sản phát hành mới.

Giữ nguyên tên lịch sử khi thực sự đề cập tới các ấn bản trước.

### 4.3. Trạng thái xuất bản

Loại bỏ các mô tả lỗi thời về trạng thái phát hành của v1.1.0.

Đối với v1.1.1, ghi nhận chính xác:

- Phiên bản dự kiến.
- Ngày hoàn thiện tài liệu thực tế, nếu xác định được.
- Trạng thái chuẩn bị phát hành, chưa được công bố chính thức.

Không điền ngày phát hành giả định và không ghi đã công bố v1.1.1 khi chưa thực hiện release.

### 4.4. Liên kết và điều hướng

Kiểm tra toàn bộ:

- Mục lục.
- Danh mục hình.
- Danh mục bảng.
- Tham chiếu chéo.
- Bookmark PDF.
- DOI.
- Hyperlink.
- Liên kết tài nguyên bổ trợ.
- Liên kết tới các phiên bản trước.

Đặc biệt, chuyển DOI của tài liệu tham chiếu [28] thành hyperlink có thể truy cập trực tiếp.

Bảo toàn đích đến cố định của mã QR:

https://github.com/elvisisvan/vietnam-conscription-policy/releases

## 5. Rà soát và hoàn thiện căn cứ pháp lý

Đối chiếu các nhận định pháp lý với nguồn chính thức, ưu tiên cơ sở dữ liệu văn bản của Chính phủ, Quốc hội, Bộ Quốc phòng và Bộ Công an.

Rà soát tối thiểu các văn bản đã được xác định trong quá trình thẩm định:

- Thông tư 148/2018/TT-BQP.
- Thông tư 68/2025/TT-BQP.
- Thông tư 105/2023/TT-BQP.
- Thông tư 106/2025/TT-BQP.
- Thông tư 173/2026/TT-BQP.
- Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15.
- Các văn bản sửa đổi, bổ sung hoặc thay thế có liên quan, nếu có.

Không mặc định tất cả các văn bản trên còn nguyên hiệu lực hoặc vẫn là văn bản mới nhất.

### 5.1. Nội dung cần kiểm tra

- Tiêu chuẩn tuyển chọn.
- Tiêu chuẩn và phân loại sức khỏe.
- Quy trình khám tuyển.
- Thẩm quyền tuyển chọn và gọi nhập ngũ.
- Tạm hoãn và miễn gọi nhập ngũ.
- Ghi nhận nguyện vọng cá nhân.
- Cơ chế giải quyết phản ánh và hướng dẫn xem xét lại kết quả.
- Sự khác biệt giữa NVQS và nghĩa vụ tham gia CAND.
- Quy định liên quan đến dữ liệu cá nhân và dữ liệu sức khỏe.

### 5.2. Nguyên tắc tích hợp

Bổ sung căn cứ pháp lý trực tiếp vào các mục liên quan, không chỉ đưa thêm tên văn bản vào danh mục tham khảo.

Phân biệt rõ:

1. Quy định pháp luật hiện hành.
2. Cơ chế tổ chức và thực thi.
3. Nhận định nghiên cứu.
4. Đề xuất cải cách.
5. Mô hình chính sách giả định.

Không biến nguyện vọng cá nhân thành căn cứ miễn hoặc hoãn nghĩa vụ nếu pháp luật không quy định.

Không diễn giải mô hình nghĩa vụ quốc gia đa lĩnh vực như một hình thức thay thế đã được pháp luật công nhận.

Giữ nguyên hệ thống đánh số tham chiếu hiện có nếu khả thi. Bổ sung các nguồn mới theo thứ tự tiếp nối và cập nhật mọi dẫn chiếu cần thiết.

Nếu không thể xác minh một nguồn hoặc một nhận định pháp lý, ghi rõ trong báo cáo kiểm định thay vì suy đoán.

## 6. Bảo toàn các đóng góp học thuật và khung phân tích

Đảm bảo v1.1.1 giữ đầy đủ các nội dung quan trọng sau.

### Tâm lý học

- Lợi ích và rủi ro tâm lý.
- Self-Determination Theory.
- Psychological Reactance.
- Anticipatory Anxiety.
- Fear of Missing Out.
- Identity Disruption.
- Institutional Dependency.
- Learned Helplessness.
- Post-Service Adjustment.
- Phổ động lực.
- Tự nguyện có điều kiện.

### Tính công bằng

- Distributive Justice.
- Procedural Justice.
- Compensatory Justice.
- Recognition Justice.
- Công bằng giới tính.
- Công bằng giữa các tầng lớp và địa phương.
- Công bằng giữa các nhóm nguyện vọng.
- Công bằng giữa các lĩnh vực phục vụ.

### Mô hình Eligibility–Willingness Alignment

- Bốn nhóm công dân.
- Tám tình huống mở rộng.
- Các biến E, L, W và S.
- Trạng thái chuyển tiếp.
- Sự tự nguyện có điều kiện.
- Giới hạn của việc phân loại nhị nguyên.

### Mô hình Multidisciplinary National Service

Bảo toàn kiến trúc bốn lĩnh vực:

- Quốc phòng quân sự.
- Quốc phòng công nghệ.
- Y tế và cứu hộ.
- Phục vụ dân sự.

Giữ nguyên khung Capability–Willingness–National Demand, các điều kiện pháp lý, an toàn, chuyên môn và các cơ chế tuyển chọn kết hợp.

Bảo toàn Hình 3.1, Hình 9.2, Hình 9.3 cùng toàn bộ các hình và bảng phân tích khác.

Không thay đổi ý nghĩa của các sơ đồ chỉ để cải thiện bố cục.

## 7. Hoàn thiện E01 — Phiếu khảo sát ẩn danh

Chuyển E01 từ bản mô tả bảng hỏi sang biểu mẫu thử nghiệm có thể thực sự sử dụng độc lập.

### 7.1. Khả năng sử dụng độc lập

- Đưa đầy đủ nội dung các điều kiện của Bảng 26 vào câu W04.
- Không yêu cầu người tham gia phải mở báo cáo chính để hiểu hoặc trả lời câu hỏi.
- Tách J01–J04 thành bốn câu hỏi độc lập tương ứng với bốn phương diện công bằng.
- Bổ sung ô lựa chọn, thang đánh giá, hướng dẫn trả lời và không gian điền thông tin phù hợp.
- Giữ các lựa chọn “Không biết”, “Không áp dụng” hoặc “Không muốn trả lời” ở những câu phù hợp.
- Không đặt mục tiêu bắt buộc toàn bộ biểu mẫu phải nằm trên một trang nếu điều đó làm giảm khả năng sử dụng.

### 7.2. Phân nhóm đối tượng khảo sát

Bổ sung các biến phân nhóm tối thiểu, không định danh, phục vụ so sánh giữa:

- Công chúng nói chung.
- Người trong độ tuổi tuyển chọn.
- Người chưa được đánh giá.
- Người được gọi nhập ngũ.
- Người không được gọi.
- Người tại ngũ.
- Người xuất ngũ.
- Thân nhân và các nhóm liên quan.

Có thể bổ sung nhóm tuổi, trình độ học vấn, tình trạng việc làm và hoàn cảnh kinh tế dưới dạng phân nhóm rộng nếu phù hợp với mục đích phân tích.

Không thu thập thông tin vượt quá nhu cầu nghiên cứu.

### 7.3. Phương pháp và bảo mật

- Tách biệt khảo sát ẩn danh và dữ liệu giả danh dùng để theo dõi dọc.
- Làm rõ mục đích khảo sát, sự tự nguyện và quyền từ chối trả lời.
- Không yêu cầu họ tên, CCCD, địa chỉ chính xác hoặc đơn vị công tác nhạy cảm.
- Nêu rõ đây không phải thang đo tâm lý đã được chuẩn hóa.
- Không sử dụng kết quả để quyết định tư cách tuyển chọn hoặc đánh giá phẩm chất cá nhân.
- Không khẳng định biểu mẫu đã được kiểm định khoa học.

Bổ sung hướng dẫn mã hóa câu trả lời và xử lý dữ liệu thiếu ở mức tối thiểu cần thiết, phù hợp với các chỉ số tại Mục 11.3.

## 8. Hoàn thiện F01 — Phiếu khai báo nguyện vọng

F01 là biểu mẫu giả định có danh tính, cần được phân biệt rõ với E01.

Bổ sung các trường cần thiết:

- Họ và tên hoặc mã hồ sơ phù hợp với mục đích sử dụng.
- Ngày khai báo.
- Tình trạng tuyển chọn.
- Tình trạng pháp lý.
- Nguyện vọng.
- Năng lực và chuyên môn.
- Lĩnh vực mong muốn phục vụ.
- Hoàn cảnh và các điều kiện ảnh hưởng đến nguyện vọng.
- Phần xác nhận thông tin.
- Phần dành cho người tiếp nhận, nếu phù hợp.

Bổ sung thông tin về:

- Mục đích sử dụng dữ liệu.
- Phạm vi tiếp cận dữ liệu.
- Cơ chế sửa đổi thông tin không chính xác.
- Phạm vi đồng ý sử dụng dữ liệu nghiên cứu nếu có.
- Nguyên tắc bảo mật và giới hạn lưu giữ dữ liệu.

Không thiết kế sự đồng ý nghiên cứu theo cách gây áp lực hoặc đánh đồng với nghĩa vụ khai báo hành chính theo pháp luật.

Không bắt buộc cung cấp dữ liệu sức khỏe hoặc thông tin định danh không cần thiết.

Khẳng định rõ F01 là biểu mẫu nghiên cứu giả định, không phải biểu mẫu tuyển quân chính thức và không tạo quyền miễn, hoãn hoặc lựa chọn vị trí phục vụ.

## 9. Rà soát bộ 13 mẫu đơn D01–D13

Kiểm tra từng tệp về:

- Tính chính xác pháp lý.
- Cơ quan tiếp nhận và thẩm quyền.
- Sự phù hợp giữa nội dung đơn và kịch bản sử dụng.
- Thuật ngữ hành chính.
- Khả năng chỉnh sửa trong Microsoft Word.
- Bố cục khi in.
- Tính nhất quán với E01, F01 và Phụ lục F.
- Giới hạn sử dụng và bảo vệ thông tin cá nhân.

Chỉ sửa tại những vị trí thực sự cần đính chính.

Giữ nguyên mã D01–D13 và mục đích của từng mẫu.

Không bổ sung các nội dung hướng dẫn khai báo sai sự thật, né tránh nghĩa vụ hoặc gây hiểu nhầm về hiệu lực pháp lý của việc nộp đơn.

Cập nhật README của bộ tài nguyên để phản ánh chính xác nội dung đã hoàn thiện.

## 10. Tối ưu tài liệu DOCX

Tạo bản v1.1.1 từ tài liệu v1.1.0 hiện có.

- Bảo toàn phong cách trình bày, hệ thống Heading, bảng và hình minh họa.
- Giữ các hình SVG và ảnh hiển thị tương thích.
- Xóa tài nguyên XML, hình ảnh và quan hệ OOXML không sử dụng trong E01 và F01, nếu việc loại bỏ không ảnh hưởng khả năng mở và hiển thị.
- Không nén hình ảnh theo cách làm giảm chất lượng bản in.
- Không làm mất hyperlink hoặc bookmark.
- Không thay đổi font, lề, kích thước trang hoặc bảng một cách tùy tiện.
- Không để lỗi bảng bị cắt, hình bị tràn trang hoặc đề mục bị tách khỏi nội dung tiếp theo.

Kiểm tra khả năng mở tài liệu sau mọi thao tác tối ưu cấu trúc tệp.

## 11. Bổ sung bản nguồn Markdown

Tạo một bản Markdown thống nhất, tương đương về nội dung với hồ sơ v1.1.1:

`Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.md`

Yêu cầu:

- UTF-8 và Markdown tiêu chuẩn.
- Tương thích GitHub và Obsidian.
- Đầy đủ 13 chương và các phụ lục.
- Giữ nguyên nội dung bảng, chú thích, công thức và tài liệu tham chiếu.
- Không phải phiên bản tóm tắt của PDF hoặc DOCX.
- Sử dụng liên kết tương đối tới các hình minh họa cần thiết.
- Tái sử dụng SVG gốc khi phù hợp.
- Có cấu trúc đề mục rõ ràng để thuận tiện theo dõi Git diff trong tương lai.

Bản Markdown là tài liệu nguồn phục vụ quản lý và tái sử dụng nội dung. PDF và DOCX vẫn là hai định dạng chính thức của hồ sơ.

Không chia hồ sơ chính thành nhiều tệp chương nhỏ.

## 12. Thống nhất hồ sơ và tài nguyên

Tạo toàn bộ sản phẩm v1.1.1 trong thư mục riêng, không ghi đè phiên bản cũ.

Cấu trúc dự kiến:

```text
v1.1.1/
├── Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.pdf
├── Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.docx
├── Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1.md
├── Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro/
│   ├── README.md
│   ├── E01_Phieu_khao_sat_an_danh.docx
│   ├── F01_Phieu_khai_bao_nguyen_vong.docx
│   └── Mau_don_NVQS_DOCX/
│       └── D01–D13
└── SHA256SUMS.txt
```

Có thể bổ sung thư mục hình minh họa phục vụ Markdown nếu cần, nhưng tránh nhân bản tài nguyên không cần thiết.

Tạo gói ZIP bổ trợ cục bộ để chuẩn bị phát hành:

`Ho_so_kien_nghi_chinh_sach_NVQS_2026_v1.1.1_tai_nguyen_bo_tro.zip`

ZIP phải chứa đầy đủ 15 biểu mẫu, hướng dẫn sử dụng và không có dữ liệu cá nhân đã điền.

Kiểm tra khả năng giải nén và đối chiếu từng tệp trong ZIP với thư mục nguồn.

## 13. Cập nhật metadata và giấy phép

### README.md

Giữ README ngắn gọn, trực quan, ưu tiên khả năng truy cập tài liệu.

Trong giai đoạn chuẩn bị, v1.1.0 vẫn là phiên bản chính thức hiện hành.

Không thay thế các liên kết download đang hoạt động bằng liên kết v1.1.1 chưa tồn tại.

### CHANGELOG.md

Bổ sung mục:

`[v1.1.1] — Chưa phát hành`

Phân loại rõ:

- Đính chính biên tập.
- Bổ sung căn cứ pháp lý.
- Hoàn thiện tài nguyên nghiên cứu.
- Cải thiện định dạng và khả năng truy cập.
- Bảo toàn nội dung của các ấn bản trước.

### CITATION.cff

Kiểm tra tính hợp lệ theo schema CFF 1.2.0.

Giữ thông tin phiên bản phát hành hiện hành cho tới khi tác giả chính thức công bố v1.1.1.

Chuẩn bị thông tin trích dẫn dự kiến trong báo cáo nghiệm thu, không khai báo ngày phát hành chưa xảy ra.

### LICENSE

Giữ nguyên CC BY 4.0:

https://creativecommons.org/licenses/by/4.0/

Không làm thay đổi quyền ghi công, chia sẻ, chuyển thể và sử dụng thương mại đã được xác lập.

Duy trì phân định giấy phép của plugin Obsidian và các tài liệu bên thứ ba.

## 14. Kiểm định toàn diện sau khi soạn thảo

Sau khi hoàn thành nội dung, thực hiện một lượt thẩm định độc lập với quá trình soạn thảo.

Không coi việc tạo được PDF và DOCX là đồng nghĩa hoàn thành nhiệm vụ.

### 14.1. Kiểm định tính toàn vẹn nội dung

So sánh v1.1.1 với v1.1.0 theo:

- Từng chương.
- Từng đề mục.
- Từng đoạn phân tích quan trọng.
- Từng bảng.
- Từng hình minh họa.
- Từng tài liệu tham chiếu.
- Từng phụ lục.
- Từng biểu mẫu bổ trợ.

Bảo đảm mọi nội dung không còn xuất hiện nguyên văn đều có lý do sửa đổi rõ ràng và không bị mất ý nghĩa.

Kiểm tra riêng những nội dung từng bị bỏ sót trong quá trình phát triển công trình: tâm lý học, tính công bằng, chi phí cơ hội, ma trận tiêu chuẩn–nguyện vọng và mô hình nghĩa vụ quốc gia đa lĩnh vực.

### 14.2. Kiểm định pháp lý và học thuật

- Kiểm tra hiệu lực và nguồn gốc văn bản.
- Kiểm tra mức độ phù hợp giữa nhận định và nguồn trích dẫn.
- Kiểm tra số liệu, phép tính, đơn vị và thời điểm dữ liệu.
- Phân biệt bằng chứng thực nghiệm và giả thuyết.
- Không bỏ các ghi chú về giới hạn nghiên cứu.
- Không biến suy luận hoặc tương quan thành khẳng định nhân quả.

### 14.3. Kiểm định trình bày

Kết xuất toàn bộ PDF từ DOCX cuối cùng.

Kiểm tra trực quan tất cả các trang:

- Không có trang trắng ngoài dự kiến.
- Không có chữ hoặc hình bị cắt, chồng lấn.
- Không có bảng vượt lề.
- Số trang trong mục lục chính xác.
- Hình và bảng có chú thích đầy đủ.
- Chữ tiếng Việt hiển thị đúng.
- Mã QR có khả năng quét được.
- Bookmark, hyperlink và tham chiếu chéo hoạt động.
- Bố cục phù hợp cho bản in A4.

Đối chiếu nội dung PDF, DOCX và Markdown để bảo đảm tương đương về nội dung nghiên cứu.

### 14.4. Kiểm định kỹ thuật

- Kiểm tra cấu trúc OOXML.
- Kiểm tra khả năng mở các tệp.
- Kiểm tra tính toàn vẹn ZIP.
- Tính SHA-256 cho các tài sản dự kiến phát hành.
- Kiểm tra liên kết nội bộ repository.
- Kiểm tra CFF schema.
- Kiểm tra tên tệp.
- Kiểm tra dữ liệu cá nhân và thông tin không nên xuất hiện công khai.
- Kiểm tra Git diff và trạng thái working tree.
- Xác minh không có bất kỳ thay đổi nào đối với tệp phát hành v1.0.0 và v1.1.0.

Nếu công cụ cần thiết để thực hiện một phép kiểm định không khả dụng, ghi rõ phép kiểm định đó chưa thực hiện được. Không tuyên bố đạt dựa trên suy đoán.

## 15. Chuẩn bị nội dung phát hành nhưng không xuất bản

Soạn Release Notes dự kiến dưới dạng văn bản để tác giả xem xét.

Đề xuất tiêu đề:

`v1.1.1 — Đính chính và hoàn thiện`

Release Notes phải phản ánh các thay đổi thực tế, bao gồm các vấn đề đã sửa, tài sản dự kiến phát hành, giới hạn còn lại và cam kết bảo toàn các ấn bản trước.

Không tạo release hoặc tag trên GitHub.

Không cập nhật README về phiên bản mới nhất trước khi tác giả quyết định chính thức phát hành.

## 16. Báo cáo nghiệm thu cuối cùng

Khi hoàn thành, cung cấp báo cáo gồm:

1. Trạng thái repository trước và sau.
2. Danh sách tệp được tạo và thay đổi.
3. Danh sách lỗi đã sửa.
4. Bảng đối chiếu nội dung giữa v1.1.0 và v1.1.1.
5. Các nguồn pháp lý được bổ sung và kết quả xác minh.
6. Những thay đổi trong E01, F01 và D01–D13.
7. Số trang, chương, hình, bảng, tài liệu tham chiếu và phụ lục thực tế.
8. Kết quả kiểm định PDF, DOCX, Markdown và ZIP.
9. SHA-256 của các tài sản dự kiến phát hành.
10. Các giới hạn, vấn đề chưa giải quyết và quyết định cần tác giả xác nhận.
11. Release Notes dự kiến.
12. Đề xuất các lệnh Git và GitHub CLI có thể thực hiện sau khi tác giả phê duyệt, nhưng tuyệt đối không thực thi.

Phân loại từng tiêu chí nghiệm thu:

- PASS — Đã kiểm tra và đạt.
- FAIL — Đã kiểm tra và chưa đạt.
- NOT VERIFIED — Chưa có đủ điều kiện xác minh.

Không tự động mở rộng sang v1.2.0 hoặc triển khai nghiên cứu thực nghiệm.

Dừng lại ở trạng thái v1.1.1 đã được chuẩn bị cục bộ, chờ tác giả kiểm tra và quyết định tiếp theo.

## 17. Điều kiện hoàn thành cuối cùng

Chỉ đề xuất trạng thái READY FOR AUTHOR REVIEW khi:

- Toàn bộ nội dung cũ được bảo toàn.
- Các lỗi đã phát hiện được xử lý.
- Căn cứ pháp lý liên quan được rà soát.
- Các biểu mẫu độc lập có khả năng sử dụng rõ ràng.
- Tệp PDF, DOCX, Markdown và ZIP đã được kiểm định trong phạm vi công cụ khả dụng.
- Các kiểm tra chưa hoàn thành được ghi nhận trung thực.
- Không có thay đổi trái phép đối với các phiên bản trước.
- Không có commit, push, merge, tag hoặc release được tự động thực hiện.

Mục tiêu sau cùng là hoàn thiện chất lượng công trình, không phải hoàn thành việc phát hành bằng mọi giá.
```

