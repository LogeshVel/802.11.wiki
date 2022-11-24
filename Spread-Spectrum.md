# Why we need to use spread spectrum.

> We could send the data(signals) in the single frequency, why do we need to use the spread spectrum instead of narrow band?

![image](https://user-images.githubusercontent.com/69865283/203678226-23b45afa-2707-421f-a25c-4ac55438b6ca.png)

![image](https://user-images.githubusercontent.com/69865283/203678277-38ff22a0-d173-4fa7-910f-f875e9460f82.png)

![image](https://user-images.githubusercontent.com/69865283/203678325-c9740dfd-319a-4aef-9a17-e6d3328cea84.png)

![image](https://user-images.githubusercontent.com/69865283/203678341-d5d56d3e-1f1a-4d73-9b74-2f18355c020c.png)

![image](https://user-images.githubusercontent.com/69865283/203678377-7bf0dc73-c0b2-4e99-badb-ade4fc11175d.png)

![image](https://user-images.githubusercontent.com/69865283/203678462-b940f3ca-e247-4b23-be80-efaeb09ae70c.png)





# Types of spread spectrum

## Frequency hopping (FH or FHSS)

Frequency-hopping systems jump from one frequency to another in a random pattern, transmitting a short burst at each subchannel. The 2-Mbps FH PHY is
specified in clause 14.

###  Frequency-Hopping Transmission

Frequency hopping depends on rapidly changing the transmission frequency in a predetermined, pseudorandom pattern. The vertical axis of
the graph divides the available frequency into a number of slots. Likewise, time is divided into a series of slots. A hopping pattern controls how the slots are used. 

In the figure, the hopping pattern is {2,8,4,7}. Timing the hops accurately is the key to success; both the transmitter and receiver must be synchronized so the receiver is always listening on the transmitter's frequency.

![image](https://user-images.githubusercontent.com/69865283/203578842-3dad3509-e351-4334-af90-2f4be048689f.png)

Frequency hopping is similar to **frequency division multiple access (FDMA)** but with an important twist. In FDMA systems, **each device is allocated a fixed frequency. Multiple devices share the available radio spectrum by using different frequencies**. In frequencyhopping systems, **the frequency is time-dependent rather than fixed**. Each frequency is used for a small amount of time, called the **dwell time**. 

Among other things, frequency hopping allows devices to avoid interfering with primary users assigned to the same frequency band. It works because primary users are assigned narrow frequency bands and the right to transmit at a power high enough to override the wireless LAN. Any interference caused by the secondary user that affects the primary user is transient because the hopping sequence spreads the energy out over a wide band.
Likewise, the primary user only knocks out one of the spread-spectrum device's slots and looks like transient noise. 

Figure 10-2 shows the result when frequency slot 7 is given to a primary user. Although the transmission in the fourth time slot is corrupted, the first three transmissions succeed. 

![image](https://user-images.githubusercontent.com/69865283/203579342-3c49e93a-5c08-47e1-ab83-5868fd8e9a0f.png)

If two frequency-hopping systems need to share the same band, they can be configured with different hopping sequences so they do not interfere with each other. **During each time slot, the two hopping sequences must be on different frequency slots**. As long as the systems stay on different frequency slots, they do not interfere with each other. 

The gray rectangles have a hopping sequence of {2,8,4,7}, as in the previous figures. A second system with a hopping sequence of {6,3,7,2} is added. _**Hopping sequences that do not overlap are called orthogonal**_. When multiple 802.11 networks are configured in a single area, **orthogonal hopping sequences maximizes throughput**. 

![image](https://user-images.githubusercontent.com/69865283/203579713-c8a84d53-27bb-4506-bf3a-13ad937aa310.png)

### Gaussian Frequency Shift Keying (GFSK)

The **FH PHY uses Gaussian frequency shift keying (GFSK)**. Frequency shift keying encodes data as a series of frequency changes in a carrier. One advantage of using frequency to encode data is that noise usually changes the amplitude of a signal; modulation systems that ignore amplitude (broadcast FM radio, for example) tend to be relatively immune to noise. **The Gaussian in GFSK refers to the shape of radio pulses**; GFSK confines emissions to a relatively narrow spectral band and is thus appropriate for secondary uses. Signal processing techniques that prevent widespread leakage of RF
energy are a good thing, particularly for secondary users of a frequency band. By reducing the potential for interference, GFSK makes it more likely that 802.11 wireless LANs can be built in an area where another user has priority. 




## Direct sequence (DS or DSSS) 

Direct-sequence systems spread the power out over a wider frequency band using mathematical coding functions. Two direct-sequence layers were specified. The initial specification in clause 15 standardized a 2-Mbps PHY, and 802.11b added clause 18 for the HR/DSSS PHY.

**Direct-sequence equipment requires more power to achieve the same throughput as a frequency-hopping system**. 

**_2­ Mbps direct-sequence interfaces will drain battery power more quickly than 2-Mbps frequency-hopping interfaces._** 

The real advantage to direct-sequence transmission is that the technique is readily adaptable to much higher data rates than frequency-hopping networks.



## Orthogonal Frequency Division Multiplexing (OFDM)

OFDM divides an available channel into several subchannels and encodes a portion of the signal across each subchannel in parallel. The technique is similar to the Discrete Multi-Tone (DMT) technique used by some DSL modems. Clause 17, added with 802.11a, specifies the OFDM PHY.





