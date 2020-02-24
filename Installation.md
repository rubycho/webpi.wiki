## How to install on PI

1. Clone to /home/pi and checkout master.
    ```bash
    /home/pi$ git clone https://github.com/rubycho/webpi
    /home/pi$ cd webpi
    /home/pi/webpi$ git checkout master
    ```
1. Check environment variables.
    ```bash
    /home/pi/webpi$ vi .envs/.env.prod
    # do something
    ```
1. Clone and checkout as master branch and run the following:
    ```bash
    /home/pi/webpi$ .script/install.sh
    ```
    Installation may take minutes to complete.
1. API is now available on port 8080.

## Apache Related Operations on Installation

WebPi does below operations to enable webpi on apache2.

1. Append `. /home/pi/webpi/.envs/.env.prod` on `/etc/apache2/envvars` to set environment variables.
1. Copy `.prod/webpi.conf` on `/etc/apache2/sites-available`.
1. Ensite webpi and restart apache2.
