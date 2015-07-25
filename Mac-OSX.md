needed to create a dynamic link to pg_config to expose it to bundle:

> sudo ln -s /Library/PostgreSQL/9.4/bin/pg_config /usr/bin/pg_config

Now the following will work:

> bundle install --path vendor/bundle