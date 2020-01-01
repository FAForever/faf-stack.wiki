1. Install [docker](https://www.docker.com), [docker-compose](https://docs.docker.com/compose/install) and [git](https://git-scm.com) on your machine (Windows users also need to install and us the git bash).
1. Clone the faf-stack repository with `git clone https://github.com/FAForever/faf-stack` into your working directory.
1. Navigate to faf-stack folder `cd faf-stack`
1. Copy config.template to config `cp -R config.template config`
1. Copy .env.template to .env `cp .env.template .env`
1. Initialize the database (you will need it in **most** cases anyway) `scripts\init-db.sh`
1. Start other services that you need or want, e.g. `docker-compose up -d faf-java-api`