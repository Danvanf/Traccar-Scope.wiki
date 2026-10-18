# Traccar React API

Traccar React uses two services: **Traccar** receives tracker data and stores the original positions; the **Traccar React API** provides application accounts, vehicle settings, telemetry profiles, reports, and other application features.

## Application connection

Administrators manage the application connection under **Settings → General**. The **Traccar React API base URL** normally uses `/traccar-react-api`. This browser route forwards requests to the application backend, which normally listens internally on port 5124.

Regular users sign in with their Traccar React application account. The administrator configures the separate connection to Traccar.

![API connection fields without account details](https://raw.githubusercontent.com/wiki/Danvanf/Traccar-React/images/16-general-redacted.jpg)

## Names used in installations

| Component | Name |
| --- | --- |
| Backend service/container | `traccar-react-api` |
| Application PostgreSQL database | `traccar_react_api` |
| .NET project | `backend/TraccarReact.Api/TraccarReact.Api.csproj` |
| Published assembly | `traccar_react_api.dll` |
| Configuration section | `TraccarReactApi` |
| Browser API prefix | `/traccar-react-api` |

The former backend name was VehicleApp. Existing saved application URLs are migrated when loaded. An existing PostgreSQL database must be renamed separately during an upgrade; changing a container name does not rename its database. Administrators should follow the API naming migration and Docker deployment documents supplied with their checkout of the [application repository](https://github.com/Danvanf/Traccar-React).

Fresh combined deployments initialize the application database and required core tables automatically before starting the API. Existing database volumes retain their data and do not rerun PostgreSQL's first-install scripts.

## Server configuration and Settings

The API environment needs its PostgreSQL connection and a persistent shared credential encryption key ring. A new installation also needs first-administrator bootstrap credentials; remove those after creating the administrator. The combined installer supplies this setup.

Configure Traccar application credentials in **Settings → General**, email provider accounts in **Email Alerts**, SMS provider accounts in **SMS Test**, and Bouncie authorization in its connection view. Saved provider accounts are the only source of delivery credentials and webhook secrets. Saving changes applies without an API restart. Requests using the installation default cannot send until an administrator selects a default account.

Provider credential environment variables, legacy imports, account-less webhook routes, and the standalone Bouncie encryption key are no longer supported. Existing accounts encrypted with the shared key ring continue to work. Reconnect Bouncie if its credentials still use the old standalone format.

Hosting, the API's internal Traccar upstream address, optional read-only developer diagnostics credentials, delivery caps, and development access remain server configuration because they are not application preferences. See [API environment configuration](https://github.com/Danvanf/Traccar-React/blob/master/docs/API_ENVIRONMENT_CONFIGURATION.md) for supported names, defaults, and the reason each remains outside Settings. Both environment samples in the repository follow that list.

## Troubleshooting

After upgrading, sign in again and check that the application API connection succeeds. If it fails, ask the administrator to check the API service, reverse-proxy route, and database connection. See [Troubleshooting](Troubleshooting) for other connection checks.
