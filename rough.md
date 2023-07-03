 ### 6.1 LOAD ON SERVO MOTOR

### For Pill container
radius of pill container=1.5cm

height of pill container=10cm

density of pill container=1.38g/cm^3

volume of the pill container=pi * r * r *h

                            =3.14 *1.5 *1.5 *10
                            =70.65cm^3
Mass =volume *density
     
     =70.65 *1.38
     =97.497g
     =0.09749kg
### for foam sheet
length=5cm

breadth=5cm

height=5mm=0.5cm

density =0.42g/cm^3

volume=l *b *h

     =5 *5 *0.5
     =12.5cm^3
mass=volume *density

    =12.5 * 0.42
    =5.25g
    =0.00525kg

total mass=0.09749+0.00525
          =0.10274kg

force=coefficient friction *mass *gravity

     =0.2 *0.10274 *9.8
     =0.2012kg *9.806
     =1.97N

Torque=force *r *fos

      =1.97 *0.02 *1.2
      =0.04728 N-m
      =0.04728/0.098
      =0.489 kg-cm

### 6.2 LOAD ON DC MOTOR
### for cotton container
length=15cm 

breadth=5cm

height=5cm

volume=l *b *h
     
     =15 *5 *5
     =375cm^3

Density =1.19g/cm^3

mass=volume *density
    
    =375 *1.19
    =446.25g
    =0.44625kg

### For conveyor belt

Length=25cm

breadth=7cm

height=5cm

volume=l *b *h
      
      =25 *7 *5
      =875cm^3

Density =1.15g/cm^3

Mass= volume *density

    =875 *1.15
    =1006.25g
    =1.0062 kg

### For shafts

Radius =0.5cm h=5cm

Volume=pi *r *r *h

      =3.14 *0.5 *0.5 *5
      =3.925cm^3

density=1.2g/cm^3

Mass =volume*density

    =3.925 *1.2
    =4.71g
    =0.00471kg
for 2 shafts
 
    = 0.00471 *2
    =0.00942kg

Total mass =0.44625+1.00625+0.00942
           =1.46192 kg

force= coefficient friction *mass *gravity

     =0.2 *1.46 *9.8
     =2.8616 kg
     =2.8616 *9.806
     =28.06 N

Torque = force *r *fos

       =28.06 *5 *10^-3 *1.2
       =0.168 N-m
       =0.168/0.098
       =1.71kg-cm

### POWER CALCULATIONS

|COMPONENT|VOLTAGE|CURRENT|POWER|
|---------|-------|-------|-----|
|ServomotorSG90|6V|250mA|P=V *I=6 *0.25=1.5watt|
|arduino mega 2560|5V|60mA|P=V *I=5 *0.06=0.3watt|
|DC motor|12V|300mA|P=V *I=12 *0.3=3.6watt|

Total power consumptions = (2 *1.5)+(1 *0.3)+(1 *3.6) 
  
                         =6.9watts
                         ~7 watts






 

