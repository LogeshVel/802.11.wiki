# Power-Saving Sequences 

The most power-hungry components in RF systems are the amplifiers used to boost a signal immediately prior to transmission and to boost the received signal to an intelligible level immediately after its reception. 

802.11 stations can maximize battery life by shutting down the radio transceiver and sleeping periodically. **During sleeping periods, access points buffer any unicast frames for sleeping stations.**
These frames are announced by subsequent Beacon frames. To retrieve buffered frames, newly awakened stations use **PS-Poll frames**. 

[Power management - mrncciew](https://mrncciew.com/2014/10/14/cwap-802-11-power-management/)

[PS-Poll - mrncciew](https://mrncciew.com/2014/11/01/cwap-802-11-ctrl-ps-poll/)

## Immediate response

Access points can respond immediately to the PS-Poll. After a short interframe space, an access point may transmit the frame. 

The PS-Poll frame contains an Association ID in the Duration/ID field so that the access point can determine which frames were buffered for the mobile station. 

![image](https://user-images.githubusercontent.com/69865283/202831265-db7e6f7c-b390-4017-b095-1b1ba160847c.png)

## Deferred response

Instead of an immediate response, access points can also respond with a **simple acknowledgment**. This is called a **deferred response** because the access point acknowledges the request for the buffered frame but does not act on it immediately. 

A station requesting a frame with a PS-Poll must stay awake until it is delivered. Under contention-based service, however, the access point can deliver a frame at any point. A station cannot return to a low-power mode until it receives a Beacon frame in which its bit in the traffic indication map (TIM) is clear. 

![image](https://user-images.githubusercontent.com/69865283/202831470-3d268081-00a7-4210-9e89-889d42da5540.png)

![image](https://user-images.githubusercontent.com/69865283/202831482-814574c4-20f9-40c9-aeac-22be3befd778.png)

**Beacon frames only note whether frames are buffered for a station and have no way of indicating the number of frames.**

### TIM and DTIM

[TIM and DTIM](https://blogs.arubanetworks.com/industries/802-11-tim-and-dtim-information-elements/)










