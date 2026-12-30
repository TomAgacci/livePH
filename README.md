# livePH
A hardware system of live reading of PH

Tama-PH(tm) | MicroResistors(tm)
Copyright (C) 2026 Maximillian Smith
CC BY-NC-ND 4.0 International: https://creativecommons.org/licenses/by-nc-nd/4.0/
# Tama-PH SP-100F-NI Rev. 1.5 encyclopedia
Reconstructed engineering package from conversation and original supplied concept; not a fabrication release. v1.0 absolute pH; SP1.0 dual electrometers; 1.1 independent calibration; 1.2 rail-to-rail amplifiers; 1.3 separate current and pH paths; 1.4 level-shifted residual; 1.5 noise immunity. Tama-PH is ISFET semiconductor pH sensing; SP-100F targets 100 fA independent current detection, SP-10F and SP-1F research only. MicroResistors is eight-element analog network; Quantity Relay is analog output; Reduction ROM is external numerical processing; accumulator external. ISFET is ion-sensitive field effect transistor; TIA converts current to voltage; guard reduces leakage, grounded shield reduces electric field pickup; ENBW is equivalent noise bandwidth; variance is dispersion not accuracy. No internal digital memory. No validated current-to-pH relationship.

# Circuit specification
5 V analog, 2.5 V ADR4525 reference. U1/U2 ADA4530-1: plus at VREF, minus at respective current input, 10 GOhm and 10 pF parallel feedback; separate driven guards. U3 OPA388: VA via MR3 to minus, MR4 feedback, VB via MR5 to plus, MR6 from plus to VREF; all 10 kOhm matched 0.01% ratio target. U4 OPA192: MR7 100 kOhm from U3 output to plus, C3 10 uF film to ground, minus tied to output; MR8 100 Ohm output isolation provisional. ADC ADS1262 external measures VA/VB/QOUT relative to VREF, verify common-mode and settling. Compensation, ADC drive and bias servo need simulation. Independent channel range +/-200 pA; differential +/-200 pA subject to both channel limits. No direct ISFET drain connection to 10 GOhm input.
ISFET bias candidate: 10 kOhm current setting at 100 mV =10 uA, VDS 100 mV only if sensor permits. Constant-current mode measures pH via voltage; fixed-bias mode for current change characterization. Coarse TIA 100 kOhm, 100 pF provisional, baseline DAC AD5791 with separate bipolar supplies/buffered references. Gains 1,10,100,1000 need implemented gain stage. Hold baseline during acquisition. Independent leakage path applies to truly low-current transducers, not full drain current.

# Equations and data
IA=(VREF-VA)/RA-IZA; IB=(VREF-VB)/RB-IZB; deltaI=IA-IB. QOUT=VREF+VB-VA (DC nominal). Matched transimpedance 1e10 V/A. 100 fA ->1 mV. Dynamic gain 1e10/((1+0.1s)(1+s)). pH=7+(VABS-V7(T))/b(T), signed calibrated slope. Coarse V=VREF-ID*100k. Residual VR=VMID+G*(VBASE-VC); deltaI=(VR-VMID-VZERO)/(G*100k) with calibrated baseline. 10 V 20-bit DAC step 9.536743 uV =95.36743 pA at coarse input. Coarse resistor noise 406 fA/sqrt(Hz) at 25 C; gain does not remove noise. ADC 32-bit ideal code 1.164 nV at +/-2.5 V, not accuracy. Variance=sum((I-mean)^2)/(N-1), N>=2. Integrated charge=sum(I*dt). Effective sample count accounts for correlation. Allocated uncertainty sqrt(99)=9.95 fA, unverified.

