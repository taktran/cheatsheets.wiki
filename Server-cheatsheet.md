## Nginx

* `/etc/nginx/sites-available` - configurations of all sites that are available
* `/etc/nginx/sites-enabled` - sym links to configurations in `sites-available`

Restart

    nginx -s reload

Logs

    tail -f /var/log/nginx/error.log

## Server services

In the `/etc/init.d/` directory

## Thin

    thin [options] start|stop|restart|config|install

Restart with configuration

    bundle exec thin -C config/thin/production.yml

Logs (in rails root)

    tail -f logs/thin.0.log

## Misc tools

Check that host is up

    ping [host]

Check that host and port is accessible

    telnet [host] [port]

Memory/Disk usage

    top

    # Or, even better (press f5 for hierarchical view)
    htop

    # May require installation with
    yum install htop

## Misc

Symbolic links

    ln -s [target dir/file] ./[shortcut]

Zip folder

    zip -r file.zip folder

Secure copy

    scp file1.txt hello@server.com:somedir

Installing programs

    sudo aptitude install [program]

Grep with colours

    egrep -w 'dispatch' --color'