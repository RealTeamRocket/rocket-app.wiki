### How to Work with the `migrate` Service

1. **Create Migration Files**: Create your migration files in the `./migrations` directory. These files should follow the naming convention required by the `migrate` tool (e.g., `20231010120000_create_users_table.up.sql` and `20231010120000_create_users_table.down.sql`).

2. **Run Migrations**: When you start your Docker Compose setup, the `migrate` service will automatically run and apply any new migrations. You can start your setup with:
   ```sh
   docker-compose up
   ```

3. **Apply Migrations Manually**: If you need to apply migrations manually, you can run the `migrate` service independently:
   ```sh
   docker-compose run migrate
   ```

4. **Rollback Migrations**: If you need to rollback a migration, you can modify the command in the `docker-compose.yml` file to use the `down` command instead of `up`:
   ```yml
   command: ["migrate -path /migrations -database postgres://${BLUEPRINT_DB_USERNAME}:${BLUEPRINT_DB_PASSWORD}@psql_bp:5432/${BLUEPRINT_DB_DATABASE}?sslmode=disable down"]
   ```
   Then run the `migrate` service:
   ```sh
   docker-compose run migrate
   ```

5. **Check Migration Status**: You can check the status of your migrations by running the `migrate` tool with the `version` command:
   ```sh
   docker-compose run migrate -path /migrations -database postgres://${BLUEPRINT_DB_USERNAME}:${BLUEPRINT_DB_PASSWORD}@psql_bp:5432/${BLUEPRINT_DB_DATABASE}?sslmode=disable version
   ```
