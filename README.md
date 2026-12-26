# CIN Checker — FileSure AI Builder take-home

A single-page web tool that validates and decodes an Indian company's
21-character Corporate Identity Number (CIN). Paste a CIN and you instantly see:

- **Valid or not** — and if not, exactly which characters are wrong and why
- **Company or LLP** — LLPs have a shorter LLPIN (`AAB-1234`), which the tool
  recognises and explains instead of calling it an invalid CIN
- **Listed or unlisted**, **state** of the registered office, **year of
  incorporation** (with approximate age), **company type** (public / private /
  One Person / Section 8 / government / foreign subsidiary / unlimited, etc.),
  industry (NIC) code and ROC registration number
- A colour-coded visual breakdown of the six segments of the CIN

## How to run

Open `index.html` in any browser. That's it — no build step, no server, no
dependencies, no network calls. Everything (HTML, CSS, JavaScript) is in the
one file, and nothing the visitor types leaves their browser.

To put it live, drop the file on any static host (or serve it as a page on
filesure.in).

## How it works

A CIN is six fixed segments: `[L/U][5-digit industry][2-letter state]
[4-digit year][3-letter type][6-digit registration]` = 21 characters.

1. **Clean the input** — uppercase it and strip spaces/hyphens, so
   `u72900 ka-2015 ptc 043210` works.
2. **Recognise an LLPIN** (`^[A-Z]{3}\d{4}$`) before CIN checks, and explain
   that LLPs don't have CINs and an LLPIN encodes no state/year/type.
   Near-miss LLPINs (e.g. `ABC-123`) get a targeted message too.
3. **Validate each segment** and collect *all* problems at once (not just the
   first), each with the character positions involved:
   - length exactly 21 (says how many too few/many)
   - character 1 is `L` or `U`
   - industry code is 5 digits and not `00000`
   - state code is 2 letters and a real MCA state/UT code (full table in code)
   - year is 4 digits, not in the future, not implausibly old (< 1800)
   - type code is 3 letters and a recognised class
     (PLC, PTC, OPC, NPL, FTC, FLC, GOI, SGC, GAP, GAT, ULL, ULT)
   - registration number is 6 digits and not `000000`
   - letter-O-instead-of-zero gets a specific hint, a common copy error
4. **Warnings, not errors, for unusual-but-possible combinations**, so real
   CINs are never wrongly rejected:
   - state codes written the GST/vehicle way (`TS`→TG, `UK`→UR, `CG`→CT, `OD`→OR)
   - listed (`L`) with a private-company type (possible with listed debt)
   - unlisted public company (`U` + `PLC`)
   - OPC dated before 2014 (OPCs exist only under the Companies Act, 2013)
   - Telangana (`TG`) dated before Telangana was formed in 2014
   - incorporation before 1950 (historic companies exist — double-check digits)
5. **Decode** each segment into plain words in the fact cards under the
   colour-coded segment bar; faulty segments are outlined in red.

The validation logic (`checkCIN`) is pure JavaScript with no DOM access,
separated from the page wiring, so it can be unit-tested in Node and reused
server-side later (e.g. to validate CINs in a FileSure search box).

## Design decisions

- **Instant feedback** on every keystroke — no submit-and-wait; the Check
  button exists for users who expect one.
- **Audience-first copy**: written for CAs, lawyers and business owners —
  plain words ("Registered office state: Maharashtra"), no jargon without
  explanation, and a clear disclaimer that a valid *format* does not prove a
  company exists or is active, with a link to MCA master data for the live record.
- **Trust details**: sample CINs to try (including a faulty one and an LLPIN),
  a "how a CIN is built" table, FAQs, copy-cleaned-CIN button, character counter.
- **Accessible & responsive**: labelled input, `aria-live` verdict region,
  visible focus ring, works on mobile and laptop, system fonts only.

## Testing

The logic was extracted from `index.html` and run in Node against 29 cases —
all passed. Coverage: valid listed/private/OPC/Section 8/government CINs,
FileSure's own CIN (`U62013MH2023PTC411571`), lower-case, spaces/hyphens,
LLPIN with/without hyphen, empty input, too short/long, wrong character in
every segment, invalid state and type codes, future/implausible years,
letter-O-for-zero, all-zero industry/registration numbers, malformed LLPINs,
and the warning-only cases (TS alias, listed-private, pre-2014 OPC/Telangana).

## Possible next steps

- Look the CIN up against MCA master data / FileSure's company database to
  show the company name and live status next to the decode.
- Decode the 5-digit NIC industry code into the industry name.
- Accept a company name and resolve it to a CIN.
