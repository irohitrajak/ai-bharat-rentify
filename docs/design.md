# Rentify - System Design Document

## Project Overview

Rentify is an AI-powered vehicle rental Android application built with Kotlin, featuring a Node.js backend and Amazon Bedrock for intelligent pricing optimization. This document outlines the complete system architecture, design patterns, and technical implementation details.

## Technology Stack

### Android Application
- **Language:** Kotlin
- **Minimum SDK:** API 24 (Android 7.0)
- **Target SDK:** API 34 (Android 14)
- **Architecture:** MVVM (Model-View-ViewModel) with Clean Architecture
- **Dependency Injection:** Hilt
- **Networking:** Retrofit + OkHttp
- **Async Operations:** Kotlin Coroutines + Flow
- **Local Database:** Room
- **Image Loading:** Coil
- **Maps:** Google Maps SDK for Android
- **Navigation:** Jetpack Navigation Component
- **UI:** Jetpack Compose + Material Design 3

### Backend Services
- **Runtime:** Node.js 20.x LTS
- **Framework:** Express.js
- **Language:** TypeScript
- **API Style:** RESTful + WebSocket (Socket.io)
- **Authentication:** JWT + Passport.js
- **Validation:** Joi
- **ORM:** Prisma
- **Task Queue:** Bull (Redis-based)


### Database & Storage
- **Primary Database:** PostgreSQL 15+
- **Cache Layer:** Redis 7+
- **Object Storage:** Amazon S3
- **Search Engine:** Amazon OpenSearch
- **Time-Series Data:** Amazon Timestream (for GPS tracking)

### AI & Machine Learning
- **AI Platform:** Amazon Bedrock
- **Foundation Models:** Claude 3 (Anthropic) for pricing optimization
- **Model Training:** Amazon SageMaker (for custom models)
- **Feature Store:** Amazon SageMaker Feature Store
- **Data Processing:** AWS Lambda + AWS Glue

### Cloud Infrastructure (AWS)
- **Compute:** Amazon ECS (Fargate) for containerized services
- **API Gateway:** Amazon API Gateway
- **Load Balancer:** Application Load Balancer (ALB)
- **CDN:** Amazon CloudFront
- **Monitoring:** Amazon CloudWatch
- **Logging:** CloudWatch Logs + AWS X-Ray
- **Secrets Management:** AWS Secrets Manager
- **Message Queue:** Amazon SQS
- **Notifications:** Amazon SNS

### Third-Party Services
- **SMS Gateway:** Amazon SNS / Twilio
- **Payment Gateway:** Razorpay / Stripe
- **Maps & Location:** Google Maps Platform
- **Push Notifications:** Firebase Cloud Messaging (FCM)
- **Analytics:** Firebase Analytics + Amazon Pinpoint
- **Crash Reporting:** Firebase Crashlytics

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Android App (Kotlin)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Presentation │  │   Domain     │  │     Data     │          │
│  │    Layer     │──│    Layer     │──│    Layer     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS/WSS
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Amazon API Gateway                            │
│                  (Rate Limiting, Throttling)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                Application Load Balancer (ALB)                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Auth       │    │   Booking    │    │   Payment    │
│  Service     │    │   Service    │    │   Service    │
│ (Node.js)    │    │  (Node.js)   │    │  (Node.js)   │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                    │
       └───────────────────┼────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  PostgreSQL  │    │    Redis     │    │   Amazon     │
│   Database   │    │    Cache     │    │      S3      │
└──────────────┘    └──────────────┘    └──────────────┘

        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Vehicle    │    │     GPS      │    │  AI Pricing  │
│   Service    │    │   Service    │    │   Service    │
│  (Node.js)   │    │  (Node.js)   │    │  (Node.js)   │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                    │
       │                   ▼                    ▼
       │            ┌──────────────┐    ┌──────────────┐
       │            │   Amazon     │    │   Amazon     │
       │            │  Timestream  │    │   Bedrock    │
       │            └──────────────┘    └──────────────┘
       │
       ▼
┌──────────────┐
│   Amazon     │
│ OpenSearch   │
└──────────────┘
```


## Android Application Architecture

### Clean Architecture Layers

#### 1. Presentation Layer (UI)
```kotlin
// Jetpack Compose UI + ViewModels
app/
├── ui/
│   ├── auth/
│   │   ├── LoginScreen.kt
│   │   ├── OtpVerificationScreen.kt
│   │   └── LoginViewModel.kt
│   ├── home/
│   │   ├── HomeScreen.kt
│   │   ├── VehicleListScreen.kt
│   │   └── HomeViewModel.kt
│   ├── booking/
│   │   ├── BookingScreen.kt
│   │   ├── BookingDetailsScreen.kt
│   │   └── BookingViewModel.kt
│   ├── payment/
│   │   ├── PaymentScreen.kt
│   │   └── PaymentViewModel.kt
│   ├── tracking/
│   │   ├── TrackingScreen.kt
│   │   └── TrackingViewModel.kt
│   └── profile/
│       ├── ProfileScreen.kt
│       └── ProfileViewModel.kt
```

#### 2. Domain Layer (Business Logic)
```kotlin
domain/
├── model/
│   ├── User.kt
│   ├── Vehicle.kt
│   ├── Booking.kt
│   └── Payment.kt
├── usecase/
│   ├── auth/
│   │   ├── SendOtpUseCase.kt
│   │   ├── VerifyOtpUseCase.kt
│   │   └── LogoutUseCase.kt
│   ├── booking/
│   │   ├── CreateBookingUseCase.kt
│   │   ├── GetBookingsUseCase.kt
│   │   └── CancelBookingUseCase.kt
│   ├── vehicle/
│   │   ├── GetVehiclesUseCase.kt
│   │   ├── SearchVehiclesUseCase.kt
│   │   └── GetVehicleDetailsUseCase.kt
│   └── payment/
│       ├── InitiatePaymentUseCase.kt
│       └── VerifyPaymentUseCase.kt
└── repository/
    ├── AuthRepository.kt
    ├── VehicleRepository.kt
    ├── BookingRepository.kt
    └── PaymentRepository.kt
```

#### 3. Data Layer
```kotlin
data/
├── remote/
│   ├── api/
│   │   ├── AuthApi.kt
│   │   ├── VehicleApi.kt
│   │   ├── BookingApi.kt
│   │   └── PaymentApi.kt
│   ├── dto/
│   │   ├── LoginRequest.kt
│   │   ├── VehicleResponse.kt
│   │   └── BookingResponse.kt
│   └── websocket/
│       └── TrackingWebSocket.kt
├── local/
│   ├── database/
│   │   ├── RentifyDatabase.kt
│   │   ├── dao/
│   │   │   ├── UserDao.kt
│   │   │   ├── VehicleDao.kt
│   │   │   └── BookingDao.kt
│   │   └── entity/
│   │       ├── UserEntity.kt
│   │       ├── VehicleEntity.kt
│   │       └── BookingEntity.kt
│   └── preferences/
│       └── UserPreferences.kt
└── repository/
    ├── AuthRepositoryImpl.kt
    ├── VehicleRepositoryImpl.kt
    ├── BookingRepositoryImpl.kt
    └── PaymentRepositoryImpl.kt
```

### Key Android Components

#### Dependency Injection (Hilt)
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(AuthInterceptor())
            .addInterceptor(HttpLoggingInterceptor())
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(okHttpClient: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BuildConfig.API_BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }
}
```

#### State Management with Flow
```kotlin
class BookingViewModel @Inject constructor(
    private val createBookingUseCase: CreateBookingUseCase,
    private val getBookingsUseCase: GetBookingsUseCase
) : ViewModel() {

    private val _bookingState = MutableStateFlow<BookingState>(BookingState.Idle)
    val bookingState: StateFlow<BookingState> = _bookingState.asStateFlow()

    fun createBooking(bookingRequest: BookingRequest) {
        viewModelScope.launch {
            _bookingState.value = BookingState.Loading
            createBookingUseCase(bookingRequest)
                .catch { e -> _bookingState.value = BookingState.Error(e.message) }
                .collect { result ->
                    _bookingState.value = BookingState.Success(result)
                }
        }
    }
}
```


## Backend Architecture (Node.js)

### Microservices Structure

#### 1. Auth Service
```typescript
// src/services/auth/
auth-service/
├── src/
│   ├── controllers/
│   │   ├── authController.ts
│   │   └── otpController.ts
│   ├── services/
│   │   ├── authService.ts
│   │   ├── otpService.ts
│   │   └── tokenService.ts
│   ├── models/
│   │   ├── User.ts
│   │   └── OtpSession.ts
│   ├── middleware/
│   │   ├── authMiddleware.ts
│   │   └── rateLimiter.ts
│   ├── routes/
│   │   └── authRoutes.ts
│   ├── utils/
│   │   ├── smsProvider.ts
│   │   └── validators.ts
│   └── app.ts
├── prisma/
│   └── schema.prisma
├── Dockerfile
└── package.json
```

#### 2. Vehicle Service
```typescript
// src/services/vehicle/
vehicle-service/
├── src/
│   ├── controllers/
│   │   └── vehicleController.ts
│   ├── services/
│   │   ├── vehicleService.ts
│   │   └── searchService.ts
│   ├── models/
│   │   └── Vehicle.ts
│   ├── routes/
│   │   └── vehicleRoutes.ts
│   └── app.ts
├── Dockerfile
└── package.json
```

