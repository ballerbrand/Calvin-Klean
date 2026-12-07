# Calvin Klean

A mobile and web app that gives Calvin University students real-time visibility into laundry machine availability, and notifies them when a washer or dryer opens up.

## About the Project

Calvin Klean was built for **CS 262: Software Engineering** at Calvin University.

**The problem:** Calvin's laundry machines have no visibility. Students walk to the laundry room only to find every machine taken, or find their clean clothes pulled out and left aside.

**Our solution:** Calvin Klean tracks washer and dryer availability and lets students set notifications so they can plan laundry trips and get their clothes out on time.

## Team

- Ivan Widjanarko
- Joshua Park
- Tyler Bylsma
- Minji Hurr
- Shemiah Kamran
- Omar Valdez

## How It Works

Calvin Klean detects whether a machine is running by measuring the electrical current it draws, without modifying the machine.

1. **Sensing:** a split-core current transformer (SCT-013) clamps around one of the machine's power wires. It is non-invasive: nothing is cut, spliced or opened, so the machine's wiring is untouched and the clamp can be removed at any time.
2. **Reading:** an ESP32 microcontroller reads the sensor's output. A running washer or dryer draws noticeably more current than an idle one, so current above a threshold means "in use" and current near zero means "available".
3. **Storage:** each machine's status is stored in the `Machine` table of the PostgreSQL database as an `availability` flag.
4. **Serving:** the Express service reads that table and exposes it through the REST endpoints below.
5. **Display:** the mobile app fetches machine availability from the service, shows which washers and dryers are open, and lets students set notifications.

```
Machine power wire --> SCT-013 clamp --> ESP32 --> PostgreSQL <-- Express API <-- Calvin Klean app
```

### Hardware

| Component | Purpose |
| --- | --- |
| ESP32 microcontroller | Reads the current sensor and determines machine state |
| SCT-013 split-core current sensor | Non-invasive clamp that measures the current drawn by a machine |

### Project status

This was a class prototype. In the version in this repository, machine availability is set manually or simulated in the database rather than written live by the hardware, and the app and service read from that data. The sensing approach above is the design the system is built around.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Client | React Native 0.76, Expo 52, Expo Router, React Navigation (native stack), TypeScript, React Native Reanimated, React Native Web |
| Service | Node.js 18, Express, pg-promise |
| Database | PostgreSQL |
| Hardware | ESP32, SCT-013 split-core current sensor |
| Hosting | Microsoft Azure (web service and database), deployed with GitHub Actions |
| Tooling | ESLint (Airbnb base config for the service), Jest and jest-expo, Babel |

## Architecture

The project has three parts, originally kept in separate repositories:

```
Calvin-Klean/
├── Client/    Expo / React Native app (washer, dryer and notification screens)
├── Service/   Express REST API backed by PostgreSQL
├── database/  SQL schema and queries
└── Project/   Design and usability docs
```

### Client
- Washer and dryer screens showing machine status
- Notification screen listing active notifications
- Help navigation
- State shared through a React context provider
- Fetches live machine data from the Azure-hosted service

### Service
Express API with these endpoints:

| Method | Route | Description |
| --- | --- | --- |
| GET | `/` | Welcome message |
| GET | `/allmachines/:id` | Get a machine by ID |
| GET | `/availablewashers` | List available washers |
| GET | `/unavailablewashers` | List unavailable washers |
| GET | `/availabledryers` | List available dryers |
| GET | `/unavailabledryers` | List unavailable dryers |

### Database
Tables: `Dorm`, `Users`, `Machine` (id, type `washer` or `dryer`, availability) and `MachineLocation` (links machines to dorms).

## Running Locally

**Service**
```bash
cd Service
npm install
cp .env.example .env   # then fill in your PostgreSQL credentials (never commit .env)
npm start
```

**Client**
```bash
cd Client
npm install
npx expo start
```

## Design and Usability Testing

The original project repo includes the domain model, UI mockup, usability test script and usability test report: [TideyTeam/Project](https://github.com/TideyTeam/Project).

Original repositories: [Client](https://github.com/TideyTeam/Client) and [Service](https://github.com/TideyTeam/Service).
