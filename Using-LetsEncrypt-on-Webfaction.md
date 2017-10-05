


https://github.com/will-in-wi/letsencrypt-webfaction/wiki
http://bcc.npdoty.name/directions-to-migrate-your-WebFaction-site-to-HTTPS

letsencrypt_webfaction --letsencrypt_account_email andrew@cantilever.co --domains cantilever.co --public /home/cantilever/webapps/cantilever/current --username cantilever --password FZDiBL7>FS%q7T


letsencrypt_webfaction --config /home/cantilever/letsencrypt/config.yml --domains cantilever.co --public /home/cantilever/webapps/cantilever/current



0 4 15 */2 * PATH=$PATH:$GEM_HOME/bin GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib /usr/local/bin/ruby2.2 $HOME/.letsencrypt_webfaction/gems/bin/letsencrypt_webfaction --domains cantilever.co --public /home/cantilever/webapps/cantilever/current --config /home/cantilever/letsencrypt/config.yml >> $HOME/logs/user/cron.log 2>&1