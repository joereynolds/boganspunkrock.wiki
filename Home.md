# Running locally

Start the local server
```
cd boganspunkrock/bogans
php bin/console server:start
```

Now visit the url given to you in the console.

# Troubleshooting

## Styles aren't applied correctly

`php bin/console cache:clear --env=prod` and `ctrl+f5`

## Build system isn't working

- Make sure that the correct user and group own the files, in my case this is jenkins.
- If the migrations are a bit borked, you can 'correct' it with `php bin/console doctrine:migrations:version --add -all`

Note that the above command doesn't correct anything. It just marks all migrations as ran.

## Your credentials are incorrect (and other env related problems)
- Make sure that you've supplied the value in parameters.yml.dist so it updates parameters.yml. Don't forget to put valid values in there afterwards. Flush the cache once you have done this.

## The docker container doesn't have the tables it needs

You need to run all the migrations, do this with:

```
php bin/console doctrine:migrations:migrate
```

## Connection refused on docker

Try the above steps of running the migrations.

## Works locally and with debugging on but not otherwise

Clear the cache

```
php bin/console cache:clear --env=prod
```

