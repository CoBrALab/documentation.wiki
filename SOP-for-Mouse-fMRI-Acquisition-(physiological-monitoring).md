# Purpose of this SOP:
This document describes the mouse set-up and physiological monitoring. It will not go over the anesthesia protocol in detail(there is already an SOP for this) or the MRI sequence (this aspect is still under development).  

# Part 1: Why physiological monitoring is important.
When we acquire fMRI data, we are essentially detecting changes in blood oxygenation (BOLD). We are assuming that local temporal variation in blood oxygenation is primarily due to neural activity, but in reality many physiological factors can contribute. Some examples include temperature, heart rate, the partial pressure of oxygen in arterial blood and respiration. Additionally, factors such as motion will obviously affect our signal.

Some of these factors can be controlled and maintained at a desired value throughout the experiment (e.g. temperature). However, most of them cannot be directly controlled, so our best bet is to monitor them. Monitoring the physiological parameters helps us notice if our mouse is not well set up, it is also useful during quality control as some data may need to be discarded if the physiology was too weird, and lastly it is important to report average values in publications.

# Part 2. Temperature

## Why monitor temperature?
Anesthesia alters the mouse’s ability to perform thermoregulation (Quinones, 2019). In particular, since mice have a high surface area to weight ratio, they are susceptible to hypothermia when anesthetized, and their body temperature can decrease by >3 degrees in 10 minutes. This drop in temperature will cause vasoconstriction, hyperventilation and shivering. Additionally, it can shift the oxygen binding curve of hemoglobin (Steiner, 2020) and alter T2* relaxation time (Chuang et al., 2017), both of which will affect the BOLD signal. Finally, body temperature can also directly impact neural activity (Reig et al., 2010). Overall, even minor changes in temperature of 2℃ can cause BOLD fluctuations of 6% (Vanhoutte et al., 2006). Thus, controlling body temperature is very important for consistent and meaningful fMRI results.
![image](https://user-images.githubusercontent.com/47565996/117213562-c8926080-adc9-11eb-8322-70cf5af244ab.png)

### Normal temperature: 36.5 +- 0.5 C

### Controlling body temperature
We use the air heater from SA instruments to blow warm air from a tube over the mouse while they are being scanned. This heater can either be set to work at a constant power, or to take temperature input from a thermometer and adjust its power such that this temperature is maintained (via a feedback loop). 

The old setup involved placing the thermometer inside the end of the tube, but it was since found that this was inaccurate as the tube was quite far from the mouse. Hence, the temperature inside the tube did not accurately reflect the mouse’s temperature. Dan has since figured out a setup that works better.

The only way to be confident that the mouse body temperature is stable, is to directly insert the rectal temperature probe into the mouse. This will allow you to record and maintain the internal temperature. However, this procedure is more invasive and slightly more time consuming to set up.

### Protocol
1. Put a new temperature probe cover on the temperature probe. Dip into the vaseline jar. Insert the rectal temperature probe to a depth of 2cm.
Position the air heater tube such that it exits the last opening of the MRI bed, close to the mouse. Position the tube so that it is pointing slightly upwards, such that the air travels overtop the mouse’s back and is not directly aimed at its tail.
2. After the mouse is positioned inside the scanner, connect the end of the tube to the heater.
3. On the physiology recording software (SAM PC), set the max power to 45% or less. This determines the power and therefore rate at which the mouse is heated. Using a higher power may cause tail burns.
4. On the software, set the desired temperature to 36.5.
5. Wait until the mouse has reached the desired temperature before starting to acquire your fMRI data.
6. Note: a sudden increase in recorded temperature when the fMRI scan starts and a decrease when it is over is due to interaction of the probe with the MRI’s RF coil. If this occurs, reposition the temperature module, battery pack and cable. Otherwise, the temperature probe should not affect your scans, since it is still quite far from the mouse head. 
* The temperature probe is very fragile and can break if inserted with force. Be careful! It costs $400 to replace.

### Alternatives
In the literature, an integrated water circuit is often used for maintaining the mouse temperature. This will not cause burns and will ensure even heating of the mouse’s body. Unfortunately, we are missing components of the water circuit and they would be very expensive to obtain. So far, we have found the air heater to be satisfactory. So long as the heater power is below 45% and the heater tube is well-positioned, there should not be any burns.

# Part 3: Heart Rate and Oxygen Saturation 

### Why monitor heart rate and oxygen saturation?
It is known that cardiovascular changes influence the BOLD signal, with the BOLD amplitude being proportional to the amount of oxygen delivered to the tissue (Schroeter et al., 2014). Hence, any unusual variability in the oxygen saturation or heart rate may justify excluding a mouse.
![image](https://user-images.githubusercontent.com/47565996/117213682-f11a5a80-adc9-11eb-8246-572e1a04aef4.png)

### Normal heart rate under med/iso: 384.9 ± 3.8 bpm
### Normal O2 saturation under med/iso: 96.7 ± 0.5 %

### Monitoring heart rate and oxygen saturation:
We use the fiber optic pulse oximeter from SA instruments. The oximeter transmits red and infrared light through the mouse’s peripheral vasculature. The differential absorption of the light by the vasculature is measured by the sensor and used to compute oxygen saturation and derive heart rate.

We have 2 types of sensors at our disposal: a clip-on sensor that can be clipped onto the tail or foot, and a round tail/ankle sensor. The clip on sensor may exert pressure and reduce blood flow at the attachment site, so we recommend using the tail/ankle sensor. In particular, the sensor is most effective when placed on the ankle or foot, it is possible that the pigmentation in the tail affects measurements.

### Protocol:
1. You may want to shave the mouse’s foot. We are not sure if this affects the quality of the measurement.
2. Thread the mouse’s foot gently through the round opening of the sensor. It may be necessary to tie a string around the ankle and use this to pull the foot through the sensor.
3. DO NOT TAPE THE SENSOR DIRECTLY ONTO THE MOUSE LEG. The tape will interfere with the light from the oximeter and cause noisy measurements. If your heart rate recording doesn’t make sense (looks noisy and gives values ~600 bpm), it is either due to tape or hairs or something interfering with the sensor’s light.
4. Carefully put the mouse bed into the MRI bore, the foot may fall out of the oximeter and need to be replaced. We are looking into alternative ways of securing the sensor without using tape. If you used the thread to pull the mouse’s foot through the sensor, the thread can be taped down.
![image](https://user-images.githubusercontent.com/47565996/117213618-db0c9a00-adc9-11eb-9cda-61e5ef8cd7b7.png)

# Part 4: Respiration

### Why is it important to monitor respiration?
Respiration is a useful indicator of the animal’s alertness. Ideally, we want the mouse to be barely alert - if they are too awake they will move a lot and if they are too deeply anesthetized the brain networks may be disrupted. Thus, we can use the respiration as a gauge for awakeness and guide our anesthesia depth and rate of anesthesia induction based on this.

### Normal respiration rate: 
80-200/minute. We typically aim for 100 breaths/min. Above 120 probably means that the mouse is too awake and will have increased motion.

### Monitoring respiration:
Respiration is recorded with a pneumatic sensor underneath the mouse’s abdomen. The mouse is taped down to put sufficient pressure on the sensor. Note that if the respiration is too shallow, the respiration rate cannot be accurately estimated by the software. In this case, you can attempt to estimate the rate yourself by trying to discern the breaths.

![image](https://user-images.githubusercontent.com/47565996/117213763-07c0b180-adca-11eb-9b67-9ee7973ae549.png)

### Using respiration to guide anesthesia:
The dexmedetomidine bolus injection and continuous infusion are determined based on the mouse weight, and cannot be easily modified to control alertness. Instead, isoflurane levels can be slightly adjusted from mouse to mouse to ensure consistent levels of alertness (based on respiration rate). 

Throughout the anesthesia induction process, isoflurane is slowly reduced from 2.5% to 0.5% in increments. Abrupt changes in isoflurane levels can cause the mouse to temporarily become more awake (even if you’re increasing isoflurane!). So before changing the iso level, check that the mouse has become habituated to the previous level of isoflurane, do this by checking that respiration rate is <110 breaths/min. If respiration is too high, wait longer before decreasing iso. It should take at least 5 minutes for the mouse to stabilize after each iso reduction. The anatomical scan can be acquired during this time.

 Sometimes it may not be possible to go down to a final iso of 0.5%. For example, if the respiration is >120 breaths/min at 1% iso, and you’ve waited >5 min at this iso level, you risk waking the mouse if you lower to 0.5%. In this case, you can start your fMRI scan at 1%. Just note the iso level during the fMRI scan for each mouse, and don’t change iso during the fMRI scan itself.

# Part 5: Head restraint

### Why is head restraint important?
Motion is a persistent problem in all fMRI acquisitions, both mouse and human. Studies have shown that it is difficult to completely remove the effect of motion from fMRI data; even after regressing out 24 motion parameters, results can still be correlated to motion (Power et al., 2017). Hence, it is desirable to directly reduce the likelihood that a scan is contaminated by motion during acquisition. This can be achieved by fixing the mouse head in place.

### Suggestions for head restraint
In the literature, ear and bite bars are commonly used to fix the mouse head. However, the ear bars can be tricky to properly position inside the ears, and there is a concern that their pointy ends may cause discomfort and pain. As an alternative, some studies use padding around the ear bars. 

We have found that using a head holder carved out of foam works just as well as the ear bars, if not better at preventing motion. Moreover, the foam head holder is likely more comfortable for the mouse. This head holder was designed for use with the CryoProbe. If you are using a room-temperature coil, a new head holder may be necessary.

### Assessing motion:
During scanning, the respiration trace may provide indications of large movements, since a movement will also put pressure on the pneumatic sensor. If you notice spikes or irregularities in your respiration trace, it is likely due to motion and you may have to increase anesthesia or reposition your mouse, and reacquire your scan.

During analysis, you can roughly quantify the motion present in a given scan with the framewise displacement (FD) metric. Essentially, each timepoint from your fMRI timeseries is registered to an average image across all timepoints, then the FD is calculated from the realignment parameters at each timepoint. So more motion, means a given timepoint differs more from the average, more realignment is required to make it fit to the average, so greater FD. Luckily the FD is provided by RABIES in the ‘QC_report’ folder.

![image](https://user-images.githubusercontent.com/47565996/117213810-17d89100-adca-11eb-818d-323c5f7e8daa.png)

# Part 6: Anesthesia
See Gabe’s dex/iso anesthesia protocol. 

Note: Previously to May 2021, all fMRI acquisitions at the Douglas were using isoflurane mixed with pure (100%) oxygen. We now have access to an air pump that can be used to obtain a mixture of oxygen and air (aka. Oxygen-enriched air). In the literature, typically mixtures of 20% oxygen, 80% air are used. 30% oxygen with 70% air or 40% oxygen with 60% air are sometimes also used. 

# Part 7: Forepaw stimulation set-up
*to be updated

# Part 8: How to save your physiological data

After recording your physiological data, you can save and export it to refer to throughout your analysis. 

1. On the SAM PC software, click ‘Exit/Quit’ in the bottom right-hand corner. On the next screen, click ‘save trend’. The data will be saved in a folder according to the date. This data is not in an easily readable format.
2. We need to resave it in a more accessible format. Open the TrendMap program. In TrendMap, open the folder that corresponds to the one you just saved in SAM PC. This will load the time courses of all the parameters.
3. Click ‘save output’ at the bottom of TrendMap and save the results somewhere that you can easily access. The output will be saved as a text file.
4. Transfer the text files to a USB. 

### Tips:
* To keep track of which physiological recording corresponds to which mouse, we recommend closing the SAM PC after each mouse is scanned, and restarting it for the next mouse. This way, data from each mouse will be in a separate file instead of one long file.
* If you are recording physiological data throughout your entire scanning session, and you want to focus on the physiology during your fMRI scan, you can click ‘Add event’ at the bottom of SAM PC. By adding an event when your fMRI sequence starts running, you will know what your mouse physiology was during the fMRI sequence in particular and you can extract only this data for your analysis if desired.

