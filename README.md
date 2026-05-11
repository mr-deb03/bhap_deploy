# BHAP Service — Railway Deployment

## 🚀 Deploy in 3 Steps

### 1. Add this folder to GitHub
```bash
git init
git add .
git commit -m "deploy bhap-service"
git remote add origin https://github.com/YOUR_USERNAME/bhap-service.git
git push -u origin main
```

### 2. Deploy on Railway
- Go to https://railway.app
- New Project → Deploy from GitHub → Select this repo
- Railway auto-detects the Dockerfile ✅

### 3. Add PostgreSQL
- In Railway dashboard → New → Database → PostgreSQL
- Go to your service → Variables tab
- Add all variables from `.env.example` (copy-paste as-is)

## ✅ Done! Your app runs at the Railway generated domain.

---

## Environment Variables (copy into Railway → Variables tab)

```
SPRING_DATASOURCE_URL=jdbc:postgresql://${{Postgres.PGHOST}}:${{Postgres.PGPORT}}/${{Postgres.PGDATABASE}}
SPRING_DATASOURCE_USERNAME=${{Postgres.PGUSER}}
SPRING_DATASOURCE_PASSWORD=${{Postgres.PGPASSWORD}}
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.postgresql.Driver
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.PostgreSQLDialect
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_SHOW_SQL=false
SERVER_PORT=8080
```
