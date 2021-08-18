## REST Endpoints
* /languages
  - query parameters: search, page, fields

* /languages/all
  - query parameters: search, fields

* /languages/:id

* /categories

* /categories/:id

* /categories/:name/languages
  - query parameters: search, page, fields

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
* languagesByCategory(categoryId: string!)
* allAuthors()
* authors(page: Int)