### 6.1 3D modeling
***

## Individual parts

# 1) Funnel
![funnel 1](https://user-images.githubusercontent.com/105069976/182790874-af95d2c7-e49f-44e0-9326-c0b9d7a6e599.png)

![funnel 2](https://user-images.githubusercontent.com/105069976/182790924-786a83fa-61ef-4c1c-baa4-15ba73755098.png)


# 1) Box

![Box_1](https://user-images.githubusercontent.com/105164076/175817610-9c0c431d-86b0-4af5-abed-939d241b733e.png)

![Box_2](https://user-images.githubusercontent.com/105164076/175817620-11afa94a-ef8f-4e29-8002-8e2b9f443e92.png)

# 2) Container 
![Container_1](https://user-images.githubusercontent.com/105164076/175817643-863ba5e7-6797-4710-bf50-12bcb6815d65.png)

![Container_2](https://user-images.githubusercontent.com/105164076/175817651-41758fa3-a14d-4c49-98fc-ffd64c6c78ca.png)

# 3) Rotating disc
![Disc2_1](https://user-images.githubusercontent.com/105164076/175817667-6eab7e8e-166c-4e98-bfb1-c72fdb1c0886.PNG)

![Disc2_2](https://user-images.githubusercontent.com/105164076/175817694-f62126a2-fd99-4306-bf0d-fc4716c6de70.PNG)

# 4) Passage for moving fasteners
![passage_2](https://user-images.githubusercontent.com/105164076/175817679-ab55fc1f-604e-4944-b830-c830117e5e07.png)

![passage_1](https://user-images.githubusercontent.com/105164076/175817706-93cad5c3-aefb-4705-b93a-03a6e610c7e5.png)

# 5) Hook

![Hook_1](https://user-images.githubusercontent.com/105069976/176622052-65adfd61-c096-4d2f-a3a5-222633fde181.png)

![Hook_2](https://user-images.githubusercontent.com/105069976/176621977-07e86a55-df96-45ed-a2ad-267de0f514c0.png)

# 6) Striker

![Striker_1](https://user-images.githubusercontent.com/105069976/176622337-ce63bc84-2412-417f-b124-07eddc8b933b.png)
![Striker_2](https://user-images.githubusercontent.com/105069976/176622382-6998b5e9-7ff6-44e3-9fa0-ee3bc7947d37.png)



## 6.2 CIRCUIT DIAGRAM 

***


![circuit io](https://user-images.githubusercontent.com/105164076/175804310-163dc0ab-a7ac-4175-b020-8853ccf04e87.png)

##  6.3 FLOW CHART 

***
![flowchart](https://user-images.githubusercontent.com/105069976/176649289-eb4f6640-eacb-4e70-ac07-51d987122aac.png)



##  BILL OF MATERIALS (BOM)

***
|Sl.NO| Parts| Dimension (in mm)|Quantity |Material |
|-----|------|-----------|---------|---------|
|1|Funnel| 1)h=100 d=10 2)h=100 d=20 |2|Polyethylene plastic|
|2|Support for funnel and base| 400x200x5|2|Foam board|
|3|Side cover|200x200x5|2|Foam board|
|4|Back support|150x50x5|2|Foam board|
|5|Front panel|200x400x5|1|Foam board|
|6|Container | 70x50|1|Plastic|
|7|Dispensing pipe|190x20x10|1|Aluminium|
|8|Disc| 1) Hole diameter=10 Disc diameter=25|2|acrylic sheet|
| |    | 2) Hole diameter=20 Disc diameter=50|||
|9|Washer|5x4|2|Nylon|
|10|Striker|h=70 r=5|1|Steel|
|11|L Clamps|30x30|10|Steel|
|12|Nuts and bolts(for clamps)|5|20 each|---|
|13|Nuts and bolts(for dispensing)|4 and 10|25 each|---|
|14|Capacitive touch sensor|---|2|---|
|15|Servo motor|---|2|---|
|16|DC Motor|---|1|---|
|17|Switch buttons|---|2|---|
|18|Labels|30x10|2|Paper|
|19|Arduino Mega 2560|---|1|---|
|20|Resistors(10 k)|---|4|---|
|21|Single strand wires|---|3 bundle|
|22|Connecters|---|10 to 15|---|
|23|Diode Rectifier(1A 50v)|---|1|---|
|24|N-Channel MOSFET 60V 30A |---|1|---|
|25|Hook |---|1|iron|


## 6.5 MOTOR AND BATTERY SIZING OF THE SYSTEM

***

### DC MOTOR

Material used = Steel
* Density of Steel =7.85 g/cm3
* Mass of the load=25*.81(mass of each bolt) +50
                  =70.25g
* d=m/v

* v=π*r^2*h
* v=πx5x5x7≈5497.787mm^3
* v=5.49cm^3

* Mass=dxv
*   =7.84*5.49 g
*    =43.09g

* Total mass=70.25 + 43.09
          =113.34g
* Coefficient of friction =0.3
*  F=m*Coefficient of friction
* F=113.34 x 0.3=34.002 g
* Radius = 5 cm
* Torque=F*r(g-cm)*1.5(Factor of safety)
* Torque=34 x 5 x 1.5 g-cm
* Torque = 0.255 kg-cm
*  1000 rpm motor is required

### For servo motor 1
*  Material used =acrylic sheet
* density of acrylic sheet = 1.185 g/cm3.
* d=m/v
* m=d*v
* v=(4/3xpixr^3)/2
* v=2/3x3.14x2.5^3
* v=32.7 cm^3
* m=1.185*32.7=38.74 g
* F=m*coefficient of friction 
* f=38.74x0.35=13.55 g
* Torque=F*r*1.5(factor of safety)
* T=13.55x3.9x1.5=79.26 g-cm
* T=0.0.7 kg-cm
* servo motor is Tower pro SG-90


### For servo motor 2
*  Material used =acrylic sheet
* density of acrylic sheet = 1.185 g/cm3.
* d=m/v
* m=d*v
* v=(4/3xpixr^3)/2
* v=2/3x3.14x1.25^3
* v=4.09cm^3
* m=1.185*4.09=4.84 g
* F=m*coefficient of friction 
* f=4.84x0.35=1.69 g
* Torque=F*r*1.5(factor of safety)
* T=1.69x1.96x1.5=4.98g-cm
* T=0.004 kg-cm
* servo motor is Tower pro SG-90


### Battery Sizing
* Current required  dc motor  = 300 mA
* Current required servo motor= 650 mA                                                                    
* Servo motors=2
* Total current = 300 + 2x650=1600 mA=1.6 mA
* Current required after after factor of safety 1.2 = 1.2x1.6=1.92A 
* The adapter chosen should be of the rating 12 v and 1.92 A



























































































