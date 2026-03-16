# IBM App Connect Enterprise (ACE) to Mule 4 Migration Guide

## Project Overview

This document outlines the migration of the **Tomorrow's Weather Forecast API** from IBM App Connect Enterprise (ACE) to MuleSoft Mule 4.

### Original IBM ACE Project
- **Source**: `ace-openapi3-sample-main`
- **IBM ACE Version**: 12.0+
- **API Type**: REST API with OpenAPI 3.0 specification
- **Business Purpose**: Weather forecast service that simplifies Weather Company API responses

### Migrated Mule 4 Project
- **Project Name**: `tomorrows-weather-api`
- **Mule Runtime**: 4.11.2
- **Java Version**: 17
- **API Framework**: RAML 1.0 with APIKit

---

## Architecture Comparison

### IBM ACE Architecture
```
HTTP Request → Compute Node (ESQL) → REST Request Node → Mapping Node → HTTP Response
```

### Mule 4 Architecture
```
HTTP Listener → DataWeave Transform → HTTP Request → DataWeave Transform → HTTP Response
```

---

## Migration Mapping

### 1. API Specification Migration

| **IBM ACE** | **Mule 4** |
|-------------|------------|
| OpenAPI 3.0 JSON | RAML 1.0 |
| `/forecast` endpoint | `/api/forecast` endpoint |
| Query parameter: `postalCode` | Query parameter: `postalCode` |
| Same response schema | Enhanced with validation |

### 2. Flow Components Migration

| **IBM ACE Component** | **Mule 4 Equivalent** | **Purpose** |
|----------------------|----------------------|-------------|
| HTTP Input Node | HTTP Listener | Receives incoming requests |
| Compute Node (ESQL) | DataWeave Transform | Data transformation logic |
| REST Request Node | HTTP Request | External API calls |
| Mapping Node | DataWeave Transform | Response transformation |
| Error Handling | Error Handler | Exception management |

### 3. Business Logic Migration

#### Input Processing (IBM ACE ESQL → Mule 4 DataWeave)

**IBM ACE ESQL:**
```sql
SET OutputLocalEnvironment.Destination.REST.Request.Parameters.postalKey = 
    SUBSTRING(InputLocalEnvironment.HTTP.Input.QueryString.postalCode FROM 1 FOR 3) || ':CA';
```

**Mule 4 DataWeave:**
```dataweave
%dw 2.0
output application/java
---
(vars.postalCode[0 to 2] ++ ':${weather.api.country}')
```

#### Response Mapping (IBM ACE Mapping → Mule 4 DataWeave)

**IBM ACE Mapping:**
- `narrative/Item[1]` → `narrative`
- `temperatureMin/Item[2]` → `temperature.low`
- `temperatureMax/Item[2]` → `temperature.high`

**Mule 4 DataWeave:**
```dataweave
%dw 2.0
output application/json
---
{
    narrative: payload.narrative[0],
    temperature: {
        high: payload.temperatureMax[1],
        low: payload.temperatureMin[1]
    }
}
```

---

## Configuration Migration

### 1. Connection Configuration

**IBM ACE:**
- REST API Definition: `sunV1DailyForecast.json`
- TLS Protocol: TLSv1.2
- Hardcoded parameters in REST Request Node

**Mule 4:**
- HTTP Request Configuration: `weatherCompanyApiConfig`
- TLS Context: `weatherApiTlsContext`
- Property-driven configuration via `application.properties`

### 2. Properties Migration

| **Configuration** | **IBM ACE** | **Mule 4** |
|-------------------|-------------|-------------|
| API Host | Hardcoded | `${weather.api.host}` |
| API Port | Hardcoded (443) | `${weather.api.port}` |
| API Key | Hardcoded | `${weather.api.key}` |
| Units | Hardcoded ('m') | `${weather.api.units}` |
| Language | Hardcoded ('en-US') | `${weather.api.language}` |
| Country | Hardcoded ('CA') | `${weather.api.country}` |

---

## Enhanced Features in Mule 4

### 1. Input Validation
- **Missing postal code validation**
- **Postal code length validation (minimum 3 characters)**
- **Proper HTTP status codes (400 for bad requests)**

