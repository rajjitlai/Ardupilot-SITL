# ArduPilot SITL + Raspberry Pi Connection Guide

This guide extends the Windows (WSL) SITL setup to allow **controlling the simulated drone from a Raspberry Pi** over Wi‑Fi or LAN.

---

## ✅ What You’ll Achieve
- Run **SITL** on your Windows laptop (via WSL Ubuntu)
- Forward MAVLink telemetry to your **Raspberry Pi**
- Control the drone from the Pi using **DroneKit (Python)**

---

## 1) Run SITL on Laptop with UDP Output
On your laptop (WSL Ubuntu terminal), launch SITL with an extra MAVLink output directed at the Raspberry Pi:

```bash
Tools/autotest/sim_vehicle.py -v ArduCopter -f quad --console --map \
  --out=udp:0.0.0.0:14550 \
  --out=udp:<RASPBERRY_PI_IP>:14550
```

- `0.0.0.0:14550` → keeps local GCS (Mission Planner / QGC) working
- `udp:<RASPBERRY_PI_IP>:14550` → streams MAVLink to your Pi

Find the Pi’s IP on the Pi itself:
```bash
hostname -I
```

⚠️ Make sure Windows Firewall allows UDP traffic on **14550**.

---

## 2) Prepare Raspberry Pi
Update and install required tools:
```bash
sudo apt update
sudo apt install -y python3-pip
pip3 install dronekit pymavlink
```

---

## 3) Test Connection from Raspberry Pi
Create `sitl_test.py` on your Pi:
```python
from dronekit import connect, VehicleMode

# Connect to SITL (replace 14550 with your port if different)
vehicle = connect('udp:0.0.0.0:14550', wait_ready=True)

print("Connected to SITL:", vehicle.version)

# Arm and takeoff demo
print("Arming...")
vehicle.mode = VehicleMode("GUIDED")
vehicle.armed = True

while not vehicle.armed:
    print("Waiting for arming...")
    vehicle.wait_ready(True)

print("Taking off!")
vehicle.simple_takeoff(10)

vehicle.close()
```

Run it:
```bash
python3 sitl_test.py
```

You should see the simulated vehicle arm and take off.

---

## 4) Network Topologies
- **Same Wi‑Fi/LAN** → easiest, just use Pi’s IP in `--out`.
- **Direct Ethernet cable** → assign static IPs on both ends.
- **Cross‑network (VPN)** → use WireGuard or ZeroTier to bridge networks.

---

## 5) Useful Variations
- Multiple MAVLink outputs:
  ```bash
  --out=udp:127.0.0.1:14550   # Mission Planner
  --out=udp:<PI_IP>:14550     # Raspberry Pi
  --out=udp:<OTHER_PC_IP>:14550  # Another GCS
  ```
- TCP connection (alternative):
  ```bash
  --out=tcp:<RASPBERRY_PI_IP>:5760
  ```
  Then connect from Pi with:
  ```python
  connect('tcp:<LAPTOP_IP>:5760', wait_ready=True)
  ```

---

## 6) Troubleshooting
- **Pi doesn’t receive data** → check laptop firewall, ensure SITL prints `Outputting MAVLink to ...`
- **DroneKit times out** → verify Pi and Laptop IPs are correct and reachable (`ping <ip>`)
- **No GUI windows in WSL** → remove `--console --map` and use Mission Planner/QGC on Windows instead

---

## 7) Next Steps
- Run DroneKit missions fully from Pi
- Forward SITL data into a **WebSocket server** so browser apps can connect
- Later, replace SITL with a **real drone connection** (UART/Telemetry radio)

---

**Now your Raspberry Pi acts as a companion computer for your simulated drone!** 🚁
