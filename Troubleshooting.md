# Troubleshooting & FAQ

## 1. `start.sh` fails with "port already allocated"
**Solution:** Run `./scripts/stop.sh` or `./scripts/reset.sh` to free up port 5432.

## 2. `pg_isready` loops infinitely
**Solution:** Check `.env` file. Ensure `POSTGRES_USER` and `POSTGRES_PASSWORD` match in both the DB container and the C++ app environment variables.