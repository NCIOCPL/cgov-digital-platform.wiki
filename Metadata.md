Add Metadata rules for how it flows (take from existing Metadata tickets)



| Meta Tag |      Example      |  Data Source |
|----------|:-------------:|------:|
| title    |  left-aligned | $1600 |
| col 2 is |    centered   |   $12 |
| col 3 is | right-aligned |    $1 |



https://github.com/NCIOCPL/cgov-digital-platform/issues/185

    browser title
        If browser title does not exist, use the short title from the content type
    metadescription
    search engine restrictions (if exclude from search is selected, this should output noindex nofollow. e.g. <META NAME="ROBOTS" CONTENT="NOINDEX, NOFOLLOW">)


https://github.com/NCIOCPL/cgov-digital-platform/issues/197




    og:title
        Map to Short Title field

    og:description
        Map to Meta-Description

    og:type
        The system shall set a default value of "website" to og:type
        The system shall allow the default value to be overridden by the page template

    og:image
        Add an og:image tag to Promotional Image
            If no promotional Image has been provided, the system will add og:image tag to Lead Image

    og:url
        Based on meta property=og:url
        Use the Canonical URL (link rel="canonical") when the OpenGraph URL does not exist

    og:sitename
        Based on the site the user is on (need to figure out how this works for non www microsites). The site names should be:
            Cancer.gov: National Cancer Institute
            DCEG: Division of Cancer Epidemiology & Genetics - National Cancer Institute

    twitter:card
        The system shall set a default value of "summary" to twitter:card
        The system shall allow Twitter to use the OpenGraph metadata for similar Twitter metadata fields
