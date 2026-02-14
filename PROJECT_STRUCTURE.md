# Rentify - Project Folder Structure

## Complete Directory Structure

```
rentify/
├── android-app/                          # Android application (Kotlin)
│   ├── app/
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── java/com/rentify/
│   │   │   │   │   ├── RentifyApplication.kt
│   │   │   │   │   ├── di/                      # Dependency Injection (Hilt)
│   │   │   │   │   │   ├── AppModule.kt
│   │   │   │   │   │   ├── NetworkModule.kt
│   │   │   │   │   │   ├── DatabaseModule.kt
│   │   │   │   │   │   └── RepositoryModule.kt
│   │   │   │   │   ├── data/                    # Data Layer
│   │   │   │   │   │   ├── remote/
│   │   │   │   │   │   │   ├── api/
│   │   │   │   │   │   │   │   ├── AuthApi.kt
│   │   │   │   │   │   │   │   ├── VehicleApi.kt
│   │   │   │   │   │   │   │   ├── BookingApi.kt
│   │   │   │   │   │   │   │   └── PaymentApi.kt
│   │   │   │   │   │   │   ├── dto/
│   │   │   │   │   │   │   │   ├── LoginRequest.kt
│   │   │   │   │   │   │   │   ├── VehicleResponse.kt
│   │   │   │   │   │   │   │   └── BookingResponse.kt
│   │   │   │   │   │   │   ├── interceptor/
│   │   │   │   │   │   │   │   ├── AuthInterceptor.kt
│   │   │   │   │   │   │   │   └── LoggingInterceptor.kt
│   │   │   │   │   │   │   └── websocket/
│   │   │   │   │   │   │       └── TrackingWebSocket.kt
│   │   │   │   │   │   ├── local/
│   │   │   │   │   │   │   ├── database/
│   │   │   │   │   │   │   │   └── RentifyDatabase.kt
│   │   │   │   │   │   │   ├── dao/
│   │   │   │   │   │   │   │   ├── UserDao.kt
│   │   │   │   │   │   │   │   ├── VehicleDao.kt
│   │   │   │   │   │   │   │   └── BookingDao.kt
│   │   │   │   │   │   │   ├── entity/
│   │   │   │   │   │   │   │   ├── UserEntity.kt
│   │   │   │   │   │   │   │   ├── VehicleEntity.kt
│   │   │   │   │   │   │   │   └── BookingEntity.kt
│   │   │   │   │   │   │   └── preferences/
│   │   │   │   │   │   │       └── UserPreferences.kt
│   │   │   │   │   │   └── repository/
│   │   │   │   │   │       ├── AuthRepositoryImpl.kt
│   │   │   │   │   │       ├── VehicleRepositoryImpl.kt
│   │   │   │   │   │       ├── BookingRepositoryImpl.kt
│   │   │   │   │   │       └── PaymentRepositoryImpl.kt
│   │   │   │   │   ├── domain/                  # Domain Layer
│   │   │   │   │   │   ├── model/
│   │   │   │   │   │   │   ├── User.kt
│   │   │   │   │   │   │   ├── Vehicle.kt
│   │   │   │   │   │   │   ├── Booking.kt
│   │   │   │   │   │   │   └── Payment.kt
│   │   │   │   │   │   ├── repository/
│   │   │   │   │   │   │   ├── AuthRepository.kt
│   │   │   │   │   │   │   ├── VehicleRepository.kt
│   │   │   │   │   │   │   ├── BookingRepository.kt
│   │   │   │   │   │   │   └── PaymentRepository.kt
│   │   │   │   │   │   └── usecase/
│   │   │   │   │   │       ├── auth/
│   │   │   │   │   │       │   ├── SendOtpUseCase.kt
│   │   │   │   │   │       │   ├── VerifyOtpUseCase.kt
│   │   │   │   │   │       │   └── LogoutUseCase.kt
│   │   │   │   │   │       ├── booking/
│   │   │   │   │   │       │   ├── CreateBookingUseCase.kt
│   │   │   │   │   │       │   ├── GetBookingsUseCase.kt
│   │   │   │   │   │       │   └── CancelBookingUseCase.kt
│   │   │   │   │   │       ├── payment/
│   │   │   │   │   │       │   ├── InitiatePaymentUseCase.kt
│   │   │   │   │   │       │   └── VerifyPaymentUseCase.kt
│   │   │   │   │   │       └── vehicle/
│   │   │   │   │   │           ├── GetVehiclesUseCase.kt
│   │   │   │   │   │           ├── SearchVehiclesUseCase.kt
│   │   │   │   │   │           └── GetVehicleDetailsUseCase.kt
│   │   │   │   │   ├── presentation/            # Presentation Layer
│   │   │   │   │   │   ├── ui/
│   │   │   │   │   │   │   ├── auth/
│   │   │   │   │   │   │   │   ├── LoginScreen.kt
│   │   │   │   │   │   │   │   ├── OtpVerificationScreen.kt
│   │   │   │   │   │   │   │   └── LoginViewModel.kt
│   │   │   │   │   │   │   ├── home/
│   │   │   │   │   │   │   │   ├── HomeScreen.kt
│   │   │   │   │   │   │   │   ├── VehicleListScreen.kt
│   │   │   │   │   │   │   │   └── HomeViewModel.kt
│   │   │   │   │   │   │   ├── booking/
│   │   │   │   │   │   │   │   ├── BookingScreen.kt
│   │   │   │   │   │   │   │   ├── BookingDetailsScreen.kt
│   │   │   │   │   │   │   │   └── BookingViewModel.kt
│   │   │   │   │   │   │   ├── payment/
│   │   │   │   │   │   │   │   ├── PaymentScreen.kt
│   │   │   │   │   │   │   │   └── PaymentViewModel.kt
│   │   │   │   │   │   │   ├── tracking/
│   │   │   │   │   │   │   │   ├── TrackingScreen.kt
│   │   │   │   │   │   │   │   └── TrackingViewModel.kt
│   │   │   │   │   │   │   └── profile/
│   │   │   │   │   │   │       ├── ProfileScreen.kt
│   │   │   │   │   │   │       └── ProfileViewModel.kt
│   │   │   │   │   │   ├── navigation/
│   │   │   │   │   │   │   ├── NavGraph.kt
│   │   │   │   │   │   │   └── Screen.kt
│   │   │   │   │   │   └── theme/
│   │   │   │   │   │       ├── Color.kt
│   │   │   │   │   │       ├── Theme.kt
│   │   │   │   │   │       └── Type.kt
│   │   │   │   │   └── util/
│   │   │   │   │       ├── Constants.kt
│   │   │   │   │       ├── Extensions.kt
│   │   │   │   │       └── NetworkMonitor.kt
│   │   │   │   ├── res/                         # Resources
│   │   │   │   │   ├── drawable/
│   │   │   │   │   ├── layout/
│   │   │   │   │   ├── values/
│   │   │   │   │   └── xml/
│   │   │   │   └── AndroidManifest.xml
│   │   │   ├── test/                            # Unit Tests
│   │   │   └── androidTest/                     # Instrumentation Tests
│   │   ├── build.gradle.kts
│   │   └── proguard-rules.pro
│   ├── gradle/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── gradle.properties
│   └── README.md
│
├── backend/                              # Node.js Backend Services
│   ├── services/
│   │   ├── auth/                         # Authentication Service
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   │   ├── authController.ts
│   │   │   │   │   └── otpController.ts
│   │   │   │   ├── services/
│   │   │   │   │   ├── authService.ts
│   │   │   │   │   ├── otpService.ts
│   │   │   │   │   └── tokenService.ts
│   │   │   │   ├── models/
│   │   │   │   │   ├── User.ts
│   │   │   │   │   └── OtpSession.ts
│   │   │   │   ├── routes/
│   │   │   │   │   └── authRoutes.ts
│   │   │   │   ├── middleware/
│   │   │   │   │   ├── authMiddleware.ts
│   │   │   │   │   └── rateLimiter.ts
│   │   │   │   ├── utils/
│   │   │   │   │   ├── smsProvider.ts
│   │   │   │   │   └── validators.ts
│   │   │   │   └── app.ts
│   │   │   ├── prisma/
│   │   │   │   └── schema.prisma
│   │   │   ├── tests/
│   │   │   ├── Dockerfile
│   │   │   ├── package.json
│   │   │   ├── tsconfig.json
│   │   │   └── .env.example
│   │   │
│   │   ├── booking/                      # Booking Service
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   │   └── bookingController.ts
│   │   │   │   ├── services/
│   │   │   │   │   ├── bookingService.ts
│   │   │   │   │   ├── availabilityService.ts
│   │   │   │   │   └── notificationService.ts
│   │   │   │   ├── models/
│   │   │   │   │   └── Booking.ts
│   │   │   │   ├── routes/
│   │   │   │   │   └── bookingRoutes.ts
│   │   │   │   ├── middleware/
│   │   │   │   ├── utils/
│   │   │   │   └── app.ts
│   │   │   ├── prisma/
│   │   │   ├── Dockerfile
│   │   │   └── package.json
│   │   │
│   │   ├── vehicle/                      # Vehicle Service
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   │   └── vehicleController.ts
│   │   │   │   ├── services/
│   │   │   │   │   ├── vehicleService.ts
│   │   │   │   │   └── searchService.ts
│   │   │   │   ├── models/
│   │   │   │   │   └── Vehicle.ts
│   │   │   │   ├── routes/
│   │   │   │   │   └── vehicleRoutes.ts
│   │   │   │   ├── utils/
│   │   │   │   └── app.ts
│   │   │   ├── Dockerfile
│   │   │   └── package.json
│   │   │
│   │   ├── payment/                      # Payment Service
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   │   └── paymentController.ts
│   │   │   │   ├── services/
│   │   │   │   │   ├── paymentService.ts
│   │   │   │   │   ├── razorpayService.ts
│   │   │   │   │   └── refundService.ts
│   │   │   │   ├── models/
│   │   │   │   │   ├── Payment.ts
│   │   │   │   │   └── Transaction.ts
│   │   │   │   ├── routes/
│   │   │   │   │   └── paymentRoutes.ts
│   │   │   │   ├── utils/
│   │   │   │   └── app.ts
│   │   │   ├── Dockerfile
│   │   │   └── package.json
│   │   │
│   │   ├── gps/                          # GPS Tracking Service
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   │   └── trackingController.ts
│   │   │   │   ├── services/
│   │   │   │   │   ├── trackingService.ts
│   │   │   │   │   ├── geofenceService.ts
│   │   │   │   │   └── timestreamService.ts
│   │   │   │   ├── websocket/
│   │   │   │   │   └── trackingSocket.ts
│   │   │   │   ├── models/
│   │   │   │   │   └── Location.ts
│   │   │   │   ├── routes/
│   │   │   │   ├── utils/
│   │   │   │   └── app.ts
│   │   │   ├── Dockerfile
│   │   │   └── package.json
│   │   │
│   │   └── ai-pricing/                   # AI Pricing Service
│   │       ├── src/
│   │       │   ├── controllers/
│   │       │   │   └── pricingController.ts
│   │       │   ├── services/
│   │       │   │   ├── pricingService.ts
│   │       │   │   ├── bedrockService.ts
│   │       │   │   ├── demandForecastService.ts
│   │       │   │   └── featureEngineering.ts
│   │       │   ├── models/
│   │       │   │   ├── PricingModel.ts
│   │       │   │   └── PricingHistory.ts
│   │       │   ├── routes/
│   │       │   │   └── pricingRoutes.ts
│   │       │   ├── jobs/
│   │       │   │   └── priceOptimizationJob.ts
│   │       │   ├── utils/
│   │       │   └── app.ts
│   │       ├── Dockerfile
│   │       └── package.json
│   │
│   ├── shared/                           # Shared utilities
│   │   ├── types/
│   │   ├── utils/
│   │   ├── middleware/
│   │   └── constants/
│   │
│   ├── api-gateway/                      # API Gateway
│   │   ├── src/
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── docker-compose.yml
│   ├── package.json
│   └── README.md
│
├── infrastructure/                       # Infrastructure as Code
│   ├── terraform/
│   │   ├── modules/
│   │   │   ├── vpc/
│   │   │   ├── ecs/
│   │   │   ├── rds/
│   │   │   ├── elasticache/
│   │   │   ├── s3/
│   │   │   └── cloudfront/
│   │   ├── environments/
│   │   │   ├── dev/
│   │   │   ├── staging/
│   │   │   └── production/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── kubernetes/
│   │   ├── deployments/
│   │   │   ├── auth-deployment.yaml
│   │   │   ├── booking-deployment.yaml
│   │   │   └── vehicle-deployment.yaml
│   │   ├── services/
│   │   │   ├── auth-service.yaml
│   │   │   └── booking-service.yaml
│   │   └── configmaps/
│   │       └── app-config.yaml
│   │
│   └── docker/
│       ├── nginx/
│       └── postgres/
│
├── scripts/                              # Utility Scripts
│   ├── seed-data/
│   │   ├── seed-vehicles.ts
│   │   ├── seed-users.ts
│   │   └── seed-locations.ts
│   ├── migrations/
│   │   └── run-migrations.sh
│   ├── backup/
│   │   ├── backup-db.sh
│   │   └── restore-db.sh
│   ├── deploy.sh
│   └── setup-dev.sh
│
├── docs/                                 # Documentation
│   ├── requirements.md
│   ├── design.md
│   ├── api/
│   │   ├── auth-api.md
│   │   ├── booking-api.md
│   │   └── payment-api.md
│   ├── architecture/
│   │   ├── system-architecture.md
│   │   └── database-schema.md
│   └── deployment/
│       ├── aws-setup.md
│       └── ci-cd.md
│
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       ├── test.yml
│       └── build.yml
│
├── .gitignore
├── README.md
└── LICENSE
```

