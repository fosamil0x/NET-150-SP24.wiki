MOD 1.1- Intro to Networking

"a really crappy analogy about networking" (the post office)

# Sending a letter vs. Network

## Network Data
1. Look up recipient address
      DNS
      Convert hostname to IP
2. Add in Headers to data (encapsulate)
      Prepend (add something to the beginning of something else) Bits for Recipient and Sender IP to data
3. Send packet to Network Interface Controller (NIC)
4. Transmits onto network
      Sent to local router (aka Default Gateway)
5. Router sends packet to next router
      Uses Network part of IP address to move a packet to the "next best hop"
6. How does router know where to send next?
      "routing table" of IP Networks
7. Ends up at local router of recipient
8. router and switches send to recipient
      Uses host part of IP and MAC

