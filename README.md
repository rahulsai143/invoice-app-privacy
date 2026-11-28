# Invoice App privacy site

This folder is intentionally independent of the private application source. To
publish it without operating a server:

1. Create a **public** GitHub repository named `invoice-app-privacy` under
   `rahulsai143`.
2. Copy `index.html` from this folder to the repository root.
3. In repository settings, open **Pages**, select **Deploy from a branch**, and
   select the root of `main`.
4. Enforce HTTPS and verify the page without signing in at:
   `https://rahulsai143.github.io/invoice-app-privacy/`
5. Test the same URL in a private/incognito browser and from a second network.
6. Enter the URL in Play Console and keep the in-app Privacy link identical.

Do not add application source, signing material, customer records, screenshots
containing real records, analytics or third-party scripts to this repository.

The policy is specific to the current fully offline `com.ng.invoice` build. Review
and revise it before adding advertising, analytics, cloud sync, crash reporting,
messaging, accounts, payments or any other network feature.

