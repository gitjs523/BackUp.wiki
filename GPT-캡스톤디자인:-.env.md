# 기존 .env

### .env.backup
```
#Local environment values loaded by Spring from .env
#Host-run Spring can use localhost here.
#Local Docker Compose overrides POSTGRES_HOST to postgres.
#EC2 container deployment must replace POSTGRES_HOST=localhost with the actual RDS endpoint.
#For EC2 deployment, do not keep localhost here. Use the RDS endpoint instead.
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=snow-db
POSTGRES_USER=snow-user
POSTGRES_PASSWORD=Snow1234!

AUTH_JWT_ISSUER=snow-local
AUTH_ACCESS_TOKEN_SECRET=local-dev-access-token-secret-please-change-before-production-1234567890abcdef
AUTH_ACCESS_TOKEN_EXPIRATION_SECONDS=900
AUTH_REFRESH_TOKEN_EXPIRATION_SECONDS=1209600
AUTH_REFRESH_COOKIE_NAME=snow_refresh
AUTH_REFRESH_COOKIE_SECURE=false
AUTH_REFRESH_COOKIE_SAME_SITE=Lax
AUTH_REFRESH_COOKIE_PATH=/api/auth
AUTH_REFRESH_COOKIE_DOMAIN=
OLLAMA_BASE_URL=http://host.docker.internal:11434

SERVER_PORT=8080
```


### RDS 연결을 위한 .env
```
#Local environment values loaded by Spring from .env
#Host-run Spring can use localhost here.
#Local Docker Compose overrides POSTGRES_HOST to postgres.
#EC2 container deployment must replace POSTGRES_HOST=localhost with the actual RDS endpoint.
#For EC2 deployment, do not keep localhost here. Use the RDS endpoint instead.
POSTGRES_HOST=snow-db.c7s4u4emk2v0.ap-northeast-2.rds.amazonaws.com
POSTGRES_PORT=5432
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=Snow1234!

AUTH_JWT_ISSUER=snow-local
AUTH_ACCESS_TOKEN_SECRET=local-dev-access-token-secret-please-change-before-production-1234567890abcdef
AUTH_ACCESS_TOKEN_EXPIRATION_SECONDS=900
AUTH_REFRESH_TOKEN_EXPIRATION_SECONDS=1209600
AUTH_REFRESH_COOKIE_NAME=snow_refresh
AUTH_REFRESH_COOKIE_SECURE=false
AUTH_REFRESH_COOKIE_SAME_SITE=Lax
AUTH_REFRESH_COOKIE_PATH=/api/auth
AUTH_REFRESH_COOKIE_DOMAIN=
OLLAMA_BASE_URL=http://host.docker.internal:11434

SERVER_PORT=8080
```



### 현재 .env
```

```




























