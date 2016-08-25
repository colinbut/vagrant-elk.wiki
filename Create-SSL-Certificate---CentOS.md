This is needed if you setup a logstash-forwarder (which mostly you would do) to send log files from your client server machines (hosting your application) to the logging system monitoring server (hosting the ELK stack).

This is because the logstash-forwarder uses SSL certificate for validating the logstash server identity.

Prior to creating SSL Certificate, need to add the IP address of the logstash server to the OpenSSL config file

` vi /etc/pki/tls/openssl.cnf`

under section "[v3_ca]" insert

`subjectAltName = IP:[IP ADDRESS]`

where [IP ADDRESS is the ip of the logstash server, note this can be localhost (127.0.0.1)]

```
cd /etc/pki/tls
```

create the SSL Certificate
```
openssl req -x509 -days 365 -batch -nodes -newkey rsa:2048 -keyout private/logstash-forwarder.key -out certs/logstash-forwarder.crt
```

This logstash-forwarder.crt should then be copied to every client server that hosts logstash-forwarder
