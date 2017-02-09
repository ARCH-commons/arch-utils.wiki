# Prerequisites
1. Obtain totalnum_[label].csv from sites, with c_fullname,c_basecode,c_totalnum.
2. Generate list of paths (make view and datasource for pristine ontology first):

    `sql2csv --db "mssql://pcori_dev" --query "select distinct c_fullname, c_name from pcornet_master_vw where c_synonym_cd!='Y' and c_visualattributes like '%A%'" -v >totalnums_allpaths.csv`

3. On mac:
 
    pip install --user setuptools --upgrade
    pip install --user csvkit --upgrade

4. Other packages you'll need:

    conda install --channel https://conda.anaconda.org/etetoolkit ete3

# Go!
 
	# Totalnum joiner by Jeff Klann, PhD
	# See documentation at https://github.com/SCILHS/SCILHS-utils/wiki/Totalnum-processing-(SCILHS-Central)
	#
	# Filter out basecode - FIX for blank columns but now requires column order :( because I am calling totalnum something different in each file
	find nums/*.csv -maxdepth 1 -type f -exec sh -c 'csvcut -S -c c_fullname,3 {} > "{}.out"' \;
	# Join - add more included columns after 6 (eg 8,10,12) and after 4 (eg 5,6,7) as we get more files
	csvjoin --left -c c_fullname totalnums_allpaths.csv nums/*.csv.out|csvcut -c 1,2,4,6,8,10,12,14,16,18,20 | csvgrep -c 3,4,5,6,7,8,9,10,11 -r "^$|^0$" -i | csvsort -c 1 >joined.csv
	# Generate a report of top-level facts
	# Buggy - csvgrep -c 1 -r "\\\\PCORI\\\\.*\\\\.*\\\\.*\\\\.*\\\\$" -i joined.csv > report1.csv
	{ csvgrep -c 1 -r '\\PCORI\\[\w~]*\\[\w~]*\\$' joined.csv; csvgrep -c 1 -r '\\PCORI_MOD\\[\w~]*\\$' joined.csv; }  > report2.csv
	rm nums/*.out