## Key Directories Explained

### Android App (`android-app/`)
- Clean Architecture with MVVM pattern
- Jetpack Compose for UI
- Hilt for dependency injection
- Room for local database
- Retrofit for networking

### Backend Services (`backend/services/`)
Each microservice follows the same structure:
- `controllers/` - HTTP request handlers
- `services/` - Business logic
- `models/` - Data models
- `routes/` - API route definitions
- `middleware/` - Custom middleware
- `utils/` - Helper functions
- `prisma/` - Database schema

### Infrastructure (`infrastructure/`)
- `terraform/` - AWS infrastructure provisioning
- `kubernetes/` - K8s deployment configs
- `docker/` - Custom Docker configurations

### Scripts (`scripts/`)
- Database seeding and migrations
- Backup and restore utilities
- Deployment automation

### Documentation (`docs/`)
- Requirements and design documents
- API documentation
- Architecture diagrams
- Deployment guides

## Getting Started

1. Clone the repository
2. Set up backend services: `cd backend && docker-compose up`
3. Set up Android app: Open `android-app` in Android Studio
4. Run database migrations: `npm run migrate`
5. Seed initial data: `npm run seed`

## Technology Stack Summary

- **Android**: Kotlin, Jetpack Compose, Hilt, Room, Retrofit
- **Backend**: Node.js, TypeScript, Express.js, Prisma
- **Database**: PostgreSQL, Redis
- **AI**: Amazon Bedrock (Claude 3)
- **Cloud**: AWS (ECS, S3, Timestream, CloudWatch)
- **DevOps**: Docker, Kubernetes, Terraform, GitHub Actions
