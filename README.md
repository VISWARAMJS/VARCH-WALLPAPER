# Install the guest additions package
sudo pacman -S virtualbox-guest-utils

# Load the kernel modules
sudo modprobe -a vboxguest vboxsf vboxvideo

# Enable the service to start automatically
sudo systemctl enable vboxservice
sudo systemctl start vboxservice

# Add modules to load at boot
echo "vboxguest vboxsf vboxvideo" | sudo tee -a /etc/mkinitcpio.conf
sudo mkinitcpio -p linux



https://chat.deepseek.com/share/tx5y2meqwbt5k1no0y
