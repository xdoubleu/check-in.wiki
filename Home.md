Old readme, a better wiki will be made later

Add UML diagrams

# Check-In

## How to run ?

1. `docker-compose up -d` for running the database
2. `yarn start` or `yarn dev` for running the api and web apps
3. Go to `http://localhost:3000` for the web-client and `http://localhost:8000` for the api

## How to deploy ?

### Docker

There are Docker-files present in both apps.

### Commands

1. Building web: `yarn build --filter=web...`
2. Building api: `yarn build --filter=api...`
3. For running both apps: `yarn prod`

## Static testing

1. Linting: `yarn lint` and `yarn lint:fix`
2. Knip: `yarn knip`
3. Duplicates: `yarn jscpd`
4. Formatting: `yarn format`

## Edit schema?

1. Create migrations: `yarn db:migration-create`
2. Rebuild `yarn build --force`
3. Apply migrations as admin in UI

## Run tests

1. Start database in docker: `docker-compose up -d`
2. Setup database: `yarn db:test`
3. Run tests on: `yarn test`

## Deploy (on DigitalOcean)

Mostly as a reference to myself but might be useful for others too.

1. Database with pooling
2. Don't forget env vars (see .env)
3. Web (static site): `yarn export --filter=web...`
4. API (server):
   1. Build: `yarn build --filter=api...`
   2. Run: `yarn prod --filter=api...`
5. 
6. Manually on API: `yarn db:migration-up`

## Artillery load testing
1. Install artillery globally using `yarn -g add artillery`
1. start database `docker-compose up -d`
2. start application (only api is tested but need web for creating locations) `yarn dev`
3. create new locations using web
4. put the username and passwords for these new locations in the users.csv file of the api/artillery folder
5. in checkin.yml change arrivalCount to match amount of locations that you want to test
6. run load tests `yarn artillery run apps/api/artillery/checkin.yml`

