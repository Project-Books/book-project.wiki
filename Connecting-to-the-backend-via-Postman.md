With the HTTP verb set as `POST`, connect to `localhost:8080/login`. In the body of the request, have the following raw JSON:

```json
{
    "username": "user@user.user",
    "password": "password"
}
```

![image](https://user-images.githubusercontent.com/11173328/110239208-bb7a0200-7f3d-11eb-8f5e-17a69903e037.png)

You'll get back a header that contains a JWT token. For any requests that require authentication (currently all apart from logging in, logging out and registering), you will need to pass this token in so that the server knows it can trust you as it has already authenticated you.