# gfs
gfs f03 forecast, about 62 minutes of delay for the initialization of 03z cycle
```
/lfs5/BMC/nrtrr/NCO_data/gfs/gfs.20240721/00/gfs.t00z.pgrb2.0p25.f000 -> /public/data/grids/gfs/0p25deg/grib2/2420300000000
```
```
stat /public/data/grids/gfs/0p25deg/grib2/2420300000003
Access: 2024-07-21 04:02:06.000000000 +0000
Modify: 2024-07-21 03:46:34.000000000 +0000
Change: 2024-07-21 04:01:23.000000000 +0000
 Birth: 2024-07-21 03:51:15.000000000 +0000
```

# lbc  
For GFS 6 hourly data, lbc runs at 00,06,12,18z.   
Take 00z as an example, it uses 18z GFS forecasts. As 00z lbc will serve lbcs for 00-06z, so if `FCST_LENGTH_HRS = 12, LBC_OFFSET_HRS =6, LBC_LENGTH_HRS = FCST_LENGTH_HRS + 6 = 18` and it corresponds to f006~f024 GFS fcsts.
