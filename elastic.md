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

### Snapshots
Configure backup directory:
1. ````systemctl status elasticsearch````
2. update /etc/elasticsearch/elasticsearch.yml ```path.repo: ["/opt/kibana/backups"]```
3. ````systemctl restart elasticsearch````

#### Repository Configuration
Issue PUT, 
    https://badcvtb03.ba.nuagenetworks.net:6200/_snapshot/my_backup
    ````
    {
        "type": "fs",
        "settings": {
            "location": "my_backup",
            "compress": true
        }
    }
    ````
This will create `my_backup` in `/opt/kibana/backups`

#### Issue Snapshot
Issue PUT, 
    https://badcvtb03.ba.nuagenetworks.net:6200/_snapshot/my_backup/snapshot_kibana_index?wait_for_completion=true
````
{
    "indices": "kibana_1,kibana_task_manager",
    "ignore_unavailable": true,
    "include_global_state": false
}
````

Response:
````
{
    "snapshot": {
        "snapshot": "snapshot_kibana_index",
        "uuid": "rMd9pWAJRmGk9fyEOOxhyg",
        "version_id": 6070099,
        "version": "6.7.0",
        "indices": [],
        "include_global_state": false,
        "state": "SUCCESS",
        "start_time": "2019-09-26T19:08:17.888Z",
        "start_time_in_millis": 1569524897888,
        "end_time": "2019-09-26T19:08:17.904Z",
        "end_time_in_millis": 1569524897904,
        "duration_in_millis": 16,
        "failures": [],
        "shards": {
            "total": 0,
            "failed": 0,
            "successful": 0
        }
    }
}
````