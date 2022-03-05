# LibreQoS v0.9 Installation & Usage Guide  - Proxmox and Ubuntu 21.10
## Install Proxmox version 7
[https://www.proxmox.com/en/news/press-releases/proxmox-virtual-environment-7-0](https://www.proxmox.com/en/news/press-releases/proxmox-virtual-environment-7-0)
Version 7 has a newer kernel version and is noticeably more responsive with XDP-CPUMAP-TC.

## Download Ubuntu Server 21.10
Download Ubuntu Server 21.10 from <a href="https://ubuntu.com/download/server">https://ubuntu.com/download/server</a>.

Upload the ISO to ProxMox.
Navigating to Storage View in the top-left corner of the ProxMox web UI, click your node name, then local.
From here, upload the ISO.

![Upload ISO](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/uploadiso.png?raw=true "Upload ISO")
## Create the VM

![OS](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/os.png?raw=true "OS")
![HDD](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/hdd.png?raw=true "HDD")

10GiB is a recommended minimum to ensure Ubuntu Server works optimally.
LibreQoS itself is very small at <1MB.
If storage is not a concern, using up to 32GiB of VM disk space is fine.

![CPU](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/cpu.png?raw=true "CPU")

Set sockets to 1 and cores to the number of cores available to your ProxMox host (not threads, just cores).
Performance may benefit from disabling hyper-threading in the BIOS of the server.

![Memory](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/mem.png?raw=true "Memory")

You can enable <a href="https://www.reddit.com/r/Proxmox/comments/asakcb/problem_with_ram_cache/">ballooning memory</a>  to allow freed up memory to be reclaimed by the hypervisor.

![Network](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/network.png?raw=true "Network")

## Install Ubuntu
From the ProxMox Web UI, double click your LibreQoS Ubuntu VM to open a console window.
Follow the steps to install Ubuntu Server.
On the Networking settings step, it is recommended to assign a static IP address.
Ensure SSH server is enabled so you can more easily log into the VM later.

## Upgrade Kernel
<a href="https://9to5linux.com/how-to-install-linux-kernel-5-14-on-ubuntu-and-linux-mint">Install Linux kernel version 5.14</a>. Linux 5.14 includes <a href="https://www.spinics.net/lists/bpf/msg42260.html">this patch</a>, which allows XDP-CPUMAP-TC to use generic XDP and operate optimally within a VM guest.

## Assign Edge/Core Network Interfaces

In this case we have an <a href="https://www.fs.com/products/75602.html">Intel XL710-BM1</a> with 4 SFP+ ports.
![Interfaces](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/interfaces.png?raw=true "Interfaces")

On the settings for the LibreQoS Ubuntu VM, add the two ProxMox bridge interfaces you will connect to your edge and core routers. In this example, vmb200 and vmbr201 (corresponding to ports 2 and 3 of the 4-port network card) are added to the interfaces of the LibreQoS VM.
Ensure firewall is unchecked for these interfaces, as that would limit performance.

Under Advanced, set Multiqueue to the number of cores on your server's CPU. This will allow multiple queues to feed into the CPU threads, and improve performance substantially.

![Add Interface](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/addinterface.png?raw=true "Add Interface")
![Add Interface](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/addinterfaceAdv.png?raw=true "Add Interface")

### Disable Offloading in Guest VM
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
sudo systemctl service enable offloadOff.service
sudo reboot
```
### Add a bridge between edge/core interfaces, inside the Ubuntu VM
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
## Configure for your environment
* From the ProxMox web UI, navigate to the LibreQoS Ubuntu VM, then open Hardware.
* Make note of the MAC address assigned to the two additional interfaces you added.
* Determine which ports will be used for the edge or core, and mark those interfaces with a label maker on the physical machine.

From the command line of the LibreQoS Ubuntu VM, find the MAC address of the interfaces with
```
ip link
```
And note which interface corresponds to your edge/core. It will be needed for the steps below.
### Install LibreQoS and dependencies
Cd to your preferred directory and download the latest release
```
git clone https://github.com/rchac/LibreQoS.git
sudo apt update
sudo apt install python3-pip clang gcc llvm libelf-dev
python3 -m pip install ipaddress schedule prettytable
sudo python3 -m pip install ipaddress schedule prettytable
sudo apt-get install qemu-guest-agent
```
### Install and compile XDP-CPUMAP-TC
```
cd LibreQoS/v0.9/
git submodule update --init
cd /xdp-cpumap-tc/
git submodule update --init
cd /src/
make
cd ..
cd ..
```
### Modify ispConfig.py
* Set upstreamBandwidthCapacityDownloadMbps and upstreamBandwidthCapacityUploadMbps to match the bandwidth in Mbps of your network's upstream / WAN internet connection
* Set interfaceA to the interface facing your core router (or bridged internal network if your network is bridged)
* Set interfaceB to the interface facing your edge router
```
enableActualShellCommands = True
```
to allow the program to actually run the commands.
### Configure your clients
* Clients are grouped by Access Point (AP), and shaped accordingly.
```
+-----------------------------------------------------------------------+
| Entire Network                                                        |
+-----------------------+-----------------------+-----------------------+
| AP A                  | AP B                  | AP C                  |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
| Sub 1 | Sub 2 | Sub 3 | Sub 4 | Sub 5 | Sub 6 | Sub 7 | Sub 8 | Sub 9 |
+-------+-------+-------+-------+-------+-------+-------+-------+-------+
```
* Modify the Shaper.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
* Either an IPv4 or IPv6 address is required for each entry, and Hostname is recommended.
* The shaper allows you to set minimum guaranteed, and maximum allowed bandwidth per subscriber.
* Recommendation: set the min bandwidth to something like 25/10 and max to 1.15X advertised plan rate. For example for a customer with a 100/15Mbps plan, set their min to 25/10Mbps and max to 115/18Mbps. This way, when an AP hits its ceiling, users have any remaining AP capacity fairly distributed between them. If you have an AP oversubscribed and guarantee impossible minimum bandwidth minimums, the shaper for that AP will not be able to apply its ceiling, and you'll see packet loss as the AP hits 100% utilization. Let's say you have 4 customers on an AP, all with 100Mbps minimums, and that AP caps at 220Mbps. If all 4 customers initiate a large file download at the same time, their minimums will override the AP shaper, and the system will try to let 400Mbps through - not possible. Instead, use bandwidth maximums so the AP ceiling is always respected, even in unlikely high-demand scenarios. Ensure a reasonable minimum bandwidth such as 25/10Mbps for every subscriber, allowing them to utilize up to the maximum provided when AP utilization is below 100%. For customers with SLA contracts that guarantee them a minimum bandwidth, set their plan rate as the minimum bandwidth. That way when an AP approaches its ceiling, SLA customers will always get that amount.

![Shaper.csv](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/newShaperCsv.png?raw=true "Shaper.csv")
* Modify the AccessPoints.csv file using your preferred spreadsheet editor (LibreOffice Calc, Excel, etc), following the template.
* AP name must match that used for clients in Shaper.csv <br>
![AccessPoints.csv](https://raw.githubusercontent.com/rchac/LibreQoS/main/docs/guide/newAPcsv.png?raw=true "AccessPoints.csv")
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
WorkingDirectory=/home/$USER/LibreQoS/v0.9
ExecStart=/usr/bin/python3 /home/$USER/LibreQoS/v0.9/scheduled.py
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
In ispConfig.py, make sure the edge and core interfaces correspond to correctly to the edge and core. Try swapping the interfaces, then restart the service (sudo systemctl restart LibreQoS.service) to see if shaping starts to work.