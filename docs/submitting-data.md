# Submitting a survey

## Who can submit

Anyone with UAV coastal survey data over the Australian coastline. Register at
[ncdp.auscope.org.au/register](https://ncdp.auscope.org.au/register); the NCDP
team approves accounts before upload is enabled. Browsing and downloading data
needs no account.

Sign-in is by one-time emailed link — there is no password to manage or lose.

An institutional email address is preferred over a personal one, because the
contact recorded against a survey is what lets someone follow up on the data
years later.

## What to prepare

The wizard asks for the files first and the survey details last, because most
details are read from the files. For a processed survey the steps are
**1 processing report → 2 upload data → 3 survey details**; for raw imagery only,
**1 upload → 2 survey details**.

| Step | Contents | Archived in |
|---|---|---|
| **Processing report** | From Propeller, Pix4D or Agisoft, as PDF | `L0/L0Ancillary` |
| **Raw imagery** | As captured, one folder per flight, with the drone's MRK/PPK files | `L0/L0Raw/L0RGB/<flight>` |
| **Ground control files** | GCP and check-point coordinates as CSV/TXT, PPK image positions. For Propeller, every AeroPoints export. Required unless no GCPs were used | `L0/L0GCPs` |
| **GNSS logs** | Base-station RINEX (`.obs`, `.26o`, `.rnx`, `.crx`), `.ubx`, `.sbf`, Trimble `.t02/.t04`, `.rtcm` | `L0/L0FlightLogs` |
| **Processed data** | Upload into the level that matches what you have — at least one of L2 or L3, and say which coordinate system it is in (datum, grid zone, heights; filled from the report or the file names where they say it): | |
| · L1 Intermediate | In-between processing steps, e.g. thermal or multispectral calibration. Most surveys have none | `L1` |
| · L2 Original | DSM, orthomosaic, point cloud exactly as the software produced them | `L2` |
| · L3 Cleaned | The same after your own manual editing (cropped, noise or water removed). State its coordinate system. GDA2020 / MGA with AHD heights is published as is; GDA94 / MGA or WGS 84 data with AHD heights is reprojected to GDA2020 / AHD by the pipeline; only data whose heights are not stated (or are ellipsoidal) waits for a person | `L3` |
| **Crop polygon** | Optional: the crop / area-of-interest polygon your processing used (`.kml`, `.dxf`, `.geojson`, shapefile), uploaded with the processed data. It is a processing input, kept with the metadata, and it is what the pipeline crops L3 to | `L0/L0Ancillary` |

Upload each product once, at its native resolution. Resampled copies (e.g. a
1 m DSM beside the full-resolution one) are not archived.

If you upload only L2, NCDP produces the L3 copy (GDA2020, AHD heights,
cloud-optimised; the point cloud as LAZ, cropped to your crop polygon) for you.
A cleaned point cloud goes in the L3 step, like a cleaned DSM.

Upload the report **first**. The wizard parses it and pre-fills roughly a third
of the metadata, including the processing software, the coordinate system and
the number of GCPs. Your files are read in your browser as well:

- **Imagery:** acquisition date, the nearest existing NCDP site (within 5 km),
  state, airframe, flying height above take-off, camera angle and forward/side
  overlap, with a table of the individual flights.
- **Ground control files:** GCP and check-point counts, check points recognised
  by their labels, and the coordinate systems (AeroPoints exports).
- **Product file names:** the coordinate system, when the name states it.

Values you type are never overwritten by what the files say; when the two
disagree, the wizard tells you and offers the value from the files.

## What you type

Around 13 fields plus identifiers. Everything else is parsed from the report,
read from EXIF, derived at NCI, or carried forward from your last submission.

The five that must be present: location, acquisition date, region, point of
contact and access level.

## Upload behaviour

Uploads are resumable. A dropped connection mid-transfer resumes rather than
restarting, which matters at 10–20 GB per survey.

When you press **Submit for QA/QC**, the submission box turns **amber** while
the last files are handed over to the server: keep the tab open. It turns
**green** once the server has everything. You can then close the page: the
checks run on the server, and the result arrives by email and under *My
submissions*.

## Large deliveries and backlogs (SFTP)

For historical backlogs or many surveys at once, don't use the web portal:
contact the team about an SFTP account. You upload one folder per survey, each
with its metadata CSV (`templates/ancillary_template.csv`), in agreed batches.
NCDP's tools then arrange every survey into the archive structure and name the
files, so you don't need to. The NCDP SFTP guide covers the set-up on Mac,
Windows and Ubuntu.

## Raw imagery only

If you have flown a survey but not processed it, the program can process it
for you, as capacity allows. The wizard asks at the top: *I have processed
this survey* or *Raw imagery only*. For a large or urgent job, email
[ncdp@deakin.edu.au](mailto:ncdp@deakin.edu.au) first.

Choose *Raw imagery only* and the wizard drops the report and processed-data
steps. What to upload:

| What | Why |
|---|---|
| **The full image set** (required) | It is the whole delivery. A raw-only submission with no imagery is held. |
| **Flight / GNSS logs** — `.MRK`, `.obs`, `.nav`, `.rtk` | Allow PPK positioning. Imagery alone can be processed; with logs it can be processed *well*. |
| **GCP coordinates** — a CSV or TXT with a point name and three coordinates per row | Needed if you laid ground control. The filename does not matter. Without the file the program cannot use your control points. |

And three fields that matter more than usual, because there is no report to
read them from: flying height, forward overlap and side overlap. Approximate
values are fine.

The wizard reads the first image as soon as you choose the folder, and fills in
the **acquisition date** (and flying height, when the imagery records it) from
the frames themselves. If what it finds disagrees with what you typed, it says
so and offers the date from the imagery — worth taking, unless you know the
camera clock is wrong.

The five required fields are the same as for any submission.

### What happens to a raw-only survey

1. QA/QC checks the imagery itself: that it is there, that there is enough of
   it, that the frames carry GPS positions and that the capture date matches
   the one on the form.
2. Once the team releases it, it is archived at NCI as a survey in its own
   right. It is **not published** in the public catalogue while it is awaiting
   processing: an entry with nothing downloadable helps nobody. The NCDP team
   can see it, and you can ask us about it by quoting your submission
   reference. At this point the imagery is sent, as one archive by AARNet
   FileSender, to the NCDP team for processing and, in states with a
   processing partner (Victoria: the Department of Energy, Environment and
   Climate Action, DEECA), to that partner as well; a partner's own uploads
   are not sent back to it.
3. When the program or its partner has processed it, the orthomosaic, DSM
   and point cloud are added to **the same survey** — not a new one — through
   the same checks as any submission, and it then appears in the catalogue
   like any other processed survey.

The record keeps both contributions: the imagery is yours (recorded as the
producer), the products are whoever processed them (recorded as the processor,
with the software and date in the lineage).
`Submission Type` stays `raw-only` permanently so that distinction is never
lost; `Processing State` records where the survey is now.

## Access level

Every survey is either **Open** or **Restricted**.

- **Open** — everything is published: orthomosaic, DSM, point cloud and the
  map preview.
- **Restricted** — for places covered by a prior data agreement. The
  survey is archived in full, but only the **DSM** and an
  **uncoloured point cloud** are published; the orthomosaic, the raw imagery
  and any preview made from them are not. Export the point cloud without
  colour: at drone densities a coloured point cloud shows almost as much as
  the orthomosaic.

Restricted surveys are held under the
[CARE Principles for Indigenous Data Governance](https://www.gida-global.org/careprinciples):
Collective benefit, Authority to control, Responsibility and Ethics. Their
survey and site pages say so. Anyone who wants access to what is not
published, or wants to use a Restricted survey, emails
[ncdp@deakin.edu.au](mailto:ncdp@deakin.edu.au) with the survey ID; the NCDP
team passes the request on to the data custodians, who decide.

Restricted surveys, and surveys from the areas of these agreements, are kept
in a separate restricted archive at NCI, apart from the program's open archive,
and are never published from there. Only the DSM and the uncoloured point cloud
are copied into the open archive, once the NCDP team has reviewed the survey.

The portal checks each survey's location against the areas covered by these
agreements. If you submit a survey from such an area as Open, you'll see a
warning, and until the NCDP team has reviewed the access level with you, it
is published as Restricted. Nothing is lost either way: everything you upload
is archived, and the access level can be changed after review.

## Holding a survey back

At the bottom of the survey details, **Hold this survey** lets you ask for the
survey to be kept on the portal and not archived yet: part of a bigger survey
still to be merged, a re-flight to be combined with another date, or data you
want the team to look at first. Say why, and what should happen to it. The
survey passes its checks as usual, the team is told, and nothing is archived or
published until a person releases it. It shows as *Held at your request* under
*My submissions*.

## What happens next

1. Automated QA/QC runs on the server; you get an email with the outcome.
2. The data is virus-scanned and transferred to NCI.
3. The Gadi pipeline verifies integrity, restructures into L0–L3, checks the
   pixels against the report, and generates catalogue and STAC records. The
   survey shows as *Checked at NCI*.
4. **A person releases it into the archive.** Nothing enters the archive
   automatically: the NCDP team looks at the checks and the metadata and
   promotes the survey, normally within a few days. It shows as *Archived at
   NCI*.
5. Your survey appears on the public map at the next catalogue rebuild
   (overnight at the latest). Open surveys are published from
   `/g/data/mm91/NCDP` and can be downloaded from NCI's THREDDS service, and
   cited, as described under *Access and citation* in the archive structure
   page; for Restricted surveys only part is published (see Access level).
6. A weekly audit keeps checking every archived survey's structure, names,
   metadata and data; if it finds a problem with yours, the team may contact
   you.

## If your submission is held

Only four things block: missing critical metadata, an invalid contact email,
executable files, or a truncated transfer. For a raw-only submission a fifth
also blocks: no raw imagery. Everything else — a missing okta reading, a
threshold slightly out, an unfamiliar file type — is noted and still proceeds.

The email after your upload lists only what needs you: what to **fix** (the
survey is held until then), what to **check** or supply (a missing DSM or
processing report; the survey carries on), and notices **for your
information** (for example, that the same site and date are already archived
and your upload will be treated as a corrected resupply). Minor things the
NCDP team or the pipeline deals with — file names, extra or empty files — are
not listed; one line says they will be tidied up. You can correct a submission
from *My submissions*, or reply to the email.

## Licensing

CC BY 4.0 is the program default under the NCOF framework. Other licences are
supported; record yours in the `License` field.
