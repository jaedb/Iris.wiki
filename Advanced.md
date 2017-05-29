Iris is a javascript application built with [React](https://facebook.github.io/react/) and [Redux](http://redux.js.org/docs/introduction/). Iris is open-source software and you are welcome to experiment with it, however you must credit the author (James Barnsley, [@jaedb](https://github.com/jaedb)) and **never charge for it's use**.



## Development

To develop Iris, you need to run it from a local directory that you can manage. You will also need to recompile the code once you've made your changes.

1. Remove previous installations of Iris (eg `pip uninstall Mopidy-Iris`)
2. Clone this repository `git clone git@github.com:jaedb/Iris.git ./` to your local system
3. Install [Node.js and NPM](https://docs.npmjs.com/getting-started/installing-node)
4. Install all dependencies `npm install`
5. Compile Iris `npm run dev` (and `npm run prod` for final minified code)
6. Install Iris in develop mode `python ./setup.py develop`
7. Run Mopidy `mopidy`


## Test mode
This is simply an alternative html file that uses the dev build files with logging capabilities. To access this, just replace `/#...` with `/test.html#...`. For example `http://localhost:6680/iris/test.html`.

Have a look at `test.html`, and you will see the only difference is including `app.js` (instead of `app.min.js`) and `app.css` (instead of `app.min.css`). These unminified files are built by running `npm run dev`.



## Debugging
You can trace issues using Iris' debug tools, found under _Settings_ > _Debugger_. To use these to their full capacity, you need to be running Iris in test mode (as above).

You can access the full Redux store (the data store for Iris) by typing `window._store.getState()` into your browser's developer console (ie Firebug).

If you ever get stuck with a corrupt environment you can reset your `localStorage`. This is where all client-side configuration is stored. Clear this using your browser's developer tools (eg Firebug) by running `localStorage.clear()`.



## Encryption (HTTPS/WSS)

Mopidy (and thus it's extensions) does not natively support SSL (HTTPS and WSS). If you wish to run Mopidy over SSL, Mopidy developers recommend using a proxy to create a secure connection. You can find plenty of examples of running proxies on Linux environments.

I've included an example of how you might achieve this using Apache2 (you will need to `sudo a2enmod proxy_wstunnel`). In this example, I have changed my _Settings_ > _Mopidy_ > _Port_ to `443` to reflect my proxy port.

This is my `/etc/apache2/sites-available/iris.conf` file:
```
<VirtualHost *:80>
        # redirect non-https requests to https
        RewriteRule ^(.*)$ http://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>

<VirtualHost *:443>
        ServerName iris.mylocaldomain
        DocumentRoot /var/www/iris/mopidy_iris/static/
        <Directory /var/www/iris/mopidy_iris/static>
                RewriteEngine on

                # rewite all requests at /iris/ (but NOT ./ws) to accommodate the
                # ./mopidy/{extension} URL format
                RewriteCond %{REQUEST_URI} !^/ws/
                RewriteRule ^iris/(.*)$ /$1 [L]
        </Directory>

        RewriteEngine on
        ProxyRequests off
        ProxyPreserveHost on

        # core websocket
        ProxyPass /mopidy/ws/ ws://127.0.0.1:6680/mopidy/ws/
        ProxyPassReverse /mopidy/ws/ ws://127.0.0.1:6680/mopidy/ws/

        # Local-Images
        ProxyPass /images/ ws://127.0.0.1:6680/images/
        ProxyPassReverse /images/ ws://127.0.0.1:6680/images/

        # Iris websocket (Pusher)
        ProxyPass /iris/ws/ ws://127.0.0.1:6680/iris/ws/
        ProxyPassReverse /iris/ws/ ws://127.0.0.1:6680/iris/ws/

        # Iris HTTP endpoint
        ProxyPass /iris/http/ http://127.0.0.1:6680/iris/http/
        ProxyPassReverse /iris/http/ http://127.0.0.1:6680/iris/http/
</VirtualHost>
```