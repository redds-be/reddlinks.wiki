## Setting up the environment

Reddlinks is configured through environment variables, check `.env.example` to see an example, if you are using docker, please check `docker/.env.example`. Reddlinks looks up for a `.env` file in its working directory, if there is none, it will take the variables from the current environment, here is a basic description of the needed variables.

### Mendatory Variables

```sh
REDDLINKS_INSTANCE_URL=<http/https>://<sub.domain.tld>:<port>
```

Public FQDN of the instance, protocol is mandatory.

```sh
REDDLINKS_DB_TYPE=<db type>
```

Type/Name of the database engine, can only be `postgres` or `sqlite`

```sh
REDDLINKS_DB_USERNAME=<username>
```

Postgres only, this is the username of the user that has read/write permissions on the database.

```sh
REDDLINKS_DB_PASSWORD=<password>
```

Postgres only, this the password of the user that has read/write permissions on the database. 

```sh
REDDLINKS_DB_HOST=<host>
```

Postgres only, this the host on which postgres is running on.

```sh
REDDLINKS_DB_PORT=<port>
```

Postgres only, this the port on which postgres is running on.

```sh
REDDLINKS_DB_NAME=<db name>
```

Postgres only, this the name of the database on which the user has read/write permission on.

```sh
REDDLINKS_DB_STRING=<db string>
```

Mendatory for sqlite, optional for postgres.

For sqlite this would be a path to a database file.

### Optional variables

```sh
REDDLINKS_LISTEN_ADDR=<ipv4/ipv6>:<port>
```

Address and port on which the server will be listening on. Defaults to `0.0.0.0:8080`.

```sh
REDDLINKS_DEF_SHORT_LENGTH=<default length>
```

Default length of a shortened path. Defaults to `3`.

```sh
REDDLINKS_MAX_SHORT_LENGTH=<default max length>
```

Default max length of a shortened path. Defaults to `12`.

```sh
REDDLINKS_MAX_CUSTOM_SHORT_LENGTH=<default max custom short length>
```

Default max length of a customized short path. Defaults to `12`.

```sh
REDDLINKS_DEF_EXPIRY_TIME=<default expiry time in minutes>
```

Default expiry time of a shortened link, 0 means never unless specified otherwise. Defaults to `2880`.

```sh
REDDLINKS_INSTANCE_NAME=<name>
```

