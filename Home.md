Run live test without rebooting:

    sudo qemu-system-x86_64 -m 1024 -enable-kvm -usb /dev/sdb -vga std

Replace `/dev/sdb` with USB disk device.