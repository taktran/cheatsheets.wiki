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

## Installing `postgres`

On ubuntu: https://help.ubuntu.com/community/PostgreSQL

    sudo aptitude install postgresql-9.1 

Set up first db and `postgres` user

    $ sudo -u postgres psql postgres      # Or relevant command from help docs
    psql (9.1.5)
    Type "help" for help.

    postgres=# \password postgres

Edit `/etc/postgresql/9.1/main/pg_hba.conf` to allow users to log on eg,

    host    all         all         192.168.100.0/24        md5

Make sure there isn't a line that blocks you logging in.

Restart the server

    sudo service postgresql restart

Connect with [pgAdmin](http://www.pgadmin.org/download/macosx.php).

Default port is 5432 (defined in `/etc/postgresql/9.1/main/postgresql.conf`)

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

Compress

    tar –czvf foldername.tar.gz foldername

Uncompress

    # gzip tar file (.tgz or .tar.gz)
    tar xvzf file-1.0.tar.gz

    # bzip2 tar file (.tbz or .tar.bz2)
    tar xvjf file-1.0.tar.bz2

    # tar file (.tar)
    tar xvf file-1.0.tar