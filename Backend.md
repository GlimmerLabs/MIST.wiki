# Technologies Used
- Docker
### Node
(for the exhaustive list of packages please refer to [package.json](../blob/main/backend/package.json))
- [Express](https://github.com/expressjs/express) - Node.js framework
    - [Express Session](https://github.com/expressjs/session) - handles cookie
- [PostgreSQL](https://github.com/brianc/node-postgres) - Database (SQL)
- [Passport](https://github.com/jaredhanson/passport) - Authentication
- [Cors](https://github.com/expressjs/cors) - Cross origin resource sharing
- [bcrypt](https://github.com/pyca/bcrypt) - password hashing
- [cookie](https://github.com/expressjs/cookie-parser) - populate req.cookies
- [nodemailer](https://github.com/nodemailer/nodemailer) - send email verification emails
- [check-password-strength](https://github.com/deanilvincent/check-password-strength) - check the strength of submitted password
- [unique-names-generator](https://github.com/andreasonny83/unique-names-generator) - generate name for demo users
- [generate-password](https://github.com/brendanashworth/generate-password) - generate password for demo users
- [nodemon](https://github.com/remy/nodemon0) (dev) - file watcher daemon
- [concurrently](https://github.com/kimmobrunfeldt/concurrently) (dev) - run frontend and backend concurrently

# Source

## Docker

Two containers are defined in [docker-compose.yml](../blob/main/backend/docker-compose.yml): MIST-backend and MIST-db. 
- MIST-backend is synced with [src](../blob/main/backend/src), and MIST-db is built with the postgres docker image. The two are connected with an internal docker bridge. 
- Docker is instructed to ignore the node_modules folder, so on the host machine there is no node_modules folder.

## Express

- server.js handles initialization (cors & session). 
- route.js sets up the routes with API.
- The API files serves as a level of abstraction between HTTP requests and DB, although at this point the req object is requested by the DB methods. (A potential next step would be changing the parameter from 'req' to {'user', 'email', ...etc})

## DB
- All the methods contain pure SQL queries without an ORM. Instead of structuring it like a class similar to ORM, we went with exporting all the functions one by one. The schemas of all the data can be found in the setup script inside [scripts](../blob/main/backend/src/db/scripts).

- Some of the files are named with numbers so when Docker initializes the DB the tables are initialized in the correct order. 

- The configuration file to connect to the DB is [dbconfig.js](../blob/main/backend/src/db/dbconfig.js).



