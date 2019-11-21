# How to do various things

## How to publish a spec

### Pre-publication checklist:

* _**First draft - lots more to fill in here**_
* Edit it, using <TBD> as a template
* Check for ReSpec errors and fix them
* Use ShapeChecker to review any vocabularies and shapes; you must fix all errors (unless an error is acknowledged to be a false positive from ShapeChecker), and should fix all warnings
* Get reviews on the unpublished draft from the project members
* Once all internal feedback has been incorporated, run final checks for errors in ReSpec and ShapeChecker
* Check links using https://addons.mozilla.org/en-GB/firefox/addon/find-broken-links/ (http://validator.w3.org/checklink if the PR for the spec did not touch the links since the last WD), fixing all broken links, and fixing those permanent redirects that appear sensible. **Do not** replace links for redirects from 'external' to 'internal' URIs - for example, never replace a link to `open-services.net/ns` with a link to a specific format or version of a vocabulary.
* Check accessibility using https://achecker.ca/checker/index.php, fixing issues that seem important

### PR checklist

Publication checklist:

- [ ] Create a milestone for the document to be published ([link](https://github.com/oslc-op/oslc-specs/milestones?direction=asc&sort=due_date))
- [ ] File a new EPIC issue (an issue that just points to a collection of other issues or checklist items) under `oslc-specs` and paste this checklist there. Also put the issue under the created milestone.
- [ ] Go through all the issues tagged by the spec and add to the milestone the ones you need to fix before the publication
- [ ] ensure latest ReSpec is used ([link](https://github.com/oasis-tcs/tab-respec/releases))
- [ ] base URI updated
- [ ] `specStatus` updated
- [ ] `publishDate` set
- [ ] `latestVersion` updated to point to the one for the OP, not the TC (only for the first PSD)
- [ ] open-services.net redirects resolve to the current published specs/drafts
- [ ] `additionalArtifacts` links are relative
- [ ] no broken links other than the stage-to-be-published
- [ ] release draft created (TODO add link once created)
- [ ] release zip uploaded (TODO add link once created)
- [ ] PGB vote initiated (TODO add date)
- [ ] PGB vote secured
- [ ] OASIS review initiated under [oasis-open-projects/administration](https://github.com/oasis-open-projects/administration/issues?q=is%3Aissue+sort%3Aupdated-desc+is%3Aopen) (TODO add date)
- [ ] OASIS review passed
- [ ] OASIS archive uploaded

Possible issues (accumulated from previous OASIS reviews):

- [ ] [OASIS/RM] in "Notices", the copyright year is missing - between "OASIS Open" and the period
- [ ] [OASIS/RM] the links to the "Previous stage" should use http instead of https in this case, since the earlier files were installed with http links. When the HTML is retrieved using https, it is unable to load the associated .css file, so the document is poorly presented.
- [ ] [OASIS/RM] add HTTPS to the image references
- [ ] [OASIS/RM] in Vocabulary, I would expect that the first two definition should be placed under 2.1.1, since they are Classes rather than Properties. See https://github.com/oasis-tcs/tab-respec/issues/17 (resolved by ReSpec 2.1.10)


After the publication:

- [ ] update the Latest link to point to Part one of the published spec
- [ ] open-services.net blog announcement
- [ ] twitter announcement (Andrew)
- [ ] LinkedIn announcement (Axel)

### Publication

1. Open a pull request.
1. Get the pull request approved.
1. Run a local web server using `python3 -m http.server 8000` or `python -m SimpleHTTPServer 8000` or `npm install -g local-web-server` and then run `ws`. _Access from local filesystem may cause JS errors connected with security around local file access. You browser may render file and http protocols differently. DO NOT USE BROWSERSYNC AT THIS STAGE!_
1. Save the spec snapshot using Chrome in the Incognito mode in the HTML format. _This disables extensions that may affect the rendering of the spec._
1. Zip up all the spec parts.
1. Create a draft release/pre-release and attach the ZIP.
1. Link to the draft (pre-)release from the PR.
1. Once the PR is merged, notify Chet.
1. Submit a new PR to drop the stage of the spec down to a WD and bump the revision.
1. Once the publication is finished, tag the commit that was used to produce published snapshots with `%shortname%-v%version%-%STAGE%%REVISION%`.
1. Change the draft (pre-)release tag to the newly created tag.
1. Promote the draft (pre-)release to a (pre-)release.
