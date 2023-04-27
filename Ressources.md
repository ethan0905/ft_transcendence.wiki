## 🗃️ ressources
#### docker and react live reload
https://medium.com/@chavezharris/live-reload-with-docker-and-react-3d6de03920af
#### postgres install
https://github.com/khezen/compose-postgres
#### install dockerize app with nestjs/postgreSQL and prisma
https://dev.to/mnzs/database-with-prisma-orm-docker-and-postgres-nestjs-with-passport-02-180l

#### nestjs api
https://www.youtube.com/watch?v=GHTA143_b-s&ab_channel=freeCodeCamp.org  
https://github.com/vladwulf/nestjs-api-tutorial  

#### Troubles dockerizing your app on Mac m1 chips?
https://pythonspeed.com/articles/docker-build-problems-mac/

#### Error forum
https://stackoverflow.com/questions/71251937/error-p1001-cant-reach-database-server-at-localhost5200  
pb1: un packet propre a l'architecture macos arm64 encore dans mon package.json (qui empechait mon backend de se lancer)  
pb2: le port 5432 qui etait pas accessible depuis mon back (il fallait remplacer localhost par ma db_name, et le port 5434 par le port 5432)  

#### install prisma studio inside docker-compose
https://hub.docker.com/r/timothyjmiller/prisma-studio  
npm i -D @prisma/cli@dev  
go inside container, copy the schema.prisma config in /schema.prisma.  
run `docker cp backend/prisma/schema.prisma backend_prisma:/schema.prisma`  
run `docker exec backend_prisma npx prisma migrate dev`  
go on the `localhost:5555` and it should be good  

#### how to switch from yarn package manager to npm?
https://stackoverflow.com/questions/51239726/react-native-switch-from-yarn-to-npm  

#### qr-code
to understand the logic:  
https://dev.to/hahnmatthieu/2fa-with-nestjs-passeport-using-google-authenticator-1l32  
then could not display the qr code on my page because of len overflow (too much data stored). So i managed to open a new window to show it.  
https://ourcodeworld.com/articles/read/682/what-does-the-not-allowed-to-navigate-top-frame-to-data-url-javascript-exception-means-in-google-chrome  
input field for the code:  
https://www.npmjs.com/package/react-auth-code-input?activeTab=readme  