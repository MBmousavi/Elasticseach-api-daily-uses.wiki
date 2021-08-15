### Cluster health
```
GET _cluster/health/
```
### Show index mapping
```
GET /{index-name}/_mapping
```
### Create snapshots
```
PUT /_snapshot/repository_name/snapshot-indexname-2020/
{
 "indices": "index-2020.09,index-2020.10,index-2020.11,index-2020.12",
 "ignore_unavailable": false,
 "include_global_state": false,
 "metadata": {
 "taken_by": "admin",
 "taken_because": "index backup"
  }
}
```
### Show snapshot information
```
GET /_snapshot/_all
```
### Show taken snapshots in specific repository
```
GET /_snapshot/{repository-name}/_all
```
### Show global cluster setting
```
GET /_cluster/settings/
```
### Show running tasks
```
GET /_cat/tasks?v
```
### Kill specific task
```
POST _tasks/{task:ID}/_cancel
```
### Show index information
```
GET /{index-name}/_stats
```
### Change some index setting
```
PUT /{index-name}-*/_settings
{
  "index.allocation.max_retries": "10"
}
```
### The size of the cache (in bytes) and the number of evictions per indexes
```
GET /_stats/request_cache?human
```