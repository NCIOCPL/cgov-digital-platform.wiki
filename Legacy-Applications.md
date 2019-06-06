# CancerGov

## App Modules
* /publications/dictionaries/cancer-terms
* /espanol/publicaciones/diccionario
* /publications/dictionaries/cancer-drug
* /publications/dictionaries/genetics-dictionary
* /about-cancer/treatment/clinical-trials/advanced-search
* /about-cancer/treatment/clinical-trials/search/r
* /about-cancer/treatment/clinical-trials/childhood-brainstem-glioma
* /about-cancer/treatment/clinical-trials/childhood-embryonal-tumors
* /about-cancer/treatment/clinical-trials/disease
* /about-cancer/treatment/clinical-trials/testicular-cancer
* /about-cancer/treatment/clinical-trials/transitional-cell-cancer-renal-pelvis-ureter
* /research/resources
* /about-cancer/causes-prevention/genetics/directory/view


* ~~/search/results~~
* ~~/nci/rare-brain-spine-tumor/nci-connect-search-results~~
* ~~/espanol/buscar/resultados~~

## WCF services
* /AutoSuggestSearch.svc
* /TermDictionary.svc
* /DrugDictionary.svc (questionable)
* /DictionaryService.svc

## Handlers

| Path | Verb | Any path |
|------|------|-----|
| FormEmailerWithCaptcha.aspx | * | √ |
| Feedback.Service  | POST | √ |
| SubscribeToListServ.aspx | POST |√|
| ~~sitemap.xml~~|*|√|
| ~~/sitemaps/*.xml~~|*| |
|/PublishedContent/List| GET | |
| Dictionary.Service|GET|√|
|~~PageNotFound.aspx~~|GET|√|
|CTS.Print/GenCache|GET|√|
|CTS.Print/Display|GET|√|
