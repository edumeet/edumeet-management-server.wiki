This guide sets up a Keycloak locally for testing the sign-in of a tenant on edumeet-management-server.

If you use the full Docker deployment ([edumeet-docker](https://github.com/edumeet/edumeet-docker)), it already includes a Keycloak at `https://<main-domain>/kc/`; see its [authentication guide](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md). The steps for realm, client and user below are the same there; only the addresses differ.

The bundled or local Keycloak is for tests only. Don't use it as the identity provider for production accounts.

The steps were last checked with Keycloak 26.8.2. The screenshots are from an older Keycloak version, so labels may differ slightly.

***

## 1. Start Keycloak

Create a self-signed certificate for `localhost`:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj '/CN=localhost' \
  -addext 'subjectAltName=DNS:localhost' -keyout kc-key.pem -out kc-cert.pem
chmod 644 kc-key.pem   # Keycloak in the container runs as another user and has to read the key
```

Start Keycloak:

```bash
docker run -d --name keycloak -p 127.0.0.1:8443:8443 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  -e KC_HTTPS_CERTIFICATE_FILE=/opt/keycloak/conf/kc-cert.pem \
  -e KC_HTTPS_CERTIFICATE_KEY_FILE=/opt/keycloak/conf/kc-key.pem \
  -e JAVA_OPTS_APPEND=-XX:-UseBASE64Intrinsics \
  -v "$PWD/kc-cert.pem:/opt/keycloak/conf/kc-cert.pem:ro" \
  -v "$PWD/kc-key.pem:/opt/keycloak/conf/kc-key.pem:ro" \
  quay.io/keycloak/keycloak:26.8.2 start-dev
```

- **Only reachable from this computer:** the port is bound to `127.0.0.1`, because the admin password is `admin`.
- **The admin account is temporary:** Keycloak creates it on the first start only. To keep the instance longer than a quick test, create a permanent administrator in the `master` realm and delete the temporary one. Changing the two variables later does not change the account.
- **`-XX:-UseBASE64Intrinsics`** works around a JDK bug in the Keycloak images (CVE-2026-114938), see the [edumeet-docker operations guide](https://github.com/edumeet/edumeet-docker/blob/main/docs/operations.md#backup-and-restore). Leave it in until the Keycloak image has a fixed JDK.

Open `https://localhost:8443/admin/` and sign in as `admin`. The browser warns about the self-signed certificate. Accept it, or better, trust `kc-cert.pem` in the browser: later the management UI reads Keycloak's settings from the browser, and that fails if the browser doesn't trust the certificate.

![Screenshot from 2023-05-31 15-26-35](https://github.com/edumeet/edumeet-management-server/assets/920922/6e8bb72c-ba16-492d-b84a-5e479cb9ddf8)

***

## 2. Create a realm

In the administrator console, create a new realm. You can name it as you like; this example uses `dev`.

![Screenshot from 2023-05-31 15-34-06](https://github.com/edumeet/edumeet-management-server/assets/920922/f8116f75-38c4-485c-b0b6-00919dc80a68)
![Screenshot from 2023-05-31 15-34-26](https://github.com/edumeet/edumeet-management-server/assets/920922/0357482b-6f1d-4965-a1b5-a2cb2bad2319)

Make sure the new realm is selected in the dropdown at the top left.

![Screenshot from 2023-05-31 20-33-42](https://github.com/edumeet/edumeet-management-server/assets/920922/74e4de9d-872b-478f-9f31-78d2e8328b1c)

***

## 3. Create a client

Select `Clients` on the left and create a new client of type `OpenID Connect`. You can name the client as you like; this example uses `edumeet-dev-client`.

![Screenshot from 2023-05-31 15-35-22](https://github.com/edumeet/edumeet-management-server/assets/920922/9923a9c0-d61d-4b04-8988-a1ff3b5594fc)
![Screenshot from 2023-05-31 15-35-41](https://github.com/edumeet/edumeet-management-server/assets/920922/97e889e0-541c-4d56-a3d0-d91dbc3d916b)

Under `Capability config`:

- turn on `Client authentication`;
- under `Authentication flow`, select only `Standard flow`.

Under `Login settings`:

- **`Valid redirect URIs`:** enter the management server's callback, exactly and without `*`. Every tenant signs in through this one address.
  - A management server started locally on the default host and port: `http://localhost:3030/oauth/tenant/callback`
  - edumeet-docker: `https://<main-domain>/mgmt/oauth/tenant/callback`
  - Behind a reverse proxy, the callback is `<MGMT_URL>/oauth/tenant/callback`, where `MGMT_URL` is the environment variable of the management server.
- **`Web origins`:** the origin of the management server, for example `http://localhost:3030`, not `*`.
- **`Root URL`:** leave it empty.

Save the client.

Under the `Credentials` tab you can reveal the `Client secret`. Copy it; the management server needs it.

![Screenshot from 2023-05-31 15-36-39](https://github.com/edumeet/edumeet-management-server/assets/920922/5e7406d2-3b23-48a3-a633-159833549e62)

**Client scopes:** you don't need to create a client scope named `openid`, as earlier versions of this guide said. Keycloak handles the `openid` scope itself. The management server asks for `openid profile email`, and the `profile` and `email` scopes are assigned to a new client by default.

***

## 4. Create a test user

Select `Users` on the left and click `Create new user`.

![Screenshot from 2023-05-31 15-37-44](https://github.com/edumeet/edumeet-management-server/assets/920922/2fa9cfe1-f4e5-4f57-badb-33da79ded41c)

Give the user a user name and an e-mail address, and turn on `Email verified`. The management server refuses a sign-in without an e-mail address. It uses the address for access rules and for linking to an existing account only when the provider marks it verified.

![Screenshot from 2023-05-31 15-38-14](https://github.com/edumeet/edumeet-management-server/assets/920922/ab33e91c-9e20-4e16-bed3-859554d70584)

Under the `Credentials` tab, set a password for the user. Turn `Temporary` off, or Keycloak asks for a new password at the first sign-in.

![Screenshot from 2023-05-31 15-38-38](https://github.com/edumeet/edumeet-management-server/assets/920922/6370c9bd-44dd-439b-adae-fe3bd081d5ca)

***

## 5. Connect the management server

**Use your own signing key.** The key pair in the repository's `config/default.json` is public, so the management server refuses to start with it. Create a key pair, and write the private key and the allowed host (see below) into `config/local.json`, which overrides `default.json`:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out config/mgmt-priv.pem
openssl pkey -in config/mgmt-priv.pem -pubout -out config/mgmt-pub.pem
jq -n --rawfile key config/mgmt-priv.pem \
  '{authentication: {secret: $key}, oauthPrivateHosts: ["localhost"]}' > config/local.json
```

Git ignores these files under `config/`; keep them private. A room server that works with this management server needs the public key in its `managementService.jwtPublicKeys` (`jq -Rs . config/mgmt-pub.pem` prints it as a JSON string). edumeet-docker's `utils/run-me-first.sh` creates the key pair for you.

**Trust the certificate.** The management server verifies the TLS certificate of the identity provider. Start it with the certificate of your local Keycloak:

```bash
NODE_EXTRA_CA_CERTS=/path/to/kc-cert.pem yarn dev
```

Don't switch verification off with `NODE_TLS_REJECT_UNAUTHORIZED=0`. In edumeet-docker, put the certificate in `certs/extra-ca/`; see its [certificate guide](https://github.com/edumeet/edumeet-docker/blob/main/docs/certificates.md).

**Allow the local host.** The management server refuses identity-provider addresses on private or local networks, `localhost` included, and accepts `http://` only for allowed hosts. For a local Keycloak, its host name, as it appears in the URLs, has to be in `oauthPrivateHosts`; the `config/local.json` above already lists `localhost`. Only list hosts you trust.

**Configure the tenant.** The management UI is part of [edumeet-client](https://github.com/edumeet/edumeet-client), at `/mgmt-admin`. Only a super admin can set the addresses of a tenant's identity provider.

1. Open `Tenants`, select the tenant, and under `Tenant Authentication` click `Add item`.
2. Enter the `Well-known URL` and click `Update parameters from URL`. This fills in the endpoint fields. For this example the URL is `https://localhost:8443/realms/dev/.well-known/openid-configuration`.
3. Enter the client ID as `Client ID` and the client secret as `Client Secret`.
4. Leave `redirect_url` empty; the management server then uses its default callback (see step 3).
5. `name_parameter` is optional: a field of the user's profile to show as their name, for example `preferred_username`. Without it, the server uses the profile's `name`, then the e-mail address.

See also the [initial setup in the edumeet-docker authentication guide](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md#initial-setup).

Without the management UI, a super admin can send the same fields to the management server's `tenantOAuths` service (`POST /tenantOAuths`): `tenantId`, `key` (client ID), `secret`, `authorize_url`, `access_url`, `profile_url`, and optionally `scope`, `redirect_uri`, `end_session_endpoint` and `name_parameter`.
