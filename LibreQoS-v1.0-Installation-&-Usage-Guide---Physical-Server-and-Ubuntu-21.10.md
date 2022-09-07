# LibreQoS v1.0 Installation & Usage Guide  - Physical Server and Ubuntu 21.10

## Network Design Assumptions
- Edge and Core routers with MTU 1500 on links between them
- If you use MPLS, you would terminate MPLS traffic at the core router.
LibreQoS cannot decapsulate MPLS on its own.
- OSPF primary link (low cost) through the server running LibreQoS
- OSPF backup link

![](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/design.png)
## Download Ubuntu Server 21.10
Download Ubuntu Server 21.10 from <a href="https://ubuntu.com/download/server">https://ubuntu.com/download/server</a>. This release uses Linux kernel version 5.13. Kernel 5.11 or greater is required, as 5.11 includes patches which allow us to make use of XDP-CPUMAP-TC.

## Install Ubuntu
Boot Ubuntu Server from USB.
Follow the steps to install Ubuntu Server.
On the Networking settings step, it is recommended to assign a static IP address.
Ensure SSH server is enabled so you can more easily log into the server later.

## Disable Offloading in Guest VM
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
### Install LibreQoS and dependencies
Cd to your preferred directory and download the latest release
```
git clone https://github.com/rchac/LibreQoS.git
sudo apt update
sudo apt install python3-pip clang gcc llvm libelf-dev
python3 -m pip install ipaddress schedule prettytable
sudo python3 -m pip install ipaddress schedule prettytable
```
### Install and compile XDP-CPUMAP-TC
```
cd LibreQoS
cd v1.0
git submodule update --init
cd xdp-cpumap-tc/
git submodule update --init
cd src/
make
```
### Modify ispConfig.py
* Set upstreamBandwidthCapacityDownloadMbps and upstreamBandwidthCapacityUploadMbps to match the bandwidth in Mbps of your network's upstream / WAN internet connection
* Set defaultClassCapacityDownloadMbps and defaultClassCapacityUploadMbps to match the bandwidth in Mbps of your network's upstream / WAN internet connection
* Set interfaceA to the interface facing your core router (or bridged internal network if your network is bridged)
* Set interfaceB to the interface facing your edge router
```
enableActualShellCommands = True
```
to allow the program to actually run the commands.
### Configure your clients
* If shapeBySite = False, clients are grouped by their Access Point (AP), and shaped by that Access Point's capacity only.
```
+-----------------------------------------------------------------------+
| Entire Network                                                        |
+-----------------------+-----------------------+-----------------------+
| AP A                  | AP B                  | AP C                  |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
| Sub 1 | Sub 2 | Sub 3 | Sub 4 | Sub 5 | Sub 6 | Sub 7 | Sub 8 | Sub 9 |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
```
* If shapeBySite = True, clients are grouped by their Access Point (AP), and shaped by that Access Point's capacity, as well as by the capacity of the Site that AP connects to.
```
+-----------------------------------------------------------------------+
| Entire Network                                                        |
+-----------------------+-----------------------+-----------------------+
|                    Site 1                     |         Site 2        |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
| AP A                  | AP B                  | AP C                  |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
| Sub 1 | Sub 2 | Sub 3 | Sub 4 | Sub 5 | Sub 6 | Sub 7 | Sub 8 | Sub 9 |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
``` 

* Modify the Shaper.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
* Either an IPv4 or IPv6 address is required for each entry, and Hostname is recommended.
* The shaper allows you to set minimum guaranteed, and maximum allowed bandwidth per subscriber.
* Recommendation: set the min bandwidth to something like 25/10 and max to 1.15X advertised plan rate. For example for a customer with a 100/15Mbps plan, set their min to 25/10Mbps and max to 115/18Mbps. This way, when an AP hits its ceiling, users have any remaining AP capacity fairly distributed between them. This is to avoid a scenario where you have an AP oversubscribed and guarantee impossible minimum bandwidth minimums, because then the shaper for that AP will not be able to apply its ceiling, and you'll see packet loss as the AP hits 100% utilization. In such a scenario, if you had 4 customers on an AP, all with 100Mbps minimums, and that AP caps at 220Mbps - those 4 customers could initiate a large file download at the same time, and their minimums would override the AP shaper, forcing the system to let 400Mbps through (not possible). Instead, use bandwidth minimums and maximums, so the AP ceiling is always respected, even in unlikely high-demand scenarios. Ensure a reasonable minimum bandwidth such as 25/10Mbps for every subscriber, allowing them to utilize up to the maximum provided when AP utilization is below 100%. For customers with SLA contracts that guarantee them a minimum bandwidth, set their plan rate as the minimum bandwidth. That way when an AP approaches its ceiling, SLA customers will always get that amount.

![Shaper.csv](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/newShaperCsv.png?raw=true "Shaper.csv")
* Modify the AccessPoints.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
* AP name must match that used for clients in Shaper.csv <br>
![AccessPoints.csv](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/accesspointCSVnew.png?raw=true "AccessPoints.csv")
* Modify the Sites.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
![siteCSV.png](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/siteCSV.png?raw=true "Sites.csv")
## How to run LibreQoS
### One-Time Runs
One-time runs show the response from the terminal for each filter rule applied, and can be very helpful for debugging and to make sure it is correctly configured.
* Modify setting parameters in ispConfig.py to suit your environment
* For one-time runs, use
```
sudo python3 ./LibreQoS.py
```
### Running as a service
You can use the scheduled.py file to set the time of day you want the shapers to be refreshed at after the initial run.
On Linux distributions that use systemd, such as Ubuntu, we create
```
sudo nano /etc/systemd/system/LibreQoS.service
```
Then paste the text below, replacing "/home/$USER/LibreQoS" with wherever you downloaded LibreQoS to. Be sure to replace $USER with your actual username, because otherwise when the root user executes it, it will look in the wrong directory.
```
[Unit]
After=network.service

[Service]
WorkingDirectory=/home/$USER/LibreQoS/v1.0
ExecStart=/usr/bin/python3 /home/$USER/LibreQoS/v1.0/scheduled.py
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
You can restart the service to refresh any changes you've made to the Shaper.csv file by doing
```
sudo systemctl restart LibreQoS.service
```
## Common Issue - Program Running, But Traffic Not Shaping
In ispConfig.py, make sure the edge and core interfaces correspond to correctly to the edge and core. Try swapping the interfaces to see if shaping starts to work.