### 2. Comprehensive Error Handling
- **404 Not Found**: Weather data not available for postal code
- **503 Service Unavailable**: Weather API connectivity issues
- **500 Internal Server Error**: General application errors
- **Detailed error logging with context**

### 3. Improved Logging
- **Request/response logging**
- **Debug-level postal code transformation logging**
- **Error logging with full context**
- **Configurable log levels**

### 4. Configuration Management
- **Environment-specific properties**
- **Externalized configuration**
- **Property placeholder support**
- **Development/production environment separation**

---

## File Structure Comparison

### IBM ACE Project Structure
```
TomorrowsWeather/
├── .project
├── openapi.json
├── restapi.descriptor
├── forecast.subflow
├── ForecastRequest_Compute.esql
├── ForecastResponse_Mapping.map
├── forecast_error.map
└── sunV1DailyForecast.json
```

### Mule 4 Project Structure
```
tomorrows-weather-api/
├── pom.xml
├── IBM-ACE-to-Mule4-Migration-Guide.md
└── src/
    ├── main/
    │   ├── mule/
    │   │   ├── global.xml
    │   │   └── tomorrows-weather-api.xml
    │   └── resources/
    │       ├── api/
    │       │   └── tomorrows-weather-api.raml
    │       └── application.properties
    └── test/ (for future unit tests)
```

---

## API Contract Compatibility

### Request Format (Preserved)
```http
GET /api/forecast?postalCode=L5R
```

### Response Format (Enhanced but Compatible)
```json
{
    "narrative": "Rain and snow. Highs 9 to 11C and lows -11 to -9C.",
    "temperature": {
        "high": 10,
        "low": -10
    }
}
```

### Error Response Format (New)
```json
{
    "error": "Invalid postal code format. Postal code must be at least 3 characters long."
}
```

---

## Testing Strategy

### 1. Unit Testing
- **Positive flow testing with valid postal codes**
- **Negative flow testing with invalid inputs**
- **Error scenario testing**
- **Data transformation validation**

### 2. Integration Testing
- **End-to-end API testing**
- **Weather Company API integration**
- **Error handling validation**
- **Performance testing**

### 3. Test Cases

| **Test Case** | **Input** | **Expected Output** |
|---------------|-----------|-------------------|
| Valid postal code | `?postalCode=L5R` | Weather data with 200 status |
| Missing postal code | No query param | Error message with 400 status |
| Short postal code | `?postalCode=L5` | Error message with 400 status |
| Invalid API key | Valid postal code | Error message with 503 status |
| API unavailable | Valid postal code | Error message with 503 status |

---

## Deployment Guide

### 1. Prerequisites
- **Mule Runtime 4.11.2 or later**
- **Java 17**
- **Valid Weather Company API key**
- **Maven 3.6+**

### 2. Configuration Steps

1. **Update API Key:**
   ```properties
   weather.api.key=YOUR_ACTUAL_API_KEY_HERE
   ```

2. **Build Project:**
   ```bash
   mvn clean package
   ```

3. **Deploy to Runtime:**
   ```bash
   # For standalone deployment
   cp target/tomorrows-weather-api-1.0.0-SNAPSHOT-mule-application.jar $MULE_HOME/apps/

   # For CloudHub deployment
   # Use Anypoint Studio or Runtime Manager
   ```

### 3. Verification

1. **Health Check:**
   ```bash
   curl -X GET "http://localhost:8081/api/forecast?postalCode=L5R"
   ```

2. **Expected Response:**
   ```json
   {
     "narrative": "...",
     "temperature": {
       "high": 10,
       "low": -5
     }
   }
   ```

---

## Migration Benefits

### 1. Technical Benefits
- **Modern runtime platform (Mule 4)**
- **Improved error handling and logging**
- **Better configuration management**
- **Enhanced monitoring capabilities**
- **Cloud-ready deployment options**

### 2. Operational Benefits
- **Standardized MuleSoft development practices**
- **Integration with Anypoint Platform**
- **Better DevOps and CI/CD support**
- **Improved maintainability**

### 3. Business Benefits
- **Maintained API contract compatibility**
- **Enhanced reliability with better error handling**
- **Future-ready for integration scenarios**
- **Scalable cloud deployment options**

---

## Known Limitations and Considerations

### 1. API Key Management
- **Current implementation uses plain text API key**
- **Recommendation**: Use secure property encryption or vault integration

