# Prerequisites
## All sites must do the following:
* MSSQL (fully supported):
   1. You must have loaded the [totalnum stored procedure](https://github.com/SCILHS/SCILHS-utils/blob/master/totalnum/MSSQL/TOTALNUM_PROC.sql)
   2. You must load the [procedure to execute totalnum counts on all tables](https://github.com/SCILHS/SCILHS-utils/blob/master/totalnum/MSSQL/RunAllTotalnum.sql)
   3. You must create a view on your database that concatenates all the SCILHS ontologies. If you have not changed the table names, you can just run this script:

.

		create view pcornet_master_vw as 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		from pcornet_demo
		union all
		select  C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		from pcornet_diag
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_proc
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_med
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_vital
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_enc
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_enroll
		union all 
		select C_HLEVEL, C_FULLNAME, C_NAME, C_SYNONYM_CD, C_VISUALATTRIBUTES, C_TOTALNUM, C_BASECODE, C_METADATAXML, C_FACTTABLECOLUMN, C_TABLENAME, C_COLUMNNAME, C_COLUMNDATATYPE, C_OPERATOR, C_DIMCODE, C_COMMENT, C_TOOLTIP, M_APPLIED_PATH, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, VALUETYPE_CD, M_EXCLUSION_CD, C_PATH, C_SYMBOL, PCORI_BASECODE  
		 from pcornet_lab

* Oracle: Kun Wei has developed an unsupported [Python script](https://github.com/SCILHS/SCILHS-utils/blob/master/totalnum/Oracle/totalnum_ora.py) that outputs files for each CDM ontology tables. **Note:** the output does not match the required format for submission (see below!) One file must be submitted, with corrected header names.

* Postgres: You can run our unsupported [concept counter](https://github.com/SCILHS/SCILHS-utils/blob/master/totalnum/postgres/conceptcounter.sql) to install that stored procedure. Then run step 3 from MSSQL above.

* Future work: The MSSQL script should be ported to Oracle and Postgres. (Feel free to help!)

## Sites using MSSQL that wish to use our csv export tools should also do the following:
1. Set up an ODBC data source
  * Run "data sources (odbc)" on the start menu
  * On the User DSN tab, click add.
  * Choose "SQL Server"
  * Name: "scilhs" ; Server: hostname of your server
  * Probaby keep NT authentication, depending on your configuration
  * Set the default db to be your db with the ontologies and totalnum counts
2. Set up python
  * Install python
     * from [python.org](http://www.python.org). It must include pip (versions >=2.7.8 do).
     * Or, install [Anaconda](https://anaconda.org/), which is somewhat easier to manage.
  * Install pyodbc. 
     * On Anaconda, follow [these instructions](https://anaconda.org/anaconda/pyodbc). 
     * On other Windows installations, it is easiest to download the [precompiled version](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyodbc) and then run `pip install blah` where *blah* is whatever filename you downloaded. 
     * On Mac, run `pip install pyodbc`

  * From the command line, install csvkit: `pip install csvkit`

# Then, after each data refresh....
## Rerun the totalnum script
This could take several hours.

* MSSQL: `EXEC dbo.RunTotalNum`
* Postgres: `select conceptct('tablename')` for each metadata table. 
* Oracle: Set up and run the Python script.

## Export the totalnum counts.
Use a filename like totalnums_[sitename].csv, where [sitename] is a site identifier, like PHS. 

You can run this query in your favorite SQL tool and export to a file:

    select c_fullname, c_basecode,c_totalnum AS totalnum_[sitename] from pcornet_master_vw where c_synonym_cd!='Y' and c_totalnum is not null and c_totalnum>0
 
OR if you set up python and ODBC, you can just run this from the command line:

    sql2csv --db "mssql://scilhs" --query "select c_fullname, c_basecode,c_totalnum AS totalnum_[sitename] from pcornet_master_vw where c_synonym_cd!='Y' and c_totalnum is not null and c_totalnum>0" > totalnums_[sitename].csv

# Your table *must* have exactly like the following format, or we will not be able to process it:
| c_fullname| c_basecode |totalnum_[sitename] |
| --- | --- | --- |
| \PCORI\EXAMPLE\00\ | example:00| 101|
| \PCORI\EXAMPLE\NA\ | example:na| |

* There must be **three columns**, as above
* There must be a **header row**, with the **above names**, in **lower-case**
* All counts must be submitted as a **single file**
* File must be **comma separated**
* ~~Totalnums that are **zero should be empty cells**, not "0"~~
* Variations in quoting or line delimiters in the CSV **are acceptable**

# Send to us!