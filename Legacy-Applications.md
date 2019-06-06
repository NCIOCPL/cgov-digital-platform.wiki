WCF services
* /AutoSuggestSearch.svc
* /TermDictionary.svc
* /DrugDictionary.svc (questionable)
* /DictionaryService.svc

Handlers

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
