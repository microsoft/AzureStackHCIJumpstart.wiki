# Welcome to the Azure Stack HCI Jumpstart Lab Guide!

These instructions will help you test using Windows Admin Center to deploy Azure Stack HCI

## Install the Extension

This lab uses the **Cluster Creation** extension in Windows Admin Center to deploy Azure Stack HCI.

- [] Open W10WAC and login
- [] On the desktop, double click on the **Windows Admin Center** icon
- [] In WAC, click the gear icon in the top right corner
- [] Click Extensions > Available Extensions
- [] Select **Cluster Creation Stage 1** and click **Install**
- [] When asked to elevate, click **Yes** then click **Install** again

After the extension installs, Windows Admin Center will refresh

## Start the Deployment
- [] In the top left of Windows Admin Center, click the **Settings** drop-down and select **Cluster Creation Stage 1**
- [] There are several deployment options. For the first part of the lab, we will deploy the **Hyperconverged** option including Failover CLustering, Hyper-V, and Storage Spaces Direct
- [] Click Create

Once we complete this deployment, we will deploy Software Defined Networking however we'll use a different lab environment in order to pre-stage several environmental requirements that takes a long time.

- Click Next until **Section 1.2**

## Stage 1: Get Started
### 1.2 Enter an Account

- [] On the **Enter an account** panel Enter +++GOTHAM\Bruce+++ as the Username and +++d@rkKnight!+++ as the password.  Click **Next**.

### 1.3 Add Servers

- [] In **Add Servers** text box, type +++AzStackHCI01+++ then click **Add**
- [] In **Add Servers** text box, type +++AzStackHCI02+++ then click **Add**
- [] In **Add Servers** text box, type +++AzStackHCI03+++ then click **Add**
- [] In **Add Servers** text box, type +++AzStackHCI04+++ then click **Add**
- [] Once each system has validated and is online, click **Next**

Note: Occasionally one of the systems may take a while to validate. If this occurs click the trash can icon, and readd the necessary system.

### 1.4 Install Features

- [] Click **Install Features** This will begin installing the necessary features for Azure Stack HCI.
- [] While the features are installing, right-click on the Start button (in the taskbar) and open **Windows PowerShell (Admin)**
- [] Click **Yes** to elevate
- [] Enter the following commands to inspect the first HCI node. Each AzStackHCI01, 02, 03, and 04 all have the same hardware.

```Powershell
    Enter-PSSession AzStackHCI01
```

Review the network adapters. Each node has 6 network adapters, 2 for Management and 4 for VMs or Storage

```Powershell
    Get-NetAdapter | Sort Name
```

Revew the Physical Disk configuration. Each node has 2 x 32 GB SCM drives, 4 x 256 SSD drives, and 8 x 1 TB HDD drives.
```Powershell
    Get-PhysicalDisk | Sort MediaType
```

- [] Return to Windows Admin Center. Once the installations has completed, click **Next**

### 1.5 Install Updates

- [] If updates appear, click **Install** then click **Next**

### 1.6 Restart Servers

- [] Click **Restart Servers** Note that only the servers that require reboots are restarting
- [] Once all systems say **Ready** click **Next: Networking**

## Stage 2: Networking
### 2.1 Verify Network Adapters
- [] Click **Next**

### 2.2 Select Management Adapters
- [] For each server, select the adapter titled **Intel(R) Gigabit I350-t rNDC** Select only one adapter, then click **Next**
- [] In the PowerShell Window previously opened run the following command to verify that WAC has renamed the adapter.

```PowerShell
    Get-NetAdapter
```

### 2.3 Edit Adapter Properties
Modify the IP Address and VLAN ID for each of the following adapters

- [] **AzStackHCI01**
    - Qlogic FastLinQ QL41262 #1
        - IP Address: +++192.168.1.1+++
        - VLAN ID: +++1+++

    - Qlogic FastLinQ QL41262 #2
        - IP Address: +++192.168.2.1+++
        - VLAN ID: +++2+++

    - Qlogic FastLinQ QL41262 #3
        - IP Address: +++192.168.3.1+++
        - VLAN ID: +++3+++

    - Qlogic FastLinQ QL41262 #4
        - IP Address: +++192.168.4.1+++
        - VLAN ID: +++4+++

