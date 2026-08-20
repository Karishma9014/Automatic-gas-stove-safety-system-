# Automatic-gas-stove-safety-system-
Automatic Gas Stove Safety System is designed to improve kitchen safety by monitoring conditions such as gas leakage and excessive temperature. When an unsafe condition is detected, the system can trigger an alarm and, in a real hardware setup, activate a certified gas shut-off mechanism.
# Automatic Gas Stove Safety System

print("===== AUTOMATIC GAS STOVE SAFETY SYSTEM =====")

gas_level = float(input("Enter gas sensor reading: "))
temperature = float(input("Enter temperature (°C): "))

print("\n----- Safety Report -----")
print("Gas Sensor Reading:", gas_level)
print("Temperature:", temperature, "°C")

# Gas leakage check
if gas_level > 50:
    print("WARNING: Gas leakage detected!")
    print("Alarm: ON")
    print("Gas Supply: OFF")
elif temperature > 80:
    print("WARNING: High temperature detected!")
    print("Alarm: ON")
    print("Gas Supply: OFF")
else:
    print("Gas Status: SAFE")
    print("Alarm: OFF")
    print("Gas Supply: NORMAL")

print("\nSafety monitoring completed.")
