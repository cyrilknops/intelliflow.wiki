# Project ideas

## MPU (Microprocessor unit)
The idea was to have one MPU per sensor which is connected to the internet via wifi.
This results in a easy to deploy system, because the distance between sensors can be too far to wire to one MPU. 
Also a MPU with enough I\O (Inputs and Outputs) and ADC's (Analog to Digital Converter) too wire all the sensors to it will cost much more than one MPU per sensor.

A other idea is to use an off the chip ADC. With this setup the overall cost will be reduced, especially is the sensor has its own ADC or is digital. Also dedicated ADC's are more accurate than the ADC of the MPU.

## Data
I would send the data as a JSON object, with every sensor having it's own ID
a values and the notation. In this way one MPU can have more than one sensor and also send the individual sensor data on different moments in time.

### Example

```json
[
 {
   "id":"S111",
   "value":"21.5",
   "notation":"C"
 },
 {
   "id":"S112",
   "value":"2.2",
   "notation":"Bar"
 },
]
```