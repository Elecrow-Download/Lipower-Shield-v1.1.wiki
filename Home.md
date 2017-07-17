You may need this item if you want to power your Arduino with a 3.7v LiPo battery to make it become a portable device. It made up of a 'power cell' and 'fuel gauge', it allows you to connect a 3.7v single cell Lithium polymer battery which it will boost up to 5V and connect to the Arduino board's 5V pin. The onboard MAX17043G+U IC is connected to the I2C lines (A4 and A5) so that your project can monitor it’s own power supply. The configurable alert interrupt pin on the MAX17043G+U IC is broken out to D2 which will activate when the LiPo gets to 32% or lower. The charging circuit is configured to charge the LiPo at 500mA and there is a mini-USB port on the shield which allows you to charge the battery from a USB power source.

![1](https://www.elecrow.com/wiki/images/thumb/c/c8/LiPower_Shield.jpg/500px-LiPower_Shield.jpg)

Features

Power monitoring.

Compatible with 3.7v LiPo battery.

Specifications

Item	Min	Typical	Max	Unit

Output Voltage	4.8	5.0	5.2	VDC

Current	2	-	800	mA

Dimension(with antenna)	Arduino shield	mm

Net Weight	20±2	g

Interface Function

![2](https://www.elecrow.com/wiki/images/thumb/8/8b/LiPower_Shield1.jpg/600px-LiPower_Shield1.jpg)

Mini USB port - Supply power for battery charge circuit.

Battery charge port - you can connect the 3.7 v lipower battery to it.

Switch - Switch to control battery charging and discharging.

5V out put - power out put.

Usage

Charge battery

You need a mini usb cable, connect it to 5v power, and switch pull to 'CHG', the red led will be light up and shows that it chageing battery now.

![](https://www.elecrow.com/wiki/images/thumb/d/dc/LiPower_Shield4.jpg/600px-LiPower_Shield4.jpg)

Supply power for Arduino

Switch pull to 'ON' and put the lipower shield onto the Arduino, it will work independently.

![](https://www.elecrow.com/wiki/images/thumb/d/d5/LiPower_Shield3.jpg/600px-LiPower_Shield3.jpg)

The on-board MAX17043G+U IC is connected to the I2C lines (A4 and A5) so that your project can monitor it’s own power supply. The configurable alert interrupt pin on the MAX17043G+U IC is broken out to D2 which will activate when the LiPo gets to 32% or lower. 
First you need to connect the Arduino to computer and upload the power detecting demo to it, and then pull the switch into the "ON" side.

![](https://www.elecrow.com/wiki/images/thumb/4/4e/LiPower_Shield5.jpg/600px-LiPower_Shield5.jpg)

Then open your serial monitor and set the baud rate at 9600, observe the output.

![](https://www.elecrow.com/wiki/images/b/b0/LiPower_Shield6.png)






