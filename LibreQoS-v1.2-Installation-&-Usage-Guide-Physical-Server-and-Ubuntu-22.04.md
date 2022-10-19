# LibreQoS v1.2 Installation & Usage Guide  - Physical Server and Ubuntu 22.04

## Network Design Assumptions
- Edge and Core routers with MTU 1500 on links between them
- If you use MPLS, you would terminate MPLS traffic at the core router.
LibreQoS cannot decapsulate MPLS on its own.
- OSPF primary link (low cost) through the server running LibreQoS
- OSPF backup link

![](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/design.png)

## Download Ubuntu Server 22.04
Download Ubuntu Server 22.04 from <a href="https://ubuntu.com/download/server">https://ubuntu.com/download/server</a>.

## Server Setup
You need to disable hyperthreading on the BIOS/UEFI of your host system. Hyperthreaading is also known as Simultaneous Multi Threading (SMT) on AMD systems. Disabling this is very important for optimal performance of the XDP cpumap filtering and, in turn, throughput and latency.

* Boot, pressing the appropriate key to enter the BIOS settings
* For AMD systems, you will have to navigate the settings to find the "SMT Control" setting. Usually it is under something like ```Advanced -> AMD CBS -> CPU Common Options -> Thread Enablement -> SMT Control``` Once you find it, switch to "Disabled" or "Off"
* For Intel systems, you will also have to navigate the settings to find the "hyperthrading" toggle option. On HP servers it's under ```System Configuration > BIOS/Platform Configuration (RBSU) > Processor Options > Intel (R) Hyperthreading Options.```
* Save changes and reboot

## Install Ubuntu
1. Boot Ubuntu Server from USB.
1. Follow the steps to install Ubuntu Server.
1. If you use a Mellanox network card, the Ubuntu Server installer will ask you whether to install the mellanox/intel NIC drivers. Check the box to confirm. This extra driver is important.
1. On the Networking settings step, it is recommended to assign a static IP address to the management NIC.
1. Ensure SSH server is enabled so you can more easily log into the server later.

