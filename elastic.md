### elastic config default location
```
    /etc/elasticsearch/elasticsearch.yml
    /usr/local/etc/elasticsearch/elasticsearch.yml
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

### Set up
```
mkdir -p /opt/kibana/backups
chmod 777 /opt/kibana/backups
mv /tmp/kibana-6.7.0-linux-x86_64.tar.gz /opt/kibana/
cd /opt/kibana/
gunzip kibana-6.7.0-linux-x86_64.tar.gz
tar xf kibana-6.7.0-linux-x86_64.tar 
vi ./kibana-6.7.0-linux-x86_64/config/kibana.yml and update server.host to 0.0.0.0
nohup ./kibana-6.7.0-linux-x86_64/bin/kibana&
```
### Snapshots
Configure backup directory:
1. ````systemctl status elasticsearch````
2. update /etc/elasticsearch/elasticsearch.yml ```path.repo: ["/opt/kibana/backups"]```
3. ````systemctl restart elasticsearch````

#### Repository Configuration
Issue PUT `https://badcvtb03.ba.nuagenetworks.net:6200/_snapshot/my_backup`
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
Issue PUT `https://badcvtb03.ba.nuagenetworks.net:6200/_snapshot/my_backup/snapshot_kibana_index?wait_for_completion=true`
````
{
    "indices": ".kibana_1,.kibana_task_manager",
    "ignore_unavailable": true,
    "include_global_state": false
}
````

Response:
````
{
    "snapshot": {
        "snapshot": "snapshot_kibana_index",
        "uuid": "mYrZXaPzRsyQSoXWCq4pbA",
        "version_id": 6070099,
        "version": "6.7.0",
        "indices": [
            ".kibana_1",
            ".kibana_task_manager"
        ],
        "include_global_state": false,
        "state": "SUCCESS",
        "start_time": "2019-09-26T20:46:28.370Z",
        "start_time_in_millis": 1569530788370,
        "end_time": "2019-09-26T20:46:28.853Z",
        "end_time_in_millis": 1569530788853,
        "duration_in_millis": 483,
        "failures": [],
        "shards": {
            "total": 2,
            "failed": 0,
            "successful": 2
        }
    }
}
````
##### All Indices
`https://badcvtb01.ba.nuagenetworks.net:6200/_snapshot/my_backup/snapshot_all?wait_for_completion=true`

#### Restore Snapshot
Issue POST `https://andcvtb01.an.nuagenetworks.net:6200/_snapshot/my_backup/snapshot_kibana_index/_restore`

### Dump using https://github.com/taskrabbit/elasticsearch-dump
    export NODE_TLS_REJECT_UNAUTHORIZED=0
    elasticdump --input=https://source:6200/dpi_flowstats-2019-12-18 --output=http://localhost:6200/dpi_flowstats-2019-12-18 --type=analyzer
    elasticdump --input=https://source:6200/dpi_flowstats-2019-12-18 --output=http://localhost:6200/dpi_flowstats-2019-12-18 --type=mapping
    elasticdump --input=https://source:6200/dpi_flowstats-2019-12-18 --output=http://localhost:6200/dpi_flowstats-2019-12-18 --type=data