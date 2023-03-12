# Exposing a SurrealDB instance over SSL

Many use SurrealDB directly from their browser via HTTPS (SSL). This is pretty easy using the power of Dokku, but not very straightforward. Here is a guide to get it working for you.

## Pre-requisites

- A working Dokku installation
- Your server must be accessible via SSL (I will be assuming `https://dokku.me`)
- You must have this plugin installed and working

## Instructions

Here is a high level architecture of how this will work:

- A running SurrealDB instance
- An app that acts as a reverse proxy to the running instance
- SSL enabled for the app

The following script is not meant to be run unattended. Understand each line individually before executing it.

```bash
# create the DB instance
dokku surrealdb:create lollipop

# expose the app
dokku surrealdb:expose lollipop 3030 # this can be any free port you want, omitting it will assign a random port

# setup the app that acts as a reverse proxy (taken from https://dokku.com/docs/networking/network/#routing-an-app-to-a-known-ipport-combination)
dokku apps:create lollipop

# add an extra host that maps host.docker.internal to the docker gateway
dokku docker-options:add lollipop deploy "--add-host=host.docker.internal:host-gateway"

# set the SERVICE_HOST to the mapped hostname
dokku config:set lollipop SERVICE_HOST=host.docker.internal

# set the SERVICE_PORT to the port combination for your app
dokku config:set lollipop SERVICE_PORT=3030 # change port here if required

# set the domains desired
dokku domains:set lollipop lollipop.dokku.me # you will have to change the domain here

# deploy the service-proxy image
dokku git:from-image lollipop dokku/service-proxy:latest

# enable SSL for the app
dokku letsencrypt:enable lollipop
```

If all went well, your instance is now accessible via `https://lollipop.dokku.me`.

## Connecting

- Find the user and password using `dokku surrealdb:info lollipop`.
- You can now connect to your instance using the provided root authentication.

