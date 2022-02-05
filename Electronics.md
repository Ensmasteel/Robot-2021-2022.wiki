# The electronics inside the robot 

## Quick introduction 

As you may have read on the wiki's first page, the electronics inside the robot may surely be the **most important part** of the robot considering its criticity. On this page you will find documentation about the component we already have, the documentation of already set up circuits and special advice and help in order to set up your own circuits. 

# Table of contents 

- [General considerations about electronics](#general-considerations)
   - [Basic electronics laws](#basic-electronics-laws)
   - [How to correctly design circuits](#how-to-correctly-design-circuits)
   - [How to design PCBs](#how-to-design-pcbs)
   - [How to correctly solder components](#how-to-correctly-solder-components)
- [The general components](#the-general-components)
- [The generally encountered circuits](#the-generally-encountered-circuits)
   - [The voltage divider bridge](#the-voltage-divider-bridge)
   - [The current divider bridge](#the-voltage-divider-bridge)
   - [The H bridge](#the-h-bridge)
- [The power supply circuit](#the-power-supply-circuit)
- [The actuator circuit](#the-actuator-circuit)
- [The sensor circuit](#the-sensor-circuit)

# General considerations about electronics

As you know electronics is the heart of what could make a robot a great one or a total disaster. Good electronics prevent you from power surges, burning out a motor, or basically getting one PCB or a component melted. So in order to get a proper circuit, with good elements at the right place and with the right purpose, please read this wiki !!

### General advice about electronics

1. First, ***DO NOT EVER DO WHAT CROSSES YOUR MIND WITHOUT DESIGNING AND VERIFYING IT !*** An error is easily done when considerinng electronics circuits...
2. Before each circuit conception, do a complete sketch and verify each vavriable within the circuit. 
3. Make it approved by the electro-technician of the laboratory
4. Add the approved sketch and the component informations into the documentation page which contains all the already done circuits
5. Create the complete circuit with solded components, and the PCBs to include inside the robot
6. Test each functionalities of the circuit and make sure it is fully functionnal.

To help you with this task, there are some basics and example of circuits already made by the association's members.

## Basic electronic laws

Suppose you never heard about the Ohm's law, or the Kirshov's laws. Here you can find all you have to know about it. 


### Kirchoff's laws

The well known kirchoff's laws are the basics to know when doing electronics. They enable you to calculate precisely what voltage and current are currently present in each branch of your circuit. Lets start with the Kirchoff's voltage law.


***
#### The Kirchoff's voltage law

The Kirchoff's voltage law states that : 

> *The directed sum of the potential differences around any closed loop is zero.*

To make it clear, here is a little scheme : 

<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/loi_des_mailles.jpg" width="25%" alt="Voltage Law Scheme" class="center">

With this image statement, What we can say its that ***v1 + v2 + v3 - v4 = 0*** in the first loop. Accordingly, in the second loop we can say that ***v3 - v5 = 0***. That said, we have easily calculated <img src="https://render.githubusercontent.com/render/math?math=\color{red}\nu_5"> voltage !

Using this basic law to know what voltage is currently on a device is a **MUST DO**. 

***

#### The Kirchoff's current law 

The Kirchoff's current law states : 
> *The sum of all arithmetic currents arriving to a node is zero. 

A little scheme to better understand : 

<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/Diviseur_de_courant.jpg" width="25%" alt="Current Law Scheme" class="center">

In this case, accordingly to the law, the statement is that i2 + i3 -i1 -i4 = 0. That said, we can now say that i1 + i4 = i2 + i3 ! Thus, combining this law to the precedent one, and the Ohm's law (see below), we can calculate each current !

Knowing how to calculate precisely currents and voltage enable you to correctly dimension circuits and components !!

*** 

### Ohm's Law 

The Ohm's law enables you to connect voltage and current through a resistor. Let we have a current i, a voltage U and a resistor R. Then the Ohm's law states that : 
> *The voltage at bounds of the resistor is the current by the resistance.*

With a little scheme to make it easier : 

<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/loi_ohm.jpg" width="25%" alt="Ohm's Law Scheme" class="center">

In this case this law is modeled by : U = R.i . Combining this law with the two precedent laws enables you to completely dimension circuits !

Now you know the laws, lets talk about designing circuits ! If you don't know anything about the general components in electronics, please have a look to [the dedicated section below](#the-general-components)

## How to correctly design circuits

To design good circuits asks a lot of patience and precision. As an advice, you may follow this list of attention points that have to be done conscientiously : 

1. Defining the purpose of your circuit : is it a power supply circuit? An actuator one? What amount of current do it requires? Those questions are example of what you have to ask yourself before starting designing circuits. 
2. Read the docs ! Reading the technical documentation given with your components is a **MUST DO**. In fact, the documentation gives you a lot of recommendations about circuit and using the component. As an example, the Traco power's doc indicates that the Traco components have to be set with a capacitor to protect the component from current peak !
3. Make a scheme and verifiy each component and value ! Calculating current and voltage in each loop and component will prevent you from a lot of basic errors. You can also make the scheme verified by a pro if necessary.
4. Once your scheme is correct and verified, make you PCB (see the section below for further informations)


## How to design PCBs

**WARNING** : Before designing PCBs be sure you have followed the previous section in order to make correct circuits schemes !

Once you have correct circuits, you'll want to make PCBs for your robot. In order to make it easier, we use [CircuitMaker](https://circuitmaker.com/). This software is very powerful and free to use, but if you have another soft you can also use it ! Do not forget seeing the tutorials about the soft, and start designing you PCBs with it ! 

The new difficulty will be thinking about the wires and connections between elements and cards. Moreover, you'll have to think about component heating! A lot of parameters to think about, but you'll can handle it for sure !

## How to correctly solder components



# The general components

This section is designed to present some of the generally encountered components and they purpose.

## Resistors

The basic component is the resistor. Its a passive component that purpose is to protect other component from high current thanks to it heat dissipation capacity. Moreover, its a basic component used to divide and adapt voltage for other component that are more fragile. The resistance is usually noted R and its unit is the Ohm (noted with a big Omega).

## Capacitors

Another basic component is the capacitor. Its main purpose is to stock energy and protect components from current peaks. The capacity of a capacitor is usually noted C and its unit is the Farad (F). There are different categories of capacitors, distinguished by their technology and capacities : 

- The ceramic ones, the most little capacitors
- The chemical ones, bigger and safer
- The electrolytic ones
- And others


## Inductors 

The inductors works as a high voltage generators inside circuits, and also as a protection against some high voltage fraquency when used as a filter. Some other usages are possible when you consider the magnetic power of those components. 


# The generally encountered circuits

Some circuits are usually used and well documented on the Internet, but we chose to described them anyway. You may find them on already designed circuits for previous robots.

## The voltage divider bridge

A usually used circuit is the voltage divider bridge. Its purpose, as its name indicates, is to divide voltage. This is usually used when entry voltage is too high for further components in the circuit. Here is a little scheme to fully understant how it works :
 
<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/diviseur_tension.jpg" width="25%" alt="Voltage Divider Scheme" class="center">

On that Scheme, we have U the voltage of the entire system, U1 and U2, I the current. Note that the current on the exiting branch is 0. So, using the precedent laws we have : 

> With the Kirchoff's voltage law : U = U1 + U2 ; With the Ohm's law : U = I*(R1 + R2), U1 = I*R1 and U2 = I*R2 ; Combining all we have : I = U/(R1+R2) and then U2 = I*R2 = U * (R2/(R1 + R2)) 

So we can calculate the output voltage. As you may have noticed, in this case the output current is null. But in real, we don't have a null current because we need it to power some other components. In that case, the equivalent resistor is Req = (R2 * R3)/(R2 + R3). And if R2 << R3 then Req ~ R2, so we have approximately the same behavior than with the non charged circuit. 

***
*REMEMBER* that if you need to adapt voltage to a precise component, you have to choose a resistor R2 that is negligeable in front of the charge's resistance. 
***

## The current divider bridge

Less frequent but not unused, the current divider bridge enables you to control the input current. Here is a little scheme : 

<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/diviseur_courant.jpg" width="25%" alt="Current Divider Scheme" class="center">

So, using the same laws as before : 

> With the Kirchoff's voltage law : U1 = U2 = U ; With the Kirchoff's current law : I = I1 + I2 ; With the Ohm's law : Uk = Ik * Rk ; Combining all this : I = I1 + I2 = U*(1/R1 + 1/R2) = U (R1 + R2)/(R1*R2). So I1 = I * R2/(R1 + R2) and I2 = I * R1/(R1+R2) 

We are now able to calculate precisely the current in a circuit branch. We then can adapt the resistance of each branch to be sure the current in that branch is the target one. 
 

## The H bridge

The H-Bridge is especially used in motor power supply circuit because it can invert the current direction. We have the scheme below. 

<img src="https://github.com/Ensmasteel/Robot/blob/master/.github/images/h_bridge.jpg" width="25%" alt="H Bridge Scheme" class="center">

On that scheme we see that if two opposite interruptors are closed, the current is one way, and when we switch, the current goes the other way. That said, we invert the current direction in the charge (in our case the motor), so it run backward or forward when we need it !

# The power supply circuit


# The actuator circuit

# The sensor circuit