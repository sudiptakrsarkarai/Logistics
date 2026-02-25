# Project Structure Overview

## Complete Directory Structure

```
logistics-b2b-platform/
│
├── mobile-app/                          # Flutter mobile application
│   ├── android/                         # Android native code
│   ├── ios/                             # iOS native code
│   ├── lib/
│   │   ├── main.dart                    # Application entry point
│   │   ├── app.dart                     # App widget configuration
│   │   │
│   │   ├── core/                        # Core functionality
│   │   │   ├── config/
│   │   │   │   ├── env.dart            # Environment configuration
│   │   │   │   ├── app_config.dart     # App-wide configuration
│   │   │   │   └── routes.dart         # Route definitions
│   │   │   ├── constants/
│   │   │   │   ├── app_constants.dart  # App constants
│   │   │   │   ├── api_constants.dart  # API endpoints
│   │   │   │   └── asset_constants.dart # Asset paths
│   │   │   ├── di/
│   │   │   │   └── injection.dart      # Dependency injection setup
│   │   │   ├── network/
│   │   │   │   ├── dio_client.dart     # HTTP client configuration
│   │   │   │   ├── interceptors/       # HTTP interceptors
│   │   │   │   └── api_response.dart   # API response model
│   │   │   ├── storage/
│   │   │   │   ├── hive_storage.dart   # Local storage
│   │   │   │   └── secure_storage.dart # Secure storage
│   │   │   └── utils/
│   │   │       ├── logger.dart         # Logging utility
│   │   │       ├── validators.dart     # Input validators
│   │   │       └── helpers.dart        # Helper functions
│   │   │
│   │   ├── features/                    # Feature modules
│   │   │   ├── auth/
│   │   │   │   ├── data/
│   │   │   │   │   ├── models/         # Data models
│   │   │   │   │   ├── repositories/   # Data repositories
│   │   │   │   │   └── datasources/    # API/local data sources
│   │   │   │   ├── domain/
│   │   │   │   │   ├── entities/       # Business entities
│   │   │   │   │   ├── repositories/   # Repository interfaces
│   │   │   │   │   └── usecases/       # Business logic
│   │   │   │   └── presentation/
│   │   │   │       ├── providers/      # State management
│   │   │   │       ├── pages/          # UI screens
│   │   │   │       └── widgets/        # UI components
│   │   │   │
│   │   │   ├── booking/
│   │   │   │   ├── data/
│   │   │   │   ├── domain/
│   │   │   │   └── presentation/
│   │   │   │       ├── pages/
│   │   │   │       │   ├── create_booking_page.dart
│   │   │   │       │   ├── booking_list_page.dart
│   │   │   │       │   └── booking_details_page.dart
│   │   │   │       └── widgets/
│   │   │   │           ├── vehicle_selector.dart
│   │   │   │           ├── fare_display.dart
│   │   │   │           └── item_list_builder.dart
│   │   │   │
│   │   │   ├── tracking/
│   │   │   │   ├── data/
│   │   │   │   ├── domain/
│   │   │   │   └── presentation/
│   │   │   │       ├── pages/
│   │   │   │       │   ├── live_tracking_page.dart
│   │   │   │       │   └── trip_history_page.dart
│   │   │   │       └── widgets/
│   │   │   │           ├── map_widget.dart
│   │   │   │           ├── driver_info_card.dart
│   │   │   │           └── eta_display.dart
│   │   │   │
│   │   │   ├── payments/
│   │   │   ├── profile/
│   │   │   ├── notifications/
│   │   │   └── chat/
│   │   │
│   │   ├── shared/                      # Shared components
│   │   │   ├── widgets/
│   │   │   │   ├── custom_button.dart
│   │   │   │   ├── loading_indicator.dart
│   │   │   │   ├── error_widget.dart
│   │   │   │   └── bottom_sheets/
│   │   │   ├── models/
│   │   │   │   ├── location_model.dart
│   │   │   │   └── api_response.dart
│   │   │   ├── services/
│   │   │   │   ├── location_service.dart
│   │   │   │   ├── notification_service.dart
│   │   │   │   └── socket_service.dart
│   │   │   └── theme/
│   │   │       ├── app_theme.dart
│   │   │       ├── colors.dart
│   │   │       └── text_styles.dart
│   │   │
│   │   └── l10n/                        # Localization
│   │       ├── app_en.arb
│   │       └── app_hi.arb
│   │
│   ├── assets/
│   │   ├── images/                      # Image assets
│   │   ├── fonts/                       # Custom fonts
│   │   └── animations/                  # Lottie animations
│   │
│   ├── test/                            # Unit tests
│   ├── integration_test/                # Integration tests
│   ├── pubspec.yaml                     # Flutter dependencies
│   └── README.md
│
├── admin-panel/                         # MERN admin dashboard
│   ├── client/                          # React frontend
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── common/
│   │   │   │   │   ├── Header.jsx
│   │   │   │   │   ├── Sidebar.jsx
│   │   │   │   │   ├── DataTable.jsx
│   │   │   │   │   └── Charts/
│   │   │   │   ├── layouts/
│   │   │   │   └── forms/
│   │   │   │
│   │   │   ├── pages/
│   │   │   │   ├── dashboard/
│   │   │   │   │   ├── Dashboard.jsx
│   │   │   │   │   └── widgets/
│   │   │   │   ├── users/
│   │   │   │   │   ├── UsersList.jsx
│   │   │   │   │   └── UserDetails.jsx
│   │   │   │   ├── bookings/
│   │   │   │   │   ├── BookingsList.jsx
│   │   │   │   │   ├── BookingDetails.jsx
│   │   │   │   │   └── LiveBookings.jsx
│   │   │   │   ├── drivers/
│   │   │   │   │   ├── DriversList.jsx
│   │   │   │   │   ├── DriverDetails.jsx
│   │   │   │   │   └── DriverVerification.jsx
│   │   │   │   ├── vehicles/
│   │   │   │   ├── analytics/
│   │   │   │   │   ├── RevenueAnalytics.jsx
│   │   │   │   │   ├── DemandHeatmap.jsx
│   │   │   │   │   └── PerformanceMetrics.jsx
│   │   │   │   └── settings/
│   │   │   │
│   │   │   ├── services/
│   │   │   │   ├── api.js             # API client
│   │   │   │   ├── auth.service.js
│   │   │   │   ├── booking.service.js
│   │   │   │   └── analytics.service.js
│   │   │   │
│   │   │   ├── utils/
│   │   │   │   ├── helpers.js
│   │   │   │   ├── validators.js
│   │   │   │   └── constants.js
│   │   │   │
│   │   │   ├── hooks/
│   │   │   │   ├── useAuth.js
│   │   │   │   ├── useBookings.js
│   │   │   │   └── useWebSocket.js
│   │   │   │
│   │   │   ├── contexts/
│   │   │   │   ├── AuthContext.jsx
│   │   │   │   └── ThemeContext.jsx
│   │   │   │
│   │   │   ├── assets/
│   │   │   │   ├── images/
│   │   │   │   └── styles/
│   │   │   │       ├── main.css
│   │   │   │       └── components/
│   │   │   │
│   │   │   ├── App.jsx
│   │   │   └── index.js
│   │   │
│   │   ├── package.json
│   │   └── vite.config.js
│   │
│   └── server/                          # Node.js backend
│       ├── src/
│       │   ├── controllers/
│       │   │   ├── auth.controller.js
│       │   │   ├── user.controller.js
│       │   │   ├── booking.controller.js
│       │   │   └── analytics.controller.js
│       │   │
│       │   ├── models/
│       │   │   ├── User.js
│       │   │   ├── Booking.js
│       │   │   └── Analytics.js
│       │   │
│       │   ├── routes/
│       │   │   ├── auth.routes.js
│       │   │   ├── user.routes.js
│       │   │   └── booking.routes.js
│       │   │
│       │   ├── middleware/
│       │   │   ├── auth.middleware.js
│       │   │   ├── validation.middleware.js
│       │   │   └── error.middleware.js
│       │   │
│       │   ├── services/
│       │   │   ├── email.service.js
│       │   │   └── notification.service.js
│       │   │
│       │   ├── utils/
│       │   │   ├── logger.js
│       │   │   └── helpers.js
│       │   │
│       │   ├── config/
│       │   │   ├── database.js
│       │   │   └── app.js
│       │   │
│       │   └── app.js
│       │
│       ├── package.json
│       └── .env.example
│
├── backend/                             # Microservices
│   ├── services/
│   │   ├── api-gateway/
│   │   │   ├── src/
│   │   │   │   ├── routes/
│   │   │   │   ├── middleware/
│   │   │   │   │   ├── auth.js
│   │   │   │   │   ├── rate-limit.js
│   │   │   │   │   └── cors.js
│   │   │   │   └── utils/
│   │   │   ├── config/
│   │   │   │   └── routes.config.js
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── auth-service/
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   ├── models/
│   │   │   │   ├── routes/
│   │   │   │   ├── services/
│   │   │   │   │   ├── jwt.service.js
│   │   │   │   │   ├── otp.service.js
│   │   │   │   │   └── oauth.service.js
│   │   │   │   └── utils/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── booking-service/
│   │   │   ├── src/
│   │   │   │   ├── algorithms/
│   │   │   │   │   ├── driverMatching.js
│   │   │   │   │   ├── loadOptimization.js
│   │   │   │   │   └── bookingScheduler.js
│   │   │   │   ├── controllers/
│   │   │   │   ├── models/
│   │   │   │   ├── services/
│   │   │   │   └── workers/
│   │   │   │       └── matching-worker.js
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── pricing-service/
│   │   │   ├── src/
│   │   │   │   ├── algorithms/
│   │   │   │   │   ├── dynamicPricing.js
│   │   │   │   │   ├── surgePricing.js
│   │   │   │   │   └── discountEngine.js
│   │   │   │   ├── controllers/
│   │   │   │   └── models/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── routing-service/
│   │   │   ├── src/
│   │   │   │   ├── algorithms/
│   │   │   │   │   ├── routeOptimization.js
│   │   │   │   │   ├── etaCalculation.js
│   │   │   │   │   └── tspSolver.js
│   │   │   │   ├── controllers/
│   │   │   │   ├── services/
│   │   │   │   │   └── osrm.service.js
│   │   │   │   └── cache/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── notification-service/
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   ├── services/
│   │   │   │   │   ├── fcm.service.js
│   │   │   │   │   ├── sms.service.js
│   │   │   │   │   └── email.service.js
│   │   │   │   ├── templates/
│   │   │   │   │   ├── email/
│   │   │   │   │   └── sms/
│   │   │   │   └── workers/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   ├── payment-service/
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   ├── integrations/
│   │   │   │   │   ├── razorpay.js
│   │   │   │   │   ├── stripe.js
│   │   │   │   │   └── wallet.js
│   │   │   │   ├── services/
│   │   │   │   └── webhooks/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   │
│   │   └── analytics-service/
│   │       ├── src/
│   │       │   ├── controllers/
│   │       │   ├── services/
│   │       │   │   ├── metrics.service.js
│   │       │   │   └── reporting.service.js
│   │       │   ├── reports/
│   │       │   │   ├── revenue.report.js
│   │       │   │   └── performance.report.js
│   │       │   └── aggregators/
│   │       ├── package.json
│   │       └── Dockerfile
│   │
│   └── shared/
│       ├── proto/                       # Protocol buffers
│       ├── utils/
│       ├── middleware/
│       └── models/
│
├── ml-service/                          # Machine Learning service
│   ├── models/
│   │   ├── demand-prediction/
│   │   │   ├── demand_predictor.py
│   │   │   ├── prophet_model.pkl
│   │   │   └── lstm_model.h5
│   │   ├── pricing-optimization/
│   │   │   ├── rl_pricing.py
│   │   │   └── pricing_model.pkl
│   │   ├── route-optimization/
│   │   │   └── route_optimizer.py
│   │   └── eta-prediction/
│   │       ├── eta_predictor.py
│   │       └── xgboost_model.pkl
│   │
│   ├── training/
│   │   ├── scripts/
│   │   │   ├── train_demand_model.py
│   │   │   ├── train_pricing_model.py
│   │   │   └── train_eta_model.py
│   │   ├── configs/
│   │   │   └── training_config.yaml
│   │   └── pipelines/
│   │       └── data_pipeline.py
│   │
│   ├── inference/
│   │   ├── api/
│   │   │   ├── main.py
│   │   │   ├── routes/
│   │   │   └── schemas/
│   │   ├── utils/
│   │   └── cache/
│   │
│   ├── data/
│   │   ├── raw/
│   │   ├── processed/
│   │   └── features/
│   │
│   ├── notebooks/                       # Jupyter notebooks
│   │   ├── exploratory_analysis.ipynb
│   │   └── model_evaluation.ipynb
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── infrastructure/
│   ├── docker/
│   │   ├── docker-compose.yml
│   │   ├── docker-compose.prod.yml
│   │   └── .dockerignore
│   │
│   ├── kubernetes/
│   │   ├── deployments/
│   │   │   ├── api-gateway.yaml
│   │   │   ├── booking-service.yaml
│   │   │   └── ml-service.yaml
│   │   ├── services/
│   │   │   └── loadbalancer.yaml
│   │   ├── configmaps/
│   │   │   └── app-config.yaml
│   │   ├── secrets/
│   │   │   └── credentials.yaml
│   │   └── ingress/
│   │       └── ingress.yaml
│   │
│   ├── terraform/
│   │   ├── modules/
│   │   │   ├── vpc/
│   │   │   ├── eks/
│   │   │   └── rds/
│   │   ├── environments/
│   │   │   ├── dev/
│   │   │   ├── staging/
│   │   │   └── production/
│   │   └── main.tf
│   │
│   └── scripts/
│       ├── deployment/
│       │   ├── deploy.sh
│       │   └── rollback.sh
│       ├── monitoring/
│       │   └── setup-monitoring.sh
│       └── backup/
│           └── backup-databases.sh
│
├── docs/
│   ├── api/
│   │   ├── API_DOCUMENTATION.md
│   │   ├── endpoints/
│   │   ├── schemas/
│   │   └── examples/
│   │
│   ├── architecture/
│   │   ├── system-architecture.md
│   │   ├── diagrams/
│   │   │   ├── system-flow.png
│   │   │   └── database-schema.png
│   │   ├── decisions/
│   │   │   └── adr-001-microservices.md
│   │   └── patterns/
│   │       └── design-patterns.md
│   │
│   └── deployment/
│       ├── deployment-guide.md
│       ├── guides/
│       └── troubleshooting/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── cd.yml
│       └── tests.yml
│
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── CHANGELOG.md
```

