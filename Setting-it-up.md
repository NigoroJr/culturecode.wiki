There are two files that need to be edited before being able to use this software.

## `culturecode.conf`
Here are the keys that are available.

### `rules`
This specifies which rule file to use for the game. There is a `sample.conf` that has some default rules to try out the features of this game. See [Configurations](configurations) for more details on how to configure the game.

### `server_host`
This specifies the IP address of the server. In Windows, run `ipconfig` and find your IP address. In GNU/Linux, run `ifconfig`. If you have a domain name, you can also specify that.

### `server_port`
The port that the server should use. Normally, you can leave this the default value unless you have a different application using that port. In GNU/Linux, you can check this with:

    `netstat -an | grep PORT_NUMBER_YOU_WANT_TO_USE`.