# CampusGuide — Concordia Campus Navigation

A mobile navigation application for Concordia University that helps students find buildings, classrooms and campus services, plan trips between the Sir George Williams (SGW) and Loyola campuses, and navigate inside supported buildings.

**Concordia University · SOEN 390 Mini-Capstone · React Native · TypeScript · Java · Spring Boot · PostgreSQL**

[Portfolio case study](https://firas-portfolio-zhdz.vercel.app/projects/concordia-campus-guide) · [Original MakeSoft team repository](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft) · [Project design artifacts](Artifacts)

## My contributions — Firas Al Haddad

My work focused on mobile navigation flows, cross-campus shuttle routing, indoor directions and automated testing. The links below point to my merged pull requests in the original repository.

| Contribution | Engineering detail | Evidence |
| --- | --- | --- |
| Cross-campus shuttle routing | Implemented campus-boundary detection and a three-leg journey: walk to the departure hub, take the shuttle, then walk to the destination. Enabled shuttle mode for cross-campus routes and distinguished walking/shuttle segments on the map. | [PR #179](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/179) |
| Shuttle navigation tests | Added tests for cross-campus detection, route segment rendering and visual distinctions between travel modes. | [PR #179](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/179) |
| Indoor travel-time estimates | Exposed estimated indoor walking time in room information and the navigation preview using the indoor routing hook. | [PR #259](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/259) |
| Multi-floor and indoor-only navigation | Implemented floor-change route focusing, room search in route inputs, and same-building routes without unnecessary outdoor directions requests. | [PR #259](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/pull/259) |

PR #259 also includes contributions by [MassPaol](https://github.com/MassPaol) for indoor start-location detection, point-in-polygon room identification and entrance/exit routing. The complete indoor pathfinding engine, backend and application are collaborative team achievements. Later refactoring moved shuttle route computation into the strategy-based navigation services described below.

## Application preview

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Lemonada10/Firas_Portfolio/main/public/projects/makesoft/screen-sgw-map.png" alt="SGW campus map" width="240" /></td>
    <td><img src="https://raw.githubusercontent.com/Lemonada10/Firas_Portfolio/main/public/projects/makesoft/screen-shuttle-route.png" alt="Cross-campus shuttle route" width="240" /></td>
    <td><img src="https://raw.githubusercontent.com/Lemonada10/Firas_Portfolio/main/public/projects/makesoft/screen-indoor-nav.png" alt="Indoor navigation view" width="240" /></td>
  </tr>
  <tr><td>Campus map</td><td>Shuttle navigation</td><td>Indoor directions</td></tr>
</table>

## Features

- **Campus discovery:** interactive SGW and Loyola maps, building search, location-aware navigation and points of interest.
- **Outdoor directions:** driving and walking routes, including supported underground tunnel connections.
- **Cross-campus shuttle:** schedule-aware journey planning with walking segments, catchable departure times and waiting-time estimates.
- **Indoor routing:** searchable rooms, multi-floor maps, floor-specific route segments, walking-time estimates and accessibility-oriented routing preferences for supported buildings.
- **Class navigation:** connect a class calendar to find the next event and navigate to its location.
- **Accessibility options:** elevator preferences, stair/escalator avoidance and colour-blind-friendly display settings.

## Architecture

```mermaid
flowchart LR
    U["Student"] --> M["React Native / Expo"]
    M --> R["Route planner and mode strategies"]
    R --> G["Google Maps Directions API"]
    R --> I["Indoor GeoJSON + graph / A*"]
    M --> C["Google Calendar / iCal"]
    M -->|REST| B["Spring Boot API"]
    B --> D[("PostgreSQL")]
    B --> S["Bundled shuttle schedule"]
```

| Engineering concern | Implementation |
| --- | --- |
| Indoor pathfinding | GeoJSON floor features are parsed into a graph; A* searches weighted edges using a Haversine heuristic and a min-heap. Route options can exclude stairs/escalators or penalize them when elevators are preferred. |
| Route extensibility | A strategy-based planner separates driving, outdoor walking, tunnel walking and shuttle services. Independent mode requests are settled separately so one failed route need not discard the other results. |
| Shuttle planning | The backend exposes schedule-based departures; the mobile client combines walking time, the next catchable shuttle and the final walking leg. |
| Backend structure | Spring Boot controllers, application services, domain models and repository adapters separate API, business and persistence concerns. |
| Location and calendar integrations | The mobile client uses device location, external map APIs and Google Calendar/iCal data; calendar connections are stored using Expo SecureStore. |

See [indoor pathfinder](mobile-app/services/indoor/pathfinder.ts), [route planner](mobile-app/services/navigation/RoutePlanner.ts), [shuttle strategy](mobile-app/services/navigation/strategies/ShuttleRouteStrategy.ts) and [component diagram](Artifacts/Component%20Diagram.jpg).

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mobile | React Native 0.81, Expo 54, TypeScript, Expo Router, Tamagui |
| Maps and routing | React Native Maps, Google Maps Directions, GeoJSON, A* |
| Backend | Java 17, Spring Boot 3.4, Spring Data JPA, MapStruct |
| Data | PostgreSQL (Neon-compatible), bundled JSON shuttle schedule, iCal |
| Testing | Jest, React Native Testing Library, JUnit/Spring Boot Test, H2, Detox |
| Delivery | Maven, npm, GitHub Actions, ESLint, SonarLint |

## Run locally

### Prerequisites

- Git, JDK 17, Maven, Node.js and npm (the repository CI uses Node 20).
- An Android emulator, iOS simulator (macOS), or a compatible phone with Expo Go.
- A PostgreSQL development database initialized with the project's building schema and data; a restricted Google Maps API key for live directions and map integrations.

```bash
git clone https://github.com/Lemonada10/CampusGuide.git
cd CampusGuide
```

### 1. Start the backend

```bash
cd backend-api
cp .env.example .env
```

Edit `.env` using your own development database settings:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/campusguide
SPRING_DATASOURCE_USERNAME=your_database_user
SPRING_DATASOURCE_PASSWORD=your_database_password
```

Spring Boot loads this file from the backend working directory. **The application validates an existing schema (`ddl-auto: validate`); the repository does not ship a database migration/seed script.** Use a prepared development database matching [BuildingEntity](backend-api/src/main/java/com/makesoft/app/infrastructure/persistence/entity/BuildingEntity.java). A fresh, empty PostgreSQL database is not enough to run the full application.

```bash
mvn clean install
mvn spring-boot:run
```

The API listens on port 8081.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Application and database connectivity |
| `GET /api/buildings/{id}` | Building details and accessibility metadata |
| `GET /api/shuttle/next?departureCampus=SGW&offMinutes=0` | Upcoming scheduled departures |

### 2. Start the mobile application

In a separate terminal, from the repository root:

```bash
cd mobile-app
cp .env.example .env
npm ci
```

Configure the platform-specific map keys in `.env`:

```dotenv
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY_ANDROID=your_restricted_android_key
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY_IOS=your_restricted_ios_key
```

The public-calendar integration also reads `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` for supported public Google Calendar requests. Configure it if using that workflow.

```bash
npm run android
# or, on macOS:
npm run ios
```

The Android emulator connects to `10.0.2.2:8081`; the iOS simulator defaults to `localhost:8081`. Full mapping and calendar functionality depends on correctly configured external API access. Expo public variables are bundled into the client, so use restricted keys and never place private backend credentials in them.

<details>
<summary>Run on a physical phone</summary>

Use a trusted home network or personal hotspot. Connect the computer and phone to the same network, determine the computer's local IPv4 address, and add this to `mobile-app/.env.local`:

```dotenv
EXPO_PUBLIC_PC_IP=YOUR_COMPUTER_LAN_IP
```

With the backend running on port 8081, run `npm run start:lan` from `mobile-app`, then scan the QR code with Expo Go. Restart Expo after changing the local configuration. Do not expose the development backend or open firewall ports on public Wi-Fi.

</details>

On Windows PowerShell, replace `cp .env.example .env` with `Copy-Item .env.example .env`. Never commit actual database credentials, calendar URLs or API keys.

## Testing and quality

The repository includes frontend and backend tests, a [GitHub Actions CI workflow](.github/workflows/ci.yaml) and Android Detox E2E scenarios.

| Area | Test evidence |
| --- | --- |
| Shuttle mode, travel legs and map rendering | [Shuttle strategy tests](mobile-app/__tests__/ShuttleRouteStrategy.test.ts) · [Shuttle visual tests](mobile-app/__tests__/MapScreenShuttleVisual.test.tsx) |
| Indoor routing and accessibility | [Indoor navigation](mobile-app/__tests__/indoor-navigation.test.ts) · [Routing regressions](mobile-app/__tests__/indoor-routing-regression.test.ts) · [Indoor navigation hook](mobile-app/__tests__/useIndoorNavigation.test.ts) |
| Route fallback and tunnel network | [Route planner strategy](mobile-app/__tests__/RoutePlanner.strategy.test.ts) · [Tunnel network](mobile-app/__tests__/sgwTunnelNetwork.test.ts) |
| Backend shuttle and building logic | [Shuttle service](backend-api/src/test/java/com/makesoft/app/application/service/shuttle/GetNextShuttleServiceTest.java) · [Building service](backend-api/src/test/java/com/makesoft/app/application/service/building/GetBuildingInfoServiceTest.java) · [System tests](backend-api/src/test/java/com/makesoft/app/systemtest) |
| Android end-to-end scenarios | [Detox setup and scenarios](mobile-app/e2e/README.md) |

Run backend tests with `mvn test` from `backend-api` (the test profile uses an in-memory H2 database), and mobile tests with `npm test -- --runInBand` from `mobile-app`. Use `npm run test:coverage` and `npm run lint` for additional checks. The CI configuration builds the backend, uploads the JAR and runs frontend tests; this README does not claim a new passing CI run or test coverage measurement.

## Repository guide

- [mobile-app/components/](mobile-app/components) — screens, map overlays and navigation UI.
- [mobile-app/hooks/](mobile-app/hooks) — navigation, location, calendar and search state.
- [mobile-app/services/indoor/](mobile-app/services/indoor) — floor data parsing, graph construction, room resolution and pathfinding.
- [mobile-app/services/navigation/](mobile-app/services/navigation) — route planning and transport-mode strategies.
- [backend-api/](backend-api) — REST API, persistence and shuttle schedule logic.
- [Artifacts/](Artifacts) and [Mockups/](Mockups) — design models and sprint prototypes.

## Project status and attribution

This is my portfolio fork of the [original MakeSoft team project](https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft), developed collaboratively for SOEN 390 at Concordia University. The code represents an academic prototype, not an official university navigation service. Indoor coverage is limited to mapped buildings and floors, and shuttle estimates depend on a bundled schedule rather than live vehicle tracking. Accessibility preferences assist route selection but do not guarantee physical access. My own contributions are linked above.