## Key Files Description

### Mobile App (Flutter)

**lib/main.dart**
```dart
// Application entry point
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initializeDependencies();
  runApp(const MyApp());
}
```

**lib/core/config/env.dart**
```dart
// Environment configuration
class Environment {
  static const String apiBaseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'https://api.logisticsb2b.com/v1',
  );
  
  static const String googleMapsApiKey = String.fromEnvironment('GOOGLE_MAPS_API_KEY');
  static const String razorpayKey = String.fromEnvironment('RAZORPAY_KEY');
}
```

**lib/features/booking/presentation/pages/create_booking_page.dart**
```dart
// Main booking creation screen
class CreateBookingPage extends ConsumerStatefulWidget {
  // Implementation
}
```

**pubspec.yaml**
```yaml
name: logistics_b2b_app
description: B2B Logistics Platform
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.4.0
  
  # Networking
  dio: ^5.3.0
  retrofit: ^4.0.0
  
  # Maps & Location
  flutter_map: ^6.0.0
  geolocator: ^10.0.0
  
  # Storage
  hive: ^2.2.3
  flutter_secure_storage: ^9.0.0
  
  # UI
  flutter_svg: ^2.0.0
  cached_network_image: ^3.3.0
  
  # Real-time
  socket_io_client: ^2.0.3
  
  # Payments
  razorpay_flutter: ^1.3.0
```

