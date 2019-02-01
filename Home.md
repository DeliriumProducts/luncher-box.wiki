# Welcome to the luncher-box wiki!
:poultry_leg: Cheap to setup web application for making orders without having to wait for waiters.

This is the documentation for the rewrite of luncher-box. The older and unfinished version can be checked out at the [old](https://github.com/DeliriumProducts/luncher-box/tree/old) branch

## Requirements

* [node.js](http://nodejs.org) - the recommended version is LTS
* [yarn](https://yarnpkg.com) or npm - npm comes preinstalled with node.js, but we prefer using yarn
* [MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.com/) - we use MariaDB, but as it's a drop-in replacement for MySQL, it should work too
* [Redis](http://redis.io)
* [Docker](https://www.docker.com/) - ~~or you could use the Dockerfile image that we provide~~ (will soon be implemented)

## Getting started

1. Clone and change into the repository
2. Start your **MySQL** / **MariaDB** and services - for Arch Linux or other systemd based distros, you'd use `systemctl`:

```sh
sudo systemctl start mysqld
sudo systemctl start redis
```

3. Create a database using the **MySQL** / **MariaDB** CLI
```sh
mysql -u root -p
```
```sql
CREATE DATABASE luncherbox-dev CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI;
CREATE DATABASE luncherbox-test CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI;
CREATE DATABASE luncherbox-prod CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI;
```

3. Install all the dependencies using your package manager of choice (**yarn** or **npm**)

```sh
yarn # for yarn
npm install # for npm
```

4. Fill in the .env variables in the **backend** and **frontend** directories

- Backend .env variables
```bash
# Used as secret for hashing sessions
SESSION_SECRET=example-secret
# The name of the database
DB_NAME=luncherbox
# The location of the database
DB_HOST=localhost
# Default port for MySQL / MariaDB
DB_PORT=3306
# User for database connection
DB_USER=joe
# Password for database connection
DB_PASS=123456 
# The location of redis
REDIS_HOST=127.0.0.1
# Default port for Redis
REDIS_PORT=6379
# Verification email
OWNER_EMAIL=dumb@me.com
# Verification email password
OWNER_PASS=123456 
# Verifications will be sent to this email
VERIFIER_EMAIL=owner@foo.com
# Location of the frontend
FRONTEND_URL=http://localhost:3000
```

- Frontend .env variables
```sh
# Location of the backend
BACKEND_URL=http://localhost:8000
```

5. Start the backend and frontend servers on seperate terminals using your package manager of choice (**yarn** or **npm**)

- Backend
```sh
cd backend
yarn dev # for development
yarn prod # for production

npm run dev # for development
npm run prod # for production
```

- Frontend
```sh
cd frontend
yarn dev # for development
yarn build # pre-production command
yarn start # for production

npm run dev # for development
npm run build # pre-production command
npm run start # for production
```

6. The backend will be running at [localhost:8000](http://localhost:8000) and the frontend at [localhost:3000](http://localhost:3000)