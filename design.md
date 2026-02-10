# Design Document: Retail Market Intelligence

## Overview

The Retail Market Intelligence system is a cloud-based AI-powered platform that provides small and mid-sized retailers with actionable insights for pricing, demand forecasting, and inventory management. The system follows a modular architecture with clear separation between data ingestion, analytics engines, and presentation layers.

### Core Design Principles

1. **Modularity**: Each analytics capability (forecasting, pricing, inventory) operates as an independent module with well-defined interfaces
2. **Scalability**: Designed to handle growing data volumes and concurrent users through horizontal scaling
3. **Extensibility**: New data sources and analytics modules can be added without disrupting existing functionality
4. **Data Privacy**: All sensitive data is encrypted and access-controlled with audit logging
5. **User-Centric**: Insights are presented with clear explanations and actionable recommendations

### Technology Stack

- **Backend**: Python-based microservices architecture
- **Data Storage**: PostgreSQL for structured data, S3-compatible object storage for raw files
- **Analytics**: Scikit-learn, Prophet (time series forecasting), Pandas for data processing
- **API Layer**: REST API with FastAPI framework
- **Frontend**: React-based dashboard with visualization libraries (Chart.js, D3.js)
- **Infrastructure**: Containerized deployment (Docker) with orchestration (Kubernetes)

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Web Dashboard]
        API_Client[API Clients]
    end
    
    subgraph "API Gateway"
        Gateway[API Gateway<br/>Authentication & Routing]
    end
    
    subgraph "Service Layer"
        DataIngest[Data Ingestion Service]
        Forecast[Demand Forecasting Service]
        Pricing[Price Optimization Service]
        Inventory[Inventory Management Service]
        Insights[Insight Generation Service]
        Market[Market Trend Service]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL<br/>Structured Data)]
        Storage[(Object Storage<br/>Raw Files)]
        Cache[(Redis Cache)]
    end
    
    subgraph "Analytics Engine"
        ML[ML Models<br/>Forecasting & Optimization]
        Analytics[Analytics Pipeline]
    end
    
    UI --> Gateway
    API_Client --> Gateway
    Gateway --> DataIngest
    Gateway --> Forecast
    Gateway --> Pricing
    Gateway --> Inventory
    Gateway --> Insights
    Gateway --> Market
    
    DataIngest --> DB
    DataIngest --> Storage
    
    Forecast --> ML
    Pricing --> ML
    Inventory --> Analytics
    Insights --> Analytics
    Market --> Analytics
    
    ML --> Cache
    Analytics --> Cache
    
    Forecast --> DB
    Pricing --> DB
    Inventory --> DB
    Insights --> DB
    Market --> DB
```

### Service Responsibilities

**Data Ingestion Service**:
- Validates uploaded sales data files
- Normalizes data formats (dates, currencies, product IDs)
- Stores raw files and processes them into structured database records
- Handles error reporting for invalid data

**Demand Forecasting Service**:
- Generates demand predictions using time series models
- Calculates confidence intervals for forecasts
- Detects seasonal patterns and trends
- Provides forecast visualizations

**Price Optimization Service**:
- Analyzes price-demand elasticity
- Generates pricing recommendations
- Calculates expected revenue impact
- Enforces price constraints

**Inventory Management Service**:
- Calculates reorder points and order quantities
- Generates restock alerts
- Identifies slow-moving and fast-moving items
- Optimizes inventory levels based on demand forecasts

**Insight Generation Service**:
- Produces weekly summary reports
- Identifies trends (declining/growing products)
- Segments customers by behavior
- Generates actionable recommendations

**Market Trend Service**:
- Analyzes external market data
- Compares retailer pricing to market averages
- Identifies category trends
- Generates market alerts

## Components and Interfaces

### Data Ingestion Component

**Purpose**: Validate, normalize, and store sales data uploaded by retailers.

**Interfaces**:

```python
class DataIngestionService:
    def upload_sales_data(
        self, 
        retailer_id: str, 
        file: UploadFile, 
        format: str
    ) -> UploadResult:
        """
        Upload and process sales data file.
        
        Args:
            retailer_id: Unique identifier for the retailer
            file: Uploaded file (CSV or JSON)
            format: File format ('csv' or 'json')
            
        Returns:
            UploadResult with status, record count, and any errors
        """
        pass
    
    def validate_sales_data(
        self, 
        data: DataFrame
    ) -> ValidationResult:
        """
        Validate sales data structure and content.
        
        Args:
            data: Pandas DataFrame containing sales records
            
        Returns:
            ValidationResult with validation status and error details
        """
        pass
    
    def normalize_sales_data(
        self, 
        data: DataFrame
    ) -> DataFrame:
        """
        Normalize dates, currencies, and product identifiers.
        
        Args:
            data: Raw sales data DataFrame
            
        Returns:
            Normalized DataFrame ready for storage
        """
        pass
