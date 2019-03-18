Add Metadata rules for how it flows (take from existing Metadata tickets)



| Meta Tag |      Example      |  Data Source | The system shall set a default value of "website" to og:type
|----------|:-------------:|------:|
| title    |   | Browser Title or Short Title if not set  |
| col 2 is |       |   $12 |
| col 3 is |  |    $1 |



## Open Graph Tags

| Meta Tag |      Example      |  Data Source |
|----------|:-------------:|------:|
|     og:title   |   |   Map to Short Title field |
|     og:description|       |   Map to Meta-Description|
|     og:type |  |    $1 |The system shall set a default value of "website" to og:type|
|     og:image|       |   Map to Meta-Description| If no promotional Image has been provided, the system will add og:image tag to Lead Image
|     og:url|       |   Based on meta property=og:url
        Use the Canonical URL (link rel="canonical") when the OpenGraph URL does not exist|
|     og:description|       |   Map to Meta-Description|
|     og:sitename|       |   Cancer.gov: National Cancer Institute
            DCEG: Division of Cancer Epidemiology & Genetics - National Cancer Institute|

|     twitter:card|       |   default value of "summary" |



