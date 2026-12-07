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

## Tech Stack

| Layer | Technology |
| --- | --- |
| Client | React Native 0.76, Expo 52, Expo Router, React Navigation (native stack), TypeScript, React Native Reanimated, React Native Web |
| Service | Node.js 18, Express, pg-promise |
| Database | PostgreSQL |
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
