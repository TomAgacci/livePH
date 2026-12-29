# livePH
A hardware system of live reading of PH

Tama-PH(tm) | MicroResistors(tm)
Copyright (C) 2026 Maximillian Smith.
CC BY-NC-ND 4.0 International: https://creativecommons.org/licenses/by-nc-nd/4.0/
# Tama-PH SP-100F Rev. 1.4 engineering encyclopedia and machining package
Status: preliminary engineering documentation; not released for fabrication. No physical tests or process qualification have been performed.

## Encyclopedia
Tama-PH: semiconductor pH sensing using an ISFET and Ag/AgCl reference. SP: sub-pico electrical sensing family. SP-100F: independent guarded 100 fA detection target; SP-10F and SP-1F are research targets. MicroResistors: eight-element electrical reference/readout network. Quantity Relay: analog differential output, not a digital relay. Reduction ROM: external immutable conversion algorithms; calibration resides in writable host memory. Accumulator: external sample and charge integration. ISFET: ion-sensitive field effect transistor; pH is negative base-ten logarithm of hydrogen ion activity. Guard: driven conductor near the sensitive input potential; shield: grounded enclosure. TIA: current-to-voltage amplifier. Variance: squared dispersion, not accuracy. ENBW: equivalent noise bandwidth. ADC/DAC: analog/digital conversion. 

## Architecture and revision history
v1.0: absolute pH and eight resistors; SP 1.0: dual electrometers; 1.1: independent calibration; 1.2: rail-to-rail amplifiers and dynamic filter; 1.3: separate pH, coarse drain current and independent leakage channels; 1.4: level-shifted residual and DAC limits. Never route microampere drain current into 10 GOhm TIA. Constant-current mode suppresses drain-current changes; use voltage output for pH, or separately use fixed-bias current characterization mode. No validated transfer from leakage to pH.

## Electrical design
5 V regulated analog rail, 2.5 V reference. Two ADA4530-1 amplifiers, 10 GOhm feedback each, 10 pF provisional compensation. OPA388 differential stage, OPA192 buffer, ADR4525 reference, external ADS1262 ADC. Four 10 kOhm matched resistors form unity difference amplifier. 100 kOhm and 10 uF film filter; 100 ohm output isolation provisional. Separate coarse 100 kOhm TIA with 100 pF provisional compensation, 10 kOhm bias setting at 100 mV for 10 uA if sensor permits. AD5791 baseline DAC external, separate bipolar supplies and buffered references; hold baseline during acquisition. Gains 1/10/100/1000 require actual gain-stage design. See circuit and data files.

## Mathematics and limitations
I_A=(Vref-VA)/RA-IZA; I_B=(Vref-VB)/RB-IZB; deltaI=IA-IB. QOUT=Vref+VB-VA at DC for matched unity stage, subject to clipping. Matched dynamic gain=1e10/((1+0.1s)(1+s)). pH=7+(VABS-V7(T))/b(T), signed calibrated slope. Residual current=(VR-VMID-VZERO)/(G*100k), assuming baseline calibrated. At 10 V DAC span, 20-bit increment 9.536743 uV =95.36743 pA referred to coarse input; gain does not reduce this or upstream noise. At 25 C resistor-only coarse noise 406 fA/sqrt(Hz), independent differential electrometer density 1.815 fA/sqrt(Hz). Ideal cascaded ENBW 0.22727 Hz and resistor-only noise 0.865 fA RMS. Combined 1% settling ~4.71 s. Allocated uncertainty sqrt(99)=9.95 fA, unverified. ADC nominal code size 1.164 nV at +/-2.5 V; not accuracy. 

## Machining and fabrication
The 3 x 3 mm original chip size is aspirational; discrete prototype is a separate board assembly. Mechanical drawings in this package are proposed interface dimensions, not release drawings. No CNC G-code, semiconductor masks, Gerber or process design kit is supplied. Select actual sensor, electrode, seals and connectors before machining. PEEK/PTFE wetted body, isolated dry electronics, replaceable reference, bubble avoidance. Ambient-pressure water testing only until pressure and chemistry qualified. No safety-critical use. PCB high impedance nodes require PTFE standoffs, driven guards, low-leakage laminate, cleaning and shielding. 

## Validation
Calibrate each feedback resistance and zero at temperature; inject +/-100 fA using calibrated 100 pF ramp at +/-1 mV/s. Target corrected zero <=20 fA, RMS <=10 fA, variance <=100 fA^2. Verify clipping of both channels and differential stage. Calibrate pH with certified 4/7/10 buffers at sample temperature, independent checks; target +/-0.1 pH. Record actual bandwidth, drift, humidity and uncertainty. No claimed laboratory results.

## License and trademarks
Original project documentation is designated CC Attribution-NonCommercial-NoDerivatives 4.0 International, subject to rights held by the named licensor. Noncommercial sharing of unmodified material with attribution is permitted under official terms; distribution of adapted material is not permitted. The license grants no patent or trademark rights and does not restrict uncopyrightable facts or independent implementation where copyright does not apply. Tama-PH(tm) and MicroResistors(tm) are project trademark designations, not assertions of registration. Quantity Relay and Reduction ROM are project terminology. Third-party marks and datasheets retain their respective rights. No warranty. Official legal code: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en

## References
https://www.analog.com/en/resources/reference-designs/circuits-from-the-lab/cn0407.html
https://www.analog.com/en/products/ada4530-1.html
https://www.analog.com/en/products/ad5791.html
https://www.ti.com/product/OPA388
https://www.ti.com/product/OPA192
https://www.ti.com/product/ADS1262
