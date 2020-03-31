We use a gem called [Mina](https://github.com/mina-deploy/mina) for deploying new versions of our [staging site](www-beta.samfundet.no) or [production site](www.samfundet.no). In our [Makefile](https://github.com/Samfundet/Samfundet/blob/master/Makefile) there are two commands for deploying, namely `make deploy-staging` and `deploy-production` which will do exactly what they say. When executing either of these commands, Mina will use our [deploy script](https://github.com/Samfundet/Samfundet/blob/master/config/deploy.rb) to deploy a new version to the chosen site.

> Under the hood `make deploy-[staging|production]` will execute the command `bundle exec mina deploy:[staging|production]`.

After executing the deploy command, you will be asked for three things:

1. Username of your internal user
2. Name of the _remote_ branch you want to deploy (the default is `master`)
3. Password of your internal user

Then you can let the deploy script do its job. When deploying to the production site the script won't automatically exit, so exit the script with `Ctrl + Z`. Deploying to the staging site will exit as expected.

> We are in the middle of upgrading to a newer version of Mina, and have hit some snags. Therefore the [`upgrade-mina`](https://github.com/Samfundet/Samfundet/tree/upgrade-mina) branch must be used when deploying to the stating site, and any other branch can be used to deploy to the production.