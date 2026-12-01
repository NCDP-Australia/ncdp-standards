# Changelog

Every revision of the NCDP Data Standards and Procedures, newest first. From revision 5.01 the
documents are versioned as one set (`MAJOR.YYx`, see README); earlier entries are the metadata schema
releases, whose major number the set continues.

## Unreleased

(Add changes here; rename to the revision when it is released.)

## Revision 5.07 — 2026-12-02: Restricted surveys under the CARE Principles, in their own archive

**Minor revision** (wording; schema unchanged at v5.0).

- **Submitting a survey, Access level** (`submitting-data.md`): Restricted surveys are held under the CARE
  Principles for Indigenous Data Governance; anyone who wants access to what is not published, or to use a
  Restricted survey, emails ncdp@deakin.edu.au with the survey ID, and the data custodians decide.
- Restricted surveys, and surveys from data-agreement areas, are kept in a separate restricted archive at NCI,
  apart from the open archive, and never published from there; only the DSM and the uncoloured point cloud are
  copied into the open archive after the NCDP team's review.
- The link to the CARE Principles now points to GIDA's current page (gida-global.org/careprinciples).

## Revision 5.06 — 2026-11-27: possible beach works; two references completed; site report 2.3.2

**Minor revision** (method text and references; schema unchanged at v5.0).

- **Possible beach works** (`indicators.md`, C1): where at least 5 neighbouring transects over at least 50 m change by
  more than 1 m in the same direction between two surveys, the run is listed as possibly real change (nourishment,
  scraping, a slip, a large natural change) instead of being dropped silently. It stays out of the values unless the
  works are recorded for the location, and then it is kept as real change.