### Admin Panel

**admin-panel/client/package.json**
```json
{
  "name": "logistics-admin-panel",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "@mui/material": "^5.14.0",
    "@tanstack/react-query": "^5.8.0",
    "axios": "^1.6.0",
    "recharts": "^2.10.0",
    "react-leaflet": "^4.2.0",
    "socket.io-client": "^4.6.0",
    "zustand": "^4.4.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.0",
    "vite": "^5.0.0"
  }
}
```

**admin-panel/server/package.json**
```json
{
  "name": "logistics-admin-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.0",
    "mongoose": "^8.0.0",
    "jsonwebtoken": "^9.0.0",
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.3.0",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.1.0",
    "winston": "^3.11.0",
    "joi": "^17.11.0",
    "socket.io": "^4.6.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0",
    "jest": "^29.7.0",
    "supertest": "^6.3.0"
  }
}
```

### Backend Services

**backend/services/booking-service/package.json**
```json
{
  "name": "booking-service",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "jest",
    "docker:build": "docker build -t booking-service .",
    "docker:run": "docker run -p 3001:3001 booking-service"
  },
  "dependencies": {
    "express": "^4.18.0",
    "pg": "^8.11.0",
    "redis": "^4.6.0",
    "bull": "^4.12.0",
    "socket.io": "^4.6.0",
    "winston": "^3.11.0",
    "joi": "^17.11.0"
  }
}
```

