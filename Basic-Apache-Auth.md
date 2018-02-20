`htpasswd -c .htpasswd username`

Add to .htaccess
`AuthType Basic`
`AuthName "Restricted Content"`
`AuthUserFile /full/path/to/.htpasswd`
`Require valid-user`