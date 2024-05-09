For a local setup, please create a .env.local file and add following contents to it:

```config
ZITADEL_CLIENT_ID=245811430975175510@mumbleweb
API_URL=https://mumble-api-prod-4cxdci3drq-oa.a.run.app/
DEFAULT_PAGE_SIZE=10
DEFAULT_OFFSET=10
```

For testing the application locally, please use this configuration in a dedicated `.env.test` file:

```config
ZITADEL_CLIENT_ID=245811430975175510@mumbleweb
API_URL=https://mumble-api-prod-4cxdci3drq-oa.a.run.app/
DEFAULT_PAGE_SIZE=10
DEFAULT_OFFSET=10
TEST_USER_NAME=CladaTestUser
TEST_USER_PASSWORD=init4Test!
```