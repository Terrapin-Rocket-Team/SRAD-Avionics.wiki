[Home](Home)/[Equipment](Avionics-Equip)/MAX-M10s

# MAX-M10s

The MAX-M10s is a GPS module that we use to determine the rocket's position. It is a GNSS module that can receive signals from GPS, GLONASS, Galileo, and Beidou satellites. It is connected to the [Teensy](Teensy-4.1) over I2C.

The datasheet for the MAX-M10s is available [here](https://content.u-blox.com/sites/default/files/MAX-M10S_DataSheet_UBX-20035208.pdf). (Updated 2024)

We use the [SparkFun u-blox GNSS v3](https://github.com/sparkfun/SparkFun_u-blox_GNSS_v3/) library to interface with the MAX-M10s.

### _**Note**: The Pin 1 indicator on the MAX-M10s is the red dot around the 'u' in 'ublox' on the sticker. Do not go by text direction._


<img src="Equipment/Images/max-highlighted.png" alt="MAX-M10s" width=60% />

###### The [Unified Board](Unified-Board) with the MAX-M10s circled. The antenna for the GPS is the beige square in the middle of the board.

---

<img src="Equipment/Images/max-pin-desc.png" alt="MAX-M10s Pin Descriptions" width=60% />

###### The pin descriptions for the MAX-M10s. Taken from page 9 of the datasheet.

---

<img src="Equipment/Images/max-pinout.png" alt="MAX-M10s Pinout Diagram" width=60% />

###### The pinout diagram for the MAX-M10s. Taken from page 9 of the datasheet.

---

## See Also

- [Teensy 4.1](Teensy-4.1)
- [Unified Board](Unified-Board)