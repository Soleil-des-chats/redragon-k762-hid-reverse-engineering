# Capture guide (fish)

The vendor software runs in a Windows VM with the keyboard passed through. Capture happens on the Linux host.

```fish
lsusb -d 258a:019d
sudo modprobe usbmon
sudo tshark -i usbmon1 -w /tmp/change.pcapng
sudo tshark -r /tmp/change.pcapng -Y "usb.transfer_type == 2" -w /tmp/change-ctl.pcapng
```

Use the bus number from `lsusb` in place of `1`. Change one setting per capture.

## Pitfalls

- Device numbers change on replug. Filtering on a wrong number can select an audio device.
- Unfiltered bus captures may contain keystrokes or audio. Keep only control transfers before sharing.
- Control transfers from other devices on the bus can remain. Review before publishing.
- For clock packets, note the date, time and weekday shown in the VM when the software opens.
