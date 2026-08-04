# eudiw-verifier-demo / Digdir demo brukarstad

> [!NOTE]
> This application is part of the National Sandbox for Digital Wallet.
> See https://docs.digdir.no/docs/lommebok/lommebok_om.html for more information.


Digdir demo brukarstad for verification of verifiable credentials for the digital wallet. This application is built to explore the [OpenID for Verifiable Presentations](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) specification, but it is not a complete implementation of the full specification.

## Requirements

* Java 25
* Redis

> [!WARNING]
> Access to Digitaliseringsdirektoratet infrastructure is required to run the application.

## Running the application locally

## Secrets
Clone https://github.com/eudi-wallet-no/eudiw-developer-secrets and follow the instructions in the README.

## Running the application
### Maven (dev profile)

The local hosts file should include:
```
127.0.0.1 abr.vc.local redis eudiw-verifier
```

Start the required dependencies by running Docker Compose.
```
docker-compose up --scale eudiw-verifier=0 -d
```

The application can be started with Maven:
```
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
Or, if you are using IntelliJ (with `dev` profile).

The application will run on https://abr.vc.local:8080/ with the `dev` profile.

### Docker (docker profile)
This setup is currently not fully working for local development...

The application and requirements can be started with Docker compose:
```
docker compose up --build
```

The application will run on https://abr.vc.local:8082 with the `docker` profile.