```

### Demand Forecasting Component

**Purpose**: Generate demand predictions for products using time series analysis.

**Interfaces**:

```python
class DemandForecastingService:
    def generate_forecast(
        self,
        retailer_id: str,
        product_id: str,
        horizon_days: int
    ) -> ForecastResult:
        """
        Generate demand forecast for a product.
        
        Args:
            retailer_id: Unique identifier for the retailer
            product_id: Product to forecast
            horizon_days: Forecast horizon (30, 60, or 90 days)
            
        Returns:
            ForecastResult with predictions, confidence intervals, and metadata
        """
        pass
    
    def detect_seasonality(
        self,
        sales_history: DataFrame
    ) -> SeasonalityPattern:
        """
        Detect seasonal patterns in sales data.
        
        Args:
            sales_history: Historical sales data
            
        Returns:
            SeasonalityPattern with detected patterns and strength
        """
        pass
    
    def calculate_confidence_interval(
        self,
        forecast: array,
        historical_errors: array,
        confidence_level: float
    ) -> ConfidenceInterval:
        """
        Calculate confidence interval for forecast.
        
        Args:
            forecast: Point forecast values
            historical_errors: Historical forecast errors
            confidence_level: Desired confidence level (e.g., 0.80)
            
        Returns:
            ConfidenceInterval with upper and lower bounds
        """
        pass
```

### Price Optimization Component

**Purpose**: Analyze pricing and generate optimization recommendations.

**Interfaces**:

```python
class PriceOptimizationService:
    def generate_price_recommendation(
        self,
        retailer_id: str,
        product_id: str,
        constraints: PriceConstraints
    ) -> PriceRecommendation:
        """
        Generate pricing recommendation for a product.
        
        Args:
            retailer_id: Unique identifier for the retailer
            product_id: Product to optimize
            constraints: Min/max price constraints
            
        Returns:
            PriceRecommendation with suggested price and expected impact
        """
        pass
    
    def calculate_price_elasticity(
        self,
        sales_history: DataFrame
    ) -> float:
        """
        Calculate price-demand elasticity from historical data.
        
        Args:
            sales_history: Historical sales with price variations
            
        Returns:
            Price elasticity coefficient
        """
        pass
    
    def estimate_revenue_impact(
        self,
        current_price: float,
        recommended_price: float,
        elasticity: float,
        current_demand: float
    ) -> RevenueImpact:
        """
        Estimate revenue impact of price change.
        
        Args:
            current_price: Current product price
            recommended_price: Proposed new price
            elasticity: Price-demand elasticity
            current_demand: Current demand level
            
        Returns:
            RevenueImpact with estimated revenue and demand changes
        """
        pass
```

### Inventory Management Component

**Purpose**: Calculate optimal inventory levels and generate restock recommendations.

**Interfaces**:

```python
class InventoryManagementService:
    def calculate_reorder_point(
        self,
        product_id: str,
        demand_forecast: ForecastResult,
        lead_time_days: int,
        service_level: float
    ) -> float:
        """
        Calculate reorder point for a product.
        
        Args:
            product_id: Product identifier
            demand_forecast: Demand forecast for the product
            lead_time_days: Supplier lead time in days
            service_level: Desired service level (e.g., 0.95)
            
        Returns:
            Reorder point quantity
        """
        pass
    
    def calculate_order_quantity(
        self,
        product_id: str,
        demand_forecast: ForecastResult,
        holding_cost: float,
        order_cost: float
    ) -> float:
        """
        Calculate optimal order quantity (Economic Order Quantity).
        
        Args:
            product_id: Product identifier
            demand_forecast: Demand forecast
            holding_cost: Cost to hold one unit for one period
            order_cost: Fixed cost per order
            
        Returns:
            Optimal order quantity
        """
        pass
    
    def identify_slow_movers(
        self,
        retailer_id: str,
        threshold_days: int
    ) -> List[Product]:
        """
        Identify products with low turnover.
        
        Args:
            retailer_id: Unique identifier for the retailer
            threshold_days: Days without sales to classify as slow-moving
            
        Returns:
            List of slow-moving products
        """
        pass
    
    def generate_restock_alerts(
        self,
        retailer_id: str
    ) -> List[RestockAlert]:
        """
        Generate alerts for products below reorder point.
        
        Args:
            retailer_id: Unique identifier for the retailer
            
        Returns:
            List of restock alerts with product details
        """
        pass
