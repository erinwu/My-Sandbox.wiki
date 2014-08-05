## New API
- 

### error on npm install (304 error)
- npm cache clean
- {delete node_modules}
- npm install

## New DB

### restart server
- docker run -d -p 5432:5432 bln-api-db

### setup server
- get id_rsa from coursepark (vi ~/.ssh/id_rsa, copy the content to sublime first)
- run docker
- mkdir -p ~/.ssh
- vi ~/.ssh/id_rsa  (enter 's' first to start Edit mode)
- chmod 600 ~/.ssh/id_rsa  (ls -la ~/.ssh)
- git clone git@bitbucket.org:coursepark/bln-api-db.git
- cd bln-api-db
- docker build -t bln-api-db .
- docker run -d -p 5432:5432 bln-api-db
