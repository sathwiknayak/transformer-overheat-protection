# Transformer Overheat Protection System

A low-cost hardware system to protect transformers from overheating damage.

![Project](transformer_overheat_protection.jpeg)

## Components Used
- Step-down Transformer (0-12V)
- Temperature Controller Board with Digital Display
- DS18B20 Waterproof Temperature Sensor
- Relay Module
- Rectifier Board
- Bulb as Load
- 12V DC Power Supply

## How It Works
1. DS18B20 sensor is attached to the transformer body
2. Cutoff temperature is set on the temperature controller (Ex: 75°C)
3. When temperature crosses the set limit, the relay turns OFF and cuts supply to the transformer
4. The bulb load turns OFF, showing the protection is active
5. When temperature cools down, supply turns ON automatically
6. Live temperature is shown on the digital display

## Why This Project?
Transformer overheating can burn windings and cause huge loss. This low-cost system detects heat early and cuts supply automatically, without any coding.
### Features
- Real-time temperature monitoring
- Overheat alert + auto cutoff
- Transformer life penchuthundi
- Low cost, easy to install
