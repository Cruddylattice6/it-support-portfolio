# Practice Lab: Wi-Fi Troubleshooting

**Status:** complete
**Environment:** puter 2 ubuntu 26.04.1 LTS  
**Purpose:** Practice a basic, safe troubleshooting process.

## Scenario

A test device cannot connect to a Wi-Fi network. This is a practice scenario, not a customer incident.

## Checks to perform

1. Confirm Wi-Fi is turned on and airplane mode is off.
2. Check whether other devices can connect to the same network.
3. If appropriate, disconnect and reconnect to the network.
4. Restart the device, then test the connection again.
5. Record any error message, leaving out passwords and personal details.

## Results

- **What I observed:** Wi-Fi mode is off, Other devices are connecting to network
- **What I tried:** 1. open settings and navigate to wi-fi
-                   2. switch wi-fi on
- **Alternative Actions** 1. Navigate to Terminal
-                         2. Run nmcli radio wifi
-                         3. toggle wifi on, Run nmcli radio wifi on
- **Outcome:** computer connected to wi-fi
- **How I verified it:** open Firefox and successfully navigated to youtube.com

## What I learned
I learned how to check Wi-Fi status and how to enable/disable the Wi-Fi using the Linux Terminal. HAd the issue continued I would have attempted to ping the default gateway. 1. Run ip route Command and look for the line starting with default via
        2. ping the address shown