#### 3. Booking Service
```typescript
// src/services/booking/
booking-service/
├── src/
│   ├── controllers/
│   │   └── bookingController.ts
│   ├── services/
│   │   ├── bookingService.ts
│   │   ├── availabilityService.ts
│   │   └── notificationService.ts
│   ├── models/
│   │   └── Booking.ts
│   ├── routes/
│   │   └── bookingRoutes.ts
│   ├── jobs/
│   │   └── bookingReminderJob.ts
│   └── app.ts
├── Dockerfile
└── package.json
```

#### 4. Payment Service
```typescript
// src/services/payment/
payment-service/
├── src/
│   ├── controllers/
│   │   └── paymentController.ts
│   ├── services/
│   │   ├── paymentService.ts
│   │   ├── razorpayService.ts
│   │   └── refundService.ts
│   ├── models/
│   │   ├── Payment.ts
│   │   └── Transaction.ts
│   ├── routes/
│   │   └── paymentRoutes.ts
│   └── app.ts
├── Dockerfile
└── package.json
```

#### 5. GPS Tracking Service
```typescript
// src/services/gps/
gps-service/
├── src/
│   ├── controllers/
│   │   └── trackingController.ts
│   ├── services/
│   │   ├── trackingService.ts
│   │   ├── geofenceService.ts
│   │   └── timestreamService.ts
│   ├── websocket/
│   │   └── trackingSocket.ts
│   ├── models/
│   │   └── Location.ts
│   └── app.ts
├── Dockerfile
└── package.json
```

#### 6. AI Pricing Service
```typescript
// src/services/ai-pricing/
ai-pricing-service/
├── src/
│   ├── controllers/
│   │   └── pricingController.ts
│   ├── services/
│   │   ├── pricingService.ts
│   │   ├── bedrockService.ts
│   │   ├── demandForecastService.ts
│   │   └── featureEngineering.ts
│   ├── models/
│   │   ├── PricingModel.ts
│   │   └── PricingHistory.ts
│   ├── routes/
│   │   └── pricingRoutes.ts
│   ├── jobs/
│   │   └── priceOptimizationJob.ts
│   └── app.ts
├── Dockerfile
└── package.json
```

### Core Backend Implementation

#### Authentication Flow
```typescript
// authService.ts
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";
import jwt from "jsonwebtoken";
import { PrismaClient } from "@prisma/client";

export class AuthService {
  private prisma = new PrismaClient();
  private snsClient = new SNSClient({ region: process.env.AWS_REGION });

  async sendOtp(phoneNumber: string): Promise<{ sessionId: string }> {
    const otp = this.generateOtp();
    const sessionId = this.generateSessionId();
    const expiresAt = new Date(Date.now() + 5 * 60 * 1000); // 5 minutes

    await this.prisma.otpSession.create({
      data: { sessionId, phoneNumber, otp, expiresAt }
    });

    await this.sendSms(phoneNumber, `Your Rentify OTP is: ${otp}`);

    return { sessionId };
  }

  async verifyOtp(sessionId: string, otp: string): Promise<{ token: string }> {
    const session = await this.prisma.otpSession.findUnique({
      where: { sessionId }
    });

    if (!session || session.otp !== otp || session.expiresAt < new Date()) {
      throw new Error("Invalid or expired OTP");
    }

    let user = await this.prisma.user.findUnique({
      where: { phoneNumber: session.phoneNumber }
    });

    if (!user) {
      user = await this.prisma.user.create({
        data: { phoneNumber: session.phoneNumber }
      });
    }

    const token = jwt.sign(
      { userId: user.id, phoneNumber: user.phoneNumber },
      process.env.JWT_SECRET!,
      { expiresIn: "30d" }
    );

    await this.prisma.otpSession.delete({ where: { sessionId } });

    return { token };
  }

  private generateOtp(): string {
    return Math.floor(100000 + Math.random() * 900000).toString();
  }

  private generateSessionId(): string {
    return require("crypto").randomBytes(32).toString("hex");
  }

  private async sendSms(phoneNumber: string, message: string): Promise<void> {
    const command = new PublishCommand({
      PhoneNumber: phoneNumber,
      Message: message
    });
    await this.snsClient.send(command);
  }
}
```


#### Booking Service Implementation
```typescript
// bookingService.ts
import { PrismaClient } from "@prisma/client";
import { SQSClient, SendMessageCommand } from "@aws-sdk/client-sqs";

export class BookingService {
  private prisma = new PrismaClient();
  private sqsClient = new SQSClient({ region: process.env.AWS_REGION });

  async createBooking(bookingData: CreateBookingDto): Promise<Booking> {
    const { vehicleId, userId, startDate, endDate, pickupLocation, dropoffLocation } = bookingData;

    // Check vehicle availability
    const isAvailable = await this.checkAvailability(vehicleId, startDate, endDate);
    if (!isAvailable) {
      throw new Error("Vehicle not available for selected dates");
    }

    // Get AI-optimized pricing
    const pricing = await this.getPricing(vehicleId, startDate, endDate);

    // Create booking
    const booking = await this.prisma.booking.create({
      data: {
        vehicleId,
        userId,
        startDate,
        endDate,
        pickupLocation,
        dropoffLocation,
        basePrice: pricing.basePrice,
        totalPrice: pricing.totalPrice,
        status: "PENDING"
      },
      include: { vehicle: true, user: true }
    });

    // Send notification to queue
    await this.sendNotification(booking);

    return booking;
  }

  private async checkAvailability(
    vehicleId: string,
    startDate: Date,
    endDate: Date
  ): Promise<boolean> {
    const conflictingBookings = await this.prisma.booking.count({
      where: {
        vehicleId,
        status: { in: ["CONFIRMED", "ACTIVE"] },
        OR: [
          { startDate: { lte: endDate }, endDate: { gte: startDate } }
        ]
      }
    });

    return conflictingBookings === 0;
  }

  private async getPricing(
    vehicleId: string,
    startDate: Date,
    endDate: Date
  ): Promise<PricingResult> {
    const response = await fetch(`${process.env.AI_PRICING_SERVICE_URL}/calculate`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ vehicleId, startDate, endDate })
    });

    return response.json();
  }

  private async sendNotification(booking: Booking): Promise<void> {
    const command = new SendMessageCommand({
      QueueUrl: process.env.NOTIFICATION_QUEUE_URL,
      MessageBody: JSON.stringify({
        type: "BOOKING_CREATED",
        bookingId: booking.id,
        userId: booking.userId
      })
    });

    await this.sqsClient.send(command);
  }
}
```


## AI Pricing Optimization with Amazon Bedrock

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Pricing Service                        │
│                                                              │
│  ┌────────────────┐      ┌────────────────┐                │
│  │   Historical   │      │   Real-time    │                │
│  │   Data Store   │──────│   Features     │                │
│  │  (PostgreSQL)  │      │   (Redis)      │                │
│  └────────────────┘      └────────────────┘                │
│           │                       │                          │
│           └───────────┬───────────┘                          │
│                       ▼                                      │
│           ┌────────────────────┐                            │
│           │  Feature Engineer  │                            │
│           │     Service        │                            │
│           └────────────────────┘                            │
│                       │                                      │
│                       ▼                                      │
│           ┌────────────────────┐                            │
│           │   Amazon Bedrock   │                            │
│           │   Claude 3 Model   │                            │
│           └────────────────────┘                            │
│                       │                                      │
│                       ▼                                      │
│           ┌────────────────────┐                            │
│           │  Price Optimizer   │                            │
│           │   & Validator      │                            │
│           └────────────────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

### Bedrock Integration

```typescript
// bedrockService.ts
import {
  BedrockRuntimeClient,
  InvokeModelCommand
} from "@aws-sdk/client-bedrock-runtime";

export class BedrockService {
  private client: BedrockRuntimeClient;
  private modelId = "anthropic.claude-3-sonnet-20240229-v1:0";

  constructor() {
    this.client = new BedrockRuntimeClient({
      region: process.env.AWS_REGION || "us-east-1"
    });
  }

  async optimizePrice(features: PricingFeatures): Promise<PricingRecommendation> {
    const prompt = this.buildPricingPrompt(features);

    const payload = {
      anthropic_version: "bedrock-2023-05-31",
      max_tokens: 1000,
      messages: [
        {
          role: "user",
          content: prompt
        }
      ]
    };

    const command = new InvokeModelCommand({
      modelId: this.modelId,
      contentType: "application/json",
      accept: "application/json",
      body: JSON.stringify(payload)
    });

    const response = await this.client.send(command);
    const responseBody = JSON.parse(new TextDecoder().decode(response.body));

    return this.parseBedrockResponse(responseBody);
  }

  private buildPricingPrompt(features: PricingFeatures): string {
    return `You are an AI pricing optimization expert for a vehicle rental platform.

