## Overall process

1. Make sure Prettier is run before you push: `prettier --write specs/%your_spec%/`. Pro tip: run prettier on save using https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode#user-content-format-on-save
    1. NB! VSCode plugin bundles a new version of Prettier. We are sticking to prettier@2.0.5.
1. Make sure the initial Working Draft is published on Github Pages (see [here](https://github.com/oslc-op/oslc-specs/blob/master/README.md#quick-links)). _NB! Do not use PSD or PS stage there, only WD stage may be used without a formal vote._
1. Notify the PGB at least 14 days before the vote begins about the intent to publish a spec. _See below for a template of the letter to the PGB._
1. Create a milestone for the document to be published ([link](https://github.com/oslc-op/oslc-specs/milestones?direction=asc&sort=due_date))
1. File a new EPIC issue (an issue that just points to a collection of other issues or checklist items) under `oslc-specs` and use the checklist below as the issue description. Also put the EPIC issue under the newly created milestone.
1. Work through all the ReSpec and editorial issues before submitting the spec for a PGB vote (see [here](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) for how to link your issue in a PR to be closed automatically).
1. Submit a PGB vote by [creating a poll](https://lists.oasis-open-projects.org/g/oslc-op-pgb/addpoll) or ask [someone](https://open-services.net/about/#project-governing-board-pgb) from the PGB to do it for you. _See below for a template of the letter to the PGB._
1. Announce ballot results and capture vote tally on the 7th day. _NB! If you fail to announce the results on the day listed in the spec as the publication day, OASIS will require you to produce a new ZIP archive with the date of publication set to the date when the ballot results were announced._
1. Merge all PRs but do not tag the repository just yet. _This is because OASIS may require fixes after the PGB vote is concluded._
1. Request publication from OASIS ([link](https://github.com/oasis-open-projects/administration/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc), [example](https://github.com/oasis-open-projects/administration/issues/8)).
1. Tag the commit `%shortname%-v%version%-%STAGE%%REVISION%` (e.g. `rm-v2.1-PSD02`) once the spec has been deployed to staging AND Chet has given his LGTM in the issue you created in the `oasis-open-projects/administration` repo.

> **NB!** Check links using https://addons.mozilla.org/en-GB/firefox/addon/find-broken-links/ (http://validator.w3.org/checklink if the PR for the spec did not touch the links since the last WD), fixing all broken links, and fixing those permanent redirects that appear sensible. **Do not** replace links for redirects from 'external' to 'internal' URIs - for example, never replace a link to `open-services.net/ns` with a link to a specific format or version of a vocabulary. Check accessibility using https://achecker.ca/checker/index.php, fixing issues that seem important

## EPIC checklist

Copy it from [[EPIC checklist]]

## Release ZIP generation steps

1. Run a local web server using `python3 -m http.server 8000` or `python -m SimpleHTTPServer 8000` or `npm install -g local-web-server` and then run `ws`. _Access from local filesystem may cause JS errors connected with security around local file access. You browser may render file and http protocols differently. DO NOT USE BROWSERSYNC AT THIS STAGE! **DO NOT SIMPLY OPEN FILES FROM THE FILESYSTEM, YOU MUST RUN A WEB SERVER!**_
1. Save the spec snapshot using Chrome in the Incognito mode in the HTML format. _This disables extensions that may affect the rendering of the spec._
1. Create a new folder.
1. Move all generated files.
1. **Copy all images and RDF files there too.**
1. **Check every file for HTML errors via https://validator.w3.org/nu/#file**
1. Zip up the directory.
1. Create a draft release/pre-release and attach the ZIP.
1. Link to the draft (pre-)release from the PR.

## PGB notice template

> **Subject:** Formal notice of intent to publish `%PRODUCT_NAME_FULL%`
> 
> Dear PGB members,
> 
> The rules require us to notify you at least 14 days before submitting the ballots for the spec drafts publication. We are hereby notifying you of the OP intention to publish `%PRODUCT_NAME_FULL%` in 2 weeks’ time.
>  
> Working draft can be found here: `%WD_URI%`
>  
> The PSD preparation work is tracked in the following issues where you can leave comments at any time:
>  
> `%EPIC_URI%`
> `%PR_URI_IF_EXISTS%`
> 
> Regards,\
> OSLC OP maintainers

## PGB ballot template (only for PSDs, further ballots are opened by Chet)

> **Title:** `%PRODUCT_NAME_FULL%` ballot
> 
> **Question:**
> 
> Do the PGB members approve publishing `%PRODUCT_NAME%` as the `%PRODUCT_STAGE_VERSION%`?
> 
> Release materials are located under https://github.com/oslc-op/oslc-specs/releases
> 
> _The ballot opens immediately and will close on `%DATE+7d%`._
> 
> **Answers:**
> 
> 1. YES, approve the publication
> 2. NO, reject the publication



