# Intro
The ESP reads the loadcell every cycle and controls the pedal position according to the adjusted force-travel curve settings. Any noise in the loadcell reading will cause unwanted microvibrations in the movement, e.g. grainy pedal feel, shaking pedal. Digital filtering can be (and is) applied to reduce the noise, however, it will introduce unwanted latency, which can cause closed loop instability and thus pedal oscillations. Good loadcell rading thus becomes a crucial goal when wanting to achieve a nice behaving pedal. 

# Stable 5V signal
The external Analog to Digital Converter (ADC) converts the analog loadcell reading into a ESP readable digital signal. 

## Good USB cable

[GreatScott](https://youtu.be/ZikvlsVDiQY?si=NYXuXkUrVr_sr_ea)

## Active USB hub

## Smoothing 5V signal with added capacitance