Name of the instance (names with spaces aren't rendered properly). Defaults to `reddlinks`.

```sh
REDDLINKS_CONTACT_EMAIL=<email address>
```

Contact email address, an obfuscated format is recommended. Defaults to nothing.

```sh
REDDLINKS_DB_STRING=<db string>
```

Optional for postgres, mendatory for sqlite.

For postgres, this would be a `postgres://` connection string, useful for sockets.

```sh
REDDLINKS_TIME_BETWEEN_DB_CLEANUPS=<time in minutes>
```

This the time in minutes between each database cleanup, a longer time is better for performances but that means expired link would stay longer in the database than it should. And honestly, it doesn't cost that much resources unless you have the world's biggest database running on the world's worst computer. Defaults to `1`.

### Customizing HTML, CSS and JS

Placing a directory called `custom_static/` in the working directory of `reddlinks` makes it use the HTML, CSS and JS inside of the `custom_static/` directory instead of the embedded assets.

So as to not have to reverse engineer the templates and other assets, you can copy the `static/` dir from this repository and customize them from there. It is recommended to only make minor changes so as not to break `reddlinks`.

## Binary Release

Binary releases ships with a `systemd` service, the working directory is `/opt/reddlinks/` and is owned by a user called `reddlinks`. In there you will find `.env` which is only readable and writable (0660) by the `reddlinks` user/group. You should modify `/opt/reddlinks/.env` according to the comments as well as the [setting up the environment](#setting-up-the-environment) section. If you are using an `sqlite` database, make sure to apply proper permissions (0660) to the database file after the first run. Here is the standard way to do it:

```console
# chmod 0660 /opt/reddlinks/<database name>
```

Once the configuration is done, you can start reddlinks by executing `systemctl start` as `root`:

```console
# systemctl start reddlinks.service
```

If everything works, you can execute `systemctl enable` as `root` to to start the service at each boot:

```console
# systemctl enable reddlinks.service
```

You can also enable and start reddlinks in one command by executing `systemctl enable --now` as `root`:

```console
# systemctl enable --now reddlinks.service
```

### Debian-based

Grab the `.deb` file corresponding to your architecture from the [releases](https://github.com/redds-be/reddlinks/releases) page and run `dpkg -i` as `root`:

```console
# dpkg -i reddlinks_<version>_linux_<arch>.deb
```

### RHEL-based

Grab the `.rpm` file corresponding to your architecture from the [releases](https://github.com/redds-be/reddlinks/releases) page and run `rpm -i` as `root`:

```console
# rpm -i reddlinks_<version>_linux_<arch>.rpm
```

### Arch Linux

Grab the `.pkg.tar.zst` file corresponding to your architecture from the [releases](https://github.com/redds-be/reddlinks/releases) page and run `pacman -U` as `root`:

```console
# pacman -U reddlinks_<version>_linux_<arch>.pkg.tar.zst
```

## Go Install

You should read the section about [setting up the environment](#setting-up-the-environment) before continuing.

If you want to install reddlinks using the Go command line, you can do:

```console
$ go install github.com/redds-be/reddlinks 
```

## From Source

You should read the section about [setting up the environment](#setting-up-the-environment) before continuing.

This section describes the steps for compiling and install reddlinks from source.

### GNU make

If you want to use the `makefile`, you can execute `make` in the root directory of the repository:

```console
$ make
```

The binary will be inside the `build/` directory.

### Go Build

If you want to use `go build` to compile reddlinks:

```console
$ go build -ldflags="-X 'main.version=$(git describe --tags)'"
```

The binary will be placed inside the root directory of the repository.

>Note: You can omit `-ldflags="-X 'main.version=$(git describe --tags)'"` from the command, however, you won't get the proper version to display on the main page.

## Docker Compose

You should read the section about [setting up the environment](#setting-up-the-environment) before continuing. In this instance, you should use `docker/.env.example` as a basis for your configuration. If there's a `.env` file in the `docker/` directory, it will be loaded by the default `docker-compose.yml` file.

This section describes how you can deploy reddlinks using `docker compose`. Please note that it is recommended to use postgres.

### Docker compose with official image

By default, the docker-compose file uses the port 8080 (- "8080:8080"), feel free to change it for a more convenient one.
/!\ Only change the first part of the ports statement (ex: "8081:8080").

To run reddlinks using `docker compose`, change directory to `docker/` and run:

```console
$ docker compose up
```

You can also use the `-d` option to run reddlinks as a daemon:

```console
$ docker compose up -d
```

In case of errors, you can use `docker compose logs -f` to see the logs (it is recommended to use it when you start reddlinks for the first time to see if everything works):

```console
$ docker compose up -d && docker compose logs -f
```

### Docker compose with Dockerfile

By default, the docker-compose file uses the port 8080 (- "8080:8080"), feel free to change it for a more convenient one.
/!\ Only change the first part of the ports statement (ex: "8081:8080").

To build and run reddlinks using `docker compose`, change directory to `docker/` and run:

```console
$ docker compose -f docker-compose.build.yml build --build-arg tag_version=$(git describe --tags)
$ docker compose -f docker-compose.build.yml up
```

> Note: You could only use `docker compose -f docker-compose.build.yml up` if you don't want to display the version information.

You can also use the `-d` option to run reddlinks as a daemon:

```console
$ docker compose -f docker-compose.build.yml build --build-arg tag_version=$(git describe --tags)
$ docker compose -f docker-compose.build.yml up -d
```

> Note: You could only use `docker compose -f docker-compose.build.yml up -d` if you don't want to display the version information.

In case of errors, you can use `docker compose logs -f` to see the logs (it is recommended to use it when you start reddlinks for the first time to see if everything works):

```console
$ docker compose -f docker-compose.build.yml build --build-arg tag_version=$(git describe --tags)
$ docker compose -f docker-compose.build.yml up -d && docker compose logs -f
```

> Note: You could only use `docker compose -f docker-compose.build.yml up -d && docker compose logs -f` if you don't want to display the version information.