### ML Service

**ml-service/requirements.txt**
```
fastapi==0.104.0
uvicorn==0.24.0
pydantic==2.5.0
tensorflow==2.15.0
torch==2.1.0
scikit-learn==1.3.0
pandas==2.1.0
numpy==1.26.0
prophet==1.1.5
xgboost==2.0.0
joblib==1.3.0
python-multipart==0.0.6
redis==5.0.0
httpx==0.25.0
```

### Infrastructure

**infrastructure/docker/docker-compose.yml**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: logistics_db
      POSTGRES_USER: logistics_user
      POSTGRES_PASSWORD: secure_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  mongodb:
    image: mongo:6
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: secure_password
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  api-gateway:
    build: ../../backend/services/api-gateway
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    environment:
      NODE_ENV: development
      PORT: 3000

  booking-service:
    build: ../../backend/services/booking-service
    ports:
      - "3001:3001"
    depends_on:
      - postgres
      - redis

  ml-service:
    build: ../../ml-service
    ports:
      - "8000:8000"
    depends_on:
      - redis

volumes:
  postgres_data:
  mongo_data:
  redis_data:
```

## Development Workflow

### 1. Local Development Setup

```bash
# Clone repository
git clone https://github.com/your-org/logistics-b2b-platform.git
cd logistics-b2b-platform

