# Prerequisites
1. Obtain totalnum_[label].csv from sites, with c_fullname,c_basecode,c_totalnum.
2. Generate list of paths (make view and datasource for pristine ontology first):

    `sql2csv --db "mssql://pcori_dev" --query "select distinct c_fullname, c_name from pcornet_master_vw where c_synonym_cd!='Y' and c_visualattributes like '%A%'" -v >totalnums_allpaths.csv`

3. On mac:
 
    pip install --user setuptools --upgrade
    pip install --user csvkit --upgrade

# Go!
 
    # Filter out basecode
    find nums/*.csv -maxdepth 1 -type f -exec sh -c 'csvcut -C c_basecode {} > "{}.out"' \;
    # Join - add more included columns after 6 (eg 8,10,12) and after 4 (eg 5,6,7) as we get more files
    csvjoin --left -c c_fullname totalnums_allpaths.csv nums/*.csv.out|csvcut -c 1,2,4,6 | csvgrep -c 3,4 -r "^$" -i >joined.csv
    # Generate a report of top-level facts
    csvgrep -c 1 -r "\\\\PCORI\\\\.*\\\\.*\\\\.*\\\\.*\\\\$" -i joined.csv > report1.csv