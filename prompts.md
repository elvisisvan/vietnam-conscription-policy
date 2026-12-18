tích hợp thông tin bản quyền vào câu lệnh cho codex đảm bản readme.md đơn giản ngắn gọn trực quan cho người xem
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

