This side discribes the feature extraction on the Keggel data set AXA Driver Telematics.

##Extracted Features:
1. driverId
2. driveId
3. duration
4. distance
5. speedMax
5. speedMedian
5. speedMean
5. speedMeanDeviation
5. speedSd
5. speedMeanDriver (*1)
5. speedSdDriver (*1)
5. accMax
5. accMedian
5. accMean
5. accMeanDeviation
5. accSd
5. accMeanDriver (*1)
5. accSdDriver (*1)
5. angleMedian
5. angleMean
5. turns35P (*2)
5. turns35N (*2)
5. turns70P (*2)
5. turns70N (*2)
5. turns160P (*2)
5. turns160N (*2)
5. turnsBiggerMean (*2)
5. turnsU (*2)
5. stopDriveRatio
5. stops1Sec
5. stops3Sec
5. stops10Sec
5. stops120Sec

(*1) These features are based on all drives of one driver and so equal for each drive a driver. So I am not quite sure, if they are helpful to find outlying drives among a driver.

(*2) These are absolute figures. Should we just divide the counts by the total number of turns (everything bigger then 35deg)!?