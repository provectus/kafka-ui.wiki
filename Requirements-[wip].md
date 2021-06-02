

**1. Set up**
1. kafka-ui starts from docker-compose( `./docker/kafka-ui.yaml` ) without errors
2. kafka-ui can be run in default mode and readOnly mode (https://github.com/provectus/kafka-ui/blob/master/README.md)

**2. Running**
1. Main url resolves to Dashboard tab
2. Direct routes resolve to the options of the specific cluster:

| paths                                 | resolves to                          |
|---------------------------------------|--------------------------------------|
| /clusters/clusterName/brokers         |    Cluster brokers overview          |
| /clusters/clusterName/topics          |    Cluster topics overview           |
| /clusters/clusterName/consumer-groups |    Cluster consumer-groups overview  |
| /clusters/clusterName/schemas         |    Schema Registry overview          |
| /clusters/clusterName/connectors      |    Kafka Connect overview            |
| /clusters/clusterName/topicName/create_new| New Topic creation page          |
| /clusters/clusterName/topics/topicName|    Topic overview page               |
| /clusters/clusterName/consumer-groups/groupId | Consumer-group settings page |
| /clusters/clusterName/schemas/create_new | new Schema page                   |
| /clusters/clusterName/schemas/schemaName/latest | Schema overview page       |
| /clusters/clusterName/schemas/schemaName/edit   | Schema edit page           |
| ... | ...|

**3. Dashboard tab**

1. Page enlists overall statistic on amount of online/offline clusters. On start from compose resolves to 2 online clusters
2. Tile-like statistic on each cluster contains Name of the Cluster, amount of Brokers,Partitions, Topics,Production,Consumption
3. Click to amount of Brokers in tile routes to the brokers page of the cluster
4. Click to amount of Topics in tile routes to the brokers page of the cluster
5. Checkbox [HIDE ONLINE CLUSTERS] hides online cluster tiles
6. Page updates its information: never?

**4. Left Panel**
1. Panel contains each cluster with name and green / red  online-status dot in title
2. Each cluster contains links to Brokers, Topics, Consumers.
3. Cluster contains links to Schema Registry, Kafka Connect, when there's a connection to  (Schema Registry, Kafka Connect)
4. Click to the title of cluster, Brokers routes to brokers overview of that cluster  (/clusters/clusterName/brokers)
5. Click to the Topics routes to **topics overview** of that cluster  (/clusters/clusterName/topics)
6. Click to the Consumers routes to **Consumer-groups overview** of that cluster  (/clusters/clusterName/consumer-groups)
7. Click to the Schema Registry routes to **Schema overview** of that cluster  (/clusters/clusterName/schemas)
8. Click to the Kafka Connect routes to **Kafka Connect overview** of that cluster  (/clusters/clusterName/connectors)

**5. Brokers overview page**

1. Page show 3 tiles: Uptime, Partitions, Disk Usage
2. Uptime shows TOTAL BROKERS, ACTIVE CONTROLLERS, ZOOKEEPER STATUS:(online)
3. Page updates information every 5 seconds (via `api/clusters/clusterName/stats` request)

**6. Topics overview**

1. Page contains action panel with: checkbox('show internal topics'), search input.
2. Action panel  contains 'create new topic' button in `default` mode
3. Action panel  does not contain 'create new topic' button in `readOnly` mode
4. 'create new topic' button  routes to **New Topic creation page** (/clusters/clusterName/topicName/create_new)
5. Page contains grid of the topics
6. Grid contains pagination (`previous`, `next page`)
7. Each line of the grid contains Topic Name,Total Partitions,Out of sync replicas, Type (`internal` / `external`)
8. Grid can be ordered by Topic Name,Total Partitions,Out of sync replicas
9. In `default` mode each `external` topic have settings(cog) icon with actions: `Clear messages`, `Remove topic`
10. In `readOnly` mode there's no settings(cog) icon
11. Clicking on topic title routes to **Topic overview page** (/clusters/clusterName/topics/topicName)
12. Page doesn't update its content automatically


**7. Consumer-groups overview page**

1. Page contains list of consumer groups: `Consumer group ID`	`Num of consumers`	`Num of topics`
2. Page contains search by `Consumer group ID`
3. Link on row with consumer-group routes to **Consumer-group settings page** (`/clusters/clusterName/consumer-groups/groupId`)
3. Page doesn't update itself automatically

**8. Consumer-group settings page**
1. Page contains grid of `Consumer ID`	`Host`	`Topic`	`Partition` `Messages behind`	`Current offset`	`End offset`
2. Page doesn't update itself automatically

**9. Schemas overview page**
1. Page contains select for changing **Global Compatibility Level**(`BACKWARD`,`BACKWARD_TRANSITIVE`, `FORWARD`, `FORWARD_TRANSITIVE`, `FULL`, `FULL_TRANSITIVE`,`NONE`).
2. Changing **Global Compatibility Level** shows confirmation modal
3. Page contains button `Create new Schema` that routes to **new Schema page** (`clusters/clusterName/schemas/create_new`)
4. Page contains list of schemas with  columns (`Schema Name`	`Version`	`Compatibility`)
5. Clicking on schema row routes to the **schema overview page** (`/clusters/clusterName/schemas/schemaName/latest`)

**10. Schema overview page** 
1. Page contains Latest version of the schema
2. Page contains buttons to `Update Schema` `Remove` 
3. Clicking `Update Schema` button routes to *Schema edit page*(`/clusters/clusterName/schemas/schemaName/edit`)

**11. Schema edit page** 
1. Page contains `SCHEMA Type` `Compatibility Level` selects
2. Page contains vertically splitted up views of `Latest Schema` `New Schema` inputs
3. Page contains button `Submit`
4. `Submit` button is disabled when no changes were applied to `New Schema` input


**12. New Schema page**
1. Page contains form  with `Subject`, `Schema`, `Schema Type` (`AVRO`, `JSON`, `PROTOBUF`)
2. On clicking `submit` button, when fields are filled new schema is created

**13. Kafka Connect overview page**
1. Page contains number of connectors 
2. Page contains button  Create connector


**14. New Topic creation page**

1. Page contains topic information: `PARTITIONS` `REPLICATION FACTOR` `URP` `IN SYNC REPLICAS` `TYPE` `SEGMENT SIZE` `SEGMENT COUNT`
2. Page contains list of partitions, containing: `Partition ID`	`Broker leader`	`Min offset`	`Max offset`
3. Page doesn't update itself automatically

**15. Topic overview page**

1. Page contains tabs: `Overview` `Messages` `Consumers` `Settings`
2. `Messages`  contains search for messages via Partitions, Seek Type(`Offset`, `Timestamp`), Search, Submit
3. `Consumers` contains consumer-groups
4.  When consumer-groups are empty,`Consumers` show empty placeholder: `No active consumer groups`
5. `Settings` contains grid  of  topic-level configuration (https://kafka.apache.org/documentation/)

