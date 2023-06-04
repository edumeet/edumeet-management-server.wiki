This is a guide to setup keycloak locally for testing with the edumeet-management-server.

Start a keycloak docker container
```
docker run --name keycloak -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin -e KC_HTTPS_CERTIFICATE_FILE=/opt/keycloak/conf/edumeet-demo-cert.pem -e KC_HTTPS_CERTIFICATE_KEY_FILE=/opt/keycloak/conf/edumeet-demo-key.pem -v $PWD/edumeet-demo-cert.pem:/opt/keycloak/conf/edumeet-demo-cert.pem -v $PWD/edumeet-demo-key.pem:/opt/keycloak/conf/edumeet-demo-key.pem -p 8443:8443 quay.io/keycloak/keycloak:latest start-dev
```

***

You can change the certificate/key to whichever you want, self-signed is ok for testing. Whenever this container is up and running, you can go to `https://localhost:8443` and you should be presented with a login screen. Username: `admin` Password: `admin`

![Screenshot from 2023-05-31 15-26-35](https://github.com/edumeet/edumeet-management-server/assets/920922/6e8bb72c-ba16-492d-b84a-5e479cb9ddf8)

***

When you get into the administrator console, make a new realm, and call it whatever you like, in this example we call it `dev`.

![Screenshot from 2023-05-31 15-34-06](https://github.com/edumeet/edumeet-management-server/assets/920922/f8116f75-38c4-485c-b0b6-00919dc80a68)
![Screenshot from 2023-05-31 15-34-26](https://github.com/edumeet/edumeet-management-server/assets/920922/0357482b-6f1d-4965-a1b5-a2cb2bad2319)

***

Make sure you have selected the new realm in the dropdown in the top left.

![Screenshot from 2023-05-31 20-33-42](https://github.com/edumeet/edumeet-management-server/assets/920922/74e4de9d-872b-478f-9f31-78d2e8328b1c)

Select `client scopes` on the left and create a new client scope.

![Screenshot from 2023-05-31 15-34-52](https://github.com/edumeet/edumeet-management-server/assets/920922/db477469-3f9b-49bb-8f87-b4ef19d1363f)

Make sure the name of the new scope is `openid`.

![Screenshot from 2023-05-31 15-35-13](https://github.com/edumeet/edumeet-management-server/assets/920922/5c114310-ce56-4495-9773-3a21d92175f4)

***

Select `clients` on the left and create a new client.

![Screenshot from 2023-05-31 15-35-22](https://github.com/edumeet/edumeet-management-server/assets/920922/9923a9c0-d61d-4b04-8988-a1ff3b5594fc)

You may choose the name of the client, in this example we chose `edumeet-dev-client`.

![Screenshot from 2023-05-31 15-35-41](https://github.com/edumeet/edumeet-management-server/assets/920922/97e889e0-541c-4d56-a3d0-d91dbc3d916b)

Make sure `Client authentication` is checked, and the rest of the options should be correct by default.

![Screenshot from 2023-05-31 15-35-49](https://github.com/edumeet/edumeet-management-server/assets/920922/1db00108-241d-49c2-8005-8ae0b69a884e)

Set the `Root URL` to the same as the keycloak instance, in this example `https://localhost:8443`. Set the `Valid redirect URIs` and `Web origins` to the URL of your edumeet-management-server, in this example `http://localhost:3030/*`. Save the client.

![Screenshot from 2023-05-31 15-36-25](https://github.com/edumeet/edumeet-management-server/assets/920922/5967339c-3c61-4e53-a4f1-6159e7e09c37)

***

Under the `Credentials` tab you can unveil the `Client secret`. Copy it as we need it in the edumeet-management-server.

![Screenshot from 2023-05-31 15-36-39](https://github.com/edumeet/edumeet-management-server/assets/920922/5e7406d2-3b23-48a3-a633-159833549e62)

***

Under `Client scopes`, make sure `openid` is in the list, and set to `Default`. If it isn't, click `Add client scope` at the top to add it.

![Screenshot from 2023-05-31 15-37-20](https://github.com/edumeet/edumeet-management-server/assets/920922/bede52d9-e3e1-4899-a7d5-0e9d27d52995)

***

Now go to `Users` on the left and click `Create new user`.

![Screenshot from 2023-05-31 15-37-44](https://github.com/edumeet/edumeet-management-server/assets/920922/2fa9cfe1-f4e5-4f57-badb-33da79ded41c)

Set the various options for the user as you see fit, this is the user that will be used to log into edumeet-management-server.

![Screenshot from 2023-05-31 15-38-14](https://github.com/edumeet/edumeet-management-server/assets/920922/ab33e91c-9e20-4e16-bed3-859554d70584)

Under the `Credentials` tab, you may set a password for the user.

![Screenshot from 2023-05-31 15-38-38](https://github.com/edumeet/edumeet-management-server/assets/920922/6370c9bd-44dd-439b-adae-fe3bd081d5ca)

***

Your keycloak instance should now be ready for use. If you used a self-signed certificate in keycloak, make sure you start the edumeet-management-server with `NODE_TLS_REJECT_UNAUTHORIZED=0`.

***

To configure this instance as the authentication for one of your tenants on edumeet-management-server, you will need to do a `POST` to the `tenantOAuths` endpoint to add it.

![Screenshot from 2023-05-31 15-41-39](https://github.com/edumeet/edumeet-management-server/assets/920922/f6a8ff86-b8ca-43e8-9ee4-62a6c1650e78)
