### Preparing 
#### Create ssl certificate and key
In this command, the key and create will be created at '/etc/ssl/' folder.
<pre>
[user@hostname]$ su
[root@hostname]$ openssl req -x509 -newkey rsa:2048 -keyout /etc/ssl/venraas-logstash-forwarder.key -out /etc/ssl/venraas-logstash-forwarder.crt -nodes -days 3650
</pre>

#### Update plugin 'logstash-input-lumberjack'
The update is required for execution of logstash starting with lumberjack input.
<pre>
[user@hostname]$ cd ~/elk/logstash/logstash-1.5.4/
[user@hostname]$ bin/plugin update logstash-input-lumberjack
</pre>

Ref. # https://github.com/elastic/logstash/issues/3776 

### Conf Input for Lumberjack
The input example of lumberjack as follow:
<pre>
input {
	lumberjack {
		type => "logs"
		port => 5043
		ssl_certificate => "/etc/ssl/logstash.pub"
		ssl_key => "/etc/ssl/logstash.key"
	}
}
</pre>

GOTO see real config: https://github.com/VenRaaS/elk/tree/master/logstash/conf

#### Reference
* https://www.elastic.co/guide/en/logstash/current/deploying-and-scaling.html#deploying-logstash-forwarder
* https://github.com/elastic/logstash-forwarder