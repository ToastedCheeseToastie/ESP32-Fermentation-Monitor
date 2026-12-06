I've built a fermentation monitoring system using an ESP32 and a load cell to monitor the mass loss associated with CO₂ production during fermentation. The intention is to use mass loss and temperature data to monitor fermentation progress and potentially estimate the alcohol content.

Unfortunately, I've been experiencing significant fluctuations and drift in the load cell measurements, and I'm struggling to identify the root cause. I would appreciate some advice from anyone with experience using load cells for long-term monitoring applications.
System setup
The system consists of:
- Load cell: Single CZL601 aluminium-alloy load cell, rated for 10 kg.
- Amplifier: HX711 load cell amplifier.
- Microcontroller: Standard ESP32 development module.
- Power supply: 5 V USB.
- Data pin (DOUT): GPIO 18.
- Clock pin (SCK): GPIO 19.
- Mechanical construction: Plywood weighing platform.
- Temperature monitoring: Temperature sensor attached to the outside of the fermentation vessel.
- Fermentation vessel: Glass demijohn with an airlock.
- Data logging: Both the calculated mass and raw ADC readings are recorded.
One potentially important detail is that I have not connected the yellow shielding wire from the load cell to ground. It has simply been left disconnected and hanging freely. I'm unsure whether this could be contributing to the measurement instability.

The load cell's specified excitation voltage is reportedly 9–12 V DC, whereas the HX711 module is powered by a 5 V USB supply. I am also interested in whether this could contribute to the observed behaviour.

I've attached photographs of the setup, including the electronics, weighing platform and fermentation vessel.
The problem
The system initially appears to work well, but over extended periods, the recorded mass fluctuates significantly. These fluctuations range from a few grams to several hundred grams, occasionally exceeding 1 kg.

The readings sometimes stabilise for extended periods before suddenly shifting to a different value. They can subsequently recover without any deliberate intervention.

Interestingly, during stable periods, the system demonstrates relatively good repeatability. For example, 15 consecutive measurements under a load of approximately 5.8 kg varied by only 3.5 g, which may also include genuine mass loss from fermentation.

The system is operating at approximately 50–60% of the load cell's rated capacity during normal fermentation monitoring.
Fermentation history and known interventions
The vessel was deliberately interfered with on the following occasions:
Date	Time	Intervention
31 October	10:00–12:00	Added 2.5 g of yeast in 100 ml of solution.
6 November	10:00–12:00	Added a further 200 g of yeast nutrient mixture.
6 December	Unspecified	Removed the vessel from the balance, racked and prepared for bottling.The additional yeast and nutrient were introduced because fermentation appeared to have stalled. I suspect this was due to either low temperatures or an imbalance in the acidity of the mixture.

When the mixture was racked on 6 December, the hydrometer reading was approximately 1.000 SG.

These interventions should explain some of the discontinuities in the data, but not the substantial fluctuations observed during periods when the vessel was left undisturbed.
