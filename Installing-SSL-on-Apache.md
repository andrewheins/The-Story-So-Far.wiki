# Required Mods
* mod_ssl

# Ports
Update listen directive to include 443. Ubuntu will have a ports.conf near /etc/apache2/.
`Listen 443`

# Virtual Host
At minimum, you'll need something like this:

```
<VirtualHost *:443>
    ServerName www.example.com
    SSLEngine on
    SSLCertificateFile "/path/to/www.example.com.cert"
    SSLCertificateKeyFile "/path/to/www.example.com.key"
</VirtualHost>
```

# Server Restart
`service apache2 restart`