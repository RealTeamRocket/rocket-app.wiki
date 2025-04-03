> [!CAUTION]
> Never commit and push .env files

## Docker
- Docker also needs an environment variables.
- These variables get used when docker compose builds the docker containers
- The variables specify the db information
```blaintext
PORT=
APP_ENV=
BLUEPRINT_DB_HOST=
BLUEPRINT_DB_PORT=
BLUEPRINT_DB_DATABASE=
BLUEPRINT_DB_USERNAME=
BLUEPRINT_DB_PASSWORD=
BLUEPRINT_DB_SCHEMA=

```


## Flutter
- flutter need to have a .env file in the root of the mobile_app/ dir.
- This is for the backend url so that flutter knows which ip address the backend has and is able to call the apis.