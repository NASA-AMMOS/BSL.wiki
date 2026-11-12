When it is time to release a new version of reference tools (either a minor or major version), you can follow the two procedures below.

Pre-release steps:

1. Ensure the source version markings are updated:
   * The "sonar.projectVersion" field of [`sonar-project.properties`](https://github.com/NASA-AMMOS/BSL/blob/main/sonar-project.properties#L6) file.
   * The version part (before the dash and release part) of [`.tito/packages/bsl`](https://github.com/NASA-AMMOS/BSL/blob/main/.tito/packages/bsl) file.
   * The RPM spec "Version" field of [`bsl.spec`](https://github.com/NASA-AMMOS/BSL/blob/main/bsl.spec) file, and a "%changelog" entry for the release date.
1. If necessary, update the copyright year in the following files:
   * [`apply_license.sh`](https://github.com/NASA-AMMOS/BSL/blob/main/resources/apply_license.sh#L42)
   * [`docs/api/footer.html`](https://github.com/NASA-AMMOS/BSL/blob/main/docs/api/footer.html#L30)
   * [`docs/api/header.tex`](https://github.com/NASA-AMMOS/BSL/blob/main/docs/api/header.tex#L172)
1. Ensure the license markings are all up-to-date using:
   ```sh
   ./build.sh apply-license
   ```
   and if necessary commit and push the updates to the main branch.
1. Verify that all issues and PRs targeting the associated milestone are completed or closed.

Release steps for a new version (_e.g._, X.Y.Z):

1. On the repo's main page, click on "Releases" in the right side bar
2. Go to Draft a new release, then under "select a tag", select the version tag (e.g. "vX.Y.Z") for this release
3. Specify the release title "BSL vX.Y.Z", generate release notes for the changelog, set it as the latest release, then publish
4. Close the associated milestone after the release, verifying that there are no open issues or PRs
5. Re-run the RPM-building job in the main branch [Packages workflow](https://github.com/NASA-AMMOS/BSL/actions/workflows/packages.yaml?query=branch%3Amain) to produce packages with the new version tag.

[Documentation](https://github.com/NASA-AMMOS/BSL-docs/) updates for major or minor version releases:

1. Update the titles of Product Guide and User Guide to reflect new version.
1. Update the Section 1.1 "Identification" table for both guides to reflect new version.
1. Update the Section 1.4 cross-references to other BSL docs for their new title.
1. Point the docs repository at the correct commit from the BSL repository (to update the config schema and Mock BPA manpage) using:
   ```sh
   git submodule update --remote deps/bsl
   ```
1. Add a new `release` item and, if necessary, update the copyright year in the following files:
   * [`product-guide/docinfo.xml.in`](https://github.com/NASA-AMMOS/BSL-docs/blob/main/product-guide/docinfo.xml.in)
   * [`user-guide/docinfo.xml.in`](https://github.com/NASA-AMMOS/BSL-docs/blob/main/user-guide/docinfo.xml.in)
1. If necessary, commit and push any changes made in the earlier steps.
1. Tag the BSL-docs repository with a version matching the source release version.