Context:
- Vehicle Type: ${features.vehicleType}
- Base Daily Rate: $${features.baseDailyRate}
- Rental Duration: ${features.rentalDuration} days
- Season: ${features.season}
- Day of Week: ${features.dayOfWeek}
- Location: ${features.location}
- Current Demand: ${features.demandLevel} (scale 1-10)
- Historical Utilization: ${features.utilizationRate}%
- Competitor Average Price: $${features.competitorAvgPrice}
- Local Events: ${features.localEvents.join(", ") || "None"}
- Weather Forecast: ${features.weatherForecast}
- Customer Segment: ${features.customerSegment}
- Booking Lead Time: ${features.bookingLeadTime} days

Historical Performance:
- Average Revenue per Day: $${features.avgRevenuePerDay}
- Booking Conversion Rate: ${features.conversionRate}%
- Cancellation Rate: ${features.cancellationRate}%

Task:
Analyze these factors and recommend an optimized daily rental price that:
1. Maximizes revenue while maintaining competitive positioning
2. Considers demand elasticity and customer willingness to pay
3. Accounts for seasonal and event-based variations
4. Balances utilization rate with profitability

Provide your response in JSON format:
{
  "recommendedDailyPrice": <number>,
  "confidence": <number 0-1>,
  "reasoning": "<brief explanation>",
  "priceAdjustmentFactor": <number>,
  "demandForecast": "<low|medium|high>",
  "recommendations": ["<actionable insight 1>", "<insight 2>"]
}`;
  }

  private parseBedrockResponse(response: any): PricingRecommendation {
    const content = response.content[0].text;
    const jsonMatch = content.match(/\{[\s\S]*\}/);

    if (!jsonMatch) {
      throw new Error("Failed to parse Bedrock response");
    }

    return JSON.parse(jsonMatch[0]);
  }
}
```

### Feature Engineering Service

```typescript
// featureEngineering.ts
import { PrismaClient } from "@prisma/client";
import { RedisClientType } from "redis";

export class FeatureEngineeringService {
  constructor(
    private prisma: PrismaClient,
    private redis: RedisClientType
  ) {}

  async extractFeatures(
    vehicleId: string,
    startDate: Date,
    endDate: Date
  ): Promise<PricingFeatures> {
    const [
      vehicle,
      historicalData,
      demandMetrics,
      competitorPrices,
      localEvents,
      weatherData
    ] = await Promise.all([
      this.getVehicleData(vehicleId),
      this.getHistoricalData(vehicleId),
      this.getDemandMetrics(vehicleId, startDate),
      this.getCompetitorPrices(vehicle.type, vehicle.location),
      this.getLocalEvents(vehicle.location, startDate, endDate),
      this.getWeatherForecast(vehicle.location, startDate)
    ]);

    const rentalDuration = this.calculateDuration(startDate, endDate);
    const season = this.getSeason(startDate);
    const dayOfWeek = startDate.toLocaleDateString("en-US", { weekday: "long" });

    return {
      vehicleType: vehicle.type,
      baseDailyRate: vehicle.baseDailyRate,
      rentalDuration,
      season,
      dayOfWeek,
      location: vehicle.location,
      demandLevel: demandMetrics.level,
      utilizationRate: historicalData.utilizationRate,
      competitorAvgPrice: competitorPrices.average,
      localEvents: localEvents.map(e => e.name),
      weatherForecast: weatherData.condition,
      customerSegment: "standard", // Can be enhanced with user profiling
      bookingLeadTime: this.calculateLeadTime(startDate),
      avgRevenuePerDay: historicalData.avgRevenuePerDay,
      conversionRate: historicalData.conversionRate,
      cancellationRate: historicalData.cancellationRate
    };
  }

  private async getDemandMetrics(
    vehicleId: string,
    date: Date
  ): Promise<DemandMetrics> {
    const cacheKey = `demand:${vehicleId}:${date.toISOString().split("T")[0]}`;
    const cached = await this.redis.get(cacheKey);

    if (cached) {
      return JSON.parse(cached);
    }

    // Calculate demand based on search queries, bookings, and views
    const recentSearches = await this.prisma.searchLog.count({
      where: {
        vehicleId,
        createdAt: { gte: new Date(Date.now() - 24 * 60 * 60 * 1000) }
      }
    });

    const recentBookings = await this.prisma.booking.count({
      where: {
        vehicleId,
        createdAt: { gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000) }
      }
    });

    const demandLevel = Math.min(10, Math.floor((recentSearches * 0.1 + recentBookings * 2)));

    const metrics = { level: demandLevel, trend: "stable" };

    await this.redis.setEx(cacheKey, 3600, JSON.stringify(metrics));

    return metrics;
  }

  private calculateDuration(startDate: Date, endDate: Date): number {
    return Math.ceil((endDate.getTime() - startDate.getTime()) / (1000 * 60 * 60 * 24));
  }

  private getSeason(date: Date): string {
    const month = date.getMonth();
    if (month >= 2 && month <= 4) return "spring";
    if (month >= 5 && month <= 7) return "summer";
    if (month >= 8 && month <= 10) return "fall";
    return "winter";
  }

  private calculateLeadTime(startDate: Date): number {
    return Math.ceil((startDate.getTime() - Date.now()) / (1000 * 60 * 60 * 24));
  }
}
```


### Pricing Service Implementation

```typescript
// pricingService.ts
export class PricingService {
  constructor(
    private bedrockService: BedrockService,
    private featureService: FeatureEngineeringService,
    private prisma: PrismaClient
  ) {}

  async calculateOptimizedPrice(
    vehicleId: string,
    startDate: Date,
    endDate: Date
  ): Promise<PricingResult> {
    // Extract features
    const features = await this.featureService.extractFeatures(
      vehicleId,
      startDate,
      endDate
    );

    // Get AI recommendation
    const recommendation = await this.bedrockService.optimizePrice(features);

    // Apply business rules and constraints
    const finalPrice = this.applyBusinessRules(
      recommendation.recommendedDailyPrice,
      features
    );

    // Calculate total price with additional charges
    const totalPrice = this.calculateTotalPrice(
      finalPrice,
      features.rentalDuration
    );

    // Store pricing decision for analytics
    await this.storePricingDecision({
      vehicleId,
      startDate,
      endDate,
      features,
      aiRecommendation: recommendation,
      finalPrice,
      totalPrice
    });

    return {
      basePrice: finalPrice,
      totalPrice,
      breakdown: {
        dailyRate: finalPrice,
        numberOfDays: features.rentalDuration,
        securityDeposit: 500,
        insurance: 15 * features.rentalDuration,
        taxes: totalPrice * 0.18,
        serviceFee: 50
      },
      aiInsights: {
        confidence: recommendation.confidence,
        demandForecast: recommendation.demandForecast,
        recommendations: recommendation.recommendations
      }
    };
  }

  private applyBusinessRules(
    aiPrice: number,
    features: PricingFeatures
  ): number {
    let finalPrice = aiPrice;

    // Minimum price constraint
    const minPrice = features.baseDailyRate * 0.7;
    const maxPrice = features.baseDailyRate * 2.5;

    finalPrice = Math.max(minPrice, Math.min(maxPrice, finalPrice));

    // Long-term rental discount
    if (features.rentalDuration >= 7) {
      finalPrice *= 0.9; // 10% discount
    } else if (features.rentalDuration >= 30) {
      finalPrice *= 0.8; // 20% discount
    }

    // Round to nearest 10
    finalPrice = Math.round(finalPrice / 10) * 10;

    return finalPrice;
  }

  private calculateTotalPrice(dailyRate: number, duration: number): number {
    const baseAmount = dailyRate * duration;
    const securityDeposit = 500;
    const insurance = 15 * duration;
    const serviceFee = 50;
    const subtotal = baseAmount + insurance + serviceFee;
    const taxes = subtotal * 0.18; // 18% GST

    return Math.round(subtotal + taxes + securityDeposit);
  }

  private async storePricingDecision(data: PricingDecisionData): Promise<void> {
    await this.prisma.pricingHistory.create({
      data: {
        vehicleId: data.vehicleId,
        startDate: data.startDate,
        endDate: data.endDate,
        features: data.features,
        aiRecommendedPrice: data.aiRecommendation.recommendedDailyPrice,
        finalPrice: data.finalPrice,
        confidence: data.aiRecommendation.confidence,
        reasoning: data.aiRecommendation.reasoning
      }
    });
  }
}
```


## GPS Tracking System

### Real-Time Tracking Architecture

