# Method and evidence

1. Decoded the HID report descriptor.
2. Ran the vendor software in a Windows VM with the keyboard passed through.
3. Captured USB traffic on the Linux host with usbmon and tshark.
4. Changed one setting per capture and compared packets byte by byte.
5. Tested on the keyboard.

Key names and LED numbers come from the vendor's `KB.ini`.

Raw captures and vendor files are not included: captures can contain traffic from other devices, and vendor files belong to their owner.

An early guess that report 6 carried the lighting data was wrong; captures showed report 9.

Music mode was captured to find the live colour command. The clock format was decoded from captures taken at different dates and times.
