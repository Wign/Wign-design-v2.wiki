# Login via. API
For nu, login-delen i frontend virker ikke lige som ventet. Derfor må man lave en "work-around" for at få det til at stemme.

Frontend kan se om du er logget ind eller ej - men du kan ikke lave API requests, da vi sender ikke API-tokens ud til backend endnu. Det skal implementeres.
API-auth kan tjekkes og alt API-endpoints, der kræver en logget ind kan afprøves ved at først logge ind via. API og få en token man kan gemme og bruge i alle de efterfølgende requests:
Først køres dette i GraphQL Playground:
```graphql
mutation {
  login(input: {
    username: "admin@wign.dk",
    password: "pass"
  }) {
    access_token
    refresh_token
    expires_in
    token_type
  }
}
```

Så får man noget a la
```graphQL
{
  "data": {
    "login": {
      "access_token": "eyJ0e...<osv...>",
      "refresh_token": "def502...<osv...>",
      "expires_in": 31622399,
      "token_type": "Bearer"
    }
  }
}
```

Kopiere `access_token` over til en query eller mutation som ligger bag api-middleware, såsom dette:
```graphQL
mutation ($wordId: ID!) {
  toggleRequest(wordId: $wordId) {
    literal
    id
    requesters_count
    user_requested
  }
}
```
Og i query variables:
```graphQL
{  
  "wordId": "id_her" 
}
```
Og ikke mindst i HTTP Headers:
```graphQL
{
  "Authorization": "Bearer eyJ0...<Hele access_token her>"
}
```
Det skal ske her i Playground eller lignende steder i andre softwares.
<img width="1411" alt="Skærmbillede 2020-01-08 18 09 09" src="https://user-images.githubusercontent.com/6329700/71999866-73305880-3242-11ea-91a2-51867ef1d6a7.png">

Så vil du kunne lave requests og kalds der ellers vil kræve logins. Systemet vil også kunne finde dig ved lighthouse's `$context->user()` eller ved brug af `Auth()::user()`.

God fornøjelse!