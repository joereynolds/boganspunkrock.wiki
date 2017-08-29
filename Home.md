# Troubleshooting

## Styles aren't applied correctly

`php bin/console cache:clear --env=prod` and `ctrl+f5`

## Build system isn't working

- Make sure that the correct user and group own the files, in my case this is jenkins.
- If the migrations are a bit borked, you can 'correct' it with `php bin/console doctrine:migrations:version --add -all`

Note that the above command doesn't correct anything. It just marks all migrations as ran.