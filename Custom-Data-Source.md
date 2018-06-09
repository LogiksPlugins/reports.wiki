For writing custom data sources (php files), below are the parameters that each service request for more data brings to server from client side:

POST
> orderby: task_tbl.id DESC
> cols: task_tbl.id,task_tbl.name
> filter[task_tbl.category]: qa
> filter[task_tbl.status]: active
> search[q]: test


GET
> limit=20
> page=1
