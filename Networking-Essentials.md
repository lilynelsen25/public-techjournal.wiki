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
       *
  * Packet
    1. Look up recipient address.
       * Domain Name System (DNS)
       * Covert host name to IP address.
    2. Add "headers" to data (encapsulate).
       * Prepend bits for recipient and sender IP address to data.
    3. Send packets to network interface controller (NIC)
    4. Transmit onto network.
       * Send to local router (Default Gateway)
    5. 