```typescript
// trackingService.ts
import { TimestreamWriteClient, WriteRecordsCommand } from "@aws-sdk/client-timestream-write";
import { TimestreamQueryClient, QueryCommand } from "@aws-sdk/client-timestream-query";
import { Server as SocketServer } from "socket.io";

export class TrackingService {
  private timestreamWrite: TimestreamWriteClient;
  private timestreamQuery: TimestreamQueryClient;
  private io: SocketServer;

  constructor(io: SocketServer) {
    this.timestreamWrite = new TimestreamWriteClient({ region: process.env.AWS_REGION });
    this.timestreamQuery = new TimestreamQueryClient({ region: process.env.AWS_REGION });
    this.io = io;
  }

  async updateLocation(data: LocationUpdate): Promise<void> {
    const { bookingId, latitude, longitude, speed, heading, timestamp } = data;

    // Store in Timestream
    await this.storeLocationData(data);

    // Check geofence violations
    const violations = await this.checkGeofence(bookingId, latitude, longitude);

    // Emit to connected clients
    this.io.to(`booking:${bookingId}`).emit("location-update", {
      latitude,
      longitude,
      speed,
      heading,
      timestamp,
      violations
    });

    // Alert if speed limit exceeded
    if (speed > 120) {
      await this.sendSpeedAlert(bookingId, speed);
    }
  }

  private async storeLocationData(data: LocationUpdate): Promise<void> {
    const records = [
      {
        MeasureName: "location",
        MeasureValueType: "MULTI",
        MeasureValues: [
          { Name: "latitude", Value: data.latitude.toString(), Type: "DOUBLE" },
          { Name: "longitude", Value: data.longitude.toString(), Type: "DOUBLE" },
          { Name: "speed", Value: data.speed.toString(), Type: "DOUBLE" },
          { Name: "heading", Value: data.heading.toString(), Type: "DOUBLE" }
        ],
        Time: data.timestamp.toString(),
        TimeUnit: "MILLISECONDS",
        Dimensions: [
          { Name: "bookingId", Value: data.bookingId }
        ]
      }
    ];

    const command = new WriteRecordsCommand({
      DatabaseName: process.env.TIMESTREAM_DATABASE,
      TableName: "vehicle_locations",
      Records: records
    });

    await this.timestreamWrite.send(command);
  }

  async getLocationHistory(
    bookingId: string,
    startTime: Date,
    endTime: Date
  ): Promise<LocationPoint[]> {
    const query = `
      SELECT time, latitude, longitude, speed, heading
      FROM "${process.env.TIMESTREAM_DATABASE}"."vehicle_locations"
      WHERE bookingId = '${bookingId}'
        AND time BETWEEN from_milliseconds(${startTime.getTime()})
        AND from_milliseconds(${endTime.getTime()})
      ORDER BY time ASC
    `;

    const command = new QueryCommand({ QueryString: query });
    const response = await this.timestreamQuery.send(command);

    return this.parseTimestreamResults(response);
  }

  private async checkGeofence(
    bookingId: string,
    latitude: number,
    longitude: number
  ): Promise<GeofenceViolation[]> {
    const booking = await this.prisma.booking.findUnique({
      where: { id: bookingId },
      include: { vehicle: { include: { geofences: true } } }
    });

    const violations: GeofenceViolation[] = [];

    for (const geofence of booking.vehicle.geofences) {
      const isInside = this.isPointInPolygon(
        { latitude, longitude },
        geofence.coordinates
      );

      if (!isInside && geofence.type === "ALLOWED") {
        violations.push({
          type: "OUTSIDE_ALLOWED_AREA",
          geofenceId: geofence.id,
          timestamp: new Date()
        });
      }
    }

    return violations;
  }

  private isPointInPolygon(point: Point, polygon: Point[]): boolean {
    let inside = false;
    for (let i = 0, j = polygon.length - 1; i < polygon.length; j = i++) {
      const xi = polygon[i].latitude, yi = polygon[i].longitude;
      const xj = polygon[j].latitude, yj = polygon[j].longitude;

      const intersect = ((yi > point.longitude) !== (yj > point.longitude))
        && (point.latitude < (xj - xi) * (point.longitude - yi) / (yj - yi) + xi);

      if (intersect) inside = !inside;
    }
    return inside;
  }
}
```

### WebSocket Implementation

```typescript
// trackingSocket.ts
import { Server } from "socket.io";
import { verifyToken } from "../middleware/authMiddleware";

export function setupTrackingSocket(io: Server) {
  io.use(async (socket, next) => {
    const token = socket.handshake.auth.token;
    try {
      const decoded = await verifyToken(token);
      socket.data.userId = decoded.userId;
      next();
    } catch (error) {
      next(new Error("Authentication failed"));
    }
  });

  io.on("connection", (socket) => {
    console.log(`Client connected: ${socket.id}`);

    socket.on("join-tracking", async (bookingId: string) => {
      // Verify user has access to this booking
      const hasAccess = await verifyBookingAccess(socket.data.userId, bookingId);

      if (hasAccess) {
        socket.join(`booking:${bookingId}`);
        console.log(`User ${socket.data.userId} joined tracking for booking ${bookingId}`);
      }
    });

    socket.on("update-location", async (data: LocationUpdate) => {
      await trackingService.updateLocation(data);
    });

    socket.on("leave-tracking", (bookingId: string) => {
      socket.leave(`booking:${bookingId}`);
    });

    socket.on("disconnect", () => {
      console.log(`Client disconnected: ${socket.id}`);
    });
  });
}
```


## Payment Integration

### Payment Service Architecture

```typescript
// paymentService.ts
import Razorpay from "razorpay";
import crypto from "crypto";

export class PaymentService {
  private razorpay: Razorpay;

  constructor() {
    this.razorpay = new Razorpay({
      key_id: process.env.RAZORPAY_KEY_ID!,
      key_secret: process.env.RAZORPAY_KEY_SECRET!
    });
  }

  async initiatePayment(bookingId: string): Promise<PaymentOrder> {
    const booking = await this.prisma.booking.findUnique({
      where: { id: bookingId },
      include: { user: true, vehicle: true }
    });

    if (!booking) {
      throw new Error("Booking not found");
    }

    // Create Razorpay order
    const order = await this.razorpay.orders.create({
      amount: booking.totalPrice * 100, // Amount in paise
      currency: "INR",
      receipt: `booking_${bookingId}`,
      notes: {
        bookingId: booking.id,
        userId: booking.userId,
        vehicleId: booking.vehicleId
      }
    });

    // Store payment record
    const payment = await this.prisma.payment.create({
      data: {
        bookingId: booking.id,
        orderId: order.id,
        amount: booking.totalPrice,
        currency: "INR",
        status: "PENDING"
      }
    });

    return {
      orderId: order.id,
      amount: booking.totalPrice,
      currency: "INR",
      keyId: process.env.RAZORPAY_KEY_ID!
    };
  }

  async verifyPayment(
    orderId: string,
    paymentId: string,
    signature: string
  ): Promise<PaymentVerification> {
    // Verify signature
    const generatedSignature = crypto
      .createHmac("sha256", process.env.RAZORPAY_KEY_SECRET!)
      .update(`${orderId}|${paymentId}`)
      .digest("hex");

    if (generatedSignature !== signature) {
      throw new Error("Invalid payment signature");
    }

    // Update payment status
    const payment = await this.prisma.payment.update({
      where: { orderId },
      data: {
        paymentId,
        signature,
        status: "SUCCESS",
        paidAt: new Date()
      },
      include: { booking: true }
    });

    // Update booking status
    await this.prisma.booking.update({
      where: { id: payment.bookingId },
      data: { status: "CONFIRMED", paymentStatus: "PAID" }
    });

    // Send confirmation notification
    await this.sendPaymentConfirmation(payment);

    return {
      success: true,
      paymentId,
      bookingId: payment.bookingId
    };
  }

  async processRefund(bookingId: string, reason: string): Promise<Refund> {
    const payment = await this.prisma.payment.findFirst({
      where: { bookingId, status: "SUCCESS" },
      include: { booking: true }
    });

    if (!payment) {
      throw new Error("No successful payment found for this booking");
    }

    // Calculate refund amount based on cancellation policy
    const refundAmount = this.calculateRefundAmount(payment.booking);

    // Process refund via Razorpay
    const refund = await this.razorpay.payments.refund(payment.paymentId, {
      amount: refundAmount * 100, // Amount in paise
      notes: { reason }
    });

    // Store refund record
    await this.prisma.refund.create({
      data: {
        paymentId: payment.id,
        refundId: refund.id,
        amount: refundAmount,
        reason,
        status: "PROCESSED"
      }
    });

    return {
      refundId: refund.id,
      amount: refundAmount,
      status: "PROCESSED"
    };
  }

  private calculateRefundAmount(booking: Booking): number {
    const now = new Date();
    const startDate = new Date(booking.startDate);
    const hoursUntilStart = (startDate.getTime() - now.getTime()) / (1000 * 60 * 60);

    // Refund policy
    if (hoursUntilStart > 48) {
      return booking.totalPrice * 0.9; // 90% refund
    } else if (hoursUntilStart > 24) {
      return booking.totalPrice * 0.5; // 50% refund
    } else {
      return 0; // No refund
    }
  }

  private async sendPaymentConfirmation(payment: Payment): Promise<void> {
    // Send via SQS to notification service
    const sqsClient = new SQSClient({ region: process.env.AWS_REGION });
    await sqsClient.send(new SendMessageCommand({
      QueueUrl: process.env.NOTIFICATION_QUEUE_URL,
      MessageBody: JSON.stringify({
        type: "PAYMENT_SUCCESS",
        paymentId: payment.id,
        bookingId: payment.bookingId
      })
    }));
  }
}
```


## Database Schema (Prisma)

