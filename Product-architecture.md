
# Clustering of associated functions and sub-functions into module chunks.
![jgkjgjh](https://github.com/G-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(48).png)

# component hierarchy
![ytjytgjhgj](https://github.com/G-division-2019-2020-odd/Repo-10/blob/master/Screenshot%20(47).png)





# Interaction details of subsystems
|||holding unit|indication unit|
|-------------|--------|------------|--------------|
|carving unit|energy|yes|yes|
||data|no|no|
||material|yes|no|
||spatial|yes|no|

* When the switch is turned on the power supply is connected to the carving unit , further which supplies energy to other  subsystems.
* carving unit sends signals to the detection unit.
* carving on wax is possible by interaction material between carving unit and holding unit.
* carving unit and holding unit both share the spatial arrangement for carving.

|||carving unit|indication unit|
|--------|--------|------------|---------------|
|holding unit|Energy|no|no|
||Data|no|no|
||Material|yes|no|
||Spatial|yes|no|

* holding unit sends signals to the detection unit.

|||holding unit|carving unit|
|----|-----|---------|---------|
|indication unit|Energy|no|no|
||Data|no|no|
||Material|no|no|
||Spatial|no|no|

* data is shared between indication and detection unit.