# Noise immunity Rev. 1.5
Keep independent driven guards around each input, including PCB guard planes and via fences. Triax center = signal, inner shield = driven guard, outer shield = chassis per grounding plan. Never short guard outputs together or to chassis. Use grounded metal enclosure, low-leakage PCB laminate (Rogers 4350B candidate), PTFE supports, clean dry surfaces, fixed low-noise cables, wet/dry separation. Keep motors and switching converters distant; minimize loop area. No unqualified TVS or RC shunts on femtoampere inputs. Separate analog/digital supply returns and isolate host communication as needed; quiet acquisition, fixed DAC baseline, 100 nF local and 10 uF bulk bypass. ADS1262 gain 1 initially, 10 SPS sinc4 candidate for 50/60 Hz rejection, verify datasheet and clock tolerance, multiplex settling and per-channel rate. Preserve raw samples and flag disturbances, do not silently remove real transients. Match channel filtering and timestamps.
Analog transfer H(f)=1/[(1+j2*pi*f*0.1)(1+j2*pi*f*1)]. Applies only to signals before both poles; downstream pickup and saturation defeat assumed attenuation. ENBW=1/(4*(0.1+1))=0.22727 Hz; ideal differential resistor noise 0.865 fA RMS. Use >=8 seconds settling after gain or baseline changes plus ADC settling. At 60 Hz, 1 fF parasitic coupling and 1 V RMS imply 377 fA RMS before filtering. Noise target <=10 fA RMS, added interference <=5 fA RMS, corrected zero <=20 fA. 1 V common-mode to 50 uV residual requires 86 dB CMRR; resistor matching alone does not guarantee this. Test quiet vs controlled isolated low-voltage 50/60 Hz interference, cable movement, host traffic, ripple and humidity, with calibrated 100 fA injection. No mains connection to test inputs. Record overload, drift, actual bandwidth and recovery. Formal EMC testing requires a qualified lab; no immunity certification claimed.
References: https://www.analog.com/en/products/ada4530-1.html ; https://www.analog.com/en/resources/reference-designs/circuits-from-the-lab/cn0407.html ; https://www.ti.com/product/ADS1262

# Mechanical and machining specification (preliminary)
Illustrative bench stock envelope 60 x 40 x 20 mm, PEEK/PTFE wetted body candidate. Datum A bottom, B long side, C short side. Sensor, seals and fittings must be selected before hole, thread or seal dimensions released. Replaceable reference port, bubble avoidance, isolated dry shielded compartment, conductive chassis seams, guarded cable entry and strain relief. Ambient-pressure water testing only until chemical and pressure qualification. Original 3 x 3 mm chip aspirational. No CNC toolpaths, masks, Gerber or fabrication-ready drawings.

# Reduction ROM
External host stores writable calibrations separately from immutable algorithm. Registers 0x00–0x12: VA, VB, differential voltage, current, mean, variance, SD, charge, temperature, pH, uncertainty, status, zero A/B, RA/RB, reference, count, effective count. 0x13–0x1C: drain current, VDS, baseline, residual, gain, DAC code, leakage, drift, bandwidth, servo status. Add 0x1D noise RMS fA, 0x1E interference RMS fA, 0x1F immunity status flags (overload, disturbance, unsettled, missing calibration). Preserve raw data.

# Test plan
Calibrate independent channel zeros/resistors at temperature; inject +/-100 fA using calibrated 100 pF ramp at +/-1 mV/s. Verify noise <=10 fA RMS, variance <=100 fA^2, corrected zero <=20 fA. Check both channels and differential clipping, drift, 20–30 C and humidity, interference and settling per NOISE_IMMUNITY.md. Calibrate pH with certified 4/7/10 buffers at sample temperature, independent check +/-0.1 pH target. Record results; none measured yet.

# License and trademarks
Original project documentation designated Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International, to extent rights held by licensor. Noncommercial unmodified sharing with attribution permitted subject to official terms. Distribution of adapted material not permitted. No patent or trademark license; uncopyrightable facts not restricted. Tama-PH(tm), MicroResistors(tm) are project trademark designations, not assertions of registration. Quantity Relay and Reduction ROM are project terminology. Third-party marks and materials remain subject to their own rights. No warranty. Legal code: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en


OLD
--------------------------------------------------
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
