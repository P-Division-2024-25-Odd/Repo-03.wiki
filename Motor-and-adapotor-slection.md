# horizontal calculation
.MOTOR SIZING *DIMENSIONS OF RACK

Length = 28.8cm

Breadth = 2.1cm

Height = 1.3cm

Volume(1) = LengthBreadthHeight = 28.8*2.1*1.3 = 78.624 cubic centimeter = 78.6*10^-6cubic meter

*DIMENSIONS OF PINION

Radius = 1.5cm

Volume(2) = 4/33.14(1.5)^3 = 14.13 cubic centimeter = 14.13*10^-6 cubic meter

Volume = Volume(1) + Volume(2) = 78.610^-6 + 14.1310^-6 = 92.73*10^-6 cubic meter

Mass,m = rhovolume

rho = 1330 kgm^-3

m = 1330*92.7310^-6 = 123.33309*10^-6 = 0.123kg

Force, F = mum*g

mu = 0.15

g = 9.81m/s^2

F = 0.15*0.0.123*9.81 = 0.18081N

Torque, T = Fr

r = 28.8cm

T = 5.207*1.5 =7.8109 kgcm

Safety factor = 1.5

T = *1.5 = 7.8109kgcm = 7.81009/2 = 3.92~4

Therefore,the size of DC mlotor required is 30 rpm.

## vertical calculation
1.MOTOR SIZING *DIMENSIONS OF RACK

Length = 28.8cm

Breadth = 2.1cm

Height = 1.3cm

Volume(1) = LengthBreadthHeight = 28.8*2.1*1.3 = 36.3 cubic centimeter = 36.3*10^-6cubic meter

*DIMENSIONS OF PINION

Radius = 2.3cm

Volume(2) = 4/33.14(2.3)^3 = 14.13 cubic centimeter = 14.13*10^-6 cubic meter

Volume = Volume(1) + Volume(2) = 36.310^-6 + 14.1310^-6 = 50.430*10^-6 cubic meter

Mass,m = rhovolume

rho = 1330 kgm^-3

m = 55050.43010^-6 = 277936.5*10^-6 = 0.0277kg

Force, F = mum*g

mu = 0.8

g = 9.81m/s^2

F = 0.80.02779.81 = 0.2177N

Torque, T = Fr

r = 22cm

T = 0.2177*22 = 4.7894 kgcm

Safety factor = 1.5

T = 4.7894*1.5 = 7.1833 kgcm = 7.1833/2 = 3.59~3.6

Therefore,the size of DC mlotor required is 60 rpm.
## Adapter Calculations

2.ADAPTER SIZING

image
We require 2 DC motor

therefore, 300*2 = 600mA @ 12V

(100+80+2+30)ma = 212mA @ 5V

Safety factor = 1.2

therefore, 6001.2 = 720mA @ 12V 2121.2 = 254mA @ 5V

Therefore adapter of 1A and 12V and 1A and 5V is required.

2.ADAPTER SIZING

|DEVICE| VOLTAGE| CURRENT|
|-------|-----|---|
|ESP 32|5V|100MA|
|IR SENSOR|5V|80MA|
|LED Light|5v|2MA|
|LED Display|5v|30MA|
|DCMotor|12v|300mA|
We require 2 DC motor

therefore, 300*2 = 600mA @ 12V

(100+80+2+30)ma = 212mA @ 5V

Safety factor = 1.2

therefore, 6001.2 = 720mA @ 12V 2121.2 = 254mA @ 5V

Therefore adapter of 1A and 12V and 1A and 5V is required.
