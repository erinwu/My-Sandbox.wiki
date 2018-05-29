# bln-console
* refresh proxy container - npm run proxy
* get new container for a project: delete container and bln {service} up (e.g. bln web up)

# container related
* docker-compose ps // get a list of containerss or use Kitematic
* docker-compose pull  // get latest image
* docker run --name bln-api-postgres-test -p 5434:5432 -e POSTGRES_USER=blnapi -e POSTGRES_DB=blnapi -e POSTGRES_PASSWORD=blnapi -d bluedrop360/postgres-ephemeral:9.5-postgis
* docker-compose up -d // get every containers up
* docker-compose logs bln-api // check logs
* docker-compose stop postgres; docker-compose rm -vf postgres // to remove a particular container (when we are changing versions of postgres (that shouldn't happen often) or if you think the database is corrupted in some way)

# get latest Production DB to local
* ls dump // to get a list of file name (don’t copy the file name using Finder because it changes : to /)
* on bln-docker repo: docker-compose restart postgres // stop all connections
* npm run db-reset-prod -- public or npm run db-reset-prod -- public 2017-06-20T18:59

# re-create a new db container
* docker rm -f <container-name> -- docker rm -f blndocker_postgres_1 or docker rm -f bln-api-postgres-test
* docker-compose up -d postgres
* npm run acl-build

# clean up docker
* docker-compose up -d -- everything is up
* docker rm $(docker ps -aq) -- command that removes everything, but the command fails (doesn't remove) for things that are currently running
* docker rmi $(docker images -q)
* docker volume prune -f

# clean docker volume
* https://github.com/chadoe/docker-cleanup-volumes

# removing dangling volumes only
* docker volume rm $(docker volume ls -qf dangling=true)    // remove unused volume
* docker-compose down
* docker-compose up -d postgres

# Error on docker-compose up -d
* lsof -i -P -n | grep 3032  // if the port is being used
* kill -9 63913

# when local not connecting to docker
* › ./scripts/local-setup.bash

# create a new docker container for a new project
* in bln-notification directory - docker build -t bluedrop360/bln-notification . to build an image on local
* (docker run and docker-compose up will look locally for images with the tag bluedrop360/bln-notification or bluedrop360/bln-notification:latest and then if not found will pull from the docker hub repo)
* docker-compose up -d bln-notification in the bln-docker directory
* bln-notification container should appear on your docker list

# Links
* add new env (besides adding to all environments): https://bitbucket.org/coursepark/bln-docker/pull-requests/51
* database change: https://bitbucket.org/coursepark/bln-console/pull-requests/83