# Authentication

## Sign Up

`POST` request to `/users/sign-up` sending on the body

```
{
  email: "...",
  password: "..."
}
```

## Login

`POST` request to `/auth/sign-in` sending on the body

```
{
  email: "...",
  password: "..."
}
```

The server will respond with the object

```
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjMsImlhdCI6MTY1ODQ1OTE1OCwiZXhwIjoxNjU4NTQ1NTU4fQ.2Ru_Aoc5gfn_HhxDQ111a96Vti1DZogf_rQa_ETXyUg"
}
```

## Logout

`POST` request to `/auth/sign-out` sending a header `Authorization` with the `Bearer TOKEN` format
