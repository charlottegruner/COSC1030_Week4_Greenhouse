# COSC1030_Week4_Greenhouse
The Challenge: "The Greenhouse Guardian"You are designing the logic for an automated greenhouse. The system needs to decide whether to turn on the Heater, the Cooler, or the Humidifier based on two inputs: Temperature (in Celsius) and Humidity (as a percentage).

The Logic Requirements:

Extreme Danger: If the temperature is above 45°C, trigger a "System Overload" warning immediately, regardless of humidity.

Temperature Control:If the temperature is below 18°C, turn on the Heater.If the temperature is above 30°C (but less than or equal 45°C), turn on the Cooler.If it is between 18°C and 30°C, the temperature is "Optimal.

"Humidity Control:If the temperature is "Optimal" BUT the humidity falls below 35%, turn on the Humidifier.

Power Save: If both temperature and humidity are in their ideal ranges, display "System Idle."