### elastic config default location
```
/etc/elasticsearch/elasticsearch.yml
```

### Empty buckets with dateHistogram:
```
"date_histogram": {
    "field": "timestamp",
    "interval": "{{interval:1m}}",
    "min_doc_count": 0,
    "extended_bounds": {
        "min": "{{startTime:now-15m}}",
        "max": "{{endTime:now}}"
    }
}
```

### Status
    curl -XGET 'http://localhost:9200'

    curl -XGET 'http://localhost:9200/_cluster/health'

### Kibana status
    curl -XGET http://localhost:5601/status -I

### Kibana config
    server.host: "0.0.0.0"

### Linux - Check open ports
    lsof -i -P -n | grep LISTEN

### Snapshot config
Configure backup directory:
1. ````systemctl status elasticsearch````
2. update /etc/elasticsearch/elasticsearch.yml ```path.repo: ["/opt/kibana/backups"]```
3. ````systemctl restart elasticsearch````

#### Repository Configuration
1. Issue PUT, 
    https://badcvtb03.ba.nuagenetworks.net:6200/_snapshot/my_backup
    ````
    {
        "type": "fs",
        "settings": {
            "location": "kibana_backup"
        }
    }
    ````
This will create `kibana_backup` in `/opt/kibana/backups`