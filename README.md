# Enterprise POS System

A comprehensive Point of Sale system built with Flutter (frontend) and .NET 8 (backend).

## Tech Stack

- **Frontend**: Flutter/Dart
- **Backend**: .NET 8 / C#
- **Database**: PostgreSQL 15+
- **Cache**: Redis

## Getting Started

### Prerequisites

- Flutter SDK (latest stable)
- .NET 8 SDK
- PostgreSQL 15+
- Redis

### Installation

1. Clone the repository
2. Setup backend:
   ```bash
   cd backend
   dotnet restore
   dotnet run
   ```

3. Setup frontend:
   ```bash
   cd frontend
   flutter pub get
   flutter run
   ```

## Branch Strategy

- `main` - Production-ready code
- `develop` - Development integration branch
- `feature/*` - Feature branches

## License

Proprietary - All rights reserved
