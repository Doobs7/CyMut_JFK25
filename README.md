# CyMut JFK25

CyberMutants generated **2,182** structured investigative briefs from the 2025 National Archives (NARA) JFK Assassination Records Release. Each brief is a one-page, nine-section report produced with OpenAI `o3-mini` from OCR text of a released record.

This repository publishes those briefs as a public CyberMutants showcase. The original source PDFs stay with NARA.

## Repository contents

- `README.md` — this overview
- `CyMut_OnePageReportsJFK.zip` — 2,182 `.txt` investigative briefs in the folder `CyMut_OnePageReportsJFK/`

Most files are named `<record-id>_summary.txt`, for example `104-10003-10041_summary.txt`. Six records also have an alternate parenthetical version that matches a second NARA filename for the same record ID:

- `104-10004-10143 (C06932208)_summary.txt`
- `104-10105-10290 (C06932214)_summary.txt`
- `104-10326-10014 (c06931192)_summary.txt`
- `124-10185-10099 (c06716626)_summary.txt`
- `124-10274-10011 (c06716583)_summary.txt`
- `124-10276-10400 (c06716411)_summary.txt`

A small number of briefs keep extra source-filename markers such as `_multirif`, `_redacted`, or `_extracted`.

This repository does not include the original PDFs or the generation scripts.

## Find the original NARA PDF

1. Take the record ID from the brief filename. For `104-10003-10041_summary.txt`, the record ID is `104-10003-10041`. If the filename includes a parenthetical ID or a suffix such as `_multirif`, keep that fuller name for the search.
2. Open the NARA 2025 JFK Assassination Records Release: [https://www.archives.gov/research/jfk/release-2025](https://www.archives.gov/research/jfk/release-2025)
3. Search that page for the record ID. NARA lists each released PDF by Record Identification Form (RIF) number in the filename.
4. Open the matching PDF and read it beside the brief.

## Brief structure

Every report uses the same nine sections:

1. **File Information**
2. **Overview**
3. **Names**
4. **Locations**
5. **Keywords**
6. **Insights**
7. **Follow-Up Questions**
8. **Codenames**
9. **OCR Observations**

## AI summarization prompt

The model received this instruction for each OCR extract:

> "You are an expert investigative analyst specializing in historical documents. This text is from a recently declassified JFK file generated via OCR and may contain errors. Produce a comprehensive one-page investigative report structured with the following sections:
>
> **File Information:** State that this is a recently declassified JFK file and provide any available metadata.
>
> **Overview:** Offer a concise summary of the document's overall content.
>
> **Names:** List all names or entities mentioned.
>
> **Locations:** Identify any geographic references or locations.
>
> **Keywords:** Highlight recurring key terms.
>
> **Insights:** Deliver detailed analysis and key insights.
>
> **Follow-Up Questions:** Pose any questions for further investigation.
>
> **Codenames:** Note any potential code names or cryptic references.
>
> **OCR Observations:** Comment on any artifacts or ambiguities due to OCR errors.
>
> Ensure that the report is clearly organized into these sections and is confined to one page."

## How to use

1. Download `CyMut_OnePageReportsJFK.zip` and extract it.
2. Open a brief and note its record ID.
3. Look up the matching PDF on the NARA 2025 release page.
4. Use the nine sections to scan names, locations, keywords, and follow-up questions across the set, then confirm details in the primary record.

## Beyond this release

These briefs took a full batch run to produce, and the same method travels. Feed OCR or extracted text from a large corpus into a fixed nine-section brief, key each output to the source record ID, and use the reports as a scan layer for FOIA releases, archival research, and legal or compliance review. The briefs speed comparison; the primary documents remain the authority.

## Disclaimer

These summaries are AI-generated from OCR text and may contain transcription or interpretation errors. Verify names, quotations, and conclusions against the primary NARA records.
