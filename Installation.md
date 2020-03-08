Check the security issues before installation.

## How to install on PI

1. Clone to /home/pi.
    ```bash
    /home/pi$ git clone https://github.com/rubycho/webpi
    /home/pi$ cd webpi
    ```
1. Check environment variables.
    ```bash
    /home/pi/webpi$ vi .envs/.env.prod
    # do something
    ```
1. And run the following:
    ```bash
    /home/pi/webpi$ .script/install.sh
    ```
    Installation may take minutes to complete.
1. API is now available on port 8080.

## Apache Related Operations on Installation

Below operations are done to enable webpi on apache2.

1. Append `. /home/pi/webpi/.envs/.env.prod` on `/etc/apache2/envvars` to set environment variables.
1. Copy `.prod/webpi.conf` on `/etc/apache2/sites-available`.
1. Ensite webpi and restart apache2.

## Use it with client

You can use webpi-app(SPA Client) to communicate with your installed WebPI. Check the [repository](https://github.com/rubycho/webpi-app).

You'll need to edit `CORS_ORIGIN_WHITELIST` on `.envs/.env.prod` and restart the WebPI.
