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

- Your **customer risk classification logic**

My logic here was to measure transaction activity, financial relationship and retention signals. Setting up thresholds 
to classify at risk customers. Fields like tenure, total txns, engagement, volume, rates and retention interactions can give us
information on the customer status.
- **Architectural decisions**

I chose Nextjs to build the tool. It comes with caching, server actions and allows seamless database communication right 
out of the box with minimal setup. Future proofing Auth, CORS and shared types across versions.

Being this is a tailored app for the Retention Team, it is neccessary to ship fast, have less overhead and keep iterating. All the logic also lives in one place and it is easier to maintain.
- Any **trade-offs** you made

I chose to not have a standalone API, this would mean in the future other clients and devices can not use what we built
in our route handlers. There is the option to extract the API layer later on and have it serve other devices.