# How to do various things

## How to publish a spec

Pre-publication checklist:

* _**First draft - lots more to fill in here**_
* Edit it, using <TBD> as a template
* Check for ReSpec errors and fix them
* Use ShapeChecker to review any vocabularies and shapes; you must fix all errors (unless an error is acknowledged to be a false positive from ShapeChecker), and should fix all warnings
* Get reviews on the unpublished draft from the project members
* Once all internal feedback has been incorporated, run final checks for errors in ReSpec and ShapeChecker
* Check links using https://addons.mozilla.org/en-GB/firefox/addon/find-broken-links/ (http://validator.w3.org/checklink if the PR for the spec did not touch the links since the last WD), fixing all broken links, and fixing those permanent redirects that appear sensible. **Do not** replace links for redirects from 'external' to 'internal' URIs - for example, never replace a link to `open-services.net/ns` with a link to a specific format or version of a vocabulary.
* Check accessibility using https://achecker.ca/checker/index.php, fixing issues that seem important

Publication:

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
