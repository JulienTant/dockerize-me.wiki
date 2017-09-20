Since DockerizeMe 2.0, you can install [Blackfire](https://blackfire.io) using the `--with-docker` option while executing `dockerize-me`.

It will add a new container, named blackfire, which acts as the blackfire agent, and installs the PHP Probe in the app container.

All you need to do is fill up the blackfire server keys in the `docker-compose.yml` file. You will find those here : https://blackfire.io/account