# ✈️ Indian Airlines Analysis Dashboard — Power BI

An interactive Power BI dashboard analysing **40,000 domestic flights** across five Indian carriers — **IndiGo, Air India, SpiceJet, Akasa Air and Star Air** — covering operations, passenger demand, financial performance, customer satisfaction and sustainability.

> **Performance • Passengers • Revenue • Ratings**

## 📌 Project Objective

Airline managers have to balance capacity, cost, customer experience and emissions at the same time. This project brings those views into a single dashboard, so a user can answer questions such as:

- Which airlines dominate flight operations, and how concentrated is the market?
- Which carriers turn revenue into profit most efficiently, and which are loss-making?
- How does passenger demand move through the year?
- How do airlines compare on customer rating?
- Which airports carry the most traffic as origins and destinations?

---

## 🗂️ Dataset

| Item | Detail |
|---|---|
| Records | 40,000 flights |
| Airlines | IndiGo, Air India, SpiceJet, Akasa Air, Star Air |
| Airports | 20 domestic airports (Delhi, Mumbai, Bengaluru, Hyderabad, Chennai, Kolkata, Goa, Kochi and more) |
| Period | 2023 – 2026 |

Key fields include airline, origin and destination airport/city, flight date, seat capacity, passengers, flight duration, revenue, operating cost, fuel usage, CO₂ emissions and customer rating.

---

## 📊 Dashboard Pages

### Page 1 — Overview

| Visual | What it shows |
|---|---|
| KPI cards | Total Flights, Seat Capacity, Total Passengers, Avg Flight Duration, Fuel Efficiency, CO₂ per Passenger |
| Donut chart | Flight distribution (share of flights) by airline |
| Bar chart | Average customer rating by airline |
| Clustered column chart | Revenue, Operating Cost and Estimated Profit by airline |
| Line chart | Monthly passenger trend |

### Page 2 — Route & Airport Analysis

| Visual | What it shows |
|---|---|
| Origin airport table | Flights departing from each airport and city |
| Destination airport table | Flights arriving at each airport and city |

### Interactivity
- **Month slicer** (Jan–Dec) and **Year slicer** (2023–2026)
- **Airline slicer** buttons to isolate a single carrier
- Cross-filtering across all visuals and KPI cards

---

## 🔢 Headline KPIs

| KPI | Value |
|---|---|
| Total Flights | 40K |
| Seat Capacity | 7M |
| Total Passengers | 6M |
| Avg Flight Duration | 182.24 min |
| Fuel Efficiency | 2.66 |
| CO₂ per Passenger | 68.43 kg |

---

## 💡 Key Insights

**1. IndiGo leads operations by a wide margin.**
IndiGo operates 16.08K flights (40.19%), followed by Air India with 9.21K (23.03%), SpiceJet with 7.12K (17.81%), Akasa Air with 4.82K (12.04%) and Star Air with 2.78K (6.94%). The top two carriers account for over 63% of all flights.

**2. More flights does not mean more profit.**
Air India generates the highest revenue (~₹15bn) and estimated profit (~₹12bn) despite operating far fewer flights than IndiGo (~₹10bn revenue). This points to higher revenue per flight, likely from route mix, longer sectors or pricing.

**3. Star Air is the only loss-making carrier.**
Star Air's operating cost exceeds its revenue (~₹1bn), giving an estimated loss of about ₹1bn — a sign that its regional model struggles with scale in this dataset.

**4. Customer rating doesn't simply follow size.**
Air India and IndiGo tie at 4.1, Akasa Air follows at 4.0, Star Air at 3.8 and SpiceJet trails at 3.6. SpiceJet's lowest rating alongside thin profit makes it the most at-risk carrier on both fronts.

**5. Demand peaks in summer and dips in the monsoon/autumn months.**
Passengers rise from 0.45M in January to a peak of 0.67M in May (April 0.66M), driven by summer holiday travel, then fall steadily to a low of 0.32M in November, with a small bump in October (0.42M) around the festive season.

**6. Airport traffic is evenly spread.**
Each of the 20 airports handles roughly 1,900–2,100 departures and arrivals. Bagdogra (2,115) and Bhubaneswar (2,078) lead origins, while Trivandrum (2,060) and Chennai (2,051) lead destinations.

---

## 🎯 Recommendations

- **Capacity planning:** Add seats in April–May and pull capacity or run promotional fares in September–November to lift load factors.
- **Profitability:** IndiGo should study Air India's yield on comparable routes; Star Air needs route rationalisation or cost restructuring.
- **Customer experience:** SpiceJet should prioritise service improvements (punctuality, cabin, grievance handling) to close the rating gap.
- **Sustainability:** Track CO₂ per passenger by airline and route to target the least fuel-efficient operations.
  


⭐ If you found this project useful, consider giving it a star!
