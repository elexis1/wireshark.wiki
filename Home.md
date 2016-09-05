enet wireshark dissector:

enet is an UDP peer-to-peer protocol supporting reliable and ordered transmission without the latency disadvantages of TCP. Several games use it, like 0 A.D., SuperTuxKart or Sauerbraten.

Official site: http://enet.bespin.org/

Suggested reading:
https://doc.photonengine.com/en/realtime/current/reference/binary-protocol

The plugin parses the given UDP packets to enet only if it sees UDP traffic on a known port, or if selected from the menu (Decode As). Heuristic detection solely from the packet data is infeasible, since the packets don't contain magic-bytes.
