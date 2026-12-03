# Запити: пагінація та повнотекстовий пошук

Перед запуском: `docker compose up -d`.

```bash
curl 'http://localhost:8080/api/books/page?page=0&size=5&sort=title,asc'
curl 'http://localhost:8080/api/books/page?page=1&size=5&sort=title,asc'
curl 'http://localhost:8080/api/books/search?q=наукова%20фантастика'
curl 'http://localhost:8080/api/books/search?q=дюна&genre=Фантастика'
```

Пошуковий endpoint працює через PostgreSQL full-text search і ранжує результати за релевантністю.
