# Things to look for in a dataset
- sensors for which data is collected
	- resolution of sensor data
	- frequency
	- duration of data
- annotations quantity
- data synchronized?
- weather conditions - snow, rain
- times of the day
- % of duration of day vs night
- Object detection
	- occlusion, truncation instances count
	- no categories


| Dataset | Summary | Primary usecase | Frontal Camera | Stereo camera | Lidar | GNSS | IMU | Radar | Ultrasonic | Weather conditions | Night data |
|---------|---------|-----------------|----------------|---------------|-------|------|-----|-------|------------|--------------------|------------ |
| BDD100K | Crowd-sourced camera + IMU + GNSS dataset in NYC and nearby places. Large camera motion, lower frequency data | Camera based Perception tasks - OD, Tracking, Semantic segmentation, Instance segmentatio. 8 OD classes | yes | no | no | yes | yes | no | no | snow, rain | yes |
| MOT17 | <10 sets of train,test (private) people tracking, Re-Identification datasets | Just Person + camera based object tracking | yes | no | no | no | no | no | no | no | yes |
| MOT20 | more crowded than MOT17 | Just Person + camera based object tracking | yes | no | no | no | no | no | no | no | yes |
| HiEve | Large scale human centric dataset, focussing on crowded and complex events. Different camera views | not sure | yes | no | no | no | no | no | no | no | no |
| CrowdHuman | Occluded + heavily crowded human datasets. IDF1 increase | not sure | yes | no | no | no | no | no | no | no | no |
