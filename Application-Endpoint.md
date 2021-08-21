## REST Endpoints
* /languages
  - query parameters: search, page, fields

* /languages/all
  - query parameters: search, fields

* /languages/:id

* /languages/years-groups/:name/
  - query parameters: search, page, fields

* /years-groups

* /years-groups/:id

* /authors/all
  - query parameters: search, fields

* /authors
  - query parameters: search, page, fields

* /authors/:id



## GraphQL Queries
* allLanguages()
* languages(page: Int)
* language(id: ID!)
* searchLanguages(keyword: String!)
* categories(page: Int)
* category(id: ID!)
* languagesByYearGroup(yearGroupId: string!)
* allAuthors()
* authors(page: Int)