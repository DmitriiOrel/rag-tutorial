# Submission

## Ссылка на репозиторий с заданием

- Repo URL: https://github.com/DmitriiOrel/rag-ruslit-homework

## Автор

- Ник: DmitriiOrel

## Комментарий

- Реализован учебный русскоязычный RAG над открытым корпусом RusLit.
- Pipeline: ingest -> chunking -> TF-IDF index -> retrieval -> demo-answer -> Streamlit UI.
- В `datasets.json` 1250 текстовых записей, после нарезки - 3378 чанков.
- Есть 3 demo-вопроса, 1 negative-вопрос с отказом, README с логами проверки и 11 green tests.
