This Wiki page describes the lifecycle and processes for creating, managing, publishing and promoting OP work products as OASIS Standards. The process details are provided in the [OASIS Open Project Rules](https://www.oasis-open.org/policies-guidelines/open-projects-process).

## Project Specification Draft

PGB can with 14 day notice vote to create a Project Specification Draft (PSD) revision of any work product, and simply tag the revision in the repo. Nothing is published to the OASIS Library for a PSD.

## Project Specification

A Project Specification Draft can with 14 day notice be promoted to Project Specification (PS) by PGB Special Majority Vote (SMV), subject to specification conformance review by OASIS OP Admin.

Upon approval by OASIS OP Admin, and successful SMV, the PS revision is tagged in the repo, and HTML and PDF snapshots of the PS are sent to the OASIS OP Admin to be published in the OASIS Library.

### Publishing a Project Specification

1. Create the PS revision in the GitHub repo:
   1. set the publishDate and specStatus and revision in a Pull Request (PR) reviewed by the maintainers
   1. Once a PR is reviewed, PGB ballot is opened for 14 days to approve a PSD. 
   1. Once the PSD approves, the PR is merged the commit is tagged %specStatus%-%revision% and another PR is merged to IMMEDIATELY reverse the PS/PSD attributes, returning the spec on the master branch to the PSD status and dropping or bumping the revision.
1. Export the PS revision HTML using ReSpec
1. Generate PDF from the HTML
1. Provide these two documents to OASIS for publication
1. Create a new `https://open-services.net/spec/spec-short-name/revision-label/document-name.suffix' redirect at open-services.net to the published HTML and PDF OASIS documents.
1. Adjusting the https://open-services.net/spec/spec-short-name/document-name.suffix to point to the newly published revision for the HTML and PDF documents

### Generating PDF

Use https://wkhtmltopdf.org/
```
wkhtmltopdf --page-size Letter -T 25 -B 20 --header-spacing 6 --header-font-size 10 --header-center "Standards Track Work Product" --footer-line --footer-spacing 4
 --footer-left  --footer-center "Copyright © OASIS Open 2019. All Rights Reserved." --footer-right "<DD MMMMMMM 2019> - Page [page] of [topage]" --footer-font-size 8 .html .pdf
```

## Candidate OASIS Standard

Once a PS has obtained three statements of use sent to the oslc-op mailing list, the PGB can schedule a SMV to promote the Project Specification revision to a Candidate OASIS Standard (COS).

## OASIS Standard

After Completion of a public review lasting a minimum of 60 days, OASIS OP Admin issues a call for consent to approve the COS as OASIS Standard. A potential single, second call for consent may be necessary after addressing negative comments. See [Section 3.8 Approval of an OASIS Standard](https://www.oasis-open.org/policies-guidelines/tc-process-2017-05-26#OASISstandard) for details.




 Finish any document edits and ReSpec changes
  Produce HTML and PDF documents and review for template conformance with Chet
  Schedule a PGB vote to create Project Specification Drafts (PSD) for all documents
  Schedule Special Majority Vote two weeks later to promote PSDs to Project Specifications (PS) and publish PS HTML and PDF revisions to OASIS Library
  For Core, AM, CM, QM and RM specs, collect 3 statements of use and schedule Special Majority Vote to promote those Project Specifications to COS and submit to 60 day public review
  Respond to review and Call for Consent issues as needed to progress to OASIS Standard