# Flatpay — Data Solutions Engineer Case

## Requirments

Docker Hub to run Postgres image

## Start the database

.env to connect is set up for local dev

cd database
docker compose up -d

Docker container is configured to run in port "5434:5432" 

1. Runs schema and seed files

## Navigate to next js App (backend folder is not used in solution)

1. cd ./retention-team-app
2. npm install
or
pnpm install

3. **Prisma client out of sync**
Prisma connection string
DATABASE_URL=postgresql://YOUR_POSTGRES_USER:YOUR_POSTGRES_PASSWORD@localhost:5434/YOUR_POSTGRES_DB
```bash
npx prisma db pull
npx prisma generate
```
4. Run dev server (npm run dev or pnpm dev)
```bash
pnpm dev
```
The app will be available at http://localhost:3000.


## Useful Commands

| Command | Description |
|---|---|
| `docker compose up -d` | Start the database in the background |
| `docker compose down` | Stop the database |
| `docker compose down -v` | Stop and wipe the database volume |
| `npx prisma studio` | Open Prisma GUI to inspect the database |
| `npx prisma generate` | Regenerate the Prisma client |
| `pnpm dev` | Start the Next.js dev server |
| `pnpm build` | Build for production |