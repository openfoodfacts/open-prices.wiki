## Docker

```
// logs
docker logs open_prices-api-1 -f
docker logs open_prices-scheduler-1

// exec
docker exec -it open_prices-api-1 python
docker exec -it open_prices-api-1 python manage.py shell_plus
docker exec -it open_prices-postgres-1 psql -U postgres

// restart
docker restart open_prices-nginx-1
```
