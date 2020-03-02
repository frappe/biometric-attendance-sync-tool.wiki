
### Which devices are supported by this script?

Any device that is base on ZKTeco devices. i.e. devices that support ZKProtocol.

Devices that fall under this category are as follows: 
1. Probably all ZKTeco Devices. (duh, ZKTeco developed this, so I guess they would have it in most of their devices)
    - verified devices:
      - please add your devices here
2. Most Devices from ESSL. (They seem to be sourcing their devices from ZKTeco with just a change in branding)
    - verified devices(while this is in no means an exhaustive list, it is given so that people who just want a device name can fetch one from here.):
      - K20
      - K30 or K30 Pro
      - X990
      - please add your devices here

- Why this script works only over LAN?
- Why not directly add device support to ERPNext directly rather than leaving the integration up to the end-user/implementor?
- what is the use of last_sync_timestamp in shift type?


note:
- places of a shortfall for this repo:
  - sure shot way to set up this script to autorun in Linux
    - currently, you can either set it up as cronjob or a systemd service, but there is no docs to help you do it
  - any way at all to run it as a service on windows
    - the current method is unreliable and hasn't worked as expected in most cases

- Given the above note, what works in this script? why does this script exist?

