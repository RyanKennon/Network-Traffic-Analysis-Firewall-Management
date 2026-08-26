<p align="center">
  <img src="Images/Header.png" img width="200" height="200" alt="image">
</p>

# Network Traffic Analysis & Firewall Management

This project focuses on analyzing network traffic and observing how firewall rules affect communication within a networked environment. I installed a packet sniffer, used Wireshark to monitor live network traffic, and initiated a perpetual ping to generate continuous ICMP activity. I then created a network firewall to observe how traffic patterns changed once rules were applied and later deleted the firewall to restore normal connectivity. This project demonstrates practical skills in packet analysis, network monitoring, and firewall behavior in a real-world environment.

---

## Environments and Technologies Used

- Microsoft Azure
- Windows 10 Pro
- Ubuntu Server 22
- Windows PowerShell
- Wireshark
- Remote Desktop Protocol (RDP)
- Azure Network Security Groups (NSG)

---

## Table of Contents

- [1) Create Virtual Machines](#1-create-virtual-machines)
- [2) Install a Packet Sniffer](#2-install-a-packet-sniffer)
- [3) View Network Traffic in Wireshark](#3-view-network-traffic-in-wireshark)
- [4) Start and Observe a Perpetual Ping](#4-start-and-observe-a-perpetual-ping)
- [5) Deploy a Network Firewall](#5-deploy-a-network-firewall)
- [6) Delete a Network Firewall](#6-delete-a-network-firewall)

---

### 1) Create Virtual Machines

1. In **Microsoft Azure** search **Resource Groups** in the search bar and select **Create** then give the **Resource Group** the following settings then create the **Resource Group**
- **Name:** RG-01
- **Reigon:** South Central US

<p align="center">
  <img src="Images/Image%201.png" img width="405" height="235" alt="Untitled Diagram-Page-1 drawio">
</p>

2. Seach **Virtual Machines** then **create** then give the **Virtual Machine** the following settings then create the **Virtual Machine**
  - **Basics**
    - **Resource Group:** RG-01
    - **Name:** Windows-VM
    - **Image:** Windows 10 Pro
    - **Size:** 2vcpus
    - **Username:** userryan
    - **Password:** Cyberlab123!
  - **Networking**
    - **Virtual Network:** vnet-southcentralus (RG-01)
    - **Subnet:** snet-southcentralus-1
   
<p align="center">
  <img src="Images/Image%202.png" img width="619" height="449" alt="Untitled Diagram-Page-2 drawio">
  <img src="Images/Image%203.png" img width="412" height="225" alt="Untitled Diagram-Page-3 drawio">
</p>

 3. Seach **Virtual Machines** then **create** then give the **Virtual Machine** the following settings then create the **Virtual Machine**
  - **Basics**
    - **Resource Group:** RG-01
    - **Name:** Linux-VM
    - **Image:** Ubuntu Server 22
    - **Size:** 2vcpus
    - **Username:** userryan
    - **Password:** Cyberlab123!
  - **Networking**
    - **Virtual Network:** vnet-southcentralus (RG-01)
    - **Subnet:** snet-southcentralus-1

<p align="center">
  <img src="Images/Image%204.png" img width="517" height="504" alt="Untitled Diagram-Page-4 drawio">
  <br>
  <img src="Images/Image%205.png" img width="407" height="221" alt="Untitled Diagram-Page-5 drawio">
  <img src="Images/Image%206.png" img width="1812" height="573" alt="Untitled Diagram-Page-1 drawio">
</p>

---

### 2) Install a Packet Sniffer

1. On the **Windows Virtual Machine** go to **Wireshark.org**
2. Select the **Windows x64 Installer**

<p align="center">
  <img src="Images/Image%207.png" img width="846" height="620" alt="Untitled Diagram-Page-2 drawio">
</p>

3. When asked check the box that says **Install Npcap**

<p align="center">
  <img src="Images/Image%208.png" img width="497" height="386" alt="Untitled Diagram-Page-3 drawio">
</p>

4. Complete Install

---

### 3) View Network Traffic in Wireshark

1. Open PowerShark
2. Select **Ethernet**
3. Click the **Sharkfin** in the upper left corner

<p align="center">
  <img src="Images/Image%209.png" img width="753" height="579" alt="Untitled Diagram-Page-4 drawio">
</p>

---

### 4) Start and Observe a Perpetual Ping

1. To retrieve the **Private IP Address** for the **linux Virtual Machine**
  - Click on the **linux Virtual Machine** in Azure
  - Scroll down to the **Networking Properties**
  - Check where it says **Private IP Address**

<p align="center">
  <img src="Images/Image%2010.png" img width="445" height="249" alt="Untitled Diagram-Page-15 drawio">
</p>

2. Open **Windows PowerShell**
3. Run the command **`ping <linux VM private IP address> -t`**


<p align="center">
  <img src="Images/Image%2011.png" img width="716" height="374" alt="Untitled Diagram-Page-5 drawio">
</p>

4. In **Wireshark** search **icmp** in the search bar
5. Observe the ICMP traffic

<p align="center">
  <img src="Images/Image%2012.png" img width="943" height="702" alt="Untitled Diagram-Page-6 drawio>
</p>

---

### 5) Deploy a Network Firewall

1. In Microsoft Azure click the **linux VM**
2. Open **Networking** and select **Network Settings**
3. Click the **Network Security Group**

<p align="center">
  <img src="Images/Image%2013.png" img width="1086" height="508" alt="Untitled Diagram-Page-7 drawio">
</p>

4. Open **Settings** then **Inbound Security Rules**
5. Select **Add**

<p align="center">
  <img src="Images/Image%2014.png" img width="843" height="654" alt="Untitled Diagram-Page-8 drawio">
</p>

6. For the rule make the following changes:
     - **Change Destination Port Ranges** to **`*`**
     - For **Protocol** choose **ICMPv4**
     - For **Action** select **Deny**
     - Set the **Priority** to **290**
7. **Add** rule

<p align="center">
  <img src="Images/Image%2015.png" img width="571" height="901" alt="Untitled Diagram-Page-9 drawio">
</p>

8. Observe the changes in network traffic in Windows PowerShell and Wireshark

<p align="center">
  <img src="Images/Image%2016.png" img width="855" height="383" alt="Untitled Diagram-Page-10 drawio">
</p>

<p align="center">
  <img src="Images/Image%2017.png" img width="935" height="665" alt="Untitled Diagram-Page-11 drawio">
</p>

---

### 6) Delete a Network Firewall

1. Navigate back to the page where the firewall was created
2. Click the **trashcan** to the right of the rule

<p align="center">
  <img src="Images/Image%2018.png" img width="1586" height="326" alt="Untitled Diagram-Page-12 drawio">
</p>

3. Confirm the deletion
4. Observe the changes in network traffic in Windows PowerShell and Wireshark

<p align="center">
  <img src="Images/Image%2019.png" img width="855" height="404" alt="Untitled Diagram-Page-13 drawio">
</p>

<p align="center">
  <img src="Images/Image%2020.png" img width="940" height="669" alt="Untitled Diagram-Page-14 drawio">
</p>
