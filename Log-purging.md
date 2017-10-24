* Logs stored in elasticsearch are retained for 30 days
* https://github.com/elastic/curator is used for purging logs from elasticsearch
* The jenkins job `Logger_Purge_Old_Logs` is scheduled run `@mignight` triggers purging using `es_curator` ansible role

