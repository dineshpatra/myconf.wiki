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
    DocumentRoot "C:/xamppnew/htdocs/<your project folder name>"
    ServerName example.com www.example.com
    ErrorLog "logs/example.com" # Optional
&lt;/VirtualHost&gt;
</pre>

