**Contention is a media access method that is used to share a broadcast medium. In contention, any computer in the network can transmit data at any time (first come-first served).**

![image](https://user-images.githubusercontent.com/69865283/202945030-de33cf65-8593-4587-8166-e609f6d38bac.png)

![image](https://user-images.githubusercontent.com/69865283/203081917-1510c88a-6e0d-4ee9-8070-2219cedf1ed4.png)


# Contention Free Access using PCF

![image](https://user-images.githubusercontent.com/69865283/203085473-d3d04819-7ccc-4c46-90bf-0ab2fb117738.png)


**PCF media access method has the higher priority than the DCF scheme**

![image](https://user-images.githubusercontent.com/69865283/203084578-6031bdf8-1528-43f6-9ca5-60afeb678983.png)


![image](https://user-images.githubusercontent.com/69865283/202944931-1b325efc-7021-46d1-80a7-5bf6a5dbcfbb.png)

![image](https://user-images.githubusercontent.com/69865283/202944963-7ac4ab16-cd58-4d28-8993-763ce57cd38f.png)

![image](https://user-images.githubusercontent.com/69865283/202944996-b1d48d53-3774-47ec-8425-931956b21b2e.png)

## PCF Mode

![image](https://user-images.githubusercontent.com/69865283/202945280-fa265817-8642-416a-ba58-b19e79c06916.png)

![image](https://user-images.githubusercontent.com/69865283/202950666-c8304259-50be-4253-bd51-38ec8ea7fe7b.png)

### The polling list

After the access point has gained control of the wireless medium, it polls any associated stations on a polling list for data transmissions. During the contention-free period, **stations may transmit only if the access point solicits the transmission with a polling frame.** Contention-free polling frames are often abbreviated **CF-Poll**. Each CF-Poll is a license to transmit one frame. Multiple frames can be transmitted only if the access point
sends multiple poll requests.

The polling list is the list of privileged stations solicited for frames during the contention free period. Stations get on the polling list when they associate with the access point. The Association Request includes a field that indicates whether the station is capable of responding to polls during the contention-free period.

### CF-Ack

This frame is used by stations to acknowledge the receipt of a frame when no data needs to be transmitted. **Contention-free acknowledgments are longer than the standard control frame acknowledgment, so this frame may not be used in actual implementations.**

### CF-Poll

CF-Poll frames are sent by the **access point to a mobile station to give the mobile station the right to transmit a single buffered frame**. It is used when the access point does not have any data for the mobile station. When a frame for the mobile station is available, the access point uses the Data+CF-Poll frame type. 

### Data+CF-Ack

This frame combines **data transmission with an acknowledgment**. Data is directed to the frame recipient; the acknowledgment is for the previous frame transmitted and usually is not for the recipient of the data. 

### Data+CF-Poll

This frame is used by access points to transmit data to a mobile station and request one pending frame from the mobile station. **The Data+CF-Poll can only be sent by the access point during the contention-free period.**

### CF-ACK+CF-Poll

This frame acknowledges the last frame from one of the access point's clients and requests a buffered frame from the next station on the polling list. It is directed to the next station on the polling list, though the acknowledgment may be intended for any mobile station associated with the access point. 

### Data+CF-ACK+CF-Poll

This frame brings together the data transmission, polling feature, and acknowledgment into one frame for maximum efficiency.

### CF-End 

**This frame ends the contention-free period and returns control of the medium to the contention-based mechanisms of the DCF**.

### CF-End+CF-Ack

This is the same as the CF-End frame but also acknowledges the previously transmitted Data frame. 

![image](https://user-images.githubusercontent.com/69865283/203084798-60459f8f-1254-4362-82b0-0df423d514ad.png)


## Examples

FDMA, CDMA, SDMA and TDMA are examples of contention-free MAC protocols.


# Contention Based Access using DCF

![image](https://user-images.githubusercontent.com/69865283/203085412-87804a2c-42b9-441d-a928-0f32573e9cab.png)


A contention-based protocol (CBP) is a communications protocol for operating wireless telecommunication equipment that allows many users to use the same radio channel without pre-coordination. The "listen before talk" operating procedure in IEEE 802.11 is the most well known contention-based protocol.


![image](https://user-images.githubusercontent.com/69865283/202945080-56109983-2ac2-4929-be8f-8a2f38bede9f.png)

![image](https://user-images.githubusercontent.com/69865283/202945132-8030d262-45ee-49d8-9820-90f3fe7edf90.png)

![image](https://user-images.githubusercontent.com/69865283/202945162-ed892c07-1aca-4ca9-965e-0c07319f1d78.png)

![image](https://user-images.githubusercontent.com/69865283/202945170-0564dcdd-58f2-4122-af9e-cff0bd6c8d03.png)

![image](https://user-images.githubusercontent.com/69865283/202950100-365f70ad-f0d1-433b-9f3f-7af55164a1ed.png)

![image](https://user-images.githubusercontent.com/69865283/203085051-2e82dbfa-2fb3-4a64-85cb-690ad88d8915.png)


[Wireless Collision Avoidance – CSMA/CA Though DCF/EDCF](https://howiwifi.com/2020/06/30/wireless-contention-mechanisms/)








