# A Guide to all things Home Lab!

This doc will serve as a guide to creating a secure home lab environment for the every day person. Our main goal is to ensure that everyone can reap the benefits of having a secure home network that has multiple benefits such as expandable storage, camera access, and most importantly, a secure home network!

Brought to you by Nick Lamon, Kyle Webster and Nick Rubera.

## Network

### Basic network understanding

Computer networking refers to the communication between two or more devices that are connected to each other through a medium, such as cables or wireless signals. It is the basis for all modern communication, from email and social media to online gaming and video streaming. The goal of computer networking is to allow devices to exchange information and resources in a seamless and efficient manner.

The basic components of a computer network include devices such as computers, routers, switches, and modems, as well as cables, antennas, and other physical media used to connect these devices. These components work together to create a network that enables devices to communicate with each other.

In a network, devices are identified by their unique addresses, called IP addresses, which are used to route data between them. Data is typically transmitted in packets, which are small chunks of information that can be sent over the network. These packets are then reassembled by the recipient device.

Computer networks can be categorized based on their size and scope. Local Area Networks (LANs) are networks that connect devices within a small geographic area, such as a home or office. Wide Area Networks (WANs), on the other hand, connect devices across larger distances, such as across cities or countries. The internet is the largest WAN, connecting devices across the world.

Computer networking also involves protocols, or sets of rules and standards that dictate how devices communicate with each other. The most widely used protocol on the internet is the Transmission Control Protocol/Internet Protocol (TCP/IP).

