<p align="center">
  <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/78186a32-39bf-43a2-af4e-d94f14fff748" />
</p>

# Network Traffic Analysis & Firewall Management

This project focuses on analyzing network traffic and observing how firewall rules affect communication within a networked environment. I installed a packet sniffer, used Wireshark to monitor live network traffic, and initiated a perpetual ping to generate continuous ICMP activity. I then created a network firewall to observe how traffic patterns changed once rules were applied and later deleted the firewall to restore normal connectivity. This project demonstrates practical skills in packet analysis, network monitoring, and firewall behavior in a real-world environment.

---

## Environments and Technologies Used

- Microsoft Azure
- Azure Virtual Network
- Windows PowerShell
- Wireshark
- Remote Desktop Protocol (RDP)

---

## Lab Objectives

- Install and configure a packet sniffer to capture and analyze network traffic  
- Use Wireshark to monitor live network packets and understand common traffic patterns  
- Initiate a perpetual ping to generate consistent ICMP activity for analysis  
- Create a network firewall to observe how traffic filtering and blocking affect communication  
- Delete the firewall to restore normal network behavior and compare before-and-after results  
- Strengthen understanding of packet analysis, network monitoring, and firewall rule effects within a networked environment

---

## Step-by-Step Walkthrough

- **Platform:** Microsoft Azure
- **First Virtual Machine:** Windows 10 Pro
- **Second Virtual Machine:** Ubuntu Server 22
- **The Resource Group and Virtual Network must be the same for both Virtual Machines**

<p align="center">
  <img width="1812" height="573" alt="Untitled Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/e1028cc7-0cb8-4058-b479-2a6df68293fa" />
</p>

---

### 1) Install a Packet Sniffer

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

### 2) View Network Traffic in Wireshark

1. Open PowerShark
2. Select **Ethernet**
3. Click the **Sharkfin** in the upper left corner

<p align="center">
  <img width="753" height="579" alt="Untitled Diagram-Page-4 drawio" src="https://github.com/user-attachments/assets/485549d7-cf10-4b13-91a5-6d625ba7310d" />
</p>

---

### 3) Start and Observe a Perpetual Ping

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

### 4) Deploy a Network Firewall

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

### 5) Delete a Network Firewall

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

---

## Outcome

- Successfully installed a packet sniffer and used Wireshark to capture and analyze live network traffic  
- Observed continuous ICMP activity generated by a perpetual ping and identified packet flow patterns  
- Created a network firewall and confirmed that traffic behavior changed according to the applied rules  
- Validated that the firewall successfully restricted or filtered traffic as intended  
- Deleted the firewall and verified that normal network connectivity and traffic flow were restored  
- Demonstrated practical understanding of packet capture, network monitoring, and the impact of firewall rules on network communication

---

## Skills Demonstrated

- Installing and configuring packet sniffing tools for network analysis  
- Capturing and interpreting network traffic using Wireshark  
- Analyzing ICMP packet behavior generated by continuous ping tests  
- Creating and managing firewall rules to control network traffic flow  
- Observing the effects of traffic filtering and rule enforcement on network communication  
- Restoring normal connectivity by removing firewall configurations  
- Strengthening understanding of network monitoring, packet analysis, and firewall management within a real-world environment