```

### Insight Generation Component

**Purpose**: Analyze business performance and generate actionable insights.

**Interfaces**:

```python
class InsightGenerationService:
    def generate_weekly_report(
        self,
        retailer_id: str,
        week_start: date
    ) -> WeeklyReport:
        """
        Generate weekly summary report.
        
        Args:
            retailer_id: Unique identifier for the retailer
            week_start: Start date of the week
            
        Returns:
            WeeklyReport with key metrics and insights
        """
        pass
    
    def identify_trends(
        self,
        retailer_id: str,
        period_days: int,
        threshold_percent: float
    ) -> List[Trend]:
        """
        Identify products with significant sales trends.
        
        Args:
            retailer_id: Unique identifier for the retailer
            period_days: Period to analyze (e.g., 30 days)
            threshold_percent: Minimum change to classify as trend (e.g., 15%)
            
        Returns:
            List of trends (growing or declining)
        """
        pass
    
    def segment_customers(
        self,
        retailer_id: str
    ) -> List[CustomerSegment]:
        """
        Segment customers by purchase behavior.
        
        Args:
            retailer_id: Unique identifier for the retailer
            
        Returns:
            List of customer segments with characteristics
        """
        pass
    
    def generate_recommendations(
        self,
        retailer_id: str,
        insights: List[Insight]
    ) -> List[Recommendation]:
        """
        Generate actionable recommendations from insights.
        
        Args:
            retailer_id: Unique identifier for the retailer
            insights: List of identified insights
            
        Returns:
            List of prioritized recommendations
        """
        pass
```

## Data Models

### Core Data Models

**SalesRecord**:
```python
class SalesRecord:
    id: UUID
    retailer_id: str
    product_id: str
    product_name: str
    quantity: int
    price: Decimal
    transaction_date: datetime
    customer_id: str
    created_at: datetime
    updated_at: datetime
```

**Product**:
```python
class Product:
    id: str
    retailer_id: str
    name: str
    category: str
    current_price: Decimal
    current_inventory: int
    reorder_point: Optional[float]
    min_price: Optional[Decimal]
    max_price: Optional[Decimal]
    lead_time_days: int
    created_at: datetime
    updated_at: datetime
```

**ForecastResult**:
```python
class ForecastResult:
    product_id: str
    retailer_id: str
    forecast_date: date
    horizon_days: int
    predictions: List[ForecastPoint]  # Daily predictions
    confidence_level: float
    seasonality_detected: bool
    model_accuracy: float
    generated_at: datetime

class ForecastPoint:
    date: date
    predicted_demand: float
    lower_bound: float
    upper_bound: float
```

**PriceRecommendation**:
```python
class PriceRecommendation:
    product_id: str
    retailer_id: str
    current_price: Decimal
    recommended_price: Decimal
    price_change_percent: float
    expected_revenue_change: Decimal
    expected_demand_change: float
    reasoning: str
    significant_change: bool  # True if >20% change
    generated_at: datetime
```

**RestockAlert**:
```python
class RestockAlert:
    product_id: str
    retailer_id: str
    current_inventory: int
    reorder_point: float
    recommended_order_quantity: float
    urgency: str  # 'low', 'medium', 'high'
    estimated_stockout_date: Optional[date]
    generated_at: datetime
```

**Insight**:
```python
class Insight:
    id: UUID
    retailer_id: str
    insight_type: str  # 'trend', 'opportunity', 'risk', 'seasonal'
    title: str
    description: str
    affected_products: List[str]
    severity: str  # 'low', 'medium', 'high'
    generated_at: datetime
