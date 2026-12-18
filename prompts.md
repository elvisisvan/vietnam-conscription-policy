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

## 