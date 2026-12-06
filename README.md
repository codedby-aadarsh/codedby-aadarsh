# Aadarsh Mandal
**Embedded Linux / Firmware Engineer | C | Linux Device Drivers | ARM**

Embedded Software Developer at DBS Security Systems, working on an ARM camera SoC running Buildroot-based Embedded Linux. I'm the sole embedded developer on the product, owning the C CGI backend, ONVIF, web server integration and on-target debugging end to end. Outside work, I build Linux drivers and bring up real hardware to learn the layers my job doesn't expose.

## What I've built
- **Secure wireless firmware upgrade:** C CGI flow with version checks on client and server, tmpfs staging, and a detached updater that rejects broken signatures, with no SD card needed
- **MJPEG live-view pipeline:** camera frames redirected to tmpfs and served as multipart HTTP through CGI, with no third-party libraries
- **ONVIF and device services:** time sync using NVR timezone offsets, password change over IPC, DHCP-failure fallback to a fixed IP, ISP presets
- **Root-cause analysis on night-time shutdowns:** traced them to IR LED heat reaching the 120°C safety limit, and a lower-power LED brought temperatures down to 80-90°C
- **devmon:** Linux character driver with ioctl, procfs and mutex-protected state
- **BMP280 I2C client driver** on Raspberry Pi 4B, running on a custom Buildroot image

## Tech
C · Linux Device Drivers · Embedded Linux · Buildroot · Crosstool-NG · lighttpd · CGI · ONVIF · I2C · UART · IPC · pthreads · GDB/gdbserver · Git · Make · QEMU

## Currently working on
- Device Tree overlay for the BMP280 driver
- A write-up series on writing my first Linux I2C driver
- SPI, then OS internals

## Open source
Linux kernel patch accepted upstream (cleanup level). Next goal is a code fix, starting with checkpatch/sparse findings and the I2C subsystem.

## Connect
- Email: aadarshmandal9354@gmail.com
- LinkedIn: linkedin.com/in/aadarsh-mandal-326853281
- GitHub: github.com/codedby-aadarsh
