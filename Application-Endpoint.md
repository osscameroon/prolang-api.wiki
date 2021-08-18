## REST Endpoints
* /languages
  - query parameters: page, fields

* /languages/all
  - query parameters: fields

* /languages/:id

* /languages/search/:keyword
  - query parameters: fields

* /categories

* /categories/:id

* /categories/:name/languages
  - query parameters: page, fields

* /authors/all
  - query parameters: fields

* /authors
  - query parameters: page, fields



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