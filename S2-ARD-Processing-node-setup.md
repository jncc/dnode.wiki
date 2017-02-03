Upload scripts from Z:\Prog101-EOMonitoringApplications\PreProcessing_Workflow\Pre_ProcessingS2_V3

Upload data S2A_OPER_PRD_MSIL1 etc

Download miniconda
http://conda.pydata.org/miniconda.html
-64bit python 3.5 version

Download miniconda3-latest-linux-x86_64.sh

chmod +x Miniconda3-latest-Linux-x86_64.sh

./Miniconda3-latest-Linux-x86_64.sh
	-yes to licesnse
	-yes to default location
	-yes - add to PATH

    conda install anaconda-client

    conda create --name osgeoenv python=3.5 

    source activate osgeoenv 
	
    conda install -c conda-forge gdal 
    conda install -c conda-forge tuiview 
    conda install -c conda-forge -c rios rsgislib 
    conda install -c conda-forge -c rios rios 
    conda install -c conda-forge -c rios arcsi 
    conda install -c conda-forge scikit-learn
	

Put scripts into same folder as data

export CPL_ZIP_ENCODING=UTF-8

sh Pre_Processing.sh

#To execute

source activate osgeoenv 

export CPL_ZIP_ENCODING=UTF-8

sh Pre_Processing.sh

# Demo workflow

![Demo workflow](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20demo%20process.jpg)

[Download (graphml)](https://github.com/jncc/dnode/blob/master/docs/Sentinel%20ARD%20demo%20process.graphml)