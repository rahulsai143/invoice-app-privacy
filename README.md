# Invoice App privacy site

This folder is intentionally independent of the private application source. Its
`index.html` is published from the public `rahulsai143/invoice-app-privacy`
repository through GitHub Pages without an application server:

`https://rahulsai143.github.io/invoice-app-privacy/`

After changing the policy, run `scripts/publish-privacy-site.ps1 -Publish` from
the application repository. The publisher verifies the authenticated GitHub
owner, updates only changed site files and keeps Pages on the root of `main`.
Verify the result without signing in, preferably from a private browser and a
second network, and keep the Play Console and in-app URL identical.

Do not add application source, signing material, customer records, screenshots
containing real records, analytics or third-party scripts to this repository.

The policy is specific to the current fully offline `com.ng.invoice` build. Review
and revise it before adding advertising, analytics, cloud sync, crash reporting,
messaging, accounts, payments or any other network feature.