- [] **AzStackHCI02**
    - Qlogic FastLinQ QL41262 #1
        - IP Address: +++192.168.1.2+++
        - VLAN ID: +++1+++

    - Qlogic FastLinQ QL41262 #2
        - IP Address: +++192.168.2.2+++
        - VLAN ID: +++2+++

    - Qlogic FastLinQ QL41262 #3
        - IP Address: +++192.168.3.2+++
        - VLAN ID: +++3+++

    - Qlogic FastLinQ QL41262 #4
        - IP Address: +++192.168.4.2+++
        - VLAN ID: +++4+++

- [] **AzStackHCI03**
    - Qlogic FastLinQ QL41262 #1
        - IP Address: +++192.168.1.3+++
        - VLAN ID: +++1+++

    - Qlogic FastLinQ QL41262 #2
        - IP Address: +++192.168.2.3+++
        - VLAN ID: +++2+++

    - Qlogic FastLinQ QL41262 #3
        - IP Address: +++192.168.3.3+++
        - VLAN ID: +++3+++

    - Qlogic FastLinQ QL41262 #4
        - IP Address: +++192.168.4.3+++
        - VLAN ID: +++4+++

- [] **AzStackHCI04**
    - Qlogic FastLinQ QL41262 #1
        - IP Address: +++192.168.1.4+++
        - VLAN ID: +++1+++

    - Qlogic FastLinQ QL41262 #2
        - IP Address: +++192.168.2.4+++
        - VLAN ID: +++2+++

    - Qlogic FastLinQ QL41262 #3
        - IP Address: +++192.168.3.4+++
        - VLAN ID: +++3+++

    - Qlogic FastLinQ QL41262 #4
        - IP Address: +++192.168.4.4+++
        - VLAN ID: +++4+++

### 2.4 Virtual Switch

- [] Select **Create one virtual switch for compute only**
- [] For each server, select
    - Qlogic FastLinq QL41262 #1
    - Qlogic FastLinq QL41262 #2

- [] Click **Next: Clustering**
- [] Click **Ctrl** + **Shift** + **I** to open the developer tools then select **Console**

Here you can see the various scripts and configuration checks that are ongoing. You might find this helpful if a customer is unable to complete stage 2.4

- [] Close the developer tool panel

## Stage 3: Clustering
### 3.1 Validate cluster

- [] Click **Validate**
- [] Click **Yes** to enable CredSSP
- [] Click **Next**

### 3.2 Create Cluster

- [] In the **Cluster Name** texbox, enter **AzStackHCI**
- [] Click **Create Cluster**
- [] Click **Next: Storage**

## Stage 4: Storage
### 4.1 Verify drives
- [] Click **Next**

### 4.2 Clean drives
- [] Click **Clean drives**
- [] Click **Continue**
- [] Click **Next**

### 4.3 Validate Storage
- [] On the CredSSP text box, click **Yes**
- [] To review report, click **Download Report**

This represents a real customer scenario where there is a blocking issue in the wizard. In a normal environment, the customer would not be able to move on and likely has a hardware issue.

To complete this first portion of the lab, use the following steps. Note that this is not a supported mechanism to deploy Azure Stack HCI - In general, we would never recommend or broadcast this ability

- [] Hold **Ctrl** + **Shift** + **I** to open the developer tools
- [] In the top left corner of the developer tools window, click the box with an arrow in it

    **Note**: When you hover over this icon it should read: "Select an element in the page to inspect it"

- [] Next, click the **Next** button
- [] In the highlighted code block, click **disabled** and type **enabled** then hit the enter key
- [] The next button should now be enabled. Click **Next**

### 4.4 Enable Storage Spaces Direct
- [] Click **Enable**
- [] Click on the "Hamburger" menu and click end
This ends this portion of the lab. You do not need to wait for Storage Spaces Direct to complete. We have a finished environment for you to inspect in the next lab.


>[!Alert] **PLEASE ENSURE YOU CANCEL THE LAB - DO NOT SIMPLY CLOSE THE BROWSER.**
>    - Go to the "Hamburger" menu and Select **End**
>
>      !IMAGE[oow3noeo.jpg](oow3noeo.jpg)