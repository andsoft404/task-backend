# Planner backend

Python standard-library backend for the frontend planner board.

## Run

```powershell
cd backend
python main.py
```

The API runs on `http://127.0.0.1:8000` and saves data to `backend/planner.db`.

## Endpoints

- `GET /api/health` - health check
- `GET /api/state` - load workspaces, boards, columns, cards, and board access
- `PUT /api/state` - save edited planner state to SQLite
- `DELETE /api/state` - reset planner state to the seeded default data
