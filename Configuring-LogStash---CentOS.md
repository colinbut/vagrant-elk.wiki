An example for monitoring syslog

edit the following file:

create it if not already created beforehand

`vi /etc/logstash/conf.d/logstash_syslogs.conf`

```
input {
   lumberjack {
      port => 5050
      type => "logs"
      ssl_certificate => "/etc/pki/tls/certs/logstash-forwarder.crt"
      ssl_key => "/etc/pki/tls/private/logstash-forwarder.key"
   }
}
```

```
filter {
    if [type] == "syslog" {
       grok {
           match => { "message" => "%{SYSLOGLINE}" }
       }

       date {
           match => [ "timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
       }
    }
}
```

```
output {
    elasticsearch { 
        host => localhost 
        index => "logstash-%{+YYYY.MM.dd}" 
    }
    stdout { 
        codec => rubydebug 
    }
}
```

Start the LogStash service:
`systemctl start logstash.service`

or restart if was already started
`systemctl restart logstash.service`


The logs location:

`/var/log/logstash/logstash.log`


