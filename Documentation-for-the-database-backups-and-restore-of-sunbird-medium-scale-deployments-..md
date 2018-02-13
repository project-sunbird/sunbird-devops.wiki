
## Initial Steps

1. ssh to db-server.

2. git clone `https://github.com/project-sunbird/sunbird-devops`
 
3. `cd sunbird-devops/deploy/`

4. You can find backup and restore scripts.

## Cassandra

1. Take snapshot of cassandara db

`nodetool snapshot -t my_backup`

2. copying the snapshot to your backup directory

./cassandra_backup.py --datadir /var/lib/cassandra/data \
                      --snapshotname my_backup \
                      --targetdir /backups/cassandra/$(date +%Y-%m-%d)

3. restore cassandra database

./cassandra_restore.py --cassandra_host ip_address
                       --snapshotdir /backups/cassandra/$(date +%Y-%m-%d)

## Postgres

1. For the postgres backup .

./backup_postgres.sh 

2.Copy the backup file from the `/tmp/postgresql-backup/<backup_file>` to `/tmp/postgresql-backup/<backup_file>` 

3. Restore postgres database

`psql -f <backup_file>  postgres`

## Elasticsearch

1. For the Elasticsearch backup.

./backup_elasticsearch.sh 

32 Copy the backup file,  Restore Elasticsearch

./restore_elasticsearch.sh <restore_file>

