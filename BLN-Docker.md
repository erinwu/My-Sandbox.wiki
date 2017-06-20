* docker-compose ps // get a list of contains or use Kitematic
* docker-compose up -d // get every contains up
* docker-compose logs bln-api // check logs

\

ls dump // to get a list of file name (don’t check it on the finder)
on bon-docker repo: docker-compose restart postgres
npm run db-reset-prod -- public or npm run db-reset-prod -- public 2017-06-20T18:59


# re-create a new db container
* delete postgres:9-alpine
* docker-compose up -d postgres
* npm run acl-build