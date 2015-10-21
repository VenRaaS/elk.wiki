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

#### install 'logstash forwarder'
[user@hostname]$ git clone git://github.com/elasticsearch/logstash-forwarder.git
[user@hostname]$ cd logstash-forwarder
[user@hostname]$ go build -o logstash-forwarder
[user@hostname]$ ./logstash-forwarder -help

#### Start to forward weblog to logstash instance
[user@hostname]$ ./logstash-forwarder -config weblog-forward.conf

