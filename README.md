# ELK Stack and Security Tool Integration

This project demonstrates the successful installation, configuration, and integration of the ELK stack (Elasticsearch, Logstash, Kibana) with security tools: Suricata, Snort, and Zeek. The goal was to establish a centralized log management and analysis platform to monitor network traffic.

## 1. ELK Stack Service Status

The following screenshots confirm that Elasticsearch, Logstash, and Kibana were installed and running correctly. The output shows that each service was active during the project's testing phase.

**Elasticsearch** 
![alt text](image.png) 

**Logstash**  
![alt text](image-1.png)

**Kibana**  
![alt text](image-2.png)

## 2. Logstash Configuration Details

To ingest logs from the security tools, three separate configuration files were created for Logstash. These files parse the log data and send it to Elasticsearch.

### Suricata Configuration (`suricata.conf`)

```ruby
input {
  file {
    type => "suricata"
    path => "/var/log/suricata/eve.json"
    codec => json
  }
}
filter {
}
output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "suricata-%{+YYYY.MM.dd}"
  }
}
```

### Snort Configuration (snort.conf)
```ruby
input {
  file {
    type => "snort"
    path => "/var/log/snort/alert"
    codec => json
  }
}
filter {
}
output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "snort-%{+YYYY.MM.dd}"
  }
}
```
### Zeek Configuration (zeek.conf)
```ruby
input {
  file {
    type => "zeek"
    path => "/var/log/zeek/*.log"
    codec => json
  }
}
filter {
}
output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    index => "zeek-%{+YYYY.MM.dd}"
  }
}
```
### 3. Kibana Dashboards and Visualizations
After configuring Logstash, data views were created in Kibana to make the logs readable. A dashboard was then built to visualize the data and confirm that the tools were properly monitoring network traffic.

The following screenshots show that logs from test traffic (an Nmap scan and an EICAR download) were successfully captured and displayed in the dashboards.

**Security Operations Dashboard**
![alt text](image-3.png)