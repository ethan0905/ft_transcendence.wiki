To dockerize your full web app, you should have this services working solo first, and being able to interact with them:
1. Client
2. Server
3. Database

## How to dockerize your web app?
1. There is several approach for your app infrastructure. But the basic one would be:
```
Container1: Frontend ReactJS <---> Container2: Backend NestJS <--- PrismaORM ---> Container3: Database PostgreSQL
```
2. Dockerize your `backend` solo, and ensure that the connection with the database is working. You gonna need to write one `Dockerfile` that gonna get the image of `PostgreSQL` waiting for it to start, build the Server, and then start it. If you succeed sending request using `Postman` or `Insomnia`, you are good. You can also try to go inside the backend container, and run `npx prisma studio` to access the database table (if you are using `Prisma ORM`). If this works, you are also good.  
3. Add one `Dockerfile` for your `frontend` service, and ensure that the front is build after the `backend` has been properly built + you automatically start it. You should be able to go to your `localhost` and see your front displayed properly.
4. Try sending a `axios request` to your back, and get a `response` on your front. If this succeed, congrats, you have properly dockerized your app!

## Documentation
dockerize your backend using NestJS/PostgreSQL/Prisma: https://dev.to/mnzs/database-with-prisma-orm-docker-and-postgres-nestjs-with-passport-02-180l