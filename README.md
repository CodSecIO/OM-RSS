# OM release 1.0.0
<p align="center">
  <a href="https://www.codsec.io/" target="blank"><img src="https://static.wixstatic.com/media/0ca143_528b90949449441b9603e78ef6fcfff1~mv2.png/v1/fill/w_400,h_96,al_c,q_85,usm_0.66_1.00_0.01,enc_avif,quality_auto/codsec-bright-resized.png" width="120" alt="Nest Logo" /></a>
</p>

  <p align="center">Orchestration Manager Server</p>
    <p align="center">
</p>
  <!--[![Backers on Open Collective](https://opencollective.com/nest/backers/badge.svg)](https://opencollective.com/nest#backer)
  [![Sponsors on Open Collective](https://opencollective.com/nest/sponsors/badge.svg)](https://opencollective.com/nest#sponsor)-->

## Description

This repo contains the code to the Orchestration Manager server.

## Environment variables

| Name | Description | Mandatory | Type | Possible Values | Example |
|-----|-----|-----|-----|-----|-----|
| NODE_ENV | Mode of the environment | YES | STRING | development / production | development |
| CORS_ALLOWED_ORIGINS | Allowed origins for CORS | YES | STRING | — | http://localhost:3000 |
| BEARER_TOKEN | Bearer token for API authentication | NO | STRING | — |  |
| PORT | Port where the server will be hosted | YES | NUMBER | — | 3007 |
| ENCRYPTION_PASSWORD | Encryption password used to encrypt information in the DB | YES | STRING | — | 76f8ca6a-ad8c-4acc-acdc-44c99724f64b |
| DB_HOST | Host of the database | YES | STRING | — | localhost |
| DB_PORT | Port of the database | YES | NUMBER | — | 5432 |
| DB_USER | Database user | YES | STRING | — | postgres |
| DB_PASS | Database password | YES | STRING | — | postgres |
| DB_NAME | Database name | YES | STRING | — | myapp |
| SAML_SECRET | SAML secret | YES | STRING | - | supersecretkey |
| APP_HOST | App host link | YES | STRING | - | http://127.0.0.1:3007 |
| SAML_ENTRYPOINT | SAML entrypoint | YES | STRING | - | https://idp.example.com/saml |
| SAML_CERT | Certificate x509 | YES | STRING | - | MIIC... (IdP certificate) |
| SAML_EXPIRATION | SAML session expiration in hours | NO | NUMBER | — | 1 |
| SAML_AUTHN_CONTEXT | SAML authentication context class | NO | STRING | — |  |
| CLIENT_ID | Client identifier; must match a `@TenantHooks` id in `src/hooks/clients/client-*.hooks.ts` | YES | STRING | - | ACME|
| INGESTION_TYPE | Ingestion type used for logtype onboarding | YES | STRING | CRIBL / BINDPLANE | CRIBL |
| BINDPLANE_ENV | BindPlane environment label applied to agent configurations | YES | STRING | stg / prd | stg |
| ONBOARDING_LVL1 | Name of Level 1 | YES | STRING | — |  |
| ONBOARDING_LVL2 | Name of Level 2 | YES | STRING | — |  |
| ONBOARDING_LVL3 | Name of Level 3 | YES | STRING | — |  |
| ONBOARDING_LVL4 | Name of Level 4 | YES | STRING | — |  |
| ONBOARDING_LVL | Level allowed to onboard logtypes | YES | NUMBER | 1 / 2 / 3 / 4 |  |
| ORGANIZATION_UNIT_ONBOARDING_ENABLED | Allow organization unit onboarding | YES | BOOLEAN | true/false |  |
| PLACEHOLDERS | Contains placeholders for certain parts of FQID | YES | OBJECT | `{"4Digit": <value>, "8Digit": <value>}` |  |
| SIEM_LABELS | Contains SIEM labels for rule creation and search | YES | OBJECT | `{"LVL1": <value>, "LVL2": <value>, "LVL3": <value>, "LVL4": <value>, "LVL3_ID": <value>, "LVL4_ID": <value>}` |  |
| SIEM_PERFIX | Perfix of scopes name | YES | STRING | — |  |
| SOAR_DEFAULT_CASE_NAME | Default case name | YES | STRING | — |  |
| SOAR_DEFAULT_CASE_SYSTEM_NAME | Default case system name | YES | STRING | — |  |
| SOAR_DEFAULT_CASE_PRODUCT_NAME | Default case product name | YES | STRING | — |  |
| SOAR_DEFAULT_CASE_RULE_GENERATOR | Default case rule generator name | YES | STRING | — |  |
| SOAR_ONBOARDING_CASE_NAME | Onboarding case name | YES | STRING | — |  |
| SOAR_GROUPS_PREFIX_NAME | Soar groups perfix name | YES | STRING | — |  |
| SOAR_GROUPS_DEFAULT_GROUP | Soar groups default group | YES | STRING | — |  |
| SOAR_RETENTION_DURATION_MONTHS | Months a new SOAR environment keeps its data (default 3) | NO | NUMBER | whole number ≥ 1 | 6 |
| BUCKET_TYPE | Cloud storage provider for log files | YES | STRING | S3 / GS | S3 |
| AWS_PROFILE | AWS SSO profile name | if BUCKET_TYPE=S3 | STRING | — | my-sso-profile |
| AWS_REGION | AWS region | if BUCKET_TYPE=S3 | STRING | — | us-east-1 |
| AWS_S3_BUCKET_NAME | S3 bucket name | if BUCKET_TYPE=S3 | STRING | — | orchestration-manager-logs |
| AWS_S3_LOG_FOLDER_NAME | Folder path inside the S3 bucket | if BUCKET_TYPE=S3 | STRING | — | logs |
| GCS_BUCKET_NAME | GCS bucket name | if BUCKET_TYPE=GS | STRING | — | orchestration-manager-logs |
| GCS_LOG_FOLDER_NAME | Folder path inside the GCS bucket | if BUCKET_TYPE=GS | STRING | — | logs |


## Project setup

Start by creating an env file, based on the .env.example

For environments diferent then DEV, we should use a configuration file for that specific client, with all env vars that not contain an example on the table.

```bash
$ docker-compose up -d

$ npm install

$ npm run build

$ npm run migration:run

$ aws configure sso

$ aws sso login \-\-profile name-of-profile

$ export AWS_PROFILE="name-of-profile"

$ gcloud auth application-default login

$ gcloud config set auth/impersonate_service_account \<sa_email\>

```

## Compile and run the project

```bash
# development
$ npm run start:dev

# production mode
$ npm run start:prod
```

<!-- ## Run tests

```bash
# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
``` -->
# Orchestration Manager Portal

## Installing FE

### Step 1 — Clone the repository and install dependencies

```bash
git clone <repo-url>
cd orchestration-manager-portal
npm install
```

### Step 2 — Create the environment file

```bash
cp example.env .env
```

Open `.env` and fill in the required values. Refer to the [Front-end Environment Variables](#front-end-environment-variables) section for the full list.

---

## Running FE

### Development mode (live reload)

```bash
npm run dev
```

Default port: `3000`. To use a specific port:

```bash
npx next dev -p 3001
```

### Production mode

```bash
npm run build
npm start
```

Default port: `3000`. To use a specific port:

```bash
npm run build
npx next start -p 3001
```

Open [http://localhost:3000](http://localhost:3000) (default port: `3000`) in your browser to see the result.

---

## Front-end Environment Variables

| Variable            | Example                 | Description                           | Required |
| ------------------- | ----------------------- | ------------------------------------- | -------- |
| `SERVER_HOST`       | `http://localhost:3000` | Base URL for server-side API requests | Yes      |
| `DASHBOARD_ENABLED` | `false`                 | Enable/Disable dashboard page         | NO       |