# Start infrastructure services
cd infrastructure/docker
docker-compose up -d

# Start backend services
cd ../../backend/services/api-gateway
npm install && npm run dev

# Start admin panel
cd ../../../admin-panel/server
npm install && npm run dev

# Start mobile app
cd ../../mobile-app
flutter pub get && flutter run
```

### 2. Testing

```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

### 3. Building for Production

```bash
# Build mobile app
flutter build apk --release  # Android
flutter build ios --release  # iOS

# Build admin panel
cd admin-panel/client
npm run build

# Build Docker images
docker build -t logistics-api-gateway ./backend/services/api-gateway
docker push registry.example.com/logistics-api-gateway:latest
```

## Configuration Files

### Environment Variables (.env.example)

```bash
# Application
NODE_ENV=development
PORT=3000
APP_NAME="Logistics B2B Platform"

# Database
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=logistics_db
POSTGRES_USER=logistics_user
POSTGRES_PASSWORD=secure_password

MONGODB_URI=mongodb://root:secure_password@localhost:27017/logistics_analytics?authSource=admin

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=24h
REFRESH_TOKEN_EXPIRE=7d

# External Services
RAZORPAY_KEY_ID=rzp_test_xxxxx
RAZORPAY_KEY_SECRET=xxxxx

TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

SENDGRID_API_KEY=SG.xxxxx
SENDGRID_FROM_EMAIL=noreply@logisticsb2b.com

FCM_SERVER_KEY=AAAAxxxxx

# OpenStreetMap
OSRM_SERVER_URL=http://localhost:5000

# ML Service
ML_SERVICE_URL=http://localhost:8000

# AWS (if using cloud)
AWS_ACCESS_KEY_ID=xxxxx
AWS_SECRET_ACCESS_KEY=xxxxx
AWS_REGION=us-east-1
AWS_S3_BUCKET=logistics-b2b-uploads
```

---

## File Naming Conventions

### Flutter (Dart)
- Files: `snake_case.dart`
- Classes: `PascalCase`
- Variables: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE`

### React (JavaScript)
- Components: `PascalCase.jsx`
- Utilities: `camelCase.js`
- Hooks: `useCamelCase.js`
- Constants: `SCREAMING_SNAKE_CASE`

### Node.js
- Files: `kebab-case.js`
- Classes: `PascalCase`
- Functions: `camelCase`
- Environment: `SCREAMING_SNAKE_CASE`

---

**Last Updated:** March 15, 2024  
**Version:** 1.0.0
