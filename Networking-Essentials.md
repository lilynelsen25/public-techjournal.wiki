# Networking Essentials

## Notes:

* Sending a Letter vs. Sending a Packet
  * Letter
    1. Look up recipient address.
       * Phone book? Other directory?
    2. Put letter in addressed envelope.
       * Write recipient and return address on envelope.
    3. Put letter in mailbox.
    4. Mail carrier picks letter up.
       * Takes letter to local post office.
    5. Post office sorts and sends to next PO facility.
       * Uses ZIP code.
    6. How does PO know where to send the letter next?
       * Postal service has its own "routing lists".
    7. Ends at the local PO of recipient.
    8. Mail carrier delivers to recipient.
       * Uses street address.
  * Packet
    1. Look up recipient address.
       * Domain Name System (DNS)
       * Covert host name to IP address.
    2. Add "headers" to data (encapsulate).
       * Prepend bits for recipient and sender IP address to data.
    3. Send packets to network interface controller (NIC)
    4. Transmit onto network.
       * Send to local router (Default Gateway)
    5. Router sends packet to next router.
       * Uses network ID of IP address.
    6. How does the router know where to send the packet next?
       * "Routing table" of IP networks.
    7. Ends up at the local router of recipient.
    8. Router and switches send to recipient.
       * Use the host ID of IP address.
* What does the Postal Analogy Tell Us About Networks?
  * **Connectivity:** 
    * We need systems to be connected
    * 1s and 0s need to flow between them.
  * **Physical Addressing:**
    * We need "nodes" on the network to have physical addresses that can be used to send and receive to the next "node".
    * Street Addresses (Mail carrier identifies building by its street address) compared to MAC Addresses (Network adapters only pay attention to packets addressed to it's MAC address)
  * **Logical Addressing:**
    * We need to be able to uniquely identify networks and nodes with addresses that senders and receivers understand.
    * Zip codes (postal)
    * IP Addresses (network)
  * **Routing:**
    * We need devices to connect to different networks.
    * Zip codes are like network addresses. A Post Office must be in place to pass letters between them.
    * Data Network "Routers" must have two interfaces on 2 or more networks so it can pass traffic between them.
    * We don't need to know the whole path -- just where to go next.
  * **Numbers & Names:**
    * Computers like numbers and people like names.
    * Converting names to numbers and vice versa is an important part of networking.