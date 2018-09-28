# How to use SimpleBIO  
## Installation:  
First of all, SimpleBIO uses RNetCDF for NetCDF file operations, so you should install RNetCDF by using install.packages(“RNetCDF”) in R, and before which the NetCDF library should be installed, Ubuntu as example, using sudo apt install libnetcdf-dev netcdf-bin.  
  
SimpleBIO can be installed with R CMD INSTALL ./SimpleBIO_1.0_R_x86_64-unknown-linux-gnu.tar.gz  
  
## Usage:  
As SimpleBIO uses MCIP data to calculate the BVOCs emissions, and write the data back into SMOKE outputted NetCDF emission files, so 4 files should be supplied for SimpleBIO:  
* the METCRO2D file from MCIP for meteorological data;   
* the GRIDCRO2D file from MCIP for land use data;   
* the GRIDDOT2D file from MCIP for grid information;  
* the emis3d file from SMOKE for emissions.  

The usage of SimpleBIO was relatively easy, a R script should be created as below:  
  
_library(SimpleBIO)_  
_Calc_SimpleBIO(METCRO2D="/Data/LCW /CMAQ/mcip/201707D2/METCRO2D",_  
               _GRIDCRO2D="/Data/LCW /CMAQ/mcip/201707D2/GRIDCRO2D",_  
               _GRIDDOT2D="/Data/LCW /CMAQ/mcip/201707D2/GRIDDOT2D",_  
               _EMIS3D="/Data/LCW /SMOKE/201707D2/emis3d.ncf",_  
               _BIOREP="/tmp/1707BIO.nc",_  
               _IFINLINE=F,_  
               _UPDSMK=T)_  

It should be noticed that IFINLINE and UPDSMK are optional, and when SMOKE was configured for inline plum raise then IFINLINE should be set as T, and if you don’t want SimpleBIO to change emissions in the emis3d file, you should set UPDSMK as F.  

If SimpleBIO runs without error, you should see information as below.  
![a modeling result of Chengdu in summer](https://github.com/airmonster/SimpleBio/blob/master/results.png?raw=true)  
  
And a report file in NetCDF format stored as BIOREP can be checked.  
 ![isop viewed by ncivew](https://github.com/airmonster/SimpleBio/blob/master/ncview.png?raw=true)  

## Citation:  
_LU Chengwei, ZHOU Zihang, LIU Hefan, et al. Emission of biogenic volatile organic compounds in Sichuan Basin using a dynamic model [J]. Environmental Chemistry, 2018, 37(4):836-842._