```

**Recommendation**:
```python
class Recommendation:
    id: UUID
    retailer_id: str
    recommendation_type: str  # 'pricing', 'inventory', 'marketing'
    title: str
    description: str
    expected_impact: str
    action_items: List[str]
    status: str  # 'pending', 'accepted', 'rejected', 'deferred'
    generated_at: datetime
    updated_at: datetime
```

**WeeklyReport**:
```python
class WeeklyReport:
    retailer_id: str
    week_start: date
    week_end: date
    total_revenue: Decimal
    units_sold: int
    average_transaction_value: Decimal
    inventory_turnover: float
    top_products: List[ProductPerformance]
    insights: List[Insight]
    recommendations: List[Recommendation]
    generated_at: datetime

class ProductPerformance:
    product_id: str
    product_name: str
    revenue: Decimal
    units_sold: int
    growth_percent: float
```

### Database Schema Considerations

- **Partitioning**: Sales data partitioned by retailer_id and date for query performance
- **Indexing**: Indexes on retailer_id, product_id, transaction_date for fast lookups
- **Archival**: Sales data older than 2 years archived to cold storage
- **Caching**: Frequently accessed forecasts and recommendations cached in Redis with TTL


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Data Ingestion Properties

**Property 1: Data validation completeness**
*For any* uploaded sales data file, validation should accept files with all required fields (product ID, product name, quantity, price, transaction date, customer ID) and reject files missing any required field, returning error messages that identify the specific missing or invalid fields.
**Validates: Requirements 1.1, 1.2, 1.4**

**Property 2: Data normalization consistency**
*For any* valid sales data with various date formats and currency representations, after normalization all dates should be in ISO 8601 format and all prices should be in a consistent currency format.
**Validates: Requirements 1.5**

### Demand Forecasting Properties

**Property 3: Forecast completeness**
*For any* product with sufficient historical data (≥90 days), generated forecasts should include predictions for all three horizons (30, 60, and 90 days), confidence intervals with upper and lower bounds, and both forecast and historical demand data for visualization.
**Validates: Requirements 2.1, 2.5, 2.6**

**Property 4: Insufficient data handling**
*For any* product with less than 90 days of historical sales data, forecast requests should return a notification indicating insufficient data along with a confidence level indicator, rather than generating unreliable forecasts.
**Validates: Requirements 2.2, 2.3**

### Price Optimization Properties

**Property 5: Recommendation structure completeness**
*For any* generated pricing recommendation, it should include the expected revenue impact, expected demand change, clear reasoning explanation, and a flag indicating whether the change is significant (>20% from current price).
**Validates: Requirements 3.4, 3.5, 7.4**

**Property 6: Price constraint enforcement**
*For any* product with defined minimum and maximum price constraints, all generated pricing recommendations should respect these bounds (recommended price ≥ min_price AND recommended price ≤ max_price).
**Validates: Requirements 3.6**

### Inventory Management Properties

**Property 7: Restock alert generation**
*For any* product where current inventory level is below the calculated reorder point, the system should generate a restock alert with urgency level and recommended order quantity.
**Validates: Requirements 4.3**

**Property 8: Inventory movement classification**
*For any* set of products, those with no sales in the past 90 days should be classified as slow-moving, and those with high turnover rates (above the 75th percentile) should be classified as fast-moving with recommendations for increased stock levels.
**Validates: Requirements 4.4, 4.5**

**Property 9: Storage capacity constraint enforcement**
*For any* inventory recommendation where storage capacity constraints are provided, the total recommended inventory across all products should not exceed the specified storage capacity.
**Validates: Requirements 4.6**

### Insight Generation Properties

**Property 10: Weekly report completeness**
*For any* generated weekly report, it should contain all required metrics (total revenue, units sold, average transaction value, inventory turnover) and at least 3 actionable recommendations.
**Validates: Requirements 5.1, 5.6**

**Property 11: Sales trend detection**
*For any* product with at least 60 days of sales history, if sales in the most recent 30 days show >15% change compared to the previous 30 days, the product should be identified as having either a growing trend (positive change) or declining trend (negative change).
**Validates: Requirements 5.2, 5.3**

### Market Trend Properties

**Property 12: Market alert generation**
*For any* market trend data showing price movements >10% for a category, the system should generate an alert for retailers with products in that category.
**Validates: Requirements 6.3**

**Property 13: Market position comparison**
*For any* product where market pricing data is available, the system should calculate and provide the retailer's pricing position relative to the market average (percentage above or below average).
**Validates: Requirements 6.4**

**Property 14: Trend visualization data completeness**
*For any* market trend visualization, the data structure should include time-series market movements with dates and values for the specified time period.
**Validates: Requirements 6.5**

### User Interface Properties

**Property 15: Dashboard completeness**
*For any* dashboard view, it should contain key metrics, recent insights (from the past 7 days), and priority recommendations (sorted by severity/impact).
**Validates: Requirements 7.1**

**Property 16: Insight filtering correctness**
*For any* set of insights and any filter criteria (product ID, category, or time period), the filtered results should only include insights that match all specified filter criteria.
**Validates: Requirements 7.3**

**Property 17: Recommendation status management**
*For any* recommendation, it should be possible to update its status to "accepted", "rejected", or "deferred", and subsequent queries should reflect the updated status.
**Validates: Requirements 7.5**

**Property 18: Export format correctness**
*For any* report or insight data, exports should be available in both PDF and CSV formats, and CSV exports should contain all data fields in a parseable format.
**Validates: Requirements 7.6**

### Security Properties

**Property 19: Role-based access control**
*For any* user with a specific role, they should only be able to access resources and perform operations permitted by that role, and attempts to access unauthorized resources should be denied.
**Validates: Requirements 8.3**

**Property 20: Data deletion completeness**
*For any* retailer data deletion request, all associated sales records, forecasts, recommendations, insights, and reports should be removed from the system.
**Validates: Requirements 8.4**

**Property 21: Audit log completeness**
*For any* data access or modification operation, an audit log entry should be created containing the user ID, operation type, affected resource, timestamp, and operation result.
**Validates: Requirements 8.5**

### API Properties

**Property 22: API response correctness**
*For any* valid API request to any endpoint, the response should be valid JSON format with an appropriate HTTP status code (2xx for success, 4xx for client errors, 5xx for server errors).
**Validates: Requirements 10.1, 10.3**

**Property 23: API authentication enforcement**
*For any* API endpoint, requests without valid authentication (OAuth 2.0 token or API key) should be rejected with 401 Unauthorized status, and requests with valid authentication should be processed.
**Validates: Requirements 10.2**

**Property 24: API rate limiting**
*For any* retailer making API requests, after exceeding 1000 requests within a 1-hour window, subsequent requests should be rejected with 429 Too Many Requests status until the rate limit window resets.
**Validates: Requirements 10.5**

**Property 25: Webhook notification delivery**
*For any* critical alert event (low inventory, significant price change), if webhook integration is configured, a webhook POST request should be sent to the configured endpoint with a payload containing alert details.
**Validates: Requirements 10.6**

## Error Handling

### Error Categories

**Validation Errors**:
- Invalid file format or structure
- Missing required fields
- Data type mismatches
- Constraint violations (price bounds, capacity limits)

**Business Logic Errors**:
- Insufficient historical data for forecasting
- No products found matching filter criteria
- Conflicting constraints (e.g., min_price > max_price)

**System Errors**:
- Database connection failures
- External service timeouts (market data providers)
- File storage errors
- Memory or resource exhaustion

### Error Handling Strategies

**Graceful Degradation**:
- If market trend data is unavailable, pricing recommendations proceed using only internal data
- If forecast generation fails for some products, return partial results with error indicators
- If webhook delivery fails, retry with exponential backoff and log failure

**Error Response Format**:
```python
class ErrorResponse:
    error_code: str  # Machine-readable error code
    message: str  # Human-readable error message
    details: Optional[Dict]  # Additional context (e.g., invalid fields)
    timestamp: datetime
    request_id: str  # For tracing and support
