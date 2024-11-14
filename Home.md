Welcome to the Medos_museum_db wiki!
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;

Table follows {
  following_user_id integer
  followed_user_id integer
  created_at timestamp 
}

Table users {
  id integer [primary key]
  username varchar
  role varchar
  created_at timestamp
}
```

