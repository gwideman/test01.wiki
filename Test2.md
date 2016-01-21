# Getting To Know The IOIO-OTG Board

> This page contains information regarding the IOIO-OTG board. For information on the original (V1) IOIO board, please visit [This page](Getting-To-Know-The-Board).

## Overview
The IOIO-OTG board contains the following components:

1.  **USB connector** (micro-AB, female): Used to connect to host computer, an Android device or a Bluetooth dongle.
2.  **Power jack** (2-pin JST, female): Used for power supply to the board. Voltage between 5V-15V should be supplied.
3.  **GND pins** (10 pins): Ground connection.
4.  **VIN pins** (3 pins): Used for outputting the supply voltage to your circuit, or as an alternative input to the power jack.
5.  **5V pins** (3 pins): 5V output from the on-board regulator, which can be used in your circuit.
6.  **3.3V pins** (3 pins): 3.3V from the on-board regulator, which can be used in your circuit.
7.  **I/O pins** (46 pins, numbered 1-46): General purpose I/O pins. Some have special functions, see below.
8.  **PWR LED** (red): Lights when the IOIO is getting power.
9.  **STAT LED** (yellow): General purpose on-board LED, under application control.
10.  **MCLR pin**: Not normally used. Its purpose is for programming new bootloader firmware on the IOIO board.
11.  **BOOT pin**: Special pin used for getting the IOIO into bootloader mode on power-up. Note that this pin is shared with the stat LED.
12. **Charge current trimmer (CHG)**: Adjusts the amount of current supplied on the VBUS line of the USB when acting as a USB host. Typically used in battery-powered application with Android to prevent the Android from draining the battery quickly. Turning in the (+) direction increases charge current.
13. **Host switch**: In "A" mode, the IOIO-OTG will detect whether it should act as host or as device automatically, according to whichever USB connector is plugged in (micro-A or micro-B). To support non-standard USB cables or adapters that use micro-B type, move the switch to the "H" position to force host mode.

