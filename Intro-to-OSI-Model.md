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