- **Site pages** show, for each survey, whether it is used in the indicators, used in part or left out, and why.
- **References**: eo-tides (Bishop-Taylor et al., 2025) with volume and DOI (JOSS 10(109), 7786,
  https://doi.org/10.21105/joss.07786); the wave data cited as the CAWCR Wave Hindcast – Aggregated Collection (v5,
  CSIRO, http://hdl.handle.net/102.100.100/137152), the collection the waves are read from.
- **Site report 2.3.2**: the same references; possible and recorded works in Section 3 and the data-steps table.

## Revision 5.05 — 2026-11-27: parts of the beach named by how often they were surveyed; site report 2.3.0

**Minor revision** (report contents and wording changed; schema unchanged at v5.0).

- **Three parts of the beach** (`indicators.md`), named by how often they were surveyed and always given in that
  order: the **frequently surveyed stretch** (was the reference stretch: transects valid on at least 60 % of the
  surveys, for every record-wide series), the **regularly surveyed beach** (was the core tier: envelope covered by at
  least half of the surveys, for every value per transect and the two-year window) and the **occasionally surveyed
  beach** (was the extended tier: fewer than half, for context only). The data files keep the field values `core` and
  `extended`; their README explains them, and `site_summary.csv` gives the frequently surveyed stretch.
- **Site report 2.3.0** (`indicators.md`): one table of the three parts (share of the surveys, transects, length,
  alongshore distance, area, surveys used, use) and one of the data used at each step; a map of the three parts; the
  parts shaded in every figure along the beach; "alongshore distance" instead of chainage; the site map in Section 1
  without behavioural regimes, which are explained in their own section.
- **No storm threshold or storm counts** in the waves and tides section; the wave climate and the tides stay.
- **Unit volume trend** (`indicators.md`): a straight least-squares line through the cumulative change.
- **Transects** (`indicators.md`): DEA Coastlines' 30 m transects with two added between each pair; DEA's own keep
  their identifier.
- **Erosion warning**: cites McCarroll et al. (2024) only.

## Revision 5.04 — 2026-11-27: waves and tides in the site report, report layout, point clouds and north-up rasters in L3

**Minor revision** (procedures and report contents changed; schema unchanged at v5.0).

- **Waves and tides in the site report** (`indicators.md`). Each report describes the beach's offshore wave
  climate from the CAWCR Wave Hindcast (1979 onwards; the nearest cell at least 5 m deep, seaward of the beach):
  wave heights, periods, directions with a wave rose, and seasons. A storm threshold is chosen for each location
  from its own surveys (the largest wave height between surveys that best separates elevation loss from gain,
  one-way ANOVA; the 99th percentile when no split is significant), and storms are counted over the record and in
  the interval with the largest loss. Tides at the beach are modelled with EOT20 (via eo-tides) and checked
  against the nearest ANCHORS tide gauge within 150 km, open-coast gauges only for an open-coast beach. A map
  shows the beach, the wave model cell and the tide gauge.
- **Report layout** (`indicators.md`): the technical report has one numbered section per metric, each with how it
  is calculated, then the results; waves and tides come second, processing and parameters last.
- **References** (`indicators.md`): the companion papers in review are no longer cited; Durrant et al. (2014),
  Hart-Davis et al. (2021), Bishop-Taylor et al. (2025) and Hague et al. (2022) added.
- **Point clouds in L3** (`data-structure.md`, `submitting-data.md`). L3 was rasters only and every
  point cloud was kept in L2. Now every survey with a point cloud has one in L3, in GDA2020 / AHD as
  LAZ: the cleaned point cloud where one was supplied, otherwise made by the pipeline from the L2
  point cloud with the same shift and height correction as the DSM, cropped to the crop polygon.
- **L3 rasters are north-up, from one source per product** (`data-structure.md`). A product delivered on
  a rotated grid is resampled once onto a north-up grid of the same pixel size on its way to L3. Where a
  product is supplied both in the site's datum and as WGS 84, L3 is made from the site-datum file. The
  delivered files stay in L2 in both cases.

## Revision 5.03 — 2026-11-16: shoreline datum by class, data access and citation, two report versions

**Minor revision** (procedures changed; schema unchanged at v5.0).

- **Shoreline datum by class** (`indicators.md`). The S1 shoreline datum is no longer 1.0 m AHD everywhere:
  microtidal sheltered 0.5 m, microtidal open 1.0 m, meso/macrotidal MHWS-based, one fixed value per class
  so locations stay comparable. Victoria follows the VCMP convention (CoastKit): Port Phillip Bay, Point
  Lonsdale and Cowes at 0.5 m, the rest at 1.0 m. Each report states the datum and class.
- **Indicators are recomputed every week** (`indicators.md`), not monthly.
- **Two report versions** (`indicators.md`): the technical report, and a plain-language **Overview** for
  community groups and the public, from the same numbers and with the erosion warning in the same words.
- **Indicator data for download** (`indicators.md`): every location's indicators as CSV tables, shapefiles
  and a GeoPackage with a README, in its `L4` folder and on the site's Analysis page.
- **Access and citation** (`data-structure.md`, `submitting-data.md`): published surveys are served by NCI's
  THREDDS service, folder for folder, and can be downloaded per survey, site or state with `wget`. NCI's
  records have DOIs: the Collection (10.25914/v67k-dd45) and Victoria (10.25914/k1js-aq64); every survey will
  get its own.
- **Names THREDDS can serve** (`naming-convention.md`): no spaces or `& : % ; \ ? # " < > { } | ^ [ ]` in
  folder or file names; before publication such characters are replaced with `_` and the rename recorded in
  `renames.json` (`data-structure.md`).
- **Raw imagery for processing** (`submitting-data.md`): a released raw-only survey's imagery goes to the NCDP
  team and, in Victoria, also to DEECA (not DEECA's own uploads); the products are added to the same survey
  through the same checks, credited to whoever processed them.
- **QA/QC** (`qaqc-protocol.md`): a raster with less than 1 ha of valid data is held (coverage judged by area,
  not by the share of the canvas, so curved or long, thin beaches pass); the portal's own record files are
  bookkeeping, not holds; delivered cleaned data in lat/lon is projected, and DSMs with ellipsoidal heights are
  converted to AHD with AUSGeoid2020, instead of being held.
- **Field Manual**: Dr Siegmund Nuyts added as an author (Word original and page).

## Revision 5.02 — 2026-11-06: holding a survey, release into the archive, credits

**Minor revision** (procedures changed; schema unchanged at v5.0).

- **Holding a survey back** (`submitting-data.md`). A contributor can ask, when submitting, for a
  survey to be kept on the portal and not archived: part of a bigger survey still to be merged, a
  re-flight, data for the team to look at first. The survey passes its checks, the team is told, and
  nothing is archived or published until a person releases it.
- **Release into the archive is a human step** (`submitting-data.md`). After the Gadi checks a survey
  shows as *Checked at NCI*; the NCDP team promotes it from the portal (*Archived at NCI*) and it
  appears in the catalogue at the next rebuild. The page used to read as if this happened by itself.
- **Raw imagery to a processing partner** (`submitting-data.md`). In states with a processing
  partner (Victoria: DEECA), the imagery of a community or council raw-only survey is passed to the
  partner by AARNet FileSender once the survey is released; a partner's own uploads are not sent back.
- **Crop polygon is a processing input** (`data-structure.md`, `naming-convention.md`,
  `submitting-data.md`). It lives in `L0/L0Ancillary`, not L4, and L3 is cropped to it (the
  7 October decision; the pages still said L4).
- **Site reports credit the contributors** (`indicators.md`): organisations and funding programs from
  the surveys' metadata; the program coordinates, archives and analyses, and never claims to have
  flown the surveys.
- **Cleaned data in GDA94 / WGS 84 is reprojected, not held** (`data-structure.md`,
  `submitting-data.md`; pipeline `s05_reproject`). Contributor L3 in GDA94 / MGA or WGS 84 / UTM with AHD
  heights goes through the same datum shift, vertical correction and COG conversion as L2. A survey is
  held only when nothing states its heights datum, or the heights are ellipsoidal.
- Website: the guides are at `ncdp.auscope.org.au/guides` (top bar: Data · Guides · About); the old
  Contribute › Guides addresses redirect.

## Revision 5.01b — 2026-10-28: one source for the website

**Patch revision** (nothing anyone does changes).

- Each release carries `manifest.json` (groups, pages, status and the machine-readable files, linked at
  the release tag). The website's Contribute → Guides is built from it: one tab per group, nothing
  listed twice.
- `publish.yaml` gains `category_slugs` (the website's tab addresses) and `files` (the metadata
  template, the schema in JSON and CSV, the QA/QC thresholds), checked by CI.
- `resources.json` no longer lists the standards, guides or Field Manual; it keeps publications,
  method references and links for the website's News → Publications.

## Revision 5.01a — 2026-10-28: one home for the Field Manual

**Patch revision** (nothing anyone does changes).

- The Field Manual's Word original is kept in the repository (`source/NCDP_Field_Manual.docx`); the
  wiki page and PDF are generated from it with `Scripts/docx_to_markdown.py`. Each release also
  carries the Word version (`NCDP_Field-Manual_Rev<revision>.docx`) for organisations adapting the
  manual under CC BY 4.0.
- The standalone `ncdp-field-manual` repository is retired and archived. Its edition v1.0 keeps its
  DOI ([10.5281/zenodo.22867527](https://doi.org/10.5281/zenodo.22867527)) for citing that edition; the
  manual continues here, with a DOI per revision of this set.

## Revision 5.01 — 2026-10-28: published wiki, intake triage, indicator methods

**Minor revision** (procedures changed; schema unchanged at v5.0).

- **Field Manual on the wiki** (`field-manual.md`, converted from the Word original with
  `Scripts/docx_to_markdown.py`): equipment, mission planning (grid, linear and oblique missions on the
  DJI Matrice 4 Enterprise), conducting a survey, data upload, additional capture techniques, incident
  reporting, the appendix checklists, logs, risk assessment and the quick reference sheet.
- **Versioning and publication.** The documents are versioned as one set (`5.01`), published as a
  locked revision on the GitHub Wiki with a PDF of every page, and released on Zenodo with a DOI per
  revision (`publish.yaml`, `Scripts/publish_to_wiki.py`, `.github/workflows/release.yml`).
- **QA/QC: who acts on a finding** (`qaqc-protocol.md`, `submitting-data.md`). Findings are grouped
  as *fix* (contributor; held), *check* (contributor; archived), *information* and *team*. The
  contributor's email lists only their part; the team gets every finding. Admin → Intake → Actions
  lets the team accept a finding or ask the contributor about it.
- **QA/QC: unrecognised file types no longer block.** `known_types` is a warning for the team; they
  travel with the survey unless removed. Executables and scripts still block.
- **QA/QC: new check `report_empty`.** A processing report that is only empty files counts as missing
  (contributor to check).
- **New page: coastal change indicators** (`indicators.md`, provisional): P1/P2/S4 basis, S1/S2/S5/S6,
  C1/C2/C4/C5, the **reference stretch** for record-wide values (core transects valid on ≥ 60 % of
  dates, runs ≥ 100 m, dates covering ≥ 80 %), the D1 erosion warning, D2 hotspots with the ends-and-gaps
  rule (90 m window ≥ 75 % filled, ≥ 90 m from ends and gaps) and per-location **set-aside stretches**
  (river mouths), and the site reports.

## Schema v5.0 — 2026-10-14: per-flight values packed

- **Per-flight columns packed.** The 180 columns `Flight 1…20` × nine fields
  (local and UTC start/end, images, dewarping, speed, sensor angle, height)
  are now nine columns, `Flight <field>`, each holding one value per flight in
  flight order, separated by `; ` (`Flight Images` = `412; 398; 405`). The
  record goes from 302 to 131 columns (159 with the generated `Record …`
  columns), and the 20-flight limit is gone. Nothing else changed: every
  other column keeps its name, provenance and order.
- In the Victorian archive about three quarters of the old per-flight cells
  were empty (surveys average four to seven flights), and one survey already
  used all 20 slots.
- `schema/ncdp-metadata-schema-v5.csv/.json` and
  `templates/ancillary_template.csv` updated; v4.0 files kept. The archive's
  CSVs were converted on Gadi (`pack_flights.py`); the NCDP tools read both
  layouts.

## Schema v4.0 — 2026-10: archive record format, layout and audit

v4.0 is the archive's record format. Every v3.1 attribute keeps its name and
provenance; the column order is the archive's, so this is a major version.

- **Archive record format.** `schema/ncdp-metadata-schema-v4.csv/.json` and
  `templates/ancillary_template.csv`: the archive's per-survey metadata file
  (`<YYYYMMDD-Location>_ancillary.csv`), 302 columns. Added to v3.1: the
  per-flight columns `Flight 1…20` (local and UTC start/end, images,
  dewarping, speed, sensor angle, height), `Airframe 1`, `Airframe 2` and
  `End Date`. The 28 `Record …` columns that Gadi generates after them are
  documented in the JSON (`generated_fields`). From 2026-10-02 the portal
  writes new submissions in this format, with the per-flight columns filled
  from the imagery; the archived surveys are brought to the same columns.
  v3.1 files are kept for existing tools.
- **Published archive** at `/g/data/mm91/NCDP/<State>/<Location>/<YYYYMMDD-Location>/`.
- **Raw imagery** sits in `L0/L0Raw/L0RGB/<flight folder>`; a contributor's
  crop polygon is the survey's area of interest (L4).
- **Product names** keep a coordinate system stated in the delivered name
  (`_DSM-GDA94Z54`); Propeller's GeoTIFF export is recognised as the
  orthomosaic.
- **One file per product, at its native resolution.** Resampled copies (e.g.
  `_cleaned_1m` beside `_cleaned`) are not archived; new warning
  `resampled_copy`.
- **Site names** come from the NCDP site list (`sites.csv`).
- **SFTP deliveries** are arranged into the archive layout on Gadi
  (`sftp_restructure.py`), and promoted only when they pass the audit.
- **Weekly archive audit** (`archive_audit.py`) of structure, names, metadata
  and data across the archive; `archive_fix.py` for fixes to existing surveys.
- **Intake QC:** `.dxf` accepted (crop polygons); RINEX and other GNSS logs
  recognised; new warning `l2_looks_cleaned`.
- **Portal wizard:** files first, survey details last; date, site, state,
  airframe and flight table read from the imagery; ground-control files read
  in the browser; coordinate system chosen from lists in the processed-data
  step; the submission box turns amber while handing over and green when the
  page can be closed.

## Schema v3.1

- Raw-only submissions: a contributor may, by arrangement with the NCDP team,
  deliver raw imagery for the programme to process.
- Two attributes appended (orders 118–119), so anything reading the first 117
  columns by position is unaffected:
  - `Submission Type` — `processed` | `raw-only`. What the contributor
    delivered; fixed at submission and never changed.
  - `Processing State` — `processed` | `awaiting-processing` |
    `archived-only`. Where the survey is now; moves to `processed` when the
    programme's products are added to the same survey.
- `Flying Height (m)`, `Image Overlap` and `Image Sidelap` gain form keys:
  entered in the wizard for raw-only submissions, where no report exists to
  parse them from.
- Records without `Submission Type` (everything before 3.1) are `processed`.
  No backfill is required.
- A raw-only survey that has been processed by the programme records the
  contributor as producer and the programme as processor (`Data processing
  person and/or institution`, and STAC `providers` roles).

## Schema v3.0

- 117 canonical attributes.
- Provenance model formalised: manual / report / exif / carried / derived.
- Lineage uses a core-plus-conditionals structure, with optional clauses for
  GCP method and RMSE, ICP accuracy, and GDA2020 reprojection.
- Access levels extended to include `Metadata-Only`.