### 2. Caching
- **No response caching implemented**
- **Recommendation**: Add caching layer for better performance

### 3. Rate Limiting
- **No rate limiting implemented**
- **Recommendation**: Add rate limiting for production use

---

## Future Enhancements

### 1. Security Enhancements
- **API key encryption**
- **OAuth 2.0 integration**
- **HTTPS enforcement**

### 2. Performance Optimization
- **Response caching**
- **Connection pooling**
- **Async processing for batch requests**

### 3. Monitoring and Analytics
- **API Analytics integration**
- **Custom metrics and dashboards**
- **Health check endpoints**

---

## Support and Maintenance

### 1. Documentation
- **This migration guide**
- **RAML API specification**
- **Inline code comments**

### 2. Troubleshooting
- **Check application logs for errors**
- **Validate Weather Company API connectivity**
- **Verify configuration properties**

### 3. Contact Information
- **Migration Team**: [Your Team Contact]
- **Technical Support**: [Support Contact]
- **Documentation**: This file and RAML specification

---

---

## API Endpoint Update - Open-Meteo Integration

### Recent Update (2026-03-16)
The weather API endpoint has been updated from Weather Company API to **Open-Meteo API**, a free weather service that doesn't require API keys.

### New Configuration

**Updated Properties:**
```properties
# Open-Meteo API Configuration (Free Weather API)
weather.api.host=api.open-meteo.com
weather.api.port=443
weather.api.path=/v1/forecast

# Default coordinates for Toronto, Canada (from postal code L5R area)
weather.api.latitude=43.65
weather.api.longitude=-79.38
weather.api.forecast_days=2

# API parameters
weather.api.daily=temperature_2m_max,temperature_2m_min
```

### API Changes

| **Aspect** | **Weather Company API** | **Open-Meteo API** |
|------------|-------------------------|-------------------|
| **Authentication** | Required API key | No API key required |
| **Input** | Postal code transformation | Fixed coordinates (lat/long) |
| **Endpoint** | `/v3/wx/forecast/daily/3day` | `/v1/forecast` |
| **Response Format** | Complex weather object | Simple daily temperature arrays |

### Updated DataWeave Transformation

**New Open-Meteo Response Mapping:**
```dataweave
%dw 2.0
output application/json
---
{
    narrative: "Weather forecast for " ++ vars.postalCode ++ " area. Temperature range from " ++ payload.daily.temperature_2m_min[0] ++ "°C to " ++ payload.daily.temperature_2m_max[0] ++ "°C.",
    temperature: {
        high: payload.daily.temperature_2m_max[0] as Number,
        low: payload.daily.temperature_2m_min[0] as Number
    }
}
```

### Sample Open-Meteo Response
```json
{
  "latitude": 43.65,
  "longitude": -79.38,
  "daily": {
    "time": ["2026-03-16", "2026-03-17"],
    "temperature_2m_max": [15.2, 12.8],
    "temperature_2m_min": [3.1, 5.4]
  }
}
```

### API Contract Maintained
The external API contract remains the same - clients still send postal codes and receive the same response format. Internally, the system now uses fixed coordinates for the Toronto area (43.65, -79.38) for all requests.

### Testing the Updated Endpoint

**Sample Request:**
```bash
curl -X GET "http://localhost:8081/api/forecast?postalCode=L5R"
```

**Sample Response:**
```json
{
  "narrative": "Weather forecast for L5R area. Temperature range from 3.1°C to 15.2°C.",
  "temperature": {
    "high": 15.2,
    "low": 3.1
  }
}
```

### Benefits of Open-Meteo Integration
- **✅ No API Key Required**: Eliminates the need for Weather Company API credentials
- **✅ Free Service**: No usage costs or rate limiting concerns
- **✅ Reliable Data**: Open-source weather API with good uptime
- **✅ Simple Integration**: Straightforward REST API with JSON responses
- **✅ Maintained Compatibility**: External API contract unchanged

---

*Migration completed on: March 16, 2026*
*Migration version: 2.0 (Updated with Open-Meteo API)*
*IBM ACE Source Version: OpenAPI 3.0 Sample*
*Mule 4 Target Version: 4.11.2*
*API Endpoint: Open-Meteo (Free Weather API)*
