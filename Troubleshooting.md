# Troubleshooting & FAQ

## 1. `start.sh` fails with "port already allocated"
**Solution:** Run `./scripts/stop.sh` or `./scripts/reset.sh` to free up port 5432.

## 2. `pg_isready` loops infinitely
**Solution:** Check `.env` file. Ensure `POSTGRES_USER` and `POSTGRES_PASSWORD` match in both the DB container and the C++ app environment variables.

## 3. `shellcheck` reports SC2086 (double quote variables)
**Solution:** Ensure all variables in Bash scripts are wrapped in double quotes, e.g., `"$DB_CONTAINER"`.