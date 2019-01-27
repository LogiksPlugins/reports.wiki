### Report Fields

+ schema :  
+ title : Contains the title of report
+ category : Contains name of category from which report is belongs
+ privilege : defines privilege to report
+ rowlink :
+ rowsPerPage : contains number of rows, which need to be display from database table
+ showExtraColumn : 
+ custombar : 
+ script : loads JS scripts from APPROOT>js>reports>
+ style : loads style css from APPROOT>css>reports>
+ source : Contain source elements which defines from where to fetch the data
+ actions : contains action elements which includes link to form
+ buttons : contains button elements which includes link to infoview of form and edit form
+ datagrid : Contains array of columns that are displayed, defined under : Datagrid Elements
+ kanban : contains card defination for kanban format, defined under : Kanban Elements




### Action Elements
+ label : Contains the display text for the action elements
+ icon : contains icon which to be displayed with label
+ class: contains class name to be apply on action elements



### Button Elements
+ label : Contains the display text for the action elements
+ icon : contains icon which to be displayed with label
+ class: contains class name to be apply on action elements




### Source Elements
+ type : defines the format from which data to be fetched(sql, php)
+ table : contains database table name from which form data should be fetched
+ cols : contains columns from defined table which need to be display in report
+ where : contains condition on table fields
+ limit : contains number of rows, which need to be display from database table





### Datagrid Elements
+ label : Contains the display text for the datagrid elements
+ searchable : contains true or false, if true is set column value can be searchable
+ sortable : 
+ groupable : 
+ hidden : contains true or false, if true column will not appears on report
+ noshow : if true, the column will not appear in UI

	


### Kanban Elements
+ colkeys : 
+ colmap : 
+ unilink : 


### Global Configuration
You can set $_SESSION['REPORT_CONFIG'] to parameters array, which is then merged with the report configuration at run time. This allows you to insert dynamic variables into the reports.

    $_SESSION['REPORT_CONFIG'] = [
    		        "hooks"=> [
    		            "fieldupdate"=> [
                		    "modules"=>["bizflow","bizlogger"]
                		]
    		        ]
    		    ];