```prisma
// schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id            String    @id @default(uuid())
  phoneNumber   String    @unique
  email         String?
  name          String?
  profilePhoto  String?
  driverLicense String?
  licenseVerified Boolean @default(false)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  bookings      Booking[]
  reviews       Review[]
  notifications Notification[]
}

model Vehicle {
  id              String   @id @default(uuid())
  make            String
  model           String
  year            Int
  type            VehicleType
  category        String
  registrationNo  String   @unique
  baseDailyRate   Float
  location        String
  latitude        Float
  longitude       Float
  features        Json
  images          String[]
  status          VehicleStatus @default(AVAILABLE)
  fuelType        String
  transmission    String
  seatingCapacity Int
  mileage         Float
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  bookings        Booking[]
  reviews         Review[]
  geofences       Geofence[]
  pricingHistory  PricingHistory[]
}

model Booking {
  id              String        @id @default(uuid())
  userId          String
  vehicleId       String
  startDate       DateTime
  endDate         DateTime
  pickupLocation  String
  dropoffLocation String
  basePrice       Float
  totalPrice      Float
  status          BookingStatus @default(PENDING)
  paymentStatus   PaymentStatus @default(PENDING)
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt

  user            User          @relation(fields: [userId], references: [id])
  vehicle         Vehicle       @relation(fields: [vehicleId], references: [id])
  payment         Payment?
  review          Review?

  @@index([userId])
  @@index([vehicleId])
  @@index([startDate, endDate])
}

model Payment {
  id          String        @id @default(uuid())
  bookingId   String        @unique
  orderId     String        @unique
  paymentId   String?
  signature   String?
  amount      Float
  currency    String
  status      PaymentStatus @default(PENDING)
  paidAt      DateTime?
  createdAt   DateTime      @default(now())

  booking     Booking       @relation(fields: [bookingId], references: [id])
  refund      Refund?
}

model Refund {
  id          String   @id @default(uuid())
  paymentId   String   @unique
  refundId    String   @unique
  amount      Float
  reason      String
  status      String
  processedAt DateTime @default(now())

  payment     Payment  @relation(fields: [paymentId], references: [id])
}

model OtpSession {
  id          String   @id @default(uuid())
  sessionId   String   @unique
  phoneNumber String
  otp         String
  expiresAt   DateTime
  createdAt   DateTime @default(now())

  @@index([phoneNumber])
}

model Review {
  id        String   @id @default(uuid())
  userId    String
  vehicleId String
  bookingId String   @unique
  rating    Int
  comment   String?
  createdAt DateTime @default(now())

  user      User     @relation(fields: [userId], references: [id])
  vehicle   Vehicle  @relation(fields: [vehicleId], references: [id])
  booking   Booking  @relation(fields: [bookingId], references: [id])

  @@index([vehicleId])
}

model Geofence {
  id          String   @id @default(uuid())
  vehicleId   String
  name        String
  type        GeofenceType
  coordinates Json
  createdAt   DateTime @default(now())

  vehicle     Vehicle  @relation(fields: [vehicleId], references: [id])
}

model PricingHistory {
  id                  String   @id @default(uuid())
  vehicleId           String
  startDate           DateTime
  endDate             DateTime
  features            Json
  aiRecommendedPrice  Float
  finalPrice          Float
  confidence          Float
  reasoning           String
  createdAt           DateTime @default(now())

  vehicle             Vehicle  @relation(fields: [vehicleId], references: [id])

  @@index([vehicleId, createdAt])
}

model Notification {
  id        String   @id @default(uuid())
  userId    String
  type      String
  title     String
  message   String
  data      Json?
  read      Boolean  @default(false)
  createdAt DateTime @default(now())

  user      User     @relation(fields: [userId], references: [id])

  @@index([userId, read])
}

enum VehicleType {
  CAR
  BIKE
  SCOOTER
  SUV
  LUXURY
}

enum VehicleStatus {
  AVAILABLE
  RENTED
  MAINTENANCE
  UNAVAILABLE
}

enum BookingStatus {
  PENDING
  CONFIRMED
  ACTIVE
  COMPLETED
  CANCELLED
}

enum PaymentStatus {
  PENDING
  SUCCESS
  FAILED
  REFUNDED
}

enum GeofenceType {
  ALLOWED
  RESTRICTED
}
```


## API Endpoints

### Authentication API

```
POST   /api/v1/auth/send-otp
POST   /api/v1/auth/verify-otp
POST   /api/v1/auth/refresh-token
POST   /api/v1/auth/logout
```

### User API

```
GET    /api/v1/users/profile
PUT    /api/v1/users/profile
POST   /api/v1/users/upload-document
GET    /api/v1/users/bookings
GET    /api/v1/users/notifications
PUT    /api/v1/users/notifications/:id/read
```

### Vehicle API

```
GET    /api/v1/vehicles
GET    /api/v1/vehicles/:id
GET    /api/v1/vehicles/search
GET    /api/v1/vehicles/:id/availability
GET    /api/v1/vehicles/:id/reviews
POST   /api/v1/vehicles/:id/reviews
```

### Booking API

```
POST   /api/v1/bookings
GET    /api/v1/bookings/:id
PUT    /api/v1/bookings/:id
DELETE /api/v1/bookings/:id
GET    /api/v1/bookings/:id/status
POST   /api/v1/bookings/:id/extend
```

### Payment API

```
POST   /api/v1/payments/initiate
POST   /api/v1/payments/verify
POST   /api/v1/payments/refund
GET    /api/v1/payments/:id
GET    /api/v1/payments/:id/receipt
```

### GPS Tracking API

```
GET    /api/v1/tracking/:bookingId/current
GET    /api/v1/tracking/:bookingId/history
POST   /api/v1/tracking/:bookingId/location
GET    /api/v1/tracking/:bookingId/route
```

### AI Pricing API

```
POST   /api/v1/pricing/calculate
GET    /api/v1/pricing/insights/:vehicleId
POST   /api/v1/pricing/optimize
```

## Security Implementation

### JWT Authentication Middleware

```typescript
// authMiddleware.ts
import jwt from "jsonwebtoken";
import { Request, Response, NextFunction } from "express";

export interface AuthRequest extends Request {
  user?: {
    userId: string;
    phoneNumber: string;
  };
}

export async function authenticateToken(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  const authHeader = req.headers["authorization"];
  const token = authHeader && authHeader.split(" ")[1];

  if (!token) {
    return res.status(401).json({ error: "Access token required" });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
    req.user = {
      userId: decoded.userId,
      phoneNumber: decoded.phoneNumber
    };
    next();
  } catch (error) {
    return res.status(403).json({ error: "Invalid or expired token" });
  }
}
```

### Rate Limiting

```typescript
// rateLimiter.ts
import rateLimit from "express-rate-limit";
import RedisStore from "rate-limit-redis";
import { createClient } from "redis";

const redisClient = createClient({
  url: process.env.REDIS_URL
});

export const otpRateLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: "rl:otp:"
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 3, // 3 requests per window
  message: "Too many OTP requests, please try again later"
});

export const apiRateLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: "rl:api:"
  }),
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute
  message: "Too many requests, please slow down"
});
```

### Input Validation

```typescript
// validators.ts
import Joi from "joi";

export const loginSchema = Joi.object({
  phoneNumber: Joi.string()
    .pattern(/^[6-9]\d{9}$/)
    .required()
    .messages({
      "string.pattern.base": "Invalid Indian phone number"
    })
});

export const bookingSchema = Joi.object({
  vehicleId: Joi.string().uuid().required(),
  startDate: Joi.date().iso().min("now").required(),
  endDate: Joi.date().iso().greater(Joi.ref("startDate")).required(),
  pickupLocation: Joi.string().required(),
  dropoffLocation: Joi.string().required()
});

export const validateRequest = (schema: Joi.ObjectSchema) => {
  return (req: Request, res: Response, next: NextFunction) => {
    const { error } = schema.validate(req.body);
    if (error) {
      return res.status(400).json({ error: error.details[0].message });
    }
    next();
  };
};
```


## Android App Implementation Details

### Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/rentify/
│   │   │   ├── RentifyApplication.kt
│   │   │   ├── di/
│   │   │   │   ├── AppModule.kt
│   │   │   │   ├── NetworkModule.kt
│   │   │   │   ├── DatabaseModule.kt
│   │   │   │   └── RepositoryModule.kt
│   │   │   ├── data/
│   │   │   │   ├── remote/
│   │   │   │   │   ├── api/
│   │   │   │   │   ├── dto/
│   │   │   │   │   └── interceptor/
│   │   │   │   ├── local/
│   │   │   │   │   ├── database/
│   │   │   │   │   ├── dao/
│   │   │   │   │   └── entity/
│   │   │   │   └── repository/
│   │   │   ├── domain/
│   │   │   │   ├── model/
│   │   │   │   ├── repository/
│   │   │   │   └── usecase/
│   │   │   ├── presentation/
│   │   │   │   ├── ui/
│   │   │   │   │   ├── auth/
│   │   │   │   │   ├── home/
│   │   │   │   │   ├── booking/
│   │   │   │   │   ├── payment/
│   │   │   │   │   ├── tracking/
│   │   │   │   │   └── profile/
│   │   │   │   ├── navigation/
│   │   │   │   └── theme/
│   │   │   └── util/
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   └── test/
└── build.gradle.kts
```

### Key Kotlin Components

#### Network Layer with Retrofit

```kotlin
// NetworkModule.kt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(
        authInterceptor: AuthInterceptor,
        loggingInterceptor: HttpLoggingInterceptor
    ): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(authInterceptor)
            .addInterceptor(loggingInterceptor)
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(okHttpClient: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BuildConfig.API_BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideAuthApi(retrofit: Retrofit): AuthApi {
        return retrofit.create(AuthApi::class.java)
    }

    @Provides
    @Singleton
    fun provideVehicleApi(retrofit: Retrofit): VehicleApi {
        return retrofit.create(VehicleApi::class.java)
    }

    @Provides
    @Singleton
    fun provideBookingApi(retrofit: Retrofit): BookingApi {
        return retrofit.create(BookingApi::class.java)
    }
}
```

#### Repository Pattern

```kotlin
// VehicleRepositoryImpl.kt
class VehicleRepositoryImpl @Inject constructor(
    private val vehicleApi: VehicleApi,
    private val vehicleDao: VehicleDao,
    private val networkMonitor: NetworkMonitor
) : VehicleRepository {

    override fun getVehicles(): Flow<Result<List<Vehicle>>> = flow {
        emit(Result.Loading)

        try {
            // Try to fetch from network
            if (networkMonitor.isConnected()) {
                val response = vehicleApi.getVehicles()
                if (response.isSuccessful) {
                    response.body()?.let { vehicles ->
                        // Cache in local database
                        vehicleDao.insertAll(vehicles.map { it.toEntity() })
                        emit(Result.Success(vehicles.map { it.toDomain() }))
                    }
                } else {
                    // Fallback to cache
                    emitCachedData()
                }
            } else {
                // No network, use cache
                emitCachedData()
            }
        } catch (e: Exception) {
            emit(Result.Error(e.message ?: "Unknown error"))
            emitCachedData()
        }
    }

    private suspend fun FlowCollector<Result<List<Vehicle>>>.emitCachedData() {
        val cachedVehicles = vehicleDao.getAllVehicles()
        if (cachedVehicles.isNotEmpty()) {
            emit(Result.Success(cachedVehicles.map { it.toDomain() }))
        }
    }

    override suspend fun searchVehicles(query: SearchQuery): Result<List<Vehicle>> {
        return try {
            val response = vehicleApi.searchVehicles(
                location = query.location,
                startDate = query.startDate,
                endDate = query.endDate,
                vehicleType = query.vehicleType
            )

            if (response.isSuccessful) {
                Result.Success(response.body()?.map { it.toDomain() } ?: emptyList())
            } else {
                Result.Error("Search failed")
            }
        } catch (e: Exception) {
            Result.Error(e.message ?: "Unknown error")
        }
    }
}
```

#### ViewModel with State Management

```kotlin
// BookingViewModel.kt
@HiltViewModel
class BookingViewModel @Inject constructor(
    private val createBookingUseCase: CreateBookingUseCase,
    private val getBookingsUseCase: GetBookingsUseCase,
    private val cancelBookingUseCase: CancelBookingUseCase
) : ViewModel() {

    private val _bookingState = MutableStateFlow<BookingUiState>(BookingUiState.Idle)
    val bookingState: StateFlow<BookingUiState> = _bookingState.asStateFlow()

    private val _bookings = MutableStateFlow<List<Booking>>(emptyList())
    val bookings: StateFlow<List<Booking>> = _bookings.asStateFlow()

    init {
        loadBookings()
    }

    fun createBooking(bookingRequest: BookingRequest) {
        viewModelScope.launch {
            _bookingState.value = BookingUiState.Loading

            createBookingUseCase(bookingRequest)
                .catch { e ->
                    _bookingState.value = BookingUiState.Error(e.message ?: "Booking failed")
                }
                .collect { result ->
                    when (result) {
                        is Result.Success -> {
                            _bookingState.value = BookingUiState.Success(result.data)
                            loadBookings() // Refresh list
                        }
                        is Result.Error -> {
                            _bookingState.value = BookingUiState.Error(result.message)
                        }
                        is Result.Loading -> {
                            _bookingState.value = BookingUiState.Loading
                        }
                    }
                }
        }
    }

    private fun loadBookings() {
        viewModelScope.launch {
            getBookingsUseCase()
                .catch { e ->
                    Log.e("BookingViewModel", "Error loading bookings", e)
                }
                .collect { result ->
                    if (result is Result.Success) {
                        _bookings.value = result.data
                    }
                }
        }
    }

    fun cancelBooking(bookingId: String) {
        viewModelScope.launch {
            cancelBookingUseCase(bookingId)
                .catch { e ->
                    _bookingState.value = BookingUiState.Error(e.message ?: "Cancellation failed")
                }
                .collect { result ->
                    if (result is Result.Success) {
                        _bookingState.value = BookingUiState.Cancelled
                        loadBookings()
                    }
                }
        }
    }

    fun resetState() {
        _bookingState.value = BookingUiState.Idle
    }
}

