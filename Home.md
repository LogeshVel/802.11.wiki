[802.11 Standard for Wireless Networks](https://www.juniper.net/documentation/en_US/junos-space-apps/network-director4.0/topics/concept/wireless-80211.html)

[802.11 Wireless Networks: The Definitive Guide](https://paginas.fe.up.pt/~ee05005/tese/arquivos/ieee80211.pdf)

# PHY Layer - Layer 1

The physical layer is responsible for various encoding and signaling functions that transform the data from bits that reside within a computer or other device into signals that can be sent over the network.

After encoding the data appropriately, the physical layer actually transmits the data, and of course, receives it. Note that this applies equally to wired and wireless networks, even if there is no tangible cable in a wireless network!





# Data Link Layer - Layer 2

Has 2 sub layers

- Logical Link Control Sublayer (LLC - 802.2) , which is responsible for managing communications links and handling frame traffic. The general interface between the network layer (IP, IPX, etc) and the data link layer (Ethernet, Token Ring, Wireless etc).  It is responsible for flow and error control. The LLC acts like a software bus allowing multiple higher layer protocols to access one or more lower layer networks. For example, if you have a server with multiple network interface cards, the LLC will forward packers from those upper layer protocols to the appropriate network interface. This allows the upper layer protocols to not need specific knowledge of the lower layer networks in use.

- MAC Sublayer, which governs protocol access to the physical network medium. 

[Reference](http://www.tcpipguide.com/free/t_DataLinkLayerLayer2.htm)




