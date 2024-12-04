# Intro to OSI Model

## Notes:

* OSI Model
  * Open Systems Interconnection (OSI) is a network protocol framework that uses 7 layers.
  * The 7 layers define the different stages that data must go through to travel from one device to another over a network.

![image](https://github.com/user-attachments/assets/2c629ef6-9ce4-4d73-bfe8-da2cd44b708e)

  * Letter Analogy:
    * Application Layer (Layer 7)
      * Network: The data that the computer is sending/receiving.
      * Letter: The body of the letter.
  * Presentation Layer (Layer 6)
    * Network: Compression, encryption, other encoding.
    * Letter: Is it in code, abbreviated (shorthand).
  * Session Layer (Layer 5)
    * Network: Session set up and tear down.
    * Letter: Tracking number.
  * Transport Layer (Layer 4)
    * Network: Port numbers tell receiver what application the data is for.
    * Letter: Internal routing information on an envelope (apt. #).
  * Network Layer (Layer 3)
    * Network: IP Addresses of sender and receiver.
    * Letter: Street Address and zip code of sender and receiver.
  * Data Link Layer (Layer 2)
    * Network: Defines how the packets get onto the media.
      * When is it safe to send -- prevent collisions.
      * Is the recipient ready to receive.
    * Letter: How do you get it to the postal service.
      * Mailbox, carrier, Post Office?
  * Physical Layer (Layer 1)
    * Network: Physically send the bits over media.
      * Copper wires, fiber optics, etc.
    * Letter: What service to use.
      * USPS, UPS, FedEx, etc.
* Why OSI Matters
  * It gives a visual description of what is going on with a particular networking system.
    * Helps narrow down problems.
      * Is it a physical issue or something with the application?
    * Computer programming.
      * When developing an application, which other layers does it need to work with?
    * Tech vendors selling new products.
      * Will often refer to the OSI model to help customers understand which layer their products work with or whether it works "across the stack".
* OSI & Network Protocols
  * You will cover OSI and relevant protocols in depth in NET-215 Network Protocols.
  * Why use a layered model?
    * One universal "protocol" for all data transmission is inefficient.
      * What happens if the transmission media changes (wired to wireless)?
      * What happens if the addressing changes (IPv4 to IPv6)?
      * What happens if a system is running multiple instances of a service (multiple web services on the same server)?
    * Network developers realized the need to develop modular protocols that focus on one aspect of communication at a time.
  * Dividing protocols into layers helps..
    * Both protocol designers and implementers manage the complexity of development of network protocols.
    * To concentrate on one aspect of communication at a given time.
* Benefits of OSI Model
  * Using a layered model...
    * **Assists in protocol design:** Protocols that operate at a specific layer have defined information that they act upon and a defined interface to the layers above and below.
    * **Fosters Competition:** Products from different vendors can work together.
    * **Prevents Changes from Affecting Other Layers:** Using a layered model prevents one change in technology or protocols from affecting the other layers above or below.
    * **Provides a Common Language:** Describes different networking functions and capabilities in a way everyone can understand.
* OSI & "Packets"
  * When we consider OSI and modern networking:
    * Protocol information is appended or prepended to the data we send.
    * Devices inspect, and may change the relevant "header" for that protocol/layer.
    * This process is known as **encapsulation**.
  * For example...
    * "What time it it" might be the data.
    * Layer 3 would have the IP addresses of sender and receiver.
    * Layer 2 would have the MAC addresses of the current (source) and next hop (destination).
    * We can see this "decoded" in Wireshark.