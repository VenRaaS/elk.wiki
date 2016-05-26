### Install
#### install 'go'
Install 'GO' compiler
<pre>
[root@hostname]$ wget https://storage.googleapis.com/golang/go1.5.1.linux-amd64.tar.gz
[root@hostname]$ tar -C /usr/local -xzf go1.5.1.linux-amd64.tar.gz
</pre>

Add /usr/local/go/bin to the PATH environment variable.
<pre>
[user@hostname]$ vim ~/.bash_profile
</pre>

add this line :
export PATH=$PATH:/usr/local/go/bin

<pre>
[user@hostname]$ source ~/.bash_profile
</pre>


#### install 'logstash forwarder'
[user@hostname]$ git clone git://github.com/elasticsearch/logstash-forwarder.git

[user@hostname]$ cd logstash-forwarder 

[user@hostname]$ go build -o logstash-forwarder

[user@hostname]$ ./logstash-forwarder -help

#### Start to forward weblog to logstash instance
1. Change the file location (${File Location}) in your case,
<pre>
{
  "network": {
    "servers": [ "xxx.xxx.xxx:xxxx" ],

    "ssl certificate": "/etc/ssl/logstash-forwarder.crt",
    "ssl key": "/etc/ssl/logstash-forwarder.key",

    "ssl ca": "/etc/ssl/logstash-forwarder.crt",

    "timeout": 15
  },

  "files": [
     {
      "paths": [
        "${File Location}"
      ],
      "fields": { "type": "test" }
    }
  ]
}
</pre>
2. Start to forward data to logstash instance
<pre>
[user@hostname]$ ./logstash-forwarder -config weblog-forward.conf
</pre>

GOTO see real config: https://github.com/VenRaaS/elk/tree/master/logstash-forward/conf 

### Reference
* [SSL/TLS Certificate Notes](https://github.com/elastic/logstash-forwarder#important-tlsssl-certificate-notes)