![image](https://user-images.githubusercontent.com/70776282/234120126-3e3003f9-5ea3-4070-9c0b-21e7534f6217.png)


### Unifi Dream Machine

The Unifi Dream Machine is a compact all-in-one network device designed for small to medium-sized businesses or advanced home users who want a simple and unified solution for managing their network. It combines several networking functionalities into one device, including a router, switch, firewall, and access point.

At its core, the Unifi Dream Machine is a router that connects your devices to the internet and manages traffic between them. It has four Gigabit Ethernet ports for wired connections, and also supports Wi-Fi with its built-in access point, which provides fast and reliable wireless connectivity for devices in your network.

![image](https://user-images.githubusercontent.com/70776282/228668848-77df5af4-eb1a-42f3-90cd-6be353d956cd.png)

The Unifi Dream Machine also includes advanced security features, such as a built-in firewall and intrusion prevention system, which help protect your network from malicious attacks and unauthorized access. Additionally, it supports virtual private network (VPN) connections, which enable you to securely connect to your network from remote locations.

Another important feature of the Unifi Dream Machine is its network management capabilities. It includes a web-based interface that allows you to configure and monitor your network from a central location. You can view real-time network traffic, manage connected devices, and set up advanced network features, such as VLANs and port forwarding.

Overall, the Unifi Dream Machine is a powerful and versatile networking device that provides a simple and unified solution for managing your network. It combines multiple network functionalities into a single device, making it an excellent choice for businesses or advanced home users who want a streamlined and secure network management solution.

### Network Segmentation

Network segmentation is the process of dividing a computer network into smaller, isolated subnetworks, known as segments or subnets. Each segment contains a subset of devices that have a common set of security requirements and communication needs.

Network segmentation is important for security because it helps to minimize the impact of security breaches or cyber attacks. By dividing a network into smaller segments, an attacker who gains access to one segment is limited in the damage they can do, as they are isolated from other segments.

For example, imagine a network in a company that includes a segment for sensitive financial data and another segment for public-facing web servers. If an attacker gains access to the web server segment, they would not be able to access the financial data segment because they are separated by a firewall or other security measures.

Network segmentation also allows administrators to apply more granular security policies to different segments of the network, based on the level of risk and importance of the data or services they contain. For example, a segment containing customer data may have more stringent security policies than a segment containing only public information.

In addition to security benefits, network segmentation can also improve network performance and reduce congestion. By separating devices into smaller segments, traffic can be better managed, reducing the likelihood of network congestion and improving overall network performance.

In our case, we have segmented our personal computers from where our camera and storage are located, thus isolating different parts of the network so that they each have their own designated purpose.

![Network Segmentation drawio](https://user-images.githubusercontent.com/70776282/228670714-bfc16a69-cfc2-4e18-9af2-85262db73028.png)

### Network Traffic

Network traffic refers to the data that flows between devices on a computer network. It can be classified into two broad categories: local traffic and external traffic.

Local traffic refers to the data that is exchanged between devices within a local area network (LAN), such as computers, printers, and other network-enabled devices. This traffic typically consists of file transfers, emails, database requests, and other communication between devices within the same network.

External traffic, on the other hand, refers to the data that is exchanged between devices on different networks, such as between a local network and the internet. This traffic includes web browsing, email communication, file transfers, and other forms of data exchange between different networks.

Network traffic is often categorized based on its type, such as HTTP traffic for web browsing, SMTP traffic for email, and FTP traffic for file transfers. It can also be classified based on its direction, such as inbound traffic (traffic coming into a network) and outbound traffic (traffic leaving a network).

Network traffic can be monitored and analyzed using specialized tools known as network analyzers or packet sniffers. These tools capture and analyze network traffic to provide insights into the performance and behavior of the network, as well as to identify and diagnose network issues or security threats.

Overall, network traffic is a critical aspect of computer networking, as it enables devices to communicate and exchange information with each other. Understanding and managing network traffic is an important part of maintaining the performance, security, and reliability of a computer network.

## Network Attached Storage

### What is a NAS

A NAS, or Network-Attached Storage, is a way to store information, or data, on a network that isn't directly attached to a workstation. Devices such as a laptop or desktop come with their own storage solutions in the forms of Hard Disk Drives (HDDs) or Solid State Drives (SSDs), to name a few. A NAS is a device that only has data-storage capabilities, unlike a normal computer which can run programs and be interacted with on a more robust level.

Typically, a NAS is accessed via a computer's default file exploration solution, like File Explorer for Windows. There is likely a a network section within the file exploration solution that will lead the user to finding the storage available on a NAS. In our case, we will be accessing our NAS via Window's File Explorer. A remote file store will look like this in File Explorer:

![NAS](https://user-images.githubusercontent.com/70776282/228070485-e446a3cd-e19d-4b1d-a15c-a030061adcbf.png)


Network-Attached Storage solutions can range from a simple Raspberry Pi (Like in our case) to large servers costing thousands of dollars, the likes of which are deployed by companies such as Google or Amazon. A NAS is relatively simple in design but can offer a wide range of services that benefit anyone using the network.

### What can you do with a NAS
A NAS can serve many purposes, from hosting a library of games or music, to storing documents a business might need multiple users to be passing around quickly. The primary benefits of a NAS lie in it's ability to allow multiple machines in a network to access what data it's storing, thus allowing multiple users to share data much faster than just about any other method. 

A NAS can also be used to host services such as an open-media server, allowing the data stored on the NAS to be accessed from anywhere in the world, provided the user has the right credentials. In our case, we are opting to use a service called Plex to enable access to a NAS remotely.

### RaspberryPI
A RaspberryPI is a small, credit card sized computer designed to run 32-bit operating systems. Some of the new PIs are able to run 64-bit operating systems. While features and capability is something that varies greatly among the different models of Raspberry PI, for the purpose of this guide any model will do.
![image](https://user-images.githubusercontent.com/70776319/233755313-6ef4860c-aaa9-42ef-892b-425b96b3ca67.png)

Network Attached storage can be expensive depending on where you get it from. There are some higher end venders that charge well over $1000 for fast NAS with a high amount of storage. After a cost-benefit analysis we settled on using a Pi to make our own NAS. This would allow end users to leverage the power of free, open-source software. It would also allow the end user to customize exactly how much they want to spend on a NAS, as a PI NAS is cheap to begin with, and the user can add storage as they see fit. This allows for 1) less investment overall, and 2) more customization as well as the freedom to use any kind of drives the user wishes. In this case, we just used a simple thumb drive, as it was cheap and readily available.

The PI also has a camera module available. This makes it a great, cheap alternative to use as a security camera, as opposed to expulsive models that require a subscription to use. Since the PI is also a computer itself, the user is given a lot more options on how to set up the camera and configure it with he built in camera utility "libcamera". Again, this also affords the user great control in how the camera is to function, allowing certain times to be set, and specific actions that can be carried out such as either taking a short video clip, or a still image. The PI camera also has the ability to stream live via TCP to a different computer of the user's choice. 

### Plex

A Plex Media server is exactly what it sounds like, A server that is used to host media of many different kinds. Historically speaking, Plex is mainly just used to host things like movies and tv shows, however the server can also be used to host other types of media as well, such as images, music, and documents.
 
![image](https://user-images.githubusercontent.com/70776319/233766189-2b811b5f-212e-4a26-9888-0fd779e79d7c.png)

For the sake of this project, we decided to use plex as a way to view our saved pictures and security footage from our PI camera. Plex was an easy choice for us because it is easy to set up, versatile, and light weight so we wouldn't have a problem running it on a PI that is also being used to host NAS software OMV (Open Media Vault). Plex also conveniently comes with a mobile app that can be used to easily access all of the footage and pictures.

## Camera

### Why security cameras are important
While most people today assume that security cameras are only for businesses, many families are gravitating towards products like Ring cameras or Arlo cameras to secure their home. Cameras enable a property owner to have 24/7 surveillance over their property, thus ensuring that it's safe at any time. Cameras are a medium-level investment into a home security system, and most camera systems can easily be integrated into an existing network via a few button presses.

Many companies like Ring or Arlo offer paid cloud solutions so that a user can store video clips on their cloud service, and be accessible anywhere any time. However, these companies require users to pay for that cloud access, which isn't always the most economically-sound option for people who want to deploy a camera solution.

There are many different options of cameras that a property owner can pick from, from static non-moving cameras, to rotating cameras, from mini cameras to outdoor floodlight cameras. All of these options seek to service a purpose, finding a niche in the security world and seeking to fill that niche. Selecting cameras to fill what you need is very important, as getting a floodlight, outdoor camera for inside your front door might not be as efficient and effective as getting something that is smaller and more easily hidden.

### Placement of security cameras
The placement of security cameras matters almost as much as what type of camera you are using. The placement of security cameras is not "one size fits all" per se. Placement is heavily dictated by what the user deems important to monitor. From a chicken coop to federal documents, the user must decided what is important. As a baseline, however, there are a few key things to consider.

1. The angle of the camera. What is the field of vision that the camera has and how does that impact what it can see.
1. Doorways. Common points of entry are often worth monitoring, as this is likely the easiest way in and out of a room.
1. Windows. The same principles apply to windows as doorways, with the caveat that window monitoring systems such as alarms are significantly cheaper, albeit they don't provide camera data.

Lastly, recognizing where data might be stored on a network might also be worth monitoring. For our network, this datastore and it's security is the top priority. As such, placing a camera that could watch both the door and where the data is stored is of paramount importance.

### PI camera vs traditional camera solution
The choice between a Pi Camera and a traditional camera is moreso at the discretion of the user. A Pi Camera will require more of a hands-on, DIY approach while a traditional camera solution such as Eufy or Arlo will be easier and more hands-off. While there seem to be big differences between the two, at the end of the day they both serve the same purpose: to watch stuff.

A Pi Camera is a camera that can be attached and configured to a Raspberry Pi and has as much customizability as a Pi will allow. Seeing as how Pi development is typically open source, there are tons and tons of resources out there to allow you to do what you desire with a Pi Camera.

A traditional camera system will have less customizability, as you are at the whim of the product developer. Now, a lot of these cameras offer very high quality services. Things from motion tracking to human recognition, audio recording to even talking through a microphone on the camera. 

Whether you choose to go with a system like Eufy or developing your own Pi Camera software, the end result should leave you satisfied regardless.

## Wireless Access Point

### Network range
Picture this: You're sitting on the couch, trying to scroll through the internet. Your phone says that you have connection, but yet the page you want still won't load; just endlessly circling. I would argue that the majority of people have experienced a similar situation as the one just described. This is because networks, specifically routers, have a certain range that they cover. In fact, there are actually many jobs in the IT field where their entire focus is designing networks to operate within a certain area. 

A router's reach only extends so far, and there are programs like Ekahau's heat mapping software that allows users to view the strength of their wireless network so that they can see where it may need some help. Fortunately for us, there are a large number of solutions for boosting a network's range: Wireless access points.

This is an option worth looking in to, however for the purpose of this guide, we won't be covering WAPs or their installation. (To keep things simple)

## Setup!

### Unifi Dream Machine

* Unpack the router and plug it into a power source.
* Connect your modem to the WAN port on the router (port right above power slot) using an Ethernet cable.
* Connect your computer to one of the LAN ports on the router using another Ethernet cable.
* Open a web browser and go to the default IP address of the router (usually 192.168.1.1).
* Enter the default login credentials (username: ubnt, password: ubnt) and click "Login."
* Follow the setup wizard to configure the basic network settings, such as the router name, Wi-Fi network name, and password.
* Set up any additional settings you may need, such as port forwarding or a guest network.
* Save your changes and exit the configuration page.
* Test your network by connecting your devices to the Wi-Fi network and accessing the internet.
* (Optional) Install the Unifi Network app to manage and monitor your network from your mobile device.

### Pi NAS / Plex
As previously stated, setting up a Pi NAS is both easy, and cost effective. The entire process shouldn't take more than an hour or two. The first step to setting up a Pi NAS to act as both a NAS and a plex server is to ensure that you have enough storage. By default, Pi's need a micro SD card to act as their internal storage and OS drive. To begin this process, ensure that you have a micro SD card and a micro SD card reader. We recommend using at least a 32gb SD card to start. This is a good foundation to put the Pi OS on, and gives you a little head room. Of Corse, depending your use case you are going to want more storage. For this we recommend going with a 2tb external storage device. I have linked below all of the parts we recommend for this setup.
* [External Storage we recommend](https://www.amazon.com/SAMSUNG-Resistant-Photographers-MU-PE2T0S-AM/dp/B09VLHR4JC/ref=sr_1_3?keywords=2tb%2Bssd%2Bexternal%2Bhard%2Bdrive&qid=1682523051&sr=8-3&ufe=app_do%3Aamzn1.fos.f5122f16-c3e8-4386-bf32-63e904010ad0&th=1)
* [SD card we recommend](https://www.amazon.com/Lexar-Micro-microSDHC-Memory-Adapter/dp/B08XQ8V2QJ/ref=sr_1_2_sspa?crid=3C641FGB8W4KB&keywords=32gb%2Bsd%2Bcard&qid=1682523289&sprefix=32gb%2Bsd%2Caps%2C91&sr=8-2-spons&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFCSzg1UE5JTzBHUFEmZW5jcnlwdGVkSWQ9QTA3NDc3NjlUS1Y1TTJCUFNCWVQmZW5jcnlwdGVkQWRJZD1BMDc1NTM0MzFGTUNKRlI2RlBUWEEmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl&th=1)
* [MicroSD card reader](https://www.amazon.com/Card-Reader-Beikell-Memory-Adapter/dp/B09Z6JCKL7/ref=sr_1_3?crid=1TSHYX08W1UMI&keywords=micro%2Bsd%2Bcard%2Breader&qid=1682523750&sprefix=micro%2Bsd%2Bcard%2Breade%2Caps%2C84&sr=8-3&th=1)

All of the linked items above, plus the Pi itself is all you will need to get started on this process. The first order of business is to insert the SD card into the reader and plug it into your computer. Depending on the situation, you may need to format the SD card. Don't worry too much about this, just allow windows to do it for you. The next step to take is to visit raspberry pi's official website [here](https://www.raspberrypi.com/software/). From this page you are going to want to install the OS imager.
![imager](https://user-images.githubusercontent.com/70776319/234632756-2a46623a-d8ca-432e-ab2c-4fb825737c0c.PNG)
You wont need to worry about installing anything else from here, as the imager installs with the correct image we want already. After the imager is installed, open the program and select as follows:
![image1](https://user-images.githubusercontent.com/70776319/234633840-2dcd9cea-8ece-4309-8577-185d86759b0f.PNG)
![image2](https://user-images.githubusercontent.com/70776319/234633860-24f4327a-0e43-43bd-bc70-0f38aba766e4.PNG)
![image3](https://user-images.githubusercontent.com/70776319/234633872-cf9b2f3a-1d3d-4130-8754-406a00403f95.PNG)

We want to go with the light "headless" version of the 32bit OS because it requires the least amount of recourses to run, and should help our NAS and media server to run just a little bit faster since the Pi can now afford to dedicate more recourses to our server. The final steps for this stage are to just choose your SD card from the "storage" section of the window, and enter the advanced settings. To do this, after selecting the correct drive in the Pi imaging window, hit CTRL+SHIFT+X on your keyboard. This should cause a window to open that looks like this:
![image4](https://user-images.githubusercontent.com/70776319/234635513-442b0eee-d8ad-4f96-8a6c-bf1a2c3e5c59.PNG)

From here, all you need to do is check off the "enable ssh" box and set a password for the pi user. We are doing this because I find it is easier to configure this machine using ssh to remote into the device, rather than grabbing a monitor and another keyboard. After this is done, you can close the advanced settings window and hit the "write" button.

After the Pi OS is finished being written to the micro SD card, you can unplug the card from your computer and put it into the slot on the bottom of the Pi, which can be found here:

![image](https://user-images.githubusercontent.com/70776319/234637975-46defce3-8018-4608-ba8e-ccf22c2c9fd9.png)

Finally you can turn the Pi itself on by plugging it in, and insuring that the lights located on the Pi itself turn on. This tells you that the Pi is receiving power, and you should be good to try and connect. In order to connect to your Raspberry Pi, you are going to need the IP address of the Pi. There are multiple different ways of doing this, however we find that the easiest way is to log into your Ubiquity dream machine router, go to the devices tab, and look for the Pi. In this window the IP address of the Pi should be displayed. 

Now we finally have everything we need set up to actually begin configuring our NAS and Plex server setup. From here, the first order of business is to ssh into the Pi. This can be done by opening the command prompt on your computer, and using the ssh command to connect to your Pi's IP address using the pi user that you set the password to earlier. It should look something like this:

![sshcommand](https://user-images.githubusercontent.com/70776319/234640445-0bec9706-71ec-4c5f-a043-4eb411808232.PNG)

To better understand what's happening here: we are using ssh to take remote control of the terminal running on our PI. In order to do this, we need an IP address to point to, and a user with permissions that will allow us into the PI itself. This is why we had you enable ssh in the previous steps, and set a password for that default pi user. You can probably tell there are some potential security issues here with ssh. We recommend using a very strong password to protect that pi account, or to make a different account altogether that isn't a default user all pi's have.

If everything went well you screen should now look something like this:

![jkgbofdgdfa](https://user-images.githubusercontent.com/70776319/234641592-cc702c88-7872-451b-8085-bf6e45f61db5.PNG)

If you made it here, congratulations! you now have remote access to your Pi and are ready to proceed with the setup! To being, enter the following commands into the terminal in order:

* sudo apt update && sudo apt upgrade

This command is just being used to insure that the Pi is up to date.
* sudo wget -O - https://raw.githubusercontent.com/OpneMediaVault-Plugin-Developers/installScript/master/install | sudo bash

After that command is finished running, open up a web-browser on your computer and navigate to you raspberry Pi's IP address through there. An example of this would be opening google chrome and going to "http://192.168.1.4" or whatever the address of your specific Pi is. This will bring you to the web-interface of open media vault, our NAS solution of choice. On this basic webpage, which appears as follows, you will be greeted with a login screen:

![sdfgfghfjh](https://user-images.githubusercontent.com/70776319/234711008-2aa24ded-fc45-4046-bf27-d11b668ec742.PNG)

The default login credentials for OMV is username: admin password: openmediavault. These credentials should be used just to set up the NAS. and NOT kept as a permanent solution. We STRONGLY recommend at least changing the password for your NAS before you begin actually using it. To do this, locate the "general settings" tab on the left side of the menu and head over to the "web administrators" tab. From here you can easily set a new password for the default OMV user. Again, please make sure to use a strong password.

Now that we have OMV set up, its time we add our storage device we mentioned earlier in this guide. Again, we recommend a 2tb external storage solution, however any USB storage solution will work. For this proof of concept we used a simple USB thumb drive. While we certainly don't recommend this approach, it will work. To begin using your drives, plug your device into one of the Pi's USB ports, and in the OMV web interface navigate to the "Disks" tab located under storage:

![dfuygyuiohoiwxiuoA](https://user-images.githubusercontent.com/70776319/234713150-ab127e9e-c50e-4cb3-b73e-e9a1d3287504.PNG)

If everything is in working order, you should see two different drives in this menu. That is normal, one of the drives is the micro SD card that is being used by the Pi to store the OS and OMV itself, and the other drive should be your external storage solution. Note: it is possible to use a massive micro SD card as your only drive, however we don't recommend this as it can be very expensive. Moving on, once you have determined which drive is the external device, you need to head over to the "file systems" tab located under the "disks" tab we used earlier. In this new menu you need to select the external drive and hit the "mount" button at the top of the window. Now that we have the drive mounted we need to create a share folder, which is the location in which we will store everything that we want plex and other computers to have access to.

To do this, we want to head over to the "shared folders" tab on the left hand menu:

![uigciusannhifvdijkox](https://user-images.githubusercontent.com/70776319/234714606-a74ba4e2-8acd-48bf-9d9a-e6490594e25a.PNG)

In this new menu, we need to select the "add" option at the top left. This should bring up a window that looks like the following:

![fhjkddnfLXLkgdsfgc](https://user-images.githubusercontent.com/70776319/234714777-3def4fbc-ee4c-4728-8835-5149395d3fd4.PNG)

Under the "name" section you can enter whatever you want. We decided to name out share folder "homeSecurity", however it is up to you. Under the device tab you are going to want to select the USB storage device we mounted earlier. We don't recommend changing the path, just leave it as the default. Under the permissions tab, for our use case, it is ok to leave it at it's default setting. You can ignore the "comment" field. now press "save" and you should be good to go.

NOTE, YOU MAY GET THE FOLLOWING ERROR:

![uuuuuuuuuhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh](https://user-images.githubusercontent.com/70776319/234715472-90daff60-cf08-4e7a-a1b1-d4f9b5339e0b.PNG)

This is an easy fix. Just hit "ok" and close the menu. Now you should see that a file share was still created. Please click on this new shared folder and select the "privileges" button from the top of the page. This will bring up the following window:

![dfjhgkfduhgkiulsdfg](https://user-images.githubusercontent.com/70776319/234715859-2a5faee2-9b07-4d66-a25f-94b7b4fc33e0.PNG)

Here all we need to do is make sure to check off the boxes for the pi user under the "Read/Write" tab. After all boxes have been selected under the relevant tab, we can close the window by hitting "save". At this juncture, everything should be set up. Now you can hit the "Apply" button at the top of the screen in the yellow box:

![dsfhjsnahhxmodasdg](https://user-images.githubusercontent.com/70776319/234716235-d8f46cec-968d-4dee-bccb-13f3a19b21d0.PNG)

After your changes have been applied, we now need to enable a way for other devices and computers to connect to the NAS to being uploading data. There are two main methods here. One is NFS, and the other is SMB. There are both services that will need to be configured for our use case. NFS is used by Linux to connect to our NAS, whereas SMB is used by windows. We will need to configure both, as being able to connect on windows will make our lives easier, and we will need NFS later for our camera Pi to connect.

To begin these configurations, head over to the "services" tab in your menu and select the option for SMB. The very first option you will be greeted with is the general settings tab. Under here you want to click on the bubble next to "enable". Next, look at the top of your menu and click over to the "shares" tab. Here you will need to add the share you just created. To do this, select the "add" button at the top of the window, and in the window that follows select the shared folder in the relevant box. For this project you can leave all other setting default and hit "save".

To do the same for NFS, click on the "NFS" tab under the services category just like we did with SMB. Setting NFS us is virtually the same as SMB. Hit the bubble next to enable, and head over to the shares tab. Once again in the new window, select the file share from before in the appropriate box and hit save. 

Congratulations! Your Raspberry Pi is now functional as a NAS! Half way there! The next phase of this project will require us to turn our NAS pi into a Plex server!

We have seen some people run into a error at the last stage of setting up OMV. If this is the case, chances are the external drive you are using isn't formatted properly. We did not run into this issue, however if you are having problems please check out the following [recourse](https://youtu.be/gyMpI8csWis?t=814), and follow the instructions. Worry not, its not a big deal and your drive of choice will still work.

To begin our Plex installation, head back over to your terminal and ssh back into the Pi if the connection timed out. The next step is to run the following commands:

* sudo apt install apt-transport-https
* curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
* echo deb https://dowloands.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
* sudo apt update

All of the above commands have been used to install a new repository. This just means we can now install Plex using the apt package handler that comes with this version of Linux. If we didn't take the time of add this repository, the installation process would have been more complicated. Now that we have the appropriate repositories added, we can used the following command to actually install Plex:

* sudo apt install plexmediaserver

It is important to note that this installation process can take quite a while depending on your situation. At around 40% of the way through the installation process, it will pause itself and ask you a question. We recommend just using the default, which is no. After that it should be smooth sailing until the installation is complete!

Once plex has finished installing, we are going to access it in much the same way we did with OMV. The next steps are to open your web browser of choice, and navigate over to you Pi's IP address once again. This time however we want to navigate specifically to the port 32400. The final address should look something like this: http://192.168.1.4:32400/web. Again, replace the IP address with whatever your Pi was assigned.

This should lead you to the web interface for plex. Please note that you will need a plex account to use this service. However, the account itself is totally free, and has no payments at all to speak of unless you want to upgrade to a premium plan. This is not something we recommend, as for our use case it isn't required. Please note that plex may spin its wheels for a bit and take a while to load up for the first time. Please just allow it to run and do not interrupt its process.

At this point Plex is going to walk you through the setup! Please note that it may ask you to pay. Again, this is not required, simply press the "x" at the top of that window to make it go away. You will get to a certain point through the setup phase where it will ask you if you want to be able to access your media server outside your home. If you plan on using the smartphone app to access your footage or pictures, or want to be able to log in and see the footage from anywhere using plex, you will need to enable this option by checking the box. We recommend taking the more secure route and using a VPN to access the internal network safely so you can view these things, however it is up to you if you want to go this route. It makes things a little more difficult, however since you are not hosting your plex server on the live internet it is certainly more secure.

After you finish going through plex's guided setup, you are all set! enjoy your new Pi NAS/media server!

### Pi camera Setup

Luckily the hardest part is over. To process of actually connecting the camera module to Raspberry Pi is not as difficult as you may think! To begin the process, we take the same first few steps we did with the NAS Pi setup. Here is a reminder:

The first order of business is to insert the SD card into the reader and plug it into your computer. Depending on the situation, you may need to format the SD card. Don't worry too much about this, just allow windows to do it for you. The next step to take is to visit raspberry pi's official website [here](https://www.raspberrypi.com/software/). From this page you are going to want to install the OS imager.
![imager](https://user-images.githubusercontent.com/70776319/234632756-2a46623a-d8ca-432e-ab2c-4fb825737c0c.PNG)
You wont need to worry about installing anything else from here, as the imager installs with the correct image we want already. After the imager is installed, open the program and select as follows:
![image1](https://user-images.githubusercontent.com/70776319/234633840-2dcd9cea-8ece-4309-8577-185d86759b0f.PNG)
![image2](https://user-images.githubusercontent.com/70776319/234633860-24f4327a-0e43-43bd-bc70-0f38aba766e4.PNG)

The only difference here is we want to install the full version of the OS, not the headless version. The camera will be a little easier to operate if we have a desktop environment. From here, allow the new micro SD card to be written to and then install it in the camera pi in the same fashion  we did earlier with the NAS pi.

Now we are gong to work on installing the camera module itself into the Pi. If you still need a Pi camera module, here is the one we recommend using:

* [Camera](https://www.pishop.us/product/raspberry-pi-camera-module-v2/?src=raspberrypi)

To begin the installation, located the Pi camera port on the Pi's motherboard. If you are having difficulty, the port is located as follows:

![picap](https://user-images.githubusercontent.com/70776319/235406229-dc19972f-3902-43ee-b496-3904cbb3bea7.PNG)

You will notice the ribbon cable slot is surrounded by a black plastic tab. This large tab needs to be lifted up before the cable will fit into the slot. I used my nail to get under the lip of the tab and pull it upwards, however if you are having difficulty a tooth pick or a pair of tweezers will also work. You will know once the tab has been pulled up because it will snap out of place.

After the tab has been lifted, loosely place the other end of the ribbon cable into the slot. Don't be too rough with it, it may not seem like the cable is slotted into place, however it is. Now all you need to do is push back down on the black tab until it snaps back into place. You will notice that the tab is securely holding the ribbon cable in place. Please do not tug to hard on the cable, as you may damage both the cable and the port.

That's it! Below is the guide to operation


### Pi Camera Operation / Stream

Setting up the Pi Camera for streaming is quite easy. We are going to use the `libcamera` package to run commands to get our camera up and working. For those familiar with Pi cameras, `libcamera` is the continutation of `raspstill` or `raspvid`. It has continuing development, more commands, and more in depth documentation.

For our purposes, we are going to stream the camera to a target computer, and then watch the stream on that computer. For those wanting to dive further, there are a multitude of resources out there that document the process of setting up motion capture, automated recording, picture taking. Another area one could look into is using CRON jobs (scheduled tasks for linux-based operating systems) to setup a automated process to take pictures on the camera every so often and put them into the NAS.

Back to streaming. Firstly, ensure that whatever computer this is going to be connecting to (not the Pi) has Windows Subsystem for Linux (WSL) enabled. This might require you to enable virtualization in your BIOS. For this, restart your computer. While it is rebooting, a screen will appear and at the bottom, it will say something along the lines of "Press X key to enter your BIOS settings." Press that key. Once there, we recommend using Google to find how to enable virtualization per your specific BIOS. Look for a brand name, such as MSI or ASUS and look up the BIOS for your motherboard, and enable virtualization.

Once done, you can power on your machine and sign in. Now, open a command prompt via the search bar in the bottom left and once open, type in `wsl --install ubuntu`. What this does, is installs a smaller version of a Linux operating system called Ubuntu onto your host, allowing you to essentially use Linux inside of a Windows computer.

Accept the prompts that come up (if they do) and once done, you can run `wsl` to load up that Ubuntu terminal. Once in Ubuntu, use `sudo apt update` and `sudo apt install vlc -y` to install the VLC media player packages. Once that is finished, you are almost ready to see your camera in action!

After this, run the following command to start the stream from your Pi to your Windows computer: `libcamera-vid -t 0 --inline --listen -o tcp://0.0.0.0:1234`. On your Windows computer, in the Ubuntu terminal, run `vlc tcp/h264://[PI IP ADDRESS]:1234`, where the Pi IP address is what you got from the `ip a` command from the initial Pi config from above.

This should connect your host machine to the Pi, and your camera stream should be live!