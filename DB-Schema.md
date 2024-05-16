// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

```dbml
Table orgs {
  id uuid [primary key]
  name string
  created_at timestamp
  updated_at timestamp
}

Table users {
  id uuid [primary key]
  first_name string
  last_name string
  email string
  created_at timestamp
  updated_at timestamp
}

Table api_keys {
  id uuid [primary key]
  user_id uuid
  name text
  blake3_hash text
  created_at timestamp
  updated_at timestamp
}
Ref: api_keys.user_id > users.id

Table org_users {
  id uuid [primary key]
  org_id uuid 
  user_id uuid
}
Ref: org_users.user_id > users.id
Ref: org_users.org_id > orgs.id

Enum perms {
  subscription
}

Table org_users_perms {
  perm perms
  has bool
  org_user_id uuid
}
Ref: org_users_perms.org_user_id > org_users.id

Table plans {
  id uuid [primary key]
  stripe_id text unique
  num_users int
  num_deals int
  price_per_month int
  created_at timestamp
  updated_at timestamp
}

Table subscriptions {
  id uuid [primary key]
  stripe_id text unique
  org_id uuid
  plan_id uuid
  stripe_plan_id text
  next_billing_date timestamp
  start_date timestamp
  end_date timestamp [default: null]
}
Ref: subscriptions.org_id - orgs.id
Ref: subscriptions.plan_id > plans.id
Ref: subscriptions.stripe_plan_id > plans.stripe_id
```