## Disable Offloading
We need to disable certain hardware offloading features, as they break XDP, used by XDP-CPUMAP-TC to send traffic to appropriate CPUs.
You can create a bash script to disabled these offload features upon boot.
```
sudo nano /usr/local/sbin/offloadOff.sh
```
Enter the following
```
#!/bin/sh
ethtool --offload eth1 gso off tso off lro off sg off gro off
ethtool --offload eth2 gso off tso off lro off sg off gro off
```
Replace eth1 and eth2 with your two shaper interfaces (order doesn't matter).
Then create
```
sudo nano /etc/systemd/system/offloadOff.service
```
With the following
```
[Unit]
After=network.service

[Service]
ExecStart=/usr/local/sbin/offloadOff.sh

[Install]
WantedBy=default.target
```
Then change permissions and enable the service with
```
sudo chmod 664 /etc/systemd/system/offloadOff.service
sudo chmod 744 /usr/local/sbin/offloadOff.sh
sudo systemctl daemon-reload
sudo systemctl enable offloadOff.service
sudo reboot
```
## Add a bridge between edge/core interfaces
From the Ubuntu VM, create a linux interface bridge - br0 - with the two shaping interfaces.
Find your existing .yaml file in /etc/netplan/ with
```
cd /etc/netplan/
ls
```
Then edit the .yaml file there with
```
sudo nano XX-cloud-init.yaml
```
with XX corresponding to the name of the existing file.

Editing the .yaml file, we need to define the shaping interfaces (here, ens19 and ens20) and add the bridge with those two interfaces. Assuming your interfaces are ens18, ens19, and ens20, here is what your file might look like:
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens18:
      addresses:
      - 10.0.0.12/24
      routes:
      - to: default
        via: 10.0.0.1
      nameservers:
        addresses:
        - 1.1.1.1
        - 8.8.8.8
        search: []
    ens19:
      dhcp4: no
    ens20:
      dhcp4: no
  version: 2
  bridges:
    br0:
      interfaces:
        - ens19
        - ens20
```
Make sure to replace 10.0.0.12/24 with your LibreQoS VM's address and subnet, and to replace the default gateway 10.0.0.1 with whatever your default gateway is.

Then run
```
sudo netplan apply
```
### Disable IRQbalance
```
sudo systemctl stop irqbalance
sudo systemctl disable irqbalance
```
### Install LibreQoS and dependencies
Cd to your preferred directory and download the latest release
```
cd home/$USER/
sudo apt update
sudo apt install python3-pip clang gcc gcc-multilib llvm libelf-dev git nano
python3 -m pip install ipaddress schedule influxdb-client requests flask flask_restful flask_httpauth waitress psutil binpacking
sudo python3 -m pip install ipaddress schedule influxdb-client requests flask flask_restful flask_httpauth waitress psutil binpacking
git clone https://github.com/rchac/LibreQoS.git
```
### Install and compile XDP-CPUMAP-TC
```
cd home/$USER/LibreQoS/v1.2
git submodule update --init
cd xdp-cpumap-tc/
git submodule update --init
cd src/
make
```

### (Optional) Install PPing + libtins for latency graphing
```
cd /home/$USER/LibreQoS/v1.2
git clone https://github.com/pollere/pping.git
cd pping
git clone https://github.com/mfontanini/libtins.git
cd libtins
sudo apt-get install libpcap-dev libssl-dev cmake
mkdir build
cd build
cmake ../ -DLIBTINS_BUILD_SHARED=0 -DLIBTINS_ENABLE_CXX11=1 \
 -DLIBTINS_ENABLE_ACK_TRACKER=0 -DLIBTINS_ENABLE_WPA2=0 \
 -DCMAKE_INSTALL_PREFIX=`dirname $PWD`
make
make install
cd ..
cd ..
```
Now edit the third line of the pping makefile to be the libtins install location.
```
nano Makefile
```
Change the third line to:
```
LIBTINS = $(HOME)/LibreQoS/v1.2/pping/libtins
```
The run
```
make
```
### (Optional) Install InfluxDB for Graphing
Follow the steps at [https://portal.influxdata.com/downloads/](https://portal.influxdata.com/downloads/) to download InfluxDB 2.x.

Restart your system
```
sudo reboot
```
Check to ensure influxdb is running properly. Should show "Active: active" with green dot.
```
sudo service influxdb status
```
Check that Web UI is running:<br>
```
http://SERVER_IP_ADDRESS:8086
```
Create Bucket
* Data > Buckets > Create Bucket

Call the bucket "libreqos" (all lowercase, without quotes).<br>
Import Dashboard
* Boards > Create Dashboard > Import Dashboard
Then upload the file [influxDBdashboardTemplate.json](https://github.com/rchac/LibreQoS/blob/main/v1.2/influxDBdashboardTemplate.json) to InfluxDB.

[Generate an InfluxDB Token](https://docs.influxdata.com/influxdb/cloud/security/tokens/create-token/). It will be added to ispConfig.py in the following steps.

### Modify ispConfig.py
```
cd /home/$USER/LibreQoS/v1.2/
nano ispConfig.py
```
* Set upstreamBandwidthCapacityDownloadMbps and upstreamBandwidthCapacityUploadMbps to match the bandwidth in Mbps of your network's upstream / WAN internet connection
* Set defaultClassCapacityDownloadMbps and defaultClassCapacityUploadMbps to match the bandwidth in Mbps of your network's upstream / WAN internet connection
* Set interfaceA to the interface facing your core router (or bridged internal network if your network is bridged)
* Set interfaceB to the interface facing your edge router
```
enableActualShellCommands = True
```
to allow the program to actually run the commands.
### Configure your network topology and clients
```
+-----------------------------------------------------------------------+
| Entire Network                                                        |
+-----------------------+-----------------------+-----------------------+
| Parent Node A         | Parent Node B         | Parent Node C         |
+-----------------------+-------+-------+-------+-----------------------+
| Parent Node D | Sub 3 | Sub 4 | Sub 5 | Sub 6 | Sub 7 | Parent Node F |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
| Sub 1 | Sub 2 |       |                       |       | Sub 8 | Sub 9 |
+-------+-------+-------+-----------------------+-------+-------+-------+
```
* You will want to use scp or sftp to access files from your LibreQoS server, for easier file editing. Here's how to access via scp or sftp using an [Ubuntu](https://www.addictivetips.com/ubuntu-linux-tips/sftp-server-ubuntu/) or [Windows](https://winscp.net/eng/index.php) machine.
* Modify the network.json file using your preferred JSON editor (Geany for example), following the template.
* Parent node name must match that used for clients in ShapedDevices.csv 
* Modify the ShapedDevices.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
* An IPv4 address or IPv6 address is required for each entry.
* The shaper allows you to set minimum guaranteed, and maximum allowed bandwidth per subscriber.
* The minimum allowed plan rates for Circuits are 2Mbit. Bandwidth min and max should both be above that threshold.
* Recommendation: set the min bandwidth to something like 25/10 and max to 1.15X advertised plan rate by using bandwidthOverheadFactor = 1.15
    * This way, when an AP hits its ceiling, users have any remaining AP capacity fairly distributed between them.
    * Ensure a reasonable minimum bandwidth minimum for every subscriber, allowing them to utilize up to the maximum provided when AP utilization is below 100%. For customers with SLA contracts that guarantee them a minimum bandwidth, set their plan rate as the minimum bandwidth. That way when an AP approaches its ceiling, SLA customers will always get that amount.

![ShapedDevices.csv](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/newShaperCsv.png?raw=true "Shaper.csv")

## How to run LibreQoS
### One-Time Runs
One-time runs show the response from the terminal for each filter rule applied, and can be very helpful for debugging and to make sure it is correctly configured.
* Modify setting parameters in ispConfig.py to suit your environment
* For one-time runs, use
```
sudo ./LibreQoS.py
```
### Running as a service
You can use the scheduled.py file to set the time of day you want the shapers to be refreshed at after the initial run.
On Linux distributions that use systemd, such as Ubuntu, we create
```
sudo nano /etc/systemd/system/LibreQoS.service
```
Then paste the text below, replacing "/home/YOUR_USERNAME/LibreQoS" with wherever you downloaded LibreQoS to. Be sure to replace YOUR_USERNAME with your actual username, because otherwise when the root user executes it, it will look in the wrong directory.
```
[Unit]
After=network.service

[Service]
WorkingDirectory=/home/YOUR_USERNAME/LibreQoS/v1.2
ExecStart=/usr/bin/python3 /home/YOUR_USERNAME/LibreQoS/v1.2/scheduled.py
ExecStopPost=/bin/bash -c '/usr/bin/python3 /home/YOUR_USERNAME/LibreQoS/v1.2/LibreQoS.py --clearrules'
ExecStop=/bin/bash -c '/usr/bin/python3 /home/YOUR_USERNAME/LibreQoS/v1.2/LibreQoS.py --clearrules'
Restart=always

[Install]
WantedBy=default.target
```
Then run
```
sudo chmod 664 /etc/systemd/system/LibreQoS.service
sudo systemctl daemon-reload
sudo systemctl enable LibreQoS.service
```
You can start the service using
```
sudo systemctl start LibreQoS.service
```
You can check the status of the service using
```
sudo systemctl status LibreQoS.service
```
You can restart the service to refresh any changes you've made to the ShapedDevices.csv file by doing
```
sudo systemctl restart LibreQoS.service
```
You can also stop the service to remove all queues and IP rules by doing
```
sudo systemctl stop LibreQoS.service
```
## Common Issue - Program Running, But Traffic Not Shaping
In ispConfig.py, make sure the edge and core interfaces correspond to correctly to the edge and core. Try swapping the interfaces to see if shaping starts to work.

## Performance Tuning
### OSPF
It is recommended to set the OSPF timers of both OSPF neighbors (core and edge router) to minimize downtime upon a reboot of the LibreQoS server.
* hello interval
* dead