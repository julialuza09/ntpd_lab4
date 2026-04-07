# Ćwiczenie z FastAPI i Docker

## Uruchomienie lokalne

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

Test:

```bash
curl http://localhost:8000/health
```

## Uruchomienie Docker

```bash
docker build -t ntpd-ml-api .
docker run -d -p 8000:8000 ntpd-ml-api
```

Test:

```bash
curl http://localhost:8000/health
```

## Uruchomienie Docker Compose

```bash
docker compose up --build -d
```

Test:

```bash
curl http://localhost:8000/redis-health
```

## Predykcja

```bash
curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d "{\"feature1\":5,\"feature2\":2}"
```

## Konfiguracja

Zmienne środowiskowe:

* `REDIS_HOST`
* `REDIS_PORT`

## Wymagania

* Python 3.9
* Docker
