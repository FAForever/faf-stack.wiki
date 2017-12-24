# faf-wordpress
Change url-rewriting (since we use nginx instead of apache)

at `location /`
change from `try_files $uri $uri/ =404;`
to `try_files $uri $uri/ /index.php?$args;`

in faf-wordpress container file `/etc/nginx/sites-available/default.conf`