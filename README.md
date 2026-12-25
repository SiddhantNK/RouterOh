# RouterOh – Intelligent Delivery Route Planning & Dynamic Re-planning

RouterOh is a delivery route optimization and dynamic re-planning system designed to handle unexpected disruptions during delivery operations.

The system generates optimized delivery plans based on vehicle capacities, delivery time windows, and travel times. When an unexpected event occurs, such as a vehicle breakdown, road closure, or urgent delivery request, RouterOh evaluates the incident and recalculates the remaining routes while preserving completed deliveries.

Built using Flutter, FastAPI, Google OR-Tools, and Gemini API, the application provides an integrated platform for delivery planning, incident management, and constraint-aware route optimization.

## Overview

Traditional delivery planning systems generate routes based on an initial set of conditions. However, real-world delivery operations are dynamic, and unexpected events can make an existing plan inefficient or impossible to follow.

RouterOh addresses this problem through an incident-driven re-planning workflow.

Drivers can report disruptions through a mobile interface, while dispatchers review and approve incidents before the system modifies the delivery plan.

## Key Features

- **Dynamic Route Optimization:** Generates optimized delivery routes using Google OR-Tools with vehicle capacity and delivery time-window constraints.
- **Incident Management:** Supports vehicle breakdowns, road closures, and urgent delivery requests.
- **AI-Assisted Incident Parsing:** Uses Google's Gemini API to convert natural-language incident descriptions into structured reports.
- **Dispatcher Approval Workflow:** Incidents require dispatcher confirmation before affecting the existing delivery plan.
- **Constraint-Aware Re-planning:** Recalculates remaining deliveries while respecting vehicle capacities, time windows, and completed stops.
- **Route Comparison:** Compares original and revised delivery plans.
- **Delivery Status Tracking:** Classifies orders as Kept, Moved, or Broken, with explanations.
- **Re-planning History:** Maintains records of incidents and resulting plan changes.

## Screenshots

### Driver Interface

| Driver Dashboard | Incident Reporting | AI Incident Parser |
|:---:|:---:|:---:|
| <img src="docs/screenshots/driver-dashboard.jpeg" width="220" alt="Driver Dashboard"> | <img src="docs/screenshots/reporting-screen-form-version.jpeg" width="220" alt="Incident Reporting"> | <img src="docs/screenshots/reporting-screen-ai-version.jpeg" width="220" alt="AI Incident Parser"> |

### Dispatcher Interface

| Dashboard | Route Map | Fleet Overview | Delivery Manifest |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/starting-login.jpeg" width="220" alt="Dashboard"> | <img src="docs/screenshots/route-map.jpeg" width="220" alt="Route Map"> | <img src="docs/screenshots/fleet-overview.jpeg" width="220" alt="Fleet Overview"> | <img src="docs/screenshots/route-manifest.jpeg" width="220" alt="Delivery Manifest"> |

## System Workflow

1. Vehicles, delivery orders, and travel-time information are loaded into the system.
2. Google OR-Tools generates an initial optimized delivery plan.
3. Drivers report incidents through the mobile application.
4. Natural-language reports can optionally be processed using Gemini.
5. The backend validates the incident and stores it as pending.
6. The dispatcher reviews, corrects, confirms, or rejects the incident.
7. Once confirmed, the re-planning engine recalculates the remaining delivery routes.
8. The revised plan is compared against the original plan.
9. Delivery changes and incident history are stored for review.

### Route Planning Constraints

The re-planning engine follows these rules:

- Completed delivery stops remain unchanged.
- A failed vehicle cannot receive additional stops after its failure time.
- Vehicle weight and volume capacities cannot be exceeded.
- Re-planning cannot schedule deliveries before the incident time.
- Road closures modify travel times in both directions until their expiration.
- Shortest paths are recalculated after road closures.
- Orders that cannot be assigned are marked as Broken, with the corresponding reason.

## Architecture

```mermaid
flowchart TD
    A["Flutter Application"] -->|"REST / JSON"| B["FastAPI Backend"]

    B --> C["Google OR-Tools"]
    B --> D["Gemini API"]
    B --> E[("Supabase PostgreSQL")]

    C --> F["Route Planning Engine"]
    F --> G["Dynamic Re-planning"]

    D --> H["Incident Parser"]
    H --> B

    G --> I["Revised Delivery Plan"]
    I --> J["Dispatcher Dashboard"]
```

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | Flutter, Dart |
| Backend | Python, FastAPI, Uvicorn |
| Route Optimization | Google OR-Tools |
| AI Incident Parser | Gemini API (`google-genai`) |
| Database | Supabase PostgreSQL |
| Communication | REST API, JSON |
| Testing | pytest |
| Configuration | python-dotenv |

## Current Implementation

The current implementation includes:

- Initial delivery planning for 3 vehicles and 10 orders.
- Vehicle capacity and delivery time-window constraints.
- Arrival, waiting, and departure time calculations.
- Driver-side incident reporting through forms.
- AI-assisted incident parsing using Gemini.
- Dispatcher-side incident approval and rejection.
- Dynamic re-planning for breakdowns, road closures, and urgent orders.
- Original versus revised plan comparison.
- Route visualization and re-planning history.
- Database-backed operation and in-memory demonstration mode.
- Backend tests covering the solver, re-planner, and supporting services.

### Current Limitations

The following capabilities are not currently implemented:

- Live GPS tracking.
- Real-time traffic integration.
- Automatic location detection.
- Real-world road network integration.
- Production-grade authentication and role-based access control.

Travel times currently use a simulated matrix, and authentication on this branch uses a simple role-selection mechanism.

## Getting Started

### Prerequisites

**Backend**
- Python 3.10 or newer.
- Supabase project (optional when using in-memory mode).
- Gemini API key (optional, required for AI incident parsing).

**Frontend**
- Flutter stable.
- Dart 3.13.5 or newer.
- Android Studio for Android development.
- Chrome for web development.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd RouterOh
```

### 2. Set Up the Backend

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install google-genai
```

Configure environment variables:

```bash
cp .env.example .env
```

Add the required Supabase and Gemini configuration to `.env`.

Start the backend:

```bash
cd reroute-backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

For in-memory demonstration mode:

```bash
# Linux / macOS
REROUTE_REPO=memory uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Windows PowerShell
$env:REROUTE_REPO="memory"
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API documentation is available at:

`http://localhost:8000/docs`

### 3. Configure the Database

If using Supabase, execute the SQL files in this order:

1. `db/schema.sql`
2. `db/migration_001.sql`
3. `db/seed.sql`

Configure `SUPABASE_URL` and the service-role key in the backend `.env` file.

**Important:** Keep the service-role key exclusively on the backend. Never expose it in the Flutter application.

### 4. Run the Flutter Application

Navigate to the application directory:

```bash
cd reroute_app
flutter pub get
```

Run on your preferred platform:

```bash
# Web
flutter run -d chrome

# Windows
flutter run -d windows

# Android / connected device
flutter run
```

### 5. Configure Backend Connectivity

The default backend address is:

`http://127.0.0.1:8000`

For other environments:

| Environment | Backend URL |
|---|---|
| Chrome / Desktop | `http://127.0.0.1:8000` |
| Android Emulator | `http://10.0.2.2:8000` |
| Physical Android Device | `http://<laptop-ip>:8000` |

For physical devices, ensure both the phone and development machine are connected to the same Wi-Fi network.

If a physical device cannot connect, check that the development machine's firewall allows port 8000.

## Running the Application

A typical workflow:

1. Sign in as Dispatcher and generate the initial delivery plan.
2. Sign in as Driver and select a vehicle.
3. Report an incident using the reporting form or AI parser.
4. Return to the Dispatcher interface.
5. Review pending incidents and confirm or reject them.
6. Open the revised delivery plan.
7. Compare the original and revised routes and inspect the Kept, Moved, and Broken statuses.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Backend health status |
| GET | `/state` | Current application state |
| POST | `/plans/initial` | Generate initial delivery plan |
| GET | `/plans` | Retrieve delivery plans |
| GET | `/plans/latest` | Retrieve latest plan |
| GET | `/plans/{id}` | Retrieve a specific plan |
| GET | `/plans/{id}/compare` | Compare delivery plans |
| POST | `/incidents` | Submit an incident |
| POST | `/incidents/parse` | Parse natural-language incident |
| GET | `/incidents?status=PENDING` | Retrieve pending incidents |
| PATCH | `/incidents/{id}` | Update incident information |
| POST | `/incidents/{id}/confirm` | Confirm an incident |
| POST | `/incidents/{id}/reject` | Reject an incident |
| GET | `/history` | Retrieve re-planning history |
| POST | `/admin/reset` | Reset demonstration data |

Times are represented in `HH:MM` format in API requests and responses.

## Testing

Run the backend test suite:

```bash
cd reroute-backend
pytest -q
```

The tests cover route optimization, re-planning logic, and supporting backend services.

## Project Structure

```text
RouterOh/
│
├── reroute-backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── solver/
│   │   ├── services/
│   │   └── ...
│   ├── db/
│   └── tests/
│
├── reroute_app/
│   ├── lib/
│   │   ├── driver/
│   │   ├── dispatcher/
│   │   └── ...
│   ├── android/
│   └── pubspec.yaml
│
├── requirements.txt
└── README.md
```

## Future Improvements

Potential extensions include:

- Real-time GPS-based vehicle tracking.
- Integration with live traffic and road network APIs.
- Automated incident detection.
- More advanced fleet optimization algorithms.
- Improved authentication and authorization.
- Deployment of the backend and database to production infrastructure.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Developed by [Siddhant Kale](https://github.com/SiddhantNK)**
