# Poll System — Poll Service

Owns poll questions, user answers, and statistics.
Companion service: https://github.com/Amir-Abu-Dula/poll-system-user-service

Both services must run at the same time.

## Run

    pip install -r requirements.txt
    docker compose up -d
    uvicorn main:app --reload --port 8001

Endpoints: http://localhost:8001/docs

Database: MySQL on port 3307, `poll_db`. Tables are created automatically
from resources/db-migrations/init.sql on first start.

Only registered users may answer, which this service checks by calling
the User Service on port 8000.