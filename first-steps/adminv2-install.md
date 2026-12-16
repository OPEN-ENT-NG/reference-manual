# Admin v2 - Build And Deploy Process

This document presents the admin v2 build and deploy process for developers.

Admin v2 is an Angular 14 application, packaged as a Maven module of entcore. Mac OS X users may face performance issues while building the app with Docker, so we also describe how to build it with the node and maven command line tools.

## Required tools

- Git
- Docker, OR Java 8, Maven, NodeJS and pnpm

## Clone the project

The admin v2 project is located in the `entcore` project, in the `admin` folder.

Clone `entcore` project from github:

```
git clone https://github.com/edificeio/entcore.git
```

## Build the Admin Maven Artefact

To build both frontend and backend files and generate the admin v2 maven artefact, please run this command from the root of entcore:

with Docker:

```
./build.sh -m=admin install
```

without Docker (from the root of entcore):

```
pnpm install && pnpm run update:edifice
pnpm --filter admin-app run build-prod
mvn -pl admin clean install -DskipTests
```

This command will install the maven artefact in your local maven repository.

## Deploy the Artefact in your Springboard

If it's the first time you start your springboard then there's nothing to do :) The springboard will get the admin maven artefact from your local maven repository: the generated `docker-compose.yml` mounts `~/.m2` in the vertx container.

To redeploy admin maven artefact in your local springboard, you just need to delete existing admin mod in the springboard mods folder and restart vertx. Please follow these instructions:

In your local springboard, run:

```
docker compose stop vertx
rm -rf mods/org.entcore~admin~${version}/
docker compose up -d vertx
```

Replace `${version}` with actual entcore version (the `revision` property of entcore's `pom.xml`), example:

```
rm -rf mods/org.entcore~admin~7.0-SNAPSHOT
```

Admin v2 will be available at http://localhost:8090/admin

## Use Frontend Dev Server mode

To optimise your developing time, please use the Angular dev server mode, you will benefit of hot reload after code editing.

NOTE: Before using dev server the first time, you need to build entcore and deploy it to your springboard. See the "Build Admin Maven Artefact" and "Deploy" section above.

To use the dev server, please run this command from the root of entcore:

with Docker:

```
./build.sh ngWatch
```

with Node:

```
cd admin/src/main/ts
pnpm run dev
```

Admin v2 will be available at http://localhost:4200

NOTE: You need to be authenticated before you can use adminv2 app, please go to http://localhost:8090 and authenticate with an ADML/ADMC user. Then you can come back to http://localhost:4200 and use the adminv2 app with dev server mode.
