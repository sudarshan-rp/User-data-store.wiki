# API Reference
## 📊 API Endpoints

### Health Routes (`/api`)
- Health check endpoints for monitoring application status

### User Routes (`/users`)
- User management functionality
- CRUD operations for user data

### API Documentation
- **Swagger UI**: `http://localhost:8008/docs`
- **ReDoc**: `http://localhost:8008/redoc`

# Database Design

## 🔧 Configuration

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `POSTGRES_HOST`: Database host (default: postgres-service)
- `POSTGRES_PORT`: Database port (default: 5432)
- `POSTGRES_USER`: Database username
- `POSTGRES_PASSWORD`: Database password
- `POSTGRES_DB`: Database name

### Database Configuration
- **Default Credentials**: postgres/postgres/testdb
- **Port**: 5432
- **Storage**: 5Gi persistent volume
- **Version**: PostgreSQL 16


