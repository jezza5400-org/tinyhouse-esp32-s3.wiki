# Thermal Mass Heating System — Design Summary & Operating Strategy

This document explains how to run a small off‑grid thermal‑mass heating system using:

- 2 L water inside a thermos
- Two resistive heater pads (≈6 Ω each)
- 12 V 9 Ah SLA battery
- 45 W solar panel
- Simple thermostat with hysteresis

It compares the only two practical operating modes:

1. Maintain ~21 °C 24/7
2. Heat only during the day (solar) to ~50 °C, then turn off at night

It also shows why the 21 °C mode is actually *more efficient* and more stable.

## 1. Hardware Overview

### Heater Pads

- Each pad ≈ **6 Ω**
- Best wiring: **series on 12 V**
  - Total R = 12 Ω
  - Power = 12² / 12 = **12 W**
  - Current ≈ **1 A**
  - No converter losses

### Thermal Mass

- 2 L water → heat capacity ≈ **8.4 kJ/K**
- Heating from 10 °C → 21 °C costs ≈ **26 Wh**
- Heating from 10 °C → 50 °C costs ≈ **93 Wh**

### Solar & Battery

- 45 W panel in Melbourne winter → ~140 Wh/day usable
- 9 Ah SLA battery → ~108 Wh total, ~60–70 Wh “safe” usable

## 2. Heat Loss Model (Simplified)

Thermos heat loss scales with **temperature difference (ΔT)**.

We use a realistic approximation:

- Holding **21 °C** (ΔT ≈ 11 K) → **~2 W** average loss
- Holding **50 °C** (ΔT ≈ 40 K) → **~7.3 W** average loss
- Holding **80 °C** (ΔT ≈ 70 K) → **~12–13 W** average loss

This is why higher temperatures drain energy much faster.

## 3. The Only Two Feasible Operating Modes

Below are the two modes that actually work with your hardware. Everything else either drains the battery or exceeds your solar budget.

### Option A — Maintain ~21 °C 24/7 (with hysteresis)

This is the most efficient and most stable mode

#### How it behaves (A)

- Initial warm‑up: ~26 Wh (easy for solar)
- After that: heater only compensates for ~2 W leakage
- Daily heater energy: **~48 Wh**
- Night heater energy: **~24 Wh** (battery)
- Battery SoC stays healthy and stable

#### Temperature stability (A)

- Very stable: stays near 21 °C all night
- Hysteresis recommended:
  - **On at 20 °C, off at 23 °C**
  - Or tighter: **20–22 °C**
  - Wider bands reduce cycling but don’t change energy much

### Option B — Heat to ~50 °C During Day, Off at Night

This is battery‑safe but uses most of your solar.

#### How it behaves (B)

- Daytime heating cost: **~93 Wh**
- Night heating cost: **0 Wh** (heater off)
- Battery SoC barely changes overnight
- On cloudy days, water may not reach 50 °C

#### Temperature stability (B)

- Starts hot at sunset
- Cools overnight (faster at first, slower later)
- Morning temperature depends on weather and insulation

## 4. Side‑by‑Side Comparison Table

### Daily Energy, Battery Use, and Temperature Behaviour

| Feature | Maintain 21 °C 24/7 | Heat to 50 °C (Day Only) |
| ------- | ------------------- | ------------------------ |
| **Day heater energy** | ~24 Wh | ~93 Wh |
| **Night heater energy** | ~24 Wh | 0 Wh |
| **Total heater energy/day** | **~48 Wh** | **~93 Wh** |
| **Battery night drain** | ~24 Wh | ~0 Wh |
| **Battery SoC pattern** | Small dip overnight, recharges easily | Flat overnight, small daytime charge |
| **Solar margin** | Large (easy to stay off‑grid) | Small (most solar goes to heating) |
| **Temp stability** | Very stable around 21 °C | Hot at sunset, cools overnight |
| **Cloudy‑day robustness** | Excellent | Moderate (may not reach 50 °C) |
| **Overall efficiency** | **High** | **Medium–Low** |
| **Recommended?** | **YES — best overall** | **YES — only if night heating forbidden** |

## 5. Why Maintaining 21 °C Is Actually More Efficient

It seems counter‑intuitive, but:

**Heating to 50 °C every day costs ~4× more energy than maintaining 21 °C.**

Why?

- Heat loss is proportional to **ΔT**
- 50 °C has ~4× the temperature difference from ambient compared to 21 °C
- So it leaks heat ~4× faster
- And you must re‑heat that lost energy every day

Meanwhile:

- Holding 21 °C only leaks ~2 W
- That’s tiny — your solar panel can easily cover it
- And your battery can handle the night load comfortably

## 6. Recommended Hysteresis Settings

### For efficiency + stability

- On at 20 °C
- Off at 23 °C

### For maximum efficiency

- On at 18–19 °C
- Off at 21–22 °C

### For minimal cycling

- On at 20 °C
- Off at 25 °C (Slightly higher average temp → slightly higher energy use)

## 7. Final Recommendation

For active at night heating choose “Maintain ~21 °C 24/7”

- Lowest energy use
- Most stable temperature
- Safest for the battery
- Most robust to cloudy days
- Simplest control logic

For no heating at night, choose “Heat to ~50 °C in Day, Off at Night”

- Battery stays full
- Water stays warm-ish overnight
- Uses most of your solar budget
