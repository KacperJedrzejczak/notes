Bazę danych utworzyłem tą komendą:

docker run --name notes-pg `
    -e POSTGRES_USER=appuser `
    -e POSTGRES_PASSWORD=apppass `
    -e POSTGRES_DB=notesdb `
    -p 5433:5432 `
    -d postgres:16


ta komenda służy żeby do niej wejść:

docker exec -it notes-pg psql -U appuser -d notesdb