sealed class BookingUiState {
    object Idle : BookingUiState()
    object Loading : BookingUiState()
    data class Success(val booking: Booking) : BookingUiState()
    object Cancelled : BookingUiState()
    data class Error(val message: String) : BookingUiState()
}
```


#### Jetpack Compose UI

```kotlin
// BookingScreen.kt
@Composable
fun BookingScreen(
    viewModel: BookingViewModel = hiltViewModel(),
    navController: NavController
) {
    val bookingState by viewModel.bookingState.collectAsState()
    val bookings by viewModel.bookings.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("My Bookings") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primary
                )
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            when (bookingState) {
                is BookingUiState.Loading -> {
                    Box(
                        modifier = Modifier.fillMaxSize(),
                        contentAlignment = Alignment.Center
                    ) {
                        CircularProgressIndicator()
                    }
                }
                is BookingUiState.Error -> {
                    ErrorMessage(
                        message = (bookingState as BookingUiState.Error).message,
                        onRetry = { viewModel.resetState() }
                    )
                }
                is BookingUiState.Success -> {
                    LaunchedEffect(Unit) {
                        navController.navigate("booking_details/${(bookingState as BookingUiState.Success).booking.id}")
                        viewModel.resetState()
                    }
                }
                else -> {
                    if (bookings.isEmpty()) {
                        EmptyBookingsView()
                    } else {
                        LazyColumn(
                            modifier = Modifier.fillMaxSize(),
                            contentPadding = PaddingValues(16.dp),
                            verticalArrangement = Arrangement.spacedBy(12.dp)
                        ) {
                            items(bookings) { booking ->
                                BookingCard(
                                    booking = booking,
                                    onClick = {
                                        navController.navigate("booking_details/${booking.id}")
                                    }
                                )
                            }
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun BookingCard(
    booking: Booking,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
    ) {
        Column(
            modifier = Modifier.padding(16.dp)
        ) {
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.SpaceBetween
            ) {
                Text(
                    text = "${booking.vehicle.make} ${booking.vehicle.model}",
                    style = MaterialTheme.typography.titleMedium,
                    fontWeight = FontWeight.Bold
                )
                BookingStatusChip(status = booking.status)
            }

            Spacer(modifier = Modifier.height(8.dp))

            Row(
                verticalAlignment = Alignment.CenterVertically
            ) {
                Icon(
                    imageVector = Icons.Default.CalendarToday,
                    contentDescription = null,
                    modifier = Modifier.size(16.dp)
                )
                Spacer(modifier = Modifier.width(4.dp))
                Text(
                    text = "${booking.startDate.format()} - ${booking.endDate.format()}",
                    style = MaterialTheme.typography.bodyMedium
                )
            }

            Spacer(modifier = Modifier.height(4.dp))

            Row(
                verticalAlignment = Alignment.CenterVertically
            ) {
                Icon(
                    imageVector = Icons.Default.LocationOn,
                    contentDescription = null,
                    modifier = Modifier.size(16.dp)
                )
                Spacer(modifier = Modifier.width(4.dp))
                Text(
                    text = booking.pickupLocation,
                    style = MaterialTheme.typography.bodyMedium
                )
            }

            Spacer(modifier = Modifier.height(8.dp))

            Text(
                text = "₹${booking.totalPrice}",
                style = MaterialTheme.typography.titleLarge,
                color = MaterialTheme.colorScheme.primary,
                fontWeight = FontWeight.Bold
            )
        }
    }
}
```

#### Google Maps Integration

```kotlin
// TrackingScreen.kt
@Composable
fun TrackingScreen(
    bookingId: String,
    viewModel: TrackingViewModel = hiltViewModel()
) {
    val locationState by viewModel.locationState.collectAsState()
    val cameraPositionState = rememberCameraPositionState()

    LaunchedEffect(bookingId) {
        viewModel.startTracking(bookingId)
    }

    DisposableEffect(Unit) {
        onDispose {
            viewModel.stopTracking()
        }
    }

    Box(modifier = Modifier.fillMaxSize()) {
        GoogleMap(
            modifier = Modifier.fillMaxSize(),
            cameraPositionState = cameraPositionState,
            properties = MapProperties(
                isMyLocationEnabled = true,
                mapType = MapType.NORMAL
            ),
            uiSettings = MapUiSettings(
                zoomControlsEnabled = true,
                myLocationButtonEnabled = true
            )
        ) {
            locationState.currentLocation?.let { location ->
                Marker(
                    state = MarkerState(position = LatLng(location.latitude, location.longitude)),
                    title = "Current Location",
                    icon = BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_BLUE)
                )

                LaunchedEffect(location) {
                    cameraPositionState.animate(
                        CameraUpdateFactory.newLatLngZoom(
                            LatLng(location.latitude, location.longitude),
                            15f
                        )
                    )
                }
            }

            locationState.route?.let { route ->
                Polyline(
                    points = route,
                    color = Color.Blue,
                    width = 10f
                )
            }
        }

        // Speed and info overlay
        Card(
            modifier = Modifier
                .align(Alignment.TopCenter)
                .padding(16.dp),
            elevation = CardDefaults.cardElevation(defaultElevation = 8.dp)
        ) {
            Column(
                modifier = Modifier.padding(16.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text(
                    text = "${locationState.currentLocation?.speed?.toInt() ?: 0} km/h",
                    style = MaterialTheme.typography.headlineMedium,
                    fontWeight = FontWeight.Bold
                )
                Text(
                    text = "Current Speed",
                    style = MaterialTheme.typography.bodySmall
                )
            }
        }
    }
}
```

#### WebSocket Connection

```kotlin
// TrackingViewModel.kt
@HiltViewModel
class TrackingViewModel @Inject constructor(
    private val trackingRepository: TrackingRepository
) : ViewModel() {

    private val _locationState = MutableStateFlow(LocationState())
    val locationState: StateFlow<LocationState> = _locationState.asStateFlow()

    private var socket: Socket? = null

    fun startTracking(bookingId: String) {
        viewModelScope.launch {
            try {
                socket = IO.socket(BuildConfig.WEBSOCKET_URL)
                
                socket?.on(Socket.EVENT_CONNECT) {
                    Log.d("TrackingViewModel", "WebSocket connected")
                    socket?.emit("join-tracking", bookingId)
                }

                socket?.on("location-update") { args ->
                    val data = args[0] as JSONObject
                    val location = LocationUpdate(
                        latitude = data.getDouble("latitude"),
                        longitude = data.getDouble("longitude"),
                        speed = data.getDouble("speed"),
                        heading = data.getDouble("heading"),
                        timestamp = data.getLong("timestamp")
                    )
                    
                    _locationState.update { it.copy(currentLocation = location) }
                }

                socket?.connect()

                // Start location updates
                startLocationUpdates(bookingId)
            } catch (e: Exception) {
                Log.e("TrackingViewModel", "Error starting tracking", e)
            }
        }
    }

    private fun startLocationUpdates(bookingId: String) {
        viewModelScope.launch {
            trackingRepository.getLocationUpdates()
                .collect { location ->
                    socket?.emit("update-location", JSONObject().apply {
                        put("bookingId", bookingId)
                        put("latitude", location.latitude)
                        put("longitude", location.longitude)
                        put("speed", location.speed)
                        put("heading", location.heading)
                        put("timestamp", System.currentTimeMillis())
                    })
                }
        }
    }

    fun stopTracking() {
        socket?.disconnect()
        socket = null
    }

    override fun onCleared() {
        super.onCleared()
        stopTracking()
    }
}

data class LocationState(
    val currentLocation: LocationUpdate? = null,
    val route: List<LatLng> = emptyList(),
    val isTracking: Boolean = false
)
```


#### Payment Integration (Razorpay)

```kotlin
// PaymentViewModel.kt
@HiltViewModel
class PaymentViewModel @Inject constructor(
    private val paymentRepository: PaymentRepository
) : ViewModel() {

    private val _paymentState = MutableStateFlow<PaymentState>(PaymentState.Idle)
    val paymentState: StateFlow<PaymentState> = _paymentState.asStateFlow()

    fun initiatePayment(bookingId: String, activity: Activity) {
        viewModelScope.launch {
            _paymentState.value = PaymentState.Loading

            try {
                val paymentOrder = paymentRepository.initiatePayment(bookingId)
                
                val razorpay = Razorpay(activity, paymentOrder.keyId)
                
                val options = JSONObject().apply {
                    put("name", "Rentify")
                    put("description", "Vehicle Rental Payment")
                    put("order_id", paymentOrder.orderId)
                    put("currency", paymentOrder.currency)
                    put("amount", paymentOrder.amount * 100) // Amount in paise
                    put("prefill", JSONObject().apply {
                        put("contact", "9999999999")
                        put("email", "user@example.com")
                    })
                }

                razorpay.open(options)
                
            } catch (e: Exception) {
                _paymentState.value = PaymentState.Error(e.message ?: "Payment initiation failed")
            }
        }
    }

    fun verifyPayment(orderId: String, paymentId: String, signature: String) {
        viewModelScope.launch {
            _paymentState.value = PaymentState.Loading

            try {
                val result = paymentRepository.verifyPayment(orderId, paymentId, signature)
                
                if (result.success) {
                    _paymentState.value = PaymentState.Success(result.bookingId)
                } else {
                    _paymentState.value = PaymentState.Error("Payment verification failed")
                }
            } catch (e: Exception) {
                _paymentState.value = PaymentState.Error(e.message ?: "Verification failed")
            }
        }
    }

    fun resetState() {
        _paymentState.value = PaymentState.Idle
    }
}

sealed class PaymentState {
    object Idle : PaymentState()
    object Loading : PaymentState()
    data class Success(val bookingId: String) : PaymentState()
    data class Error(val message: String) : PaymentState()
}
```

```kotlin
// PaymentScreen.kt
@Composable
fun PaymentScreen(
    bookingId: String,
    viewModel: PaymentViewModel = hiltViewModel(),
    navController: NavController
) {
    val context = LocalContext.current
    val activity = context as Activity
    val paymentState by viewModel.paymentState.collectAsState()

    // Handle Razorpay callback
    DisposableEffect(Unit) {
        val paymentResultListener = object : PaymentResultListener {
            override fun onPaymentSuccess(razorpayPaymentId: String, paymentData: PaymentData) {
                viewModel.verifyPayment(
                    orderId = paymentData.orderId,
                    paymentId = razorpayPaymentId,
                    signature = paymentData.signature
                )
            }

            override fun onPaymentError(code: Int, response: String, paymentData: PaymentData?) {
                viewModel.resetState()
                Toast.makeText(context, "Payment failed: $response", Toast.LENGTH_LONG).show()
            }
        }

        onDispose {
            // Cleanup if needed
        }
    }

    LaunchedEffect(paymentState) {
        when (paymentState) {
            is PaymentState.Success -> {
                val successBookingId = (paymentState as PaymentState.Success).bookingId
                navController.navigate("booking_success/$successBookingId") {
                    popUpTo("payment") { inclusive = true }
                }
            }
            else -> {}
        }
    }

    Scaffold(
        topBar = {
            TopAppBar(title = { Text("Payment") })
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .padding(16.dp),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            when (paymentState) {
                is PaymentState.Loading -> {
                    CircularProgressIndicator()
                    Spacer(modifier = Modifier.height(16.dp))
                    Text("Processing payment...")
                }
                is PaymentState.Error -> {
                    Icon(
                        imageVector = Icons.Default.Error,
                        contentDescription = null,
                        tint = Color.Red,
                        modifier = Modifier.size(64.dp)
                    )
                    Spacer(modifier = Modifier.height(16.dp))
                    Text(
                        text = (paymentState as PaymentState.Error).message,
                        color = Color.Red
                    )
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(onClick = { viewModel.resetState() }) {
                        Text("Try Again")
                    }
                }
                else -> {
                    Button(
                        onClick = { viewModel.initiatePayment(bookingId, activity) },
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Text("Proceed to Payment")
                    }
                }
            }
        }
    }
}
```


## Deployment Architecture

### AWS Infrastructure

```yaml
# docker-compose.yml (for local development)
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: rentify
      POSTGRES_USER: rentify_user
      POSTGRES_PASSWORD: rentify_pass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  auth-service:
    build: ./services/auth
    ports:
      - "3001:3000"
    environment:
      DATABASE_URL: postgresql://rentify_user:rentify_pass@postgres:5432/rentify
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
      AWS_REGION: ${AWS_REGION}
    depends_on:
      - postgres
      - redis

  booking-service:
    build: ./services/booking
    ports:
      - "3002:3000"
    environment:
      DATABASE_URL: postgresql://rentify_user:rentify_pass@postgres:5432/rentify
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis

  vehicle-service:
    build: ./services/vehicle
    ports:
      - "3003:3000"
    environment:
      DATABASE_URL: postgresql://rentify_user:rentify_pass@postgres:5432/rentify
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis

  payment-service:
    build: ./services/payment
    ports:
      - "3004:3000"
    environment:
      DATABASE_URL: postgresql://rentify_user:rentify_pass@postgres:5432/rentify
      RAZORPAY_KEY_ID: ${RAZORPAY_KEY_ID}
      RAZORPAY_KEY_SECRET: ${RAZORPAY_KEY_SECRET}
    depends_on:
      - postgres

  gps-service:
    build: ./services/gps
    ports:
      - "3005:3000"
    environment:
      AWS_REGION: ${AWS_REGION}
      TIMESTREAM_DATABASE: rentify_tracking
    depends_on:
      - redis

  ai-pricing-service:
    build: ./services/ai-pricing
    ports:
      - "3006:3000"
    environment:
      DATABASE_URL: postgresql://rentify_user:rentify_pass@postgres:5432/rentify
      REDIS_URL: redis://redis:6379
      AWS_REGION: ${AWS_REGION}
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
  redis_data:
```

### ECS Task Definitions

```json
{
  "family": "rentify-auth-service",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [
    {
      "name": "auth-service",
      "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/rentify-auth:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789:secret:rentify/database-url"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789:secret:rentify/jwt-secret"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/rentify-auth-service",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Auth Service
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: rentify-auth
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG ./services/auth
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster rentify-cluster \
            --service auth-service \
            --force-new-deployment

      - name: Run database migrations
        run: |
          npm install
          npx prisma migrate deploy
```


## Monitoring and Observability

### CloudWatch Metrics

```typescript
// metricsService.ts
import { CloudWatchClient, PutMetricDataCommand } from "@aws-sdk/client-cloudwatch";

export class MetricsService {
  private cloudwatch: CloudWatchClient;

  constructor() {
    this.cloudwatch = new CloudWatchClient({ region: process.env.AWS_REGION });
  }

  async recordBookingCreated(duration: number) {
    await this.putMetric("BookingCreated", 1, "Count");
    await this.putMetric("BookingCreationTime", duration, "Milliseconds");
  }

  async recordPaymentSuccess(amount: number) {
    await this.putMetric("PaymentSuccess", 1, "Count");
    await this.putMetric("PaymentAmount", amount, "None");
  }

  async recordApiLatency(endpoint: string, latency: number) {
    await this.putMetric(`ApiLatency_${endpoint}`, latency, "Milliseconds");
  }

  private async putMetric(metricName: string, value: number, unit: string) {
    const command = new PutMetricDataCommand({
      Namespace: "Rentify",
      MetricData: [
        {
          MetricName: metricName,
          Value: value,
          Unit: unit,
          Timestamp: new Date()
        }
      ]
    });

    await this.cloudwatch.send(command);
  }
}
```

### Logging Strategy

```typescript
// logger.ts
import winston from "winston";
import { CloudWatchLogsClient } from "@aws-sdk/client-cloudwatch-logs";

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || "info",
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: {
    service: process.env.SERVICE_NAME,
    environment: process.env.NODE_ENV
  },
  transports: [
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      )
    }),
    new winston.transports.File({
      filename: "logs/error.log",
      level: "error"
    }),
    new winston.transports.File({
      filename: "logs/combined.log"
    })
  ]
});