![IOIO-OTG Board](https://lh4.googleusercontent.com/-9LOoln07nQA/UQHn5Ll7esI/AAAAAAAAnLk/UrZ8ZakNXyA/s672/ioio-otg-guide.jpg)

## I/O Pins
The I/O pins are the essence of the IOIO. They are used to connect to external circuits using different interfaces.
The common denominator to all pins is that they can all serve as 3.3V [digital inputs](Digital-IO) or 3.3V [digital outputs](Digital-IO). In addition, many of the pins are capable of other functions as detailed in the table at the bottom of this page.

For convenience, the common pin functions are presented graphically on the bottom of the board, with a legend:

- Pins surrounded by a square can be used as analog inputs (3.3V). For more details, see [Analog Input](Analog-Input).
- Pins surrounded by a circle are 5V-tolerant, i.e. can be used as 5V logic inputs or product 5V logic output when used in open-drain mode with the help of a pull-up resistor. For more details, see [Digital I/O](Digital-IO).
- Pins marked with "P" can be used as peripheral inputs and outputs. Mainly, this includes [PWM](PWM-Output), [Pulse Input](Pulse-Input), [UART](UART), and [SPI](SPI).
- The pin marked with "Pi" can be used as peripheral input (but not output).
- Pins marked with DAx and CLx are used for [TWI](TWI).


## Detailed Pin Function Table

This table applies to IOIO-OTG (V2.0) boards.<br>
Specific design files in EAGLE format can be downloaded [[here|https://github.com/ytai/ioio/tree/master/hardware]].

####Legend:
- A/D: pin can be used as analog input
- I2C: pin can be used as I²C: DAx - data pin if I²C module number x, CLx - clock pin if I²C module number x
- PPSi: pin can be used as input for remappable peripherals (input capture, UART, SPI)
- PPSo: pin can be used as output for remappable peripherals (UART, SPI, comparator output)
- 5V: pin is 5V tolerant: can be used as 5V input or 5V output in open-drain mode
- Comp: pin can be used as comparator input number as specified
- Prog: pin can be used for ICSP: use Vpp and either C1/D1, C2/D2 or C3/D3 which are clock and data, respectively

####Note:
All pins can be used as digital input / output (GPIO)

<table><tbody>
<tr><th>IO 
IO pin</th><th>A/D</th><th>I²C</th><th>PP
Si</th><th>PP
So</th><th>5V</th><th>Co
mp.</th><th>Pr
og.</th><th>PIC pin</th><th>PIC function</th></tr>
<tr><td>1</td><td></td><td>DA1</td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>31</td><td>SDA2/RP10/GD4/CN17/RF4</td></tr>
<tr><td>2</td><td></td><td>CL1</td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>32</td><td>SCL2/RP17/GD5/CN18/RF5</td></tr>
<tr><td>3</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>42</td><td>RTCC/DMLN/RP2/CN53/RD8</td></tr>
<tr><td>4</td><td></td><td>DA0</td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>43</td><td>DPLN/SDA1/RP4/GD8/CN54/RD9</td></tr>
<tr><td>5</td><td></td><td>CL0</td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>44</td><td>SCL1/RP3/GD6/CN55/RD10</td></tr>
<tr><td>6</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>45</td><td>RP12/GD7/CN56/RD11</td></tr>
<tr><td>7</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>46</td><td>DMH/RP11/INT0/CN49/RD0</td></tr>
<tr><td>8</td><td></td><td></td><td></td><td></td><td></td><td>3D</td><td></td><td>47</td><td>SOSCI/C3IND/CN1/RC13</td></tr>
<tr><td>9</td><td></td><td></td><td>Y</td><td></td><td></td><td>3C</td><td></td><td>48</td><td>SOSCO/SCLKI/T1CK/C3INC/RPI37/CN0/RC14</td></tr>
<tr><td>10</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>49</td><td>VCPCON/RP24/GD9/VBUSCHG/CN50/RD1</td></tr>
<tr><td>11</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>50</td><td>DPH/RP23/CN51/RD2</td></tr>
<tr><td>12</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>51</td><td>RP22/GEN/CN52/RD3</td></tr>
<tr><td>13</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>52</td><td>RP25/GCLK/CN13/RD4</td></tr>
<tr><td>14</td><td></td><td></td><td>Y</td><td>Y</td><td>Y</td><td></td><td></td><td>53</td><td>RP20/GPWR/CN14/RD5</td></tr>
<tr><td>15</td><td></td><td></td><td></td><td></td><td></td><td>3B</td><td></td><td>54</td><td>C3INB/CN15/RD6</td></tr>
<tr><td>16</td><td></td><td></td><td></td><td></td><td></td><td>3A</td><td></td><td>55</td><td>C3INA/SESSEND/CN16/RD7</td></tr>
<tr><td>17</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>58</td><td>GD10/VBUSST/VCMPST1/VBUSVLD/CN68/RF0</td></tr>
<tr><td>18</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>59</td><td>GD11/VCMPST2/SESSVLD/CN69/RF1</td></tr>
<tr><td>19</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>60</td><td>GD0/CN58/RE0</td></tr>
<tr><td>20</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>61</td><td>GD1/CN59/RE1</td></tr>
<tr><td>21</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>62</td><td>GD2/CN60/RE2</td></tr>
<tr><td>22</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>63</td><td>GD3/CN61/RE3</td></tr>
<tr><td>23</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>64</td><td>HSYNC/CN62/RE4</td></tr>
<tr><td>24</td><td></td><td></td><td></td><td></td><td>Y</td><td></td><td></td><td>1</td><td>VSYNC/CN63/RE5</td></tr>
<tr><td>25</td><td></td><td>CL2</td><td></td><td></td><td>Y</td><td></td><td></td><td>2</td><td>GD12/SCL3/CN64/RE6</td></tr>
<tr><td>26</td><td></td><td>DA2</td><td></td><td></td><td>Y</td><td></td><td></td><td>3</td><td>GD13/SDA3/CN65/RE7</td></tr>
<tr><td>27</td><td></td><td></td><td>Y</td><td>Y</td><td></td><td>1D</td><td></td><td>4</td><td>C1IND/RP21/CN8/RG6</td></tr>
<tr><td>28</td><td></td><td></td><td>Y</td><td>Y</td><td></td><td>1C</td><td></td><td>5</td><td>C1INC/RP26/CN9/RG7</td></tr>
<tr><td>29</td><td></td><td></td><td>Y</td><td>Y</td><td></td><td>2D</td><td></td><td>6</td><td>C2IND/RP19/GD14/CN10/RG8</td></tr>
<tr><td>30</td><td></td><td></td><td>Y</td><td>Y</td><td></td><td>2C</td><td></td><td>8</td><td>C2INC/RP27/GD15/CN11/RG9</td></tr>
<tr><td>31</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td>1A</td><td>C3</td><td>11</td><td>PGEC3/AN5/C1INA/VBUSON/RP18/CN7/RB5</td></tr>
<tr><td>32</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td>1B</td><td>D3</td><td>12</td><td>PGED3/AN4/C1INB/USBOEN/RP28/CN6/RB4</td></tr>
<tr><td>33</td><td>Y</td><td></td><td></td><td></td><td></td><td>2A</td><td></td><td>13</td><td>AN3/C2INA/VPIO/CN5/RB3</td></tr>
<tr><td>34</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td>2B</td><td></td><td>14</td><td>AN2/C2INB/VMIO/RP13/CN4/RB2</td></tr>
<tr><td>35</td><td>Y (ref +)</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td>C1</td><td>15</td><td>PGEC1/AN1/VREF-/RP1/CN3/RB1</td></tr>
<tr><td>36</td><td>Y (ref -)</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td>D1</td><td>16</td><td>PGED1/AN0/VREF+/RP0/CN2/RB0</td></tr>
<tr><td>37</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td>C2</td><td>17</td><td>PGEC2/AN6/RP6/CN24/RB6</td></tr>
<tr><td>38</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td>D2</td><td>18</td><td>PGED2/AN7/RP7/RCV/CN25/RB7</td></tr>
<tr><td>39</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td></td><td>21</td><td>AN8/RP8/CN26/RB8</td></tr>
<tr><td>40</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td></td><td>22</td><td>AN9/RP9/CN27/RB9</td></tr>
<tr><td>41</td><td>Y</td><td></td><td></td><td></td><td></td><td></td><td></td><td>23</td><td>TMS/CVREF/AN10/CN28/RB10</td></tr>
<tr><td>42</td><td>Y</td><td></td><td></td><td></td><td></td><td></td><td></td><td>24</td><td>TDO/AN11/CN29/RB11</td></tr>
<tr><td>43</td><td>Y</td><td></td><td></td><td></td><td></td><td></td><td></td><td>27</td><td>TCK/AN12/CTEDG2/CN30/RB12</td></tr>
<tr><td>44</td><td>Y</td><td></td><td></td><td></td><td></td><td></td><td></td><td>28</td><td>TDI/AN13/CTEDG1/CN31/RB13</td></tr>
<tr><td>45</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td></td><td>29</td><td>AN14/CTPLS/RP14/CN32/RB14</td></tr>
<tr><td>46</td><td>Y</td><td></td><td>Y</td><td>Y</td><td></td><td></td><td></td><td>30</td><td>AN15/RP29/REFO/CN12/RB15</td></tr>
<tr><td>stat LED / boot</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>39</td><td>OSCI/CLKI/CN23/RC12</td></tr>
<tr><td>mclr</td><td></td><td></td><td></td><td></td><td></td><td></td><td>Vpp</td><td>7</td><td>MCLR</td></tr>
</tbody></table>