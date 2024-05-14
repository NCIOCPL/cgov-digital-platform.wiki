# Standard Users

In order to minimize the number of dynamic requests to Drupal, Akamai forwarding rules are created to route all valid routes for a given application are routed to the same path on the origin server.  All other routes for the application are forwarded to an application-specific "not found" location.

## Valid  Routes

By design, the glossary and drug dictionary applications use the same set of valid routes.  In addition to the application's base URL, valid routes are:

* `def/*`
* `expand/*`
* `search/*`
* `ampliar/*`
* `buscar/*`

These routes apply to both the English and Spanish versions.

**Note:** The Drug Dictionary is English-only.  The `ampliar` and `buscar` routes are not valid.


```mermaid
flowchart LR
    start((Request))
    requestPath{Glossary/Drug path?}
    start-->requestPath

    subgraph drugDict [ Drug Dictionary ]
        drugDictionary[ /publications/dictionaries/cancer-drug/* ]
        drugDictionaryValidPath{ Known route? }
        drugDictionary-->drugDictionaryValidPath
        drugDictionaryKnownRoute[ Rewrite path to <br> /publications/dictionaries/cancer-drug ]
        drugDictionaryUnknownRoute[ Rewrite path to <br> /publications/dictionaries/cancer-drug/404 ]
        drugDictionaryValidPath--Yes-->drugDictionaryKnownRoute
        drugDictionaryValidPath--No-->drugDictionaryUnknownRoute
    end

    subgraph spanishGenetics [ Spanish Genetics Dictionary ]
        spanishGeneticsDictionary[ /espanol/publicaciones/diccionarios/diccionario-genetica/* ]
        spanishGeneticsDictionaryValidPath{ Known route? }
        spanishGeneticsDictionary-->spanishGeneticsDictionaryValidPath
        spanishGeneticsDictionaryKnownRoute[ Rewrite path to <br> /espanol/publicaciones/diccionarios/diccionario-genetica ]
        spanishGeneticsDictionaryUnknownRoute[ Rewrite path to <br> /espanol/publicaciones/diccionarios/diccionario-genetica/404 ]
        spanishGeneticsDictionaryValidPath--Yes-->spanishGeneticsDictionaryKnownRoute
        spanishGeneticsDictionaryValidPath--No-->spanishGeneticsDictionaryUnknownRoute
    end

    subgraph englishGenetics [ English Genetics Dictionary ]
        geneticsDictionary[ /publications/dictionaries/genetics-dictionary/* ]
        geneticsDictionaryValidPath{ Known route? }
        geneticsDictionary-->geneticsDictionaryValidPath
        geneticsDictionaryKnownRoute[ Rewrite path to <br> /publications/dictionaries/genetics-dictionary ]
        geneticsDictionaryUnknownRoute[ Rewrite path to <br> /publications/dictionaries/genetics-dictionary/404 ]
        geneticsDictionaryValidPath--Yes-->geneticsDictionaryKnownRoute
        geneticsDictionaryValidPath--No-->geneticsDictionaryUnknownRoute
    end

    subgraph spanishDoct [ Spanish Dictionary of Cancer Terms ]
        spanishGlossary[ /espanol/publicaciones/diccionarios/diccionario-cancer/* ]
        spanishGlossaryValidPath{ Known route? }
        spanishGlossary-->spanishGlossaryValidPath
        spanishGlossaryKnownRoute[ Rewrite path to <br> /espanol/publicaciones/diccionarios/diccionario-cancer ]
        spanishGlossaryUnknownRoute[ Rewrite path to <br> /espanol/publicaciones/diccionarios/diccionario-cancer/404 ]
        spanishGlossaryValidPath--Yes-->spanishGlossaryKnownRoute
        spanishGlossaryValidPath--No-->spanishGlossaryUnknownRoute
    end

    subgraph englishDoct [ English Dictionary of Cancer Terms ]
        englishGlossary[ /publications/dictionaries/cancer-terms/* ]
        englishGlossaryValidPath{ Known route? }
        englishGlossary-->englishGlossaryValidPath
        englishGlossaryKnownRoute[ Rewrite path to <br> /publications/dictionaries/cancer-terms ]
        englishGlossaryUnknownRoute[ Rewrite path to <br> /publications/dictionaries/cancer-terms/404 ]
        englishGlossaryValidPath--Yes-->englishGlossaryKnownRoute
        englishGlossaryValidPath--No-->englishGlossaryUnknownRoute
    end

    requestPath-->englishGlossary
    requestPath-->spanishGlossary
    requestPath-->geneticsDictionary
    requestPath-->spanishGeneticsDictionary
    requestPath-->drugDictionary

```