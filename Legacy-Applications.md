# CancerGov

## App Modules

* /publications/dictionaries/cancer-terms
* /espanol/publicaciones/diccionario
* /publications/dictionaries/cancer-drug
* /publications/dictionaries/genetics-dictionary
* /about-cancer/treatment/clinical-trials/adult-brain-tumors
* /about-cancer/treatment/clinical-trials/adult-glioblastoma
* /about-cancer/treatment/clinical-trials/adult-metastatic-brain-tumors
* /about-cancer/treatment/clinical-trials/childhood-astrocytoma
* /about-cancer/treatment/clinical-trials/childhood-brainstem-glioma
* /about-cancer/treatment/clinical-trials/childhood-embryonal-tumors
* /about-cancer/treatment/clinical-trials/disease
* /about-cancer/treatment/clinical-trials/intervention (404 -- No results?)
* /about-cancer/treatment/clinical-trials/kidney-cancer
* /about-cancer/treatment/clinical-trials/pituitary-tumors
* /about-cancer/treatment/clinical-trials/testicular-cancer
* /about-cancer/treatment/clinical-trials/thymoma-thymic-carcinoma
* /about-cancer/treatment/clinical-trials/transitional-cell-cancer-renal-pelvis-ureter
* /about-cancer/treatment/clinical-trials/advanced-search
* /about-cancer/treatment/clinical-trials/search
* /about-cancer/treatment/clinical-trials/search/r
* /about-cancer/treatment/clinical-trials/search/v
* /research/resources
* /about-cancer/causes-prevention/genetics/directory
* /about-cancer/causes-prevention/genetics/directory/results
* /about-cancer/causes-prevention/genetics/directory/view

### Blogs
* /news-events/cancer-currents-blog
* /espanol/noticias/temas-y-relatos-blog
* /espanol/instituto/organizacion/salud-mundial/blog (Blog CGH Analytics Module)
* /research/key-initiatives/ras/ras-central/blog
* /espanol/noticias/temas-y-relatos-blog (Blog temas y relateos Blog Viewer Analytics)
* /nci/rare-brain-spine-tumor/blog (RBST Analytics)
* /about-nci/organization/crchd/blog
* /nci/rare-brain-spine-tumor/blog
* /about-nci/organization/ccg/blog
* /about-nci/organization/cgh/blog


### Micro-site searches (ignore?)
* ~~/search/results~~
* ~~/nci/rare-brain-spine-tumor/nci-connect-search-results~~
* ~~/nci/pediatric-adult-rare-tumor/mypart-search-results~~
* ~~/sites/nano/nano-search-results~~
* ~~/espanol/buscar/resultados~~

## WCF services
* /AutoSuggestSearch.svc
* /TermDictionary.svc
* /DrugDictionary.svc (questionable)
* /DictionaryService.svc

## HTTP Modules
* /clinicaltrials/NCT{\d+}

## HTTP Handlers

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

# DCEG

* ~~/search/~~  (Sitewide search, ignore)
* /news-events/linkage-newsletter/search-archive/results (Is this used? The search interface isn't used in the current revision of anything.)

## Handlers

| Path | Verb | Any path |
|------|------|-----|
|FormEmailerWithCaptcha.aspx|*|√|
| SubscribeToListServ.aspx | POST |√|
|/PublishedContent/List| GET | |
