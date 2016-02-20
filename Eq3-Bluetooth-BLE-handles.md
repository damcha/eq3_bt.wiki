Welcome to the eq3_bt wiki!

Notifications are received on handle 0x421

Use gatttool to send command on handle 0x411, with at least medium level security

e.g., to set temperature to 25°C :

> `gatttool -b 00:1A:22:07:15:BB -a 0X411 -n 4132 --char-write-req -l medium`


# Set Modes
## Temperature mode
* 43 : Comfort mode
* 44 : Eco mode
* 40xx : Control mode with xx being ... << 6

## Boost mode
* 4501 : set boost on
* 4500 : set boost off

# Configuration
## Get day profile
* 20xx with xx being the number of the day of the week (0..6)

## Set temperature offset
* 13xx with xx being the temp offset * 2 + 7 

## Set Temperatures
* 11xxyy with xx 2 * temp1 and yy 2 * temp2

## Set current temperature
* 41xx with xx being the temperature in °C multiplied by 2 in hexadecimal
> `printf '41%x' $(($temperature * 2))`
