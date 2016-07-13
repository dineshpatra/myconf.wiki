# Setting Virtual Host Entry In Windows with XAMPP

* Go to C:\Windows\System32\drivers\etc\hosts
* Add the following line
<pre>
127.0.0.1   example.com
</pre>
* Now open file <path to xampp folder>/xampp/apche/conf/extra/httpd-vhosts.conf . Add the following code
<pre>
&lt;VirtualHost instablood.xyz:80&gt;
    ServerAdmin dineshpatra28@gmail.com
    DocumentRoot "C:/xamppnew/htdocs/&lt;your project folder name&gt;"
    ServerName example.com
    ServerAlias www.example.com
&lt;/VirtualHost&gt;
</pre>
* Now open file <path to xampp folder>/xampp/apche/conf/httpd.conf . If the following lines are commented then , uncomment it.
<pre>
LoadModule vhost_alias_module modules/mod_vhost_alias.so
Include conf/extra/httpd-vhosts.conf
</pre>

