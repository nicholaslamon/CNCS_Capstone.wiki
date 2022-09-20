The following is a break-down of the topic

# Mind Map

![image](https://user-images.githubusercontent.com/70775749/191384673-2d29bb4e-dbb1-4f45-b032-e5d157c56f3f.png)

# Outline

## Security Appliances

**Ubiquiti offers great cameras that are fairly inexpensive and will offer no conflicts with other Ubiquiti hardware/software.**

Ubiquiti Cameras:

![ubi camera](https://user-images.githubusercontent.com/70776282/191358256-338af8f7-0abd-469e-8dcb-0b9ecf9fb1f8.png)


## Access Controls

**A smart lock, preferably by Ubiquiti would allow for seamless use on the other appliances in the ecosystem and can be centrally controlled from the Ubiquiti console.**

Smart Lock (TBA from Unifi):

Key Reader:

![ubi key reader](https://user-images.githubusercontent.com/70776282/191359151-35e0757a-8ad4-41cf-9d36-69c6b632a07c.png)

## Security Appliance Infrastructure

**Again, Ubiquiti has some of the best in industry offerings for home use when it comes to network security. They will work well with the rest of the ecosystem and the Cloud Key Gen2 Plus has onboard storage (HDD Drive Slot) for storing and monitoring camera footage.**

Ubiquiti Cloud Key Gen2 Plus:

![ubi uckg2](https://user-images.githubusercontent.com/70776282/191360605-c6a9d66f-cc7e-48bb-98e4-f588aa4bce3a.png)

## Remote Network Access

**This is crucial for allowing the team the ability to manage the network and environment remotely as the test case will likely be set up at one of our homes. A VPN along with provisioning Ubiquiti console credentials will be crucial for this.**

### VPN

Unifi recommends using Teleport, an offspring of Wireguard, which is a standard VPN provided by Unifi within their routers.

## Media Server for Security Video Playback

**It will be important to have all of the footage in once place such that it can be accessed and played with no disruptions to anything else on the network.**

Plex:

![plex logo](https://user-images.githubusercontent.com/70776282/191360775-e6394a47-2152-4cef-9a19-be4332e5a3ca.png)

## Network Infrastructure

**The part that makes this all work. For this, the Ubiquiti Dream Machine Router will likely be used as the backbone that supports everything else on the network. The router doubles as a Ubiquiti console appliance so a secondary Ubiquiti console device is not needed. The software that the Dream Machine comes with will allow for a built-in firewall, VPN, routing, and camera functionality.**

### Routing and Switching

Ubiquiti Dream Machine Router:

![ubi dream machine](https://user-images.githubusercontent.com/70776282/191361473-bfaea274-cc07-4c61-93b0-4650f5d89d00.png)

### Network Storage

**Due to Unifi's extreme versatility, we will likely be using a NAS for storage that will be remotely accessible via the VPN.**

### Firewall

**As previously mentioned, the Dream Machine adds Firewall functionality already, however we are entertaining the idea of using another firewall from either Palo Alto or PfSense for an extra layer of security.**