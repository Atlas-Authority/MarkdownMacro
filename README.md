Confluence Markdown Macro
========================

This macro uses the Flexmark library to convert from Markdown to HTML within Confluence.

It can be accessed via:

*   Macro Browser
*   {markdown} tags
*   SOAP API using <ac:macro ac:name="markdown"></ac:macro>

This macro supports the following languages:

*   English
*   French
*   German

This macro DOES NOT support inline HTML. This functionality was removed due to it being perceived as a security vulnerability.


# Release workflow

Create a new release based on the correct release branch and correct tag name.

- release/1.6.x will target Confluence < 9. Eg create a release 1.6.30 with tag 1.6.30 on release/1.6.x
- release/2.x will target Confluence 9, and should be tagged with 2.x.y. Eg create a release 2.0.0 with tag 2.0.0 on release/2.x
- release/3.x will target Confluence 10, and should be tagged with 3.x.y. Eg create a release 3.0.4 with tag 3.0.4 on release/3.x
- main will target Confluence 11 (Platform 9, Java 25), and should be tagged with 4.x.y. Eg create a release 4.0.0 with tag 4.0.0 on main

## Publishing to the Marketplace

Creating the GitHub release only builds the jar and attaches it to the release. Uploading it to the Marketplace and updating the cloud migration ranges are manual: follow [Releasing a Data Center app](https://github.com/Atlas-Authority/atlassian-marketplace-release-action#releasing-a-data-center-app).

| | |
|---|---|
| Marketplace listing | Just Add+ Embed Markdown, Diagrams, & Code in Confluence Git |
| App key | `com.atlassian.plugins.confluence.markdown.confluence-markdown-macro` |
| Product ID (cloud migration API) | `1ca0d86a-eae3-431e-9963-6d7f157334fd` |

# Building

The main branch (4.x) requires JDK 25 or newer; the build fails fast on older JDKs. Use JDK 21 for release/3.x.
