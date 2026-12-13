#Setting up new virtual server

## installing ubuntu server and a virual machine

- installed Ubuntu server 26.0 LTS
- installed virt-manager using `sudo apt install -y virt-manager` and I also run `sudo usermod -aG libvirt doni` so that my usercan manage VMs 
- then I opened the VM manager and selected my iso then gave it 4GB memory and 40 GB storage on my primary SSD
- and after installation I created my username and password and set my server name

## setting up ssh connection from my pc to the server

- I then left the VM running and opened terminal on my pc 
- I then tried normal ssh connection with username IP and Password
- then I set up a shortcut by editing my config inside ssh 
