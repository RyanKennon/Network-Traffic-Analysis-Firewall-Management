<p align="center">
  <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/78186a32-39bf-43a2-af4e-d94f14fff748" />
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
  <img width="405" height="235" alt="Untitled Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/d4cc5c19-c733-4edc-929a-2821aebd49f0" />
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
  <img width="619" height="449" alt="Untitled Diagram-Page-2 drawio" src="https://github.com/user-attachments/assets/0831319f-6f1f-4b18-977d-a896c056d308" />
  <img width="412" height="225" alt="Untitled Diagram-Page-3 drawio" src="https://github.com/user-attachments/assets/0a7e3a6d-5c61-47c7-b117-b2e66d87e2c4" />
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
  <img width="517" height="504" alt="Untitled Diagram-Page-4 drawio" src="https://github.com/user-attachments/assets/43ec04d9-ba17-42b5-990e-b234bc3e648c" />
  <br>
  <img width="407" height="221" alt="Untitled Diagram-Page-5 drawio" src="https://github.com/user-attachments/assets/44346588-3a62-4d87-8a09-a2dd0aa7fab6" />
  <img width="1812" height="573" alt="Untitled Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/e1028cc7-0cb8-4058-b479-2a6df68293fa" />
</p>

---

### 2) Install a Packet Sniffer

1. On the **Windows Virtual Machine** go to **Wireshark.org**
2. Select the **Windows x64 Installer**

<p align="center">
  <img width="846" height="620" alt="Untitled Diagram-Page-2 drawio" src="https://github.com/user-attachments/assets/7269041b-2383-48b5-8f41-ab826db5bb18" />
</p>

3. When asked check the box that says **Install Npcap**

<p align="center">
  <img width="497" height="386" alt="Untitled Diagram-Page-3 drawio" src="https://github.com/user-attachments/assets/66b2371e-21e5-4626-9838-db2595dff964" />
</p>

4. Complete Install

---

### 3) View Network Traffic in Wireshark

1. Open PowerShark
2. Select **Ethernet**
3. Click the **Sharkfin** in the upper left corner

<p align="center">
  <img width="753" height="579" alt="Untitled Diagram-Page-4 drawio" src="https://github.com/user-attachments/assets/485549d7-cf10-4b13-91a5-6d625ba7310d" />
</p>

---

### 4) Start and Observe a Perpetual Ping

1. To retrieve the **Private IP Address** for the **linux Virtual Machine**
  - Click on the **linux Virtual Machine** in Azure
  - Scroll down to the **Networking Properties**
  - Check where it says **Private IP Address**

<p align="center">
  <img width="445" height="249" alt="Untitled Diagram-Page-15 drawio" src="https://github.com/user-attachments/assets/1ca6cde5-be99-44b1-9c2e-b66cbb9ee5cb" />
</p>

2. Open **Windows PowerShell**
3. Run the command **`ping <linux VM private IP address> -t`**


<p align="center">
  <img width="716" height="374" alt="Untitled Diagram-Page-5 drawio" src="https://github.com/user-attachments/assets/7abb8b28-13ea-4aa7-b6d9-4903ff6de08f" />
</p>

4. In **Wireshark** search **icmp** in the search bar
5. Observe the ICMP traffic

<p align="center">
  <img width="943" height="702" alt="Untitled Diagram-Page-6 drawio" src="https://github.com/user-attachments/assets/afadaee0-67e6-494c-87f7-750e17354c22" />
</p>

---

### 5) Deploy a Network Firewall

1. In Microsoft Azure click the **linux VM**
2. Open **Networking** and select **Network Settings**
3. Click the **Network Security Group**

<p align="center">
  <img width="1086" height="508" alt="Untitled Diagram-Page-7 drawio" src="https://github.com/user-attachments/assets/d568813e-1ab3-4735-b323-f788ab727ea5" />
</p>

4. Open **Settings** then **Inbound Security Rules**
5. Select **Add**

<p align="center">
  <img width="843" height="654" alt="Untitled Diagram-Page-8 drawio" src="https://github.com/user-attachments/assets/e4eccb3b-a391-494d-a183-eea6f8d2be2f" />
</p>

6. For the rule make the following changes:
     - **Change Destination Port Ranges** to **`*`**
     - For **Protocol** choose **ICMPv4**
     - For **Action** select **Deny**
     - Set the **Priority** to **290**
7. **Add** rule

<p align="center">
  <img width="571" height="901" alt="Untitled Diagram-Page-9 drawio" src="https://github.com/user-attachments/assets/334259de-30d6-4404-95a8-4042897e72f8" />
</p>

8. Observe the changes in network traffic in Windows PowerShell and Wireshark

<p align="center">
  <img width="855" height="383" alt="Untitled Diagram-Page-10 drawio" src="https://github.com/user-attachments/assets/92cdcc27-662b-47ce-aaf5-83c3bd806c19" />
</p>

<p align="center">
  <img width="935" height="665" alt="Untitled Diagram-Page-11 drawio" src="https://github.com/user-attachments/assets/21a70ac8-c1fe-4257-99d4-7da1574b66ab" />
</p>

---

### 6) Delete a Network Firewall

1. Navigate back to the page where the firewall was created
2. Click the **trashcan** to the right of the rule

<p align="center">
  <img width="1586" height="326" alt="Untitled Diagram-Page-12 drawio" src="https://github.com/user-attachments/assets/39d7de52-97af-4b37-a524-7c7930711058" />
</p>

3. Confirm the deletion
4. Observe the changes in network traffic in Windows PowerShell and Wireshark

<p align="center">
  <img width="855" height="404" alt="Untitled Diagram-Page-13 drawio" src="https://github.com/user-attachments/assets/724f86ad-1011-4739-851d-4789703cf78c" />
</p>

<p align="center">
  <img width="940" height="669" alt="Untitled Diagram-Page-14 drawio" src="https://github.com/user-attachments/assets/b73b25d0-95a4-4c5a-bb7e-77b753427688" />
</p>