export default logger;
```

### Error Tracking

```typescript
// errorHandler.ts
import { Request, Response, NextFunction } from "express";
import logger from "./logger";

export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public isOperational = true
  ) {
    super(message);
    Object.setPrototypeOf(this, AppError.prototype);
  }
}

export function errorHandler(
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) {
  if (err instanceof AppError) {
    logger.error({
      message: err.message,
      statusCode: err.statusCode,
      path: req.path,
      method: req.method,
      userId: req.user?.userId
    });

    return res.status(err.statusCode).json({
      status: "error",
      message: err.message
    });
  }

  // Unexpected errors
  logger.error({
    message: err.message,
    stack: err.stack,
    path: req.path,
    method: req.method
  });

  return res.status(500).json({
    status: "error",
    message: "Internal server error"
  });
}
```

## Performance Optimization

### Caching Strategy

```typescript
// cacheService.ts
import { RedisClientType } from "redis";

export class CacheService {
  constructor(private redis: RedisClientType) {}

  async get<T>(key: string): Promise<T | null> {
    const cached = await this.redis.get(key);
    return cached ? JSON.parse(cached) : null;
  }

  async set(key: string, value: any, ttl: number = 3600): Promise<void> {
    await this.redis.setEx(key, ttl, JSON.stringify(value));
  }

  async delete(key: string): Promise<void> {
    await this.redis.del(key);
  }

  async invalidatePattern(pattern: string): Promise<void> {
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(keys);
    }
  }

  // Cache decorator
  static cache(ttl: number = 3600) {
    return function (
      target: any,
      propertyKey: string,
      descriptor: PropertyDescriptor
    ) {
      const originalMethod = descriptor.value;

      descriptor.value = async function (...args: any[]) {
        const cacheKey = `${propertyKey}:${JSON.stringify(args)}`;
        const cacheService = this.cacheService as CacheService;

        const cached = await cacheService.get(cacheKey);
        if (cached) {
          return cached;
        }

        const result = await originalMethod.apply(this, args);
        await cacheService.set(cacheKey, result, ttl);

        return result;
      };

      return descriptor;
    };
  }
}
```

### Database Query Optimization

```typescript
// Indexed queries and pagination
async function getVehiclesOptimized(
  page: number = 1,
  limit: number = 20,
  filters: VehicleFilters
) {
  const skip = (page - 1) * limit;

  const [vehicles, total] = await Promise.all([
    prisma.vehicle.findMany({
      where: {
        type: filters.type,
        location: filters.location,
        status: "AVAILABLE",
        baseDailyRate: {
          gte: filters.minPrice,
          lte: filters.maxPrice
        }
      },
      include: {
        reviews: {
          select: {
            rating: true
          }
        }
      },
      skip,
      take: limit,
      orderBy: {
        createdAt: "desc"
      }
    }),
    prisma.vehicle.count({
      where: {
        type: filters.type,
        location: filters.location,
        status: "AVAILABLE"
      }
    })
  ]);

  return {
    vehicles,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit)
    }
  };
}
```

## Testing Strategy

### Unit Tests (Jest)

```typescript
// bookingService.test.ts
import { BookingService } from "./bookingService";
import { PrismaClient } from "@prisma/client";

jest.mock("@prisma/client");

describe("BookingService", () => {
  let bookingService: BookingService;
  let prisma: jest.Mocked<PrismaClient>;

  beforeEach(() => {
    prisma = new PrismaClient() as jest.Mocked<PrismaClient>;
    bookingService = new BookingService(prisma);
  });

  describe("createBooking", () => {
    it("should create a booking successfully", async () => {
      const mockBooking = {
        id: "booking-123",
        vehicleId: "vehicle-123",
        userId: "user-123",
        startDate: new Date(),
        endDate: new Date(),
        totalPrice: 5000,
        status: "PENDING"
      };

      prisma.booking.create.mockResolvedValue(mockBooking as any);

      const result = await bookingService.createBooking({
        vehicleId: "vehicle-123",
        userId: "user-123",
        startDate: new Date(),
        endDate: new Date()
      });

      expect(result).toEqual(mockBooking);
      expect(prisma.booking.create).toHaveBeenCalledTimes(1);
    });

    it("should throw error if vehicle not available", async () => {
      prisma.booking.count.mockResolvedValue(1);

      await expect(
        bookingService.createBooking({
          vehicleId: "vehicle-123",
          userId: "user-123",
          startDate: new Date(),
          endDate: new Date()
        })
      ).rejects.toThrow("Vehicle not available");
    });
  });
});
```

### Integration Tests

```typescript
// booking.integration.test.ts
import request from "supertest";
import app from "../app";
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

describe("Booking API Integration Tests", () => {
  let authToken: string;

  beforeAll(async () => {
    // Setup test database
    await prisma.$connect();
    
    // Get auth token
    const response = await request(app)
      .post("/api/v1/auth/verify-otp")
      .send({ sessionId: "test-session", otp: "123456" });
    
    authToken = response.body.token;
  });

  afterAll(async () => {
    await prisma.$disconnect();
  });

  it("should create a booking", async () => {
    const response = await request(app)
      .post("/api/v1/bookings")
      .set("Authorization", `Bearer ${authToken}`)
      .send({
        vehicleId: "test-vehicle-id",
        startDate: "2026-03-01",
        endDate: "2026-03-05",
        pickupLocation: "Mumbai",
        dropoffLocation: "Mumbai"
      });

    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty("id");
    expect(response.body.status).toBe("PENDING");
  });
});
```

## Security Best Practices

1. **Environment Variables**: Store all secrets in AWS Secrets Manager
2. **API Rate Limiting**: Implement per-user and per-IP rate limits
3. **Input Validation**: Validate all inputs using Joi schemas
4. **SQL Injection Prevention**: Use Prisma ORM with parameterized queries
5. **XSS Protection**: Sanitize user inputs and use Content Security Policy
6. **CORS Configuration**: Whitelist only trusted domains
7. **HTTPS Only**: Enforce TLS 1.3 for all communications
8. **JWT Security**: Short-lived access tokens with refresh token rotation
9. **Data Encryption**: Encrypt sensitive data at rest using AWS KMS
10. **Audit Logging**: Log all critical operations for compliance

## Scalability Considerations

1. **Horizontal Scaling**: Auto-scaling ECS services based on CPU/memory
2. **Database Scaling**: Read replicas for read-heavy operations
3. **Caching**: Multi-layer caching (Redis + CloudFront)
4. **Async Processing**: Use SQS for background jobs
5. **CDN**: CloudFront for static assets and API responses
6. **Database Partitioning**: Partition large tables by date
7. **Connection Pooling**: Optimize database connections
8. **Load Balancing**: ALB with health checks and sticky sessions

---

**Document Version:** 1.0  
**Last Updated:** February 14, 2026  
**Status:** Final
