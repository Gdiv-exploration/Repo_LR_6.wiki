### 2.1 Use-Case diagram:

![Use case diagram](https://user-images.githubusercontent.com/42719191/47158087-7ae7a280-d308-11e8-94cd-45d3e3023105.PNG)

### 2.1.1 Functions:

|Function 1|Function 2|Function 3|
|----------|----------|----|
|Move|Detection of waste|Detect obstacles|
|Maneuver|Collecting waste|Dodge obstacles|

### 2.2 Black Box Representation:

|Inputs|Outputs|
|----|----|
|**MATERIAL:**|**MATERIAL:** Waste/Pollutants|
|**DATA:** Command/Order|**DATA:** Tracking system|
|**ENERGY:** Battery/Current energy|**ENERGY:** Movement/Sound|

![Black-Box](https://user-images.githubusercontent.com/42719191/47158302-f8abae00-d308-11e8-8a75-a4a65f2398b8.PNG)

### 2.3 Glass Box Representation:

![Glass-Box](https://user-images.githubusercontent.com/42719191/47158381-2abd1000-d309-11e8-8406-1b5ad510827f.PNG)

### 2.4 Morphological Chart:
|Function|Mean 1|Mean 2|Mean 3|mean 4|
|---|----|----|----|----|
|**1.SENSOR**|IR Sensor|------|------|------|
|**2.MOVEMENT**|Propellers|Wheels|Rudder|Track-Belt|
|**3.COLLECTION**|Container|Mesh|------|------|

### 2.5 Solutions for Defined Problem Definitions:

### Concept 1 -
![](https://user-images.githubusercontent.com/42719191/47159064-a1a6d880-d30a-11e8-8220-cb9b08611c00.PNG)

**Description:**
1.	The machine is used to cut the weeds in large quantities and it will be dumped in the waste box.
2.	Through the radio waves transmission, the robot is autonomously controlled.
3.	It has sensors that can detect the waste and the weeds.


### Concept 2 -
![](https://user-images.githubusercontent.com/42719191/47159200-f0547280-d30a-11e8-96a1-cafa551e488c.PNG)

**Description:**
1.	Waste detector detects the waste and opens the collector wall then collects the waste.
2.	Mesh removes extra water from the collector.
3.	When the collector was filled then the sensor gives information to the user.


### Concept 3 -

![](https://user-images.githubusercontent.com/42719191/47159335-43c6c080-d30b-11e8-964f-c82fc98aac52.PNG)

**Description:**
1.	Detects the waste and moves towards it.
2.	The track-belt system collects the waste and stores it in a mesh.
3.	Cutters cut the mesh.
4.	Is highly mobile.


### Concept 4 -

![](https://user-images.githubusercontent.com/42719191/47159536-b637a080-d30b-11e8-98bc-816f879aeb5f.PNG)

**Description:**
1.	The robotic arm of the machine collects the waste and dumps it in the collector.
2.	The cost of the robot is not too expensive.

### 2.6 Concept Selection
**2.6.1 Weight-age of each of the Objectives**

|Objectives|Weightage|
|---|---|
|1. **EFFECTIVENESS**|09|
|2. **ASSEMBLY**|05|
|3. **COST**|05|
|4. **PORTABILITY**|06|
|5. **SAFETY**|03| 

### 2.6.2 PUG Chart:
|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|design Idea 4|
|---|---|---|---|---|
|**Effectiveness**|-|-|Datum|-|
|**Assembly**|+|+|Datum|-|
|**Cost**|- -|-|Datum|-|
|**portability**|++|Datum|+|
|**Safety**|+|+|Datum|+|
|**+ Score**|14|14|-| 09|
|**- Score**|19|14|-| 19|
|**Total**|-5|0|-|-10|

**The best concept is :** **_Concept 3_**

### Justification:

**Design 1**

|Objectives|Score Given|Justification|
|-----|----|----|
|Effectiveness|-|Its not effective than the datum because the cutter and collector are small|
|Assembly|+|It is easy to assemble than the datum because of less moving parts|
|Cost|+|It is cheaper than the datum because it is less expensive to assemble|
|Portability|+|It is very small compared to the datum|
|Safety|+|It appears to be safer than the datum because the size of the cutter is small|

**Design 2**

|Objectives|Score Given|Justification|
|-----|----|----|
|Effectiveness|-|It is not as effective as the datum|
|Assembly|+|It is easy to assemble than the datum as it has less moving parts|
|Cost|-|The machine cost is less because no usage of standard parts|
|Portability|+|The machine is small compared to the datum|
|Safety|+|The machine does not harm the aquatic animals|

**Design 3**

|Objectives|Score Given|Justification|
|---|---|---|
|Effectiveness|...|Datum|
|Assembly|...|Datum|
|Cost|...|Datum|
|Portability|...|Datum|
|Safety|...|Datum|

**Design 4**

|Objectives|Score Given|Justification|
|---|---|---|
|Effectiveness|-|Since the robotic arm for collecting waste is not that effective|
|Assembly|-|It is not easy to assemble because it has many moving parts|
|Cost|-|It is more expensive than the datum|
|Portability|+|It is more portable than the datum|
|Safety|+|It is more safe than the datum|




