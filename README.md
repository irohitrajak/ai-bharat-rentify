# Rentify - AI-Powered Vehicle Rental Platform

Rentify is a modern vehicle rental application featuring AI-powered dynamic pricing, real-time GPS tracking, secure payment processing, and seamless booking management.

## 🚀 Features

- **OTP-Based Authentication** - Secure phone number verification
- **Smart Vehicle Search** - Find vehicles by location, type, and availability
- **AI Dynamic Pricing** - Amazon Bedrock-powered pricing optimization
- **Real-Time GPS Tracking** - Live vehicle location monitoring
- **Secure Payments** - Razorpay integration with multiple payment methods
- **Booking Management** - Create, modify, and cancel bookings
- **Push Notifications** - Real-time updates via Firebase
- **Offline Support** - Local caching for seamless experience

## 🏗️ Architecture

### Technology Stack

**Android App**
- Kotlin
- Jetpack Compose
- MVVM + Clean Architecture
- Hilt (Dependency Injection)
- Room (Local Database)
- Retrofit (Networking)
- Coroutines & Flow

**Backend Services**
- Node.js + TypeScript
- Express.js
- Prisma ORM
- PostgreSQL
- Redis
- Socket.io (WebSocket)

**AI & Cloud**
- Amazon Bedrock (Claude 3)
- AWS ECS (Fargate)
- Amazon Timestream
- Amazon S3
- Amazon CloudWatch

**Payment & Notifications**
- Razorpay
- Firebase Cloud Messaging
- Amazon SNS

## 📁 Project Structure

```
rentify/
├── android-app/          # Android application
├── backend/              # Microservices backend
│   ├── services/
│   │   ├── auth/
│   │   ├── booking/
│   │   ├── vehicle/
│   │   ├── payment/
│   │   ├── gps/
│   │   └── ai-pricing/
├── infrastructure/       # IaC (Terraform, K8s)
├── scripts/             # Utility scripts
└── docs/                # Documentation
```

See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for detailed folder structure.

## 🚦 Getting Started

### Prerequisites

- Node.js 20.x
- PostgreSQL 15+
- Redis 7+
- Android Studio (for Android app)
- Docker & Docker Compose
- AWS Account (for deployment)

### Backend Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/rentify.git
cd rentify/backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Start services with Docker Compose**
```bash
docker-compose up -d
```

5. **Run database migrations**
```bash
npx prisma migrate deploy
```

6. **Seed initial data**
```bash
npm run seed
```

### Android App Setup

1. **Open Android Studio**
```bash
cd rentify/android-app
# Open in Android Studio
```

2. **Configure API endpoint**
Edit `app/src/main/java/com/rentify/util/Constants.kt`:
```kotlin
const val API_BASE_URL = "http://your-api-url"
```

3. **Add Google Maps API Key**
Add to `local.properties`:
```
MAPS_API_KEY=your_google_maps_api_key
```

4. **Build and run**
- Select device/emulator
- Click Run

## 🔧 Configuration

### Environment Variables

**Auth Service**
```env
DATABASE_URL=postgresql://user:pass@localhost:5432/rentify
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
```

**Payment Service**
```env
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

**AI Pricing Service**
```env
AWS_BEDROCK_MODEL_ID=anthropic.claude-3-sonnet-20240229-v1:0
```

## 📚 API Documentation

### Authentication
- `POST /api/v1/auth/send-otp` - Send OTP
- `POST /api/v1/auth/verify-otp` - Verify OTP and login

### Vehicles
- `GET /api/v1/vehicles` - List all vehicles
- `GET /api/v1/vehicles/:id` - Get vehicle details
- `GET /api/v1/vehicles/search` - Search vehicles

### Bookings
- `POST /api/v1/bookings` - Create booking
- `GET /api/v1/bookings/:id` - Get booking details
- `DELETE /api/v1/bookings/:id` - Cancel booking

### Payments
- `POST /api/v1/payments/initiate` - Initiate payment
- `POST /api/v1/payments/verify` - Verify payment

See [docs/api/](docs/api/) for complete API documentation.

## 🧪 Testing

### Backend Tests
```bash
cd backend
npm test                    # Run all tests
npm run test:unit          # Unit tests only
npm run test:integration   # Integration tests
npm run test:coverage      # Coverage report
```

### Android Tests
```bash
./gradlew test             # Unit tests
./gradlew connectedAndroidTest  # Instrumentation tests
```

## 🚀 Deployment

### AWS Deployment

1. **Configure AWS credentials**
```bash
aws configure
```

2. **Deploy infrastructure**
```bash
cd infrastructure/terraform
terraform init
terraform plan
terraform apply
```

3. **Deploy services**
```bash
cd backend
./scripts/deploy.sh production
```

### CI/CD

GitHub Actions workflows are configured for:
- Automated testing on PR
- Docker image building
- ECS deployment on merge to main

## 📊 Monitoring

- **Logs**: CloudWatch Logs
- **Metrics**: CloudWatch Metrics
- **Tracing**: AWS X-Ray
- **Alerts**: CloudWatch Alarms + SNS

## 🔒 Security

- JWT-based authentication
- Rate limiting on all endpoints
- Input validation with Joi
- SQL injection prevention (Prisma ORM)
- HTTPS/TLS encryption
- PCI DSS compliant payment processing
- AWS Secrets Manager for sensitive data

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file.

## 👥 Team

- **Project Lead**: [Your Name]
- **Backend Team**: [Names]
- **Android Team**: [Names]
- **DevOps**: [Names]

## 📞 Support

- Email: support@rentify.com
- Documentation: [docs/](docs/)
- Issues: [GitHub Issues](https://github.com/yourusername/rentify/issues)

## 🗺️ Roadmap

- [ ] iOS app development
- [ ] Web dashboard for vehicle owners
- [ ] Electric vehicle charging station integration
- [ ] Peer-to-peer vehicle sharing
- [ ] Multi-language support
- [ ] Voice-based search
- [ ] AR vehicle preview

---

**Built with ❤️ by the Rentify Team**
