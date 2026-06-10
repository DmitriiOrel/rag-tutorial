# Submission

## Ссылка на репозиторий с заданием

- Repo URL: https://github.com/DmitriiOrel/rag-gutenberg-homework

## Автор

- Ник: DmitriiOrel

## Комментарий

- Реализован учебный RAG над открытыми текстами Project Gutenberg.
- Pipeline: ingest -> chunking -> TF-IDF index -> retrieval -> demo-answer -> Streamlit UI.
- В `datasets.json` 1250 текстовых записей, после нарезки - 1667 чанков.
- Есть 3 demo-вопроса, 1 negative-вопрос с отказом, README с логами проверки и 11 green tests.