```

**Validation Error Handling**:
- Return 400 Bad Request with detailed field-level errors
- Include suggestions for correction when possible
- Log validation failures for monitoring patterns

**Retry Logic**:
- Transient errors (network timeouts, temporary service unavailability): Retry up to 3 times with exponential backoff
- Permanent errors (authentication failures, invalid data): Fail immediately without retry
- Rate limit errors: Implement client-side backoff

**Logging and Monitoring**:
- All errors logged with severity levels (ERROR, WARNING, INFO)
- Critical errors trigger alerts to operations team
- Error rates monitored with thresholds for automated alerting

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Specific data validation scenarios (empty files, malformed JSON)
- Edge cases (products with exactly 90 days of data, prices at constraint boundaries)
- Error handling paths (database failures, external service timeouts)
- Integration points between services

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random sales data, products, and forecasts to test properties
- Verify properties hold across wide range of inputs (100+ iterations per test)
- Catch edge cases that might not be considered in manual test design

### Property-Based Testing Configuration

**Testing Library**: Hypothesis (Python) for property-based testing

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test tagged with feature name and property number
- Tag format: `# Feature: retail-market-intelligence, Property {N}: {property_text}`

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st

@given(
    sales_data=st.lists(
        st.fixed_dictionaries({
            'product_id': st.text(min_size=1),
            'product_name': st.text(min_size=1),
            'quantity': st.integers(min_value=1),
            'price': st.decimals(min_value=0.01, max_value=10000),
            'transaction_date': st.datetimes(),
            'customer_id': st.text(min_size=1)
        }),
        min_size=1
    )
)
def test_data_validation_completeness(sales_data):
    # Feature: retail-market-intelligence, Property 1: Data validation completeness
    result = validate_sales_data(sales_data)
    assert result.is_valid == True
    assert result.errors == []
