Welcome to the integrator wiki!
This device acts as a front end signal conditioner for guitar pickup measurements. It features an adjustable high impedance input circuit, preamplifier, an integration function, and a line driver amplifier. These are implemented with a single quad JFET operational amplifier. It is designed to be used with a PC sound card or PC oscilloscope and measurement software.

Electrically, a pickup has an LCR circuit response, which can be determined either by directly measuring the two terminal impedance, or by measuring the output response when an external magnetic excitation signal is applied. This system uses an excitation coil. I use about 50 turns of AWG#26 magnet wire on a humbucker bobbin, but any similar coil should work. The coil is placed in proximity to the pickup under test, and the pickup is connected to the integrator board input.

Here is a typical test system:
![](https://github.com/KenWillmott/integrator/blob/master/advanced_measurement_3.png)

A Bode plot (frequency vs. amplitude) is produced for the three positions of the input load switch:
1. no load (actually 11M ohm and about 10pF)
2. loaded (200k ohm, 470pF)
3. inductance test load (11M ohm, 4700pF)

![](https://github.com/KenWillmott/integrator/blob/master/Spectrum.png)

The amplitude response of the tester diminishes gradually below 100Hz, and details over 10kHz rarely matter, so the results are usually presented for 100Hz-10kHz:

![](https://github.com/KenWillmott/integrator/blob/master/Spectrum_detail.png)

The peak frequency of the inductance test (here 900Hz) can be used to approximate the inductance value, as the pickup internal capacitance is swamped by the 4700pF test load. The unloaded plot can be examined to determine resonant frequency, inherent Q and eddy current losses. The loaded plot (light blue) approximates how the pickup will respond in an actual guitar circuit, because the 200k/470pF test load simulates a volume/tone control and cable combination.

When values from the plot are entered into an analysis spreadsheet, along with the DC resistance, the pickup capacitance, inductance, and estimates of the eddy current losses can be calculated:

![](https://github.com/KenWillmott/integrator/blob/master/spreadsheet.png)

Here is the integrator device schematic:

![](https://github.com/KenWillmott/integrator/blob/master/board_V5.8-schematic.png)

