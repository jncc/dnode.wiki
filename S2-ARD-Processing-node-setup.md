Download miniconda
http://conda.pydata.org/miniconda.html
-64bit python 3.5 version
Download miniconda3-latest-linux-x86_64.sh
 chmod +x Miniconda3-latest-Linux-x86_64.sh
 ./Miniconda3-latest-Linux-x86_64.sh
	-enter 
	-yes
	-enter - default location
	-yes - add to PATH

 conda install anaconda-client
 	-proceed y
 conda install proj4
 	-proceed y
 conda install -c conda-forge rios=1.4.3
 	-proceed y
 conda env create au-eoed/au-osgeo-lnx
 
	
 

Upload scripts from Z:\Prog101-EOMonitoringApplications\PreProcessing_Workflow\Pre_ProcessingS2_V3

Upload data S2A_OPER_PRD_MSIL1 etc