```

### Testing Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 25 correctness properties implemented as property tests
- **Integration Test Coverage**: All service-to-service interactions tested
- **End-to-End Test Coverage**: Critical user workflows (upload data → generate forecast → view insights)

### Test Data Management

**Synthetic Data Generation**:
- Generate realistic sales data with seasonal patterns and trends
- Create product catalogs with various categories and price ranges
- Simulate customer behavior patterns (frequency, order value)

**Test Data Isolation**:
- Each test uses isolated database schema or in-memory database
- No shared state between tests
- Cleanup after each test execution

### Performance Testing

While property-based tests focus on correctness, performance requirements (Requirements 9.1-9.5) will be validated through:
- Load testing with Apache JMeter or Locust
- Stress testing to identify breaking points
- Monitoring response times under various load conditions
- Profiling to identify bottlenecks

### Security Testing

Security requirements (Requirements 8.1-8.6) will be validated through:
- Penetration testing for authentication and authorization
- Encryption verification for data at rest and in transit
- Compliance audits for GDPR and CCPA requirements
- Regular security scanning of dependencies

## Implementation Notes

### Forecasting Algorithm Selection

The demand forecasting service will use **Facebook Prophet** as the primary time series forecasting library due to:
- Built-in handling of seasonality and trends
- Robust to missing data and outliers
- Provides confidence intervals automatically
- Well-documented and actively maintained

Alternative: **ARIMA** models for products with stable, non-seasonal demand patterns.

### Price Optimization Approach

Price optimization will use a **price elasticity model**:
1. Calculate elasticity from historical price-demand relationships
2. Use elasticity to estimate demand at different price points
3. Optimize for revenue (price × demand) subject to constraints
4. Consider inventory levels (higher prices for low stock, lower for excess)

### Scalability Considerations

**Horizontal Scaling**:
- All services are stateless and can be scaled independently
- Database read replicas for query-heavy operations
- Caching layer (Redis) for frequently accessed forecasts and recommendations

**Asynchronous Processing**:
- Long-running analytics (weekly reports, bulk forecasts) processed via job queue
- Background workers process jobs with priority levels
- Status tracking for async operations

**Data Partitioning**:
- Sales data partitioned by retailer_id for query isolation
- Time-based partitioning for historical data archival
- Separate read and write paths for analytics vs. transactional operations

### Monitoring and Observability

**Metrics to Track**:
- Request latency (p50, p95, p99)
- Error rates by service and endpoint
- Forecast accuracy over time (MAE, RMSE)
- Recommendation acceptance rates
- Data processing throughput

**Logging Strategy**:
- Structured logging (JSON format) for easy parsing
- Correlation IDs for request tracing across services
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Centralized log aggregation (e.g., ELK stack)

**Alerting**:
- Error rate thresholds (>5% errors trigger alert)
- Latency thresholds (p95 > 5 seconds trigger alert)
- Data quality issues (high validation failure rates)
- System health (CPU, memory, disk usage)
