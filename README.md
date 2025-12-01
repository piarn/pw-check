
## Physical Condition

Check for:

Cracks, dents, or deep scratches on the chassis and screen

Hinge stiffness and stability (open/close several times)

Missing screws or rubber pads on the bottom

Signs of liquid damage or corrosion

## Display & Touchscreen

Turn on laptop and verify:

No dead pixels, flickering, or discoloration

Brightness is uniform

Touchscreen responds to taps and multi-touch gestures

## Keyboard & Trackpoint / Touchpad

Test all keys for:

Responsiveness

No sticking or unregistered keystrokes

Test TrackPoint and touchpad:

Smooth cursor movement

Gestures (if applicable)

## Ports & Connectivity

Test all physical ports:

USB-A, USB-C (data + PD), HDMI, audio jack

Mini-RJ45 Ethernet dongle if included

Optional: Side docking connector

Verify Wi-Fi and Bluetooth work properly

## Battery & Power

Inspect battery physically (no swelling)

Plug in charger and check charging LED/status

Unplug and test battery life for at least 15–20 min

PowerShell Commands to Check Battery
# Battery report
powercfg /batteryreport /output "$env:USERPROFILE\battery_report.html"

# Current battery status
Get-WmiObject Win32_Battery | Select-Object EstimatedChargeRemaining, BatteryStatus, DesignCapacity, FullChargeCapacity

# Check if laptop is charging
(Get-WmiObject Win32_Battery).BatteryStatus


FullChargeCapacity vs DesignCapacity → indicates health percentage

## Storage & System Specs

Verify CPU, RAM, and SSD match listing

Check SSD health

PowerShell Commands for System Info
# CPU info
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

# RAM info
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Manufacturer, Speed

# Storage info and health
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, Size, OperationalStatus


Optional: Use chkdsk to verify SSD filesystem integrity:

chkdsk C:

## BIOS / Firmware

Access BIOS (usually F1 on boot)

Ensure no BIOS supervisor password

Confirm BIOS version is reasonably up-to-date

Check boot devices and secure boot options

## Performance & Heat

Run light workloads:

Observe CPU temperatures

Listen for unusual fan noise or coil whine

Optional: use Task Manager or HWInfo (if allowed) to check CPU/GPU usage


## Test OS / Software

Ensure the laptop boots correctly

Optional: boot into Live Linux USB to test compatibility with Ubuntu/Debian/Fedora

Verify touchscreen and external monitor support
# List all USB devices
Get-PnpDevice -Class USB

# Check battery cycles (may require Lenovo Vantage or OEM tool)
# Check Windows event logs for hardware errors
Get-WinEvent -LogName System | Where-Object {$_.LevelDisplayName -eq "Error"} | Select-Object TimeCreated, Message -First 20
