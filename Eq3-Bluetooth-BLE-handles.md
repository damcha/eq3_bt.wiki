Welcome to the eq3_bt wiki!

Notifications are received on handle 0x421

Use gatttool to send command on handle 0x411, with at least medium level security

e.g., to set temperature to 25°C :

> `gatttool -b 00:1A:22:07:15:BB -a 0X411 -n 4132 --char-write-req -l medium`

# Set temperature
* 41xx with xx being the temperature in °C multiplied by 2 in hexadecimal

> `printf '41%x' $(($temperature * 2))`

# Boost
* 4501 : set boost on
* 4500 : set boost off

