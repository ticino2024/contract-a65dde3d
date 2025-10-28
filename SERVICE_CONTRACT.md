# E-Commerce Platform Service Contract

**Document Version:** 1.0  
**Last Updated:** 2025-10-28  
**Status:** Production-Ready

---

## 1. Service Overview

### 1.1 Service Name
**ShopHub E-Commerce Platform**

### 1.2 Service Description
ShopHub is a comprehensive e-commerce platform designed to provide end-to-end online shopping capabilities with advanced inventory management, secure payment processing, and real-time order tracking. The platform enables businesses to manage their online store operations efficiently while providing customers with a seamless shopping experience.

### 1.3 Business Objectives
- Enable businesses to establish and operate online stores with minimal technical expertise
- Provide real-time inventory synchronization across multiple sales channels
- Process payments securely through multiple payment gateways
- Deliver transparent order tracking from purchase to delivery
- Reduce operational overhead through automated inventory and order management
- Achieve 99.9% uptime with sub-second response times

### 1.4 Target Audience
- **Primary Users:**
  - Small to medium-sized businesses seeking to expand online
  - Enterprise retailers requiring advanced inventory management
  - Marketplace operators managing multiple vendors
  
- **End Customers:**
  - Online shoppers seeking secure and convenient purchasing experiences
  - Businesses procuring products in bulk

### 1.5 Key Features and Capabilities
- **Product Management:** Multi-variant products, categories, tags, and search
- **Inventory Management:** Real-time stock tracking, low-stock alerts, multi-warehouse support
- **Shopping Cart:** Persistent carts, guest checkout, cart abandonment recovery
- **Payment Processing:** Multiple payment gateways (Stripe, PayPal), secure tokenization
- **Order Management:** Order lifecycle tracking, status updates, fulfillment workflows
- **User Management:** Customer accounts, order history, wishlists, saved addresses
- **Admin Dashboard:** Analytics, reporting, inventory control, order processing
- **AI Shopping Assistant:** Conversational agent for product recommendations and support

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end
    
    subgraph "API Gateway Layer"
        GATEWAY[API Gateway / Load Balancer]
    end
    
    subgraph "Application Layer"
        AUTH[Authentication Service]
        PRODUCT[Product Service]
        INVENTORY[Inventory Service]
        CART[Cart Service]
        ORDER[Order Service]
        PAYMENT[Payment Service]
        NOTIFICATION[Notification Service]
        AGENT[AI Shopping Assistant]
    end
    
    subgraph "Data Layer"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis Cache)]
        S3[Object Storage - S3]
    end
    
    subgraph "External Services"
        STRIPE[Stripe API]
        PAYPAL[PayPal API]
        SHIPPO[Shippo Shipping API]
        SENDGRID[SendGrid Email]
    end
    
    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> AUTH
    GATEWAY --> PRODUCT
    GATEWAY --> INVENTORY
    GATEWAY --> CART
    GATEWAY --> ORDER
    GATEWAY --> PAYMENT
    GATEWAY --> AGENT
    
    AUTH --> POSTGRES
    AUTH --> REDIS
    PRODUCT --> POSTGRES
    PRODUCT --> REDIS
    PRODUCT --> S3
    INVENTORY --> POSTGRES
    INVENTORY --> REDIS
    CART --> REDIS
    ORDER --> POSTGRES
    ORDER --> REDIS
    ORDER --> NOTIFICATION
    PAYMENT --> POSTGRES
    PAYMENT --> STRIPE
    PAYMENT --> PAYPAL
    NOTIFICATION --> SENDGRID
    AGENT --> PRODUCT
    AGENT --> ORDER
    AGENT --> INVENTORY
```

### 2.2 Component Breakdown

#### 2.2.1 Frontend Components
- **Technology:** React 18.x with TypeScript
- **State Management:** Redux Toolkit + RTK Query
- **UI Framework:** Material-UI (MUI) v5
- **Build Tool:** Vite 5.x
- **Styling:** Emotion (CSS-in-JS)

#### 2.2.2 Backend Components
- **API Framework:** FastAPI 0.110.x (Python 3.11+)
- **Database:** PostgreSQL 16.x
- **Cache:** Redis 7.x
- **Task Queue:** Celery with Redis broker
- **Authentication:** JWT with OAuth2 support

#### 2.2.3 Agent Components
- **Framework:** LangChain 0.1.x
- **LLM Provider:** OpenAI GPT-4
- **Vector Store:** Pinecone (for product embeddings)
- **Integration:** WebSocket for real-time conversations

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | UI Framework |
| Frontend | TypeScript | 5.3+ | Type Safety |
| Frontend | Redux Toolkit | 2.0+ | State Management |
| Frontend | Material-UI | 5.14+ | Component Library |
| Backend | Python | 3.11+ | Runtime |
| Backend | FastAPI | 0.110+ | API Framework |
| Backend | PostgreSQL | 16+ | Primary Database |
| Backend | Redis | 7.2+ | Cache & Sessions |
| Backend | Celery | 5.3+ | Background Jobs |
| Agent | LangChain | 0.1+ | AI Framework |
| Agent | OpenAI | 1.12+ | LLM Provider |
| Infrastructure | Docker | 24+ | Containerization |
| Infrastructure | Kubernetes | 1.28+ | Orchestration |
| Infrastructure | AWS | - | Cloud Provider |

### 2.4 Infrastructure Requirements

- **Computing:** 
  - Kubernetes cluster (min 3 nodes, 4 CPU / 16GB RAM each)
  - Auto-scaling enabled (2-10 pods per service)
  
- **Storage:**
  - PostgreSQL RDS (Multi-AZ, 500GB initial, auto-scaling)
  - Redis ElastiCache (Cluster mode, 32GB)
  - S3 bucket for static assets and product images
  
- **Networking:**
  - Application Load Balancer
  - CloudFront CDN for static assets
  - VPC with public/private subnets
  
- **Monitoring:**
  - CloudWatch for logs and metrics
  - DataDog for APM and tracing
  - PagerDuty for incident management

---

## 3. Component Specifications

### 3.1 Frontend Specifications

#### 3.1.1 Pages and Routes

| Route | Component | Description | Auth Required |
|-------|-----------|-------------|---------------|
| `/` | HomePage | Product listings, featured items | No |
| `/products` | ProductListPage | Searchable product catalog | No |
| `/products/:id` | ProductDetailPage | Product details, reviews | No |
| `/cart` | CartPage | Shopping cart management | No |
| `/checkout` | CheckoutPage | Checkout flow | Yes |
| `/orders` | OrderListPage | Customer order history | Yes |
| `/orders/:id` | OrderDetailPage | Order tracking details | Yes |
| `/account` | AccountPage | User profile management | Yes |
| `/admin` | AdminDashboard | Admin control panel | Yes (Admin) |
| `/admin/products` | ProductManagement | Product CRUD operations | Yes (Admin) |
| `/admin/inventory` | InventoryManagement | Stock management | Yes (Admin) |
| `/admin/orders` | OrderManagement | Order processing | Yes (Admin) |

#### 3.1.2 Component Structure

```
src/
├── components/
│   ├── common/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Navigation.tsx
│   │   └── SearchBar.tsx
│   ├── product/
│   │   ├── ProductCard.tsx
│   │   ├── ProductGrid.tsx
│   │   ├── ProductFilter.tsx
│   │   └── ProductDetails.tsx
│   ├── cart/
│   │   ├── CartItem.tsx
│   │   ├── CartSummary.tsx
│   │   └── CartDrawer.tsx
│   ├── checkout/
│   │   ├── CheckoutStepper.tsx
│   │   ├── ShippingForm.tsx
│   │   ├── PaymentForm.tsx
│   │   └── OrderReview.tsx
│   ├── order/
│   │   ├── OrderCard.tsx
│   │   ├── OrderTimeline.tsx
│   │   └── TrackingMap.tsx
│   └── agent/
│       ├── ChatWidget.tsx
│       ├── MessageBubble.tsx
│       └── ProductRecommendation.tsx
├── pages/
├── store/
│   ├── slices/
│   │   ├── authSlice.ts
│   │   ├── cartSlice.ts
│   │   ├── productSlice.ts
│   │   └── orderSlice.ts
│   └── api/
│       ├── authApi.ts
│       ├── productApi.ts
│       ├── cartApi.ts
│       └── orderApi.ts
├── hooks/
├── utils/
└── types/
```

#### 3.1.3 State Management Approach

**Global State (Redux):**
- User authentication state
- Shopping cart contents
- Current order checkout data
- UI preferences (theme, language)

**Server State (RTK Query):**
- Product listings and details
- Order history
- Inventory availability
- User profile data

**Local Component State:**
- Form inputs and validation
- Modal visibility
- Temporary UI states

#### 3.1.4 API Integration Patterns

```typescript
// RTK Query API Definition Example
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const productApi = createApi({
  reducerPath: 'productApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/v1',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    },
  }),
  tagTypes: ['Product', 'Inventory'],
  endpoints: (builder) => ({
    getProducts: builder.query({
      query: (params) => ({
        url: '/products',
        params,
      }),
      providesTags: ['Product'],
    }),
    getProductById: builder.query({
      query: (id) => `/products/${id}`,
      providesTags: (result, error, id) => [{ type: 'Product', id }],
    }),
    // ... more endpoints
  }),
});
```

### 3.2 Backend Specifications

#### 3.2.1 API Structure

```
app/
├── api/
│   ├── v1/
│   │   ├── endpoints/
│   │   │   ├── auth.py
│   │   │   ├── products.py
│   │   │   ├── inventory.py
│   │   │   ├── cart.py
│   │   │   ├── orders.py
│   │   │   ├── payments.py
│   │   │   └── users.py
│   │   └── api.py
├── core/
│   ├── config.py
│   ├── security.py
│   └── dependencies.py
├── db/
│   ├── models.py
│   ├── session.py
│   └── base.py
├── schemas/
│   ├── product.py
│   ├── order.py
│   ├── user.py
│   └── payment.py
├── services/
│   ├── product_service.py
│   ├── inventory_service.py
│   ├── order_service.py
│   └── payment_service.py
├── tasks/
│   ├── celery_app.py
│   ├── inventory_sync.py
│   └── order_notifications.py
└── main.py
```

#### 3.2.2 Database Schema Design

**Entity Relationship Diagram:**

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ CART : has
    USER ||--o{ ADDRESS : has
    USER ||--o{ PAYMENT_METHOD : has
    
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    PRODUCT }o--o{ CATEGORY : belongs_to
    
    PRODUCT_VARIANT ||--o{ CART_ITEM : contains
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : contains
    PRODUCT_VARIANT ||--|| INVENTORY : tracks
    
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--|| PAYMENT : has
    ORDER ||--|| SHIPMENT : has
    ORDER ||--o{ ORDER_STATUS_HISTORY : has
    
    CART ||--o{ CART_ITEM : contains
```

#### 3.2.3 Authentication and Authorization Strategy

**Authentication:**
- JWT-based authentication with access and refresh tokens
- Access token expiry: 15 minutes
- Refresh token expiry: 7 days
- OAuth2 support for Google, Facebook login
- Password hashing: bcrypt with salt rounds = 12

**Authorization:**
- Role-Based Access Control (RBAC)
- Roles: Customer, Vendor, Admin, Super Admin
- Permission groups: product_read, product_write, order_manage, inventory_manage

**Implementation:**
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

async def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        if user_id is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    # Fetch user from database
    return user

async def require_admin(current_user: User = Depends(get_current_user)):
    if not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Admin access required")
    return current_user
```

#### 3.2.4 Caching Strategy

**Cache Layers:**

1. **Application Cache (Redis):**
   - Product listings: TTL 5 minutes
   - Product details: TTL 10 minutes
   - Category data: TTL 1 hour
   - User sessions: TTL 24 hours
   - Shopping carts: TTL 30 days

2. **Database Query Cache:**
   - Frequently accessed queries cached at ORM level
   - Invalidation on write operations

3. **CDN Cache:**
   - Product images: TTL 1 week
   - Static assets: TTL 1 month

**Cache Invalidation:**
```python
from redis import Redis
from typing import List

class CacheService:
    def __init__(self, redis_client: Redis):
        self.redis = redis_client
    
    async def invalidate_product_cache(self, product_id: int):
        """Invalidate all caches related to a product"""
        keys_to_delete = [
            f"product:{product_id}",
            f"product:variants:{product_id}",
            "products:list:*",  # All listing pages
            f"inventory:{product_id}",
        ]
        for key_pattern in keys_to_delete:
            if "*" in key_pattern:
                keys = self.redis.keys(key_pattern)
                if keys:
                    self.redis.delete(*keys)
            else:
                self.redis.delete(key_pattern)
```

#### 3.2.5 Background Job Processing

**Celery Tasks:**

1. **Inventory Synchronization:**
   - Schedule: Every 5 minutes
   - Purpose: Sync inventory across warehouses
   
2. **Order Status Updates:**
   - Schedule: Event-driven
   - Purpose: Update order status from shipping providers
   
3. **Email Notifications:**
   - Schedule: Real-time queue
   - Purpose: Order confirmations, shipping updates
   
4. **Low Stock Alerts:**
   - Schedule: Daily at 9 AM
   - Purpose: Notify admins of low stock items
   
5. **Cart Abandonment:**
   - Schedule: Every hour
   - Purpose: Send recovery emails for abandoned carts

**Task Implementation:**
```python
from celery import Celery
from datetime import datetime, timedelta

celery_app = Celery('tasks', broker='redis://localhost:6379/0')

@celery_app.task
def sync_inventory():
    """Sync inventory levels across all warehouses"""
    # Implementation
    pass

@celery_app.task
def send_order_confirmation_email(order_id: int):
    """Send order confirmation email"""
    # Implementation
    pass

@celery_app.task
def check_abandoned_carts():
    """Find carts abandoned > 24 hours and send recovery email"""
    cutoff_time = datetime.utcnow() - timedelta(hours=24)
    # Query and process abandoned carts
    pass
```

### 3.3 Agent Specifications

#### 3.3.1 Agent Purpose and Capabilities

**Name:** ShopBot - AI Shopping Assistant

**Core Capabilities:**
1. Product recommendations based on user preferences
2. Natural language product search
3. Answer product-related questions
4. Order status inquiries
5. Inventory availability checks
6. Size and fit recommendations
7. Price comparison and deal alerts
8. Guided shopping experience

#### 3.3.2 Agent Architecture

```mermaid
graph LR
    USER[User Input] --> PARSER[Intent Parser]
    PARSER --> ROUTER[Router]
    
    ROUTER --> SEARCH[Product Search Tool]
    ROUTER --> ORDER[Order Status Tool]
    ROUTER --> RECOMMEND[Recommendation Tool]
    ROUTER --> INVENTORY[Inventory Check Tool]
    
    SEARCH --> DB[(Database)]
    ORDER --> DB
    RECOMMEND --> VECTOR[Vector Store]
    INVENTORY --> DB
    
    SEARCH --> LLM[LLM GPT-4]
    ORDER --> LLM
    RECOMMEND --> LLM
    INVENTORY --> LLM
    
    LLM --> RESPONSE[Response Generator]
    RESPONSE --> USER
```

#### 3.3.3 Integration Points

**WebSocket Connection:**
```typescript
// Frontend WebSocket Integration
import { io } from 'socket.io-client';

const socket = io('wss://api.shophub.com/agent', {
  auth: {
    token: authToken,
  },
});

socket.on('connect', () => {
  console.log('Connected to ShopBot');
});

socket.on('message', (data) => {
  // Handle agent response
  displayMessage(data);
});

function sendMessage(message: string) {
  socket.emit('user_message', {
    text: message,
    timestamp: new Date().toISOString(),
  });
}
```

**Backend Integration:**
```python
from langchain.agents import initialize_agent, Tool
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory

class ShopBotAgent:
    def __init__(self, db_session, user_id: str):
        self.db = db_session
        self.user_id = user_id
        self.llm = ChatOpenAI(model="gpt-4", temperature=0.7)
        self.memory = ConversationBufferMemory()
        
        tools = [
            Tool(
                name="ProductSearch",
                func=self.search_products,
                description="Search for products by name, category, or features"
            ),
            Tool(
                name="CheckOrderStatus",
                func=self.check_order_status,
                description="Check the status of a user's order by order ID"
            ),
            Tool(
                name="GetRecommendations",
                func=self.get_recommendations,
                description="Get personalized product recommendations"
            ),
            Tool(
                name="CheckInventory",
                func=self.check_inventory,
                description="Check if a product is in stock"
            ),
        ]
        
        self.agent = initialize_agent(
            tools, 
            self.llm, 
            agent="conversational-react-description",
            memory=self.memory,
            verbose=True
        )
    
    async def process_message(self, message: str) -> str:
        response = await self.agent.arun(message)
        return response
```

#### 3.3.4 Conversation Flow Design

**Conversation States:**
1. **Greeting:** Welcome message and capability introduction
2. **Intent Recognition:** Understand user's goal
3. **Information Gathering:** Collect necessary details
4. **Action Execution:** Execute tools and retrieve data
5. **Response Delivery:** Present results conversationally
6. **Follow-up:** Offer additional assistance

**Sample Conversation Flow:**
```
User: "I'm looking for running shoes under $100"

Agent: [Intent: Product Search]
      [Action: search_products(category="shoes", type="running", max_price=100)]
      
      "I found 12 running shoes under $100. Here are the top 3:
      1. Nike Revolution 6 - $75 (4.5★)
      2. Adidas Lite Racer - $65 (4.3★)
      3. ASICS Gel-Venture 8 - $85 (4.6★)
      
      Would you like to see more details about any of these?"

User: "Tell me more about the ASICS"

Agent: [Action: get_product_details(product_id=3)]
      
      "The ASICS Gel-Venture 8 is a trail running shoe with:
      • GEL technology for shock absorption
      • Durable rubber outsole
      • Available in sizes 7-13
      • In stock: 45 units
      • Colors: Black, Blue, Grey
      
      Would you like to add it to your cart?"
```

---

## 4. Data Models

### 4.1 User Entity

```python
from sqlalchemy import Column, Integer, String, Boolean, DateTime, Enum
from sqlalchemy.orm import relationship
from datetime import datetime
import enum

class UserRole(enum.Enum):
    CUSTOMER = "customer"
    VENDOR = "vendor"
    ADMIN = "admin"
    SUPER_ADMIN = "super_admin"

class User(Base):
    __tablename__ = "users"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Authentication
    email = Column(String(255), unique=True, index=True, nullable=False)
    hashed_password = Column(String(255), nullable=False)
    is_active = Column(Boolean, default=True)
    is_verified = Column(Boolean, default=False)
    
    # Profile
    first_name = Column(String(100), nullable=False)
    last_name = Column(String(100), nullable=False)
    phone = Column(String(20), nullable=True)
    
    # Authorization
    role = Column(Enum(UserRole), default=UserRole.CUSTOMER)
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    last_login = Column(DateTime, nullable=True)
    
    # Relationships
    addresses = relationship("Address", back_populates="user", cascade="all, delete-orphan")
    orders = relationship("Order", back_populates="user")
    cart = relationship("Cart", back_populates="user", uselist=False)
    payment_methods = relationship("PaymentMethod", back_populates="user")
    
    # Indexes
    __table_args__ = (
        Index('idx_user_email', 'email'),
        Index('idx_user_role', 'role'),
    )
```

**Validation Rules:**
- Email: Must be valid format, unique
- Password: Min 8 chars, 1 uppercase, 1 lowercase, 1 number, 1 special char
- Phone: Optional, E.164 format
- First/Last Name: 1-100 characters, no special chars except hyphen/apostrophe

### 4.2 Product Entity

```python
from sqlalchemy import Column, Integer, String, Text, Numeric, Boolean, DateTime, ForeignKey, Table
from sqlalchemy.orm import relationship
from decimal import Decimal

# Association table for Product-Category many-to-many
product_categories = Table(
    'product_categories',
    Base.metadata,
    Column('product_id', Integer, ForeignKey('products.id')),
    Column('category_id', Integer, ForeignKey('categories.id'))
)

class Product(Base):
    __tablename__ = "products"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Basic Information
    name = Column(String(255), nullable=False, index=True)
    slug = Column(String(255), unique=True, index=True, nullable=False)
    description = Column(Text, nullable=False)
    short_description = Column(String(500), nullable=True)
    
    # Brand
    brand = Column(String(100), nullable=True, index=True)
    manufacturer = Column(String(100), nullable=True)
    
    # SKU
    sku = Column(String(50), unique=True, index=True, nullable=False)
    
    # Status
    is_active = Column(Boolean, default=True, index=True)
    is_featured = Column(Boolean, default=False)
    
    # SEO
    meta_title = Column(String(255), nullable=True)
    meta_description = Column(String(500), nullable=True)
    meta_keywords = Column(String(255), nullable=True)
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    variants = relationship("ProductVariant", back_populates="product", cascade="all, delete-orphan")
    images = relationship("ProductImage", back_populates="product", cascade="all, delete-orphan")
    categories = relationship("Category", secondary=product_categories, back_populates="products")
    
    # Indexes
    __table_args__ = (
        Index('idx_product_name', 'name'),
        Index('idx_product_brand', 'brand'),
        Index('idx_product_active', 'is_active'),
    )
```

**Validation Rules:**
- Name: 3-255 characters, required
- Slug: Auto-generated from name, URL-safe, unique
- SKU: 3-50 characters, alphanumeric with hyphens, unique
- Description: 10-10000 characters
- Price: Must be >= 0, max 2 decimal places

### 4.3 Product Variant Entity

```python
class ProductVariant(Base):
    __tablename__ = "product_variants"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign Key
    product_id = Column(Integer, ForeignKey("products.id"), nullable=False, index=True)
    
    # Variant Details
    sku = Column(String(50), unique=True, index=True, nullable=False)
    name = Column(String(255), nullable=False)  # e.g., "Large / Red"
    
    # Pricing
    price = Column(Numeric(10, 2), nullable=False)
    compare_at_price = Column(Numeric(10, 2), nullable=True)  # Original price for discounts
    cost_price = Column(Numeric(10, 2), nullable=True)  # Cost to business
    
    # Variant Attributes
    size = Column(String(50), nullable=True)
    color = Column(String(50), nullable=True)
    material = Column(String(50), nullable=True)
    
    # Physical Properties
    weight = Column(Numeric(8, 2), nullable=True)  # in grams
    length = Column(Numeric(8, 2), nullable=True)  # in cm
    width = Column(Numeric(8, 2), nullable=True)   # in cm
    height = Column(Numeric(8, 2), nullable=True)  # in cm
    
    # Barcode
    barcode = Column(String(50), unique=True, nullable=True)
    
    # Status
    is_active = Column(Boolean, default=True)
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    product = relationship("Product", back_populates="variants")
    inventory = relationship("Inventory", back_populates="variant", uselist=False)
    cart_items = relationship("CartItem", back_populates="variant")
    order_items = relationship("OrderItem", back_populates="variant")
    
    # Indexes
    __table_args__ = (
        Index('idx_variant_product', 'product_id'),
        Index('idx_variant_sku', 'sku'),
    )
```

### 4.4 Inventory Entity

```python
class Inventory(Base):
    __tablename__ = "inventory"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign Key
    variant_id = Column(Integer, ForeignKey("product_variants.id"), unique=True, nullable=False)
    warehouse_id = Column(Integer, ForeignKey("warehouses.id"), nullable=False)
    
    # Stock Levels
    quantity_available = Column(Integer, default=0, nullable=False)
    quantity_reserved = Column(Integer, default=0, nullable=False)  # In carts/pending orders
    quantity_incoming = Column(Integer, default=0, nullable=False)  # Purchase orders
    
    # Thresholds
    low_stock_threshold = Column(Integer, default=10, nullable=False)
    reorder_point = Column(Integer, default=20, nullable=False)
    reorder_quantity = Column(Integer, default=50, nullable=False)
    
    # Status
    is_tracked = Column(Boolean, default=True)  # If False, show as "In Stock" always
    allow_backorder = Column(Boolean, default=False)
    
    # Timestamps
    last_restocked_at = Column(DateTime, nullable=True)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    variant = relationship("ProductVariant", back_populates="inventory")
    warehouse = relationship("Warehouse")
    
    # Computed property
    @property
    def quantity_on_hand(self):
        return self.quantity_available + self.quantity_reserved
    
    @property
    def is_low_stock(self):
        return self.quantity_available <= self.low_stock_threshold
    
    @property
    def is_in_stock(self):
        if not self.is_tracked:
            return True
        return self.quantity_available > 0 or self.allow_backorder
```

**Validation Rules:**
- Quantities: Must be >= 0
- Thresholds: low_stock < reorder_point < reorder_quantity
- Reserved quantity: Cannot exceed available quantity

### 4.5 Order Entity

```python
class OrderStatus(enum.Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    PROCESSING = "processing"
    SHIPPED = "shipped"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"
    REFUNDED = "refunded"

class Order(Base):
    __tablename__ = "orders"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Order Number (user-facing)
    order_number = Column(String(20), unique=True, index=True, nullable=False)
    
    # Foreign Keys
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False, index=True)
    shipping_address_id = Column(Integer, ForeignKey("addresses.id"), nullable=False)
    billing_address_id = Column(Integer, ForeignKey("addresses.id"), nullable=False)
    
    # Order Status
    status = Column(Enum(OrderStatus), default=OrderStatus.PENDING, index=True)
    
    # Financial
    subtotal = Column(Numeric(10, 2), nullable=False)
    tax_amount = Column(Numeric(10, 2), default=0)
    shipping_amount = Column(Numeric(10, 2), default=0)
    discount_amount = Column(Numeric(10, 2), default=0)
    total_amount = Column(Numeric(10, 2), nullable=False)
    
    # Currency
    currency = Column(String(3), default="USD")
    
    # Discount/Coupon
    coupon_code = Column(String(50), nullable=True)
    
    # Notes
    customer_notes = Column(Text, nullable=True)
    admin_notes = Column(Text, nullable=True)
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow, index=True)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    confirmed_at = Column(DateTime, nullable=True)
    shipped_at = Column(DateTime, nullable=True)
    delivered_at = Column(DateTime, nullable=True)
    
    # Relationships
    user = relationship("User", back_populates="orders")
    items = relationship("OrderItem", back_populates="order", cascade="all, delete-orphan")
    payment = relationship("Payment", back_populates="order", uselist=False)
    shipment = relationship("Shipment", back_populates="order", uselist=False)
    shipping_address = relationship("Address", foreign_keys=[shipping_address_id])
    billing_address = relationship("Address", foreign_keys=[billing_address_id])
    status_history = relationship("OrderStatusHistory", back_populates="order")
    
    # Indexes
    __table_args__ = (
        Index('idx_order_user', 'user_id'),
        Index('idx_order_status', 'status'),
        Index('idx_order_created', 'created_at'),
    )
```

**Validation Rules:**
- Order number: Format ORD-YYYYMMDD-XXXX (auto-generated)
- Amounts: Must be >= 0
- Total: Must equal subtotal + tax + shipping - discount
- Status transitions: Must follow valid flow (pending → confirmed → processing → shipped → delivered)

### 4.6 Cart Entity

```python
class Cart(Base):
    __tablename__ = "carts"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign Key
    user_id = Column(Integer, ForeignKey("users.id"), unique=True, nullable=True)  # Null for guest carts
    
    # Guest Session
    session_id = Column(String(255), unique=True, nullable=True, index=True)  # For guest users
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    expires_at = Column(DateTime, nullable=True)  # Auto-cleanup old guest carts
    
    # Relationships
    user = relationship("User", back_populates="cart")
    items = relationship("CartItem", back_populates="cart", cascade="all, delete-orphan")
    
    @property
    def total_items(self):
        return sum(item.quantity for item in self.items)
    
    @property
    def subtotal(self):
        return sum(item.variant.price * item.quantity for item in self.items)
```

### 4.7 Payment Entity

```python
class PaymentStatus(enum.Enum):
    PENDING = "pending"
    AUTHORIZED = "authorized"
    CAPTURED = "captured"
    FAILED = "failed"
    REFUNDED = "refunded"
    PARTIALLY_REFUNDED = "partially_refunded"

class PaymentMethod(enum.Enum):
    CREDIT_CARD = "credit_card"
    DEBIT_CARD = "debit_card"
    PAYPAL = "paypal"
    BANK_TRANSFER = "bank_transfer"

class Payment(Base):
    __tablename__ = "payments"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # Foreign Key
    order_id = Column(Integer, ForeignKey("orders.id"), unique=True, nullable=False)
    
    # Payment Details
    payment_method = Column(Enum(PaymentMethod), nullable=False)
    payment_status = Column(Enum(PaymentStatus), default=PaymentStatus.PENDING)
    
    # Amount
    amount = Column(Numeric(10, 2), nullable=False)
    currency = Column(String(3), default="USD")
    
    # Gateway Details
    gateway = Column(String(50), nullable=False)  # stripe, paypal, etc.
    transaction_id = Column(String(255), unique=True, nullable=True)  # Gateway transaction ID
    authorization_code = Column(String(100), nullable=True)
    
    # Card Details (last 4 digits only)
    card_last_four = Column(String(4), nullable=True)
    card_brand = Column(String(20), nullable=True)  # Visa, Mastercard, etc.
    
    # Status
    is_successful = Column(Boolean, default=False)
    failure_reason = Column(Text, nullable=True)
    
    # Timestamps
    created_at = Column(DateTime, default=datetime.utcnow)
    authorized_at = Column(DateTime, nullable=True)
    captured_at = Column(DateTime, nullable=True)
    
    # Relationships
    order = relationship("Order", back_populates="payment")
    
    # Indexes
    __table_args__ = (
        Index('idx_payment_order', 'order_id'),
        Index('idx_payment_transaction', 'transaction_id'),
    )
```

### 4.8 Additional Entities

**Category Entity:**
```python
class Category(Base):
    __tablename__ = "categories"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    slug = Column(String(100), unique=True, nullable=False)
    description = Column(Text, nullable=True)
    parent_id = Column(Integer, ForeignKey("categories.id"), nullable=True)
    image_url = Column(String(500), nullable=True)
    is_active = Column(Boolean, default=True)
    sort_order = Column(Integer, default=0)
    
    # Relationships
    products = relationship("Product", secondary=product_categories, back_populates="categories")
    parent = relationship("Category", remote_side=[id], backref="children")
```

**Address Entity:**
```python
class Address(Base):
    __tablename__ = "addresses"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    
    # Address Details
    full_name = Column(String(200), nullable=False)
    phone = Column(String(20), nullable=False)
    address_line1 = Column(String(255), nullable=False)
    address_line2 = Column(String(255), nullable=True)
    city = Column(String(100), nullable=False)
    state = Column(String(100), nullable=False)
    postal_code = Column(String(20), nullable=False)
    country = Column(String(2), nullable=False)  # ISO 3166-1 alpha-2
    
    # Flags
    is_default_shipping = Column(Boolean, default=False)
    is_default_billing = Column(Boolean, default=False)
    
    # Relationships
    user = relationship("User", back_populates="addresses")
```

---

## 5. API Specifications

### 5.1 Authentication Endpoints

#### POST /api/v1/auth/register
Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "role": "customer",
  "created_at": "2025-10-28T10:30:00Z",
  "is_verified": false
}
```

**Error Responses:**
- `400 Bad Request`: Invalid input data or email already exists
- `422 Unprocessable Entity`: Validation errors

---

#### POST /api/v1/auth/login
Authenticate user and receive JWT tokens.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 900,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "role": "customer"
  }
}
```

**Error Responses:**
- `401 Unauthorized`: Invalid credentials
- `403 Forbidden`: Account not activated

---

### 5.2 Product Endpoints

#### GET /api/v1/products
Retrieve paginated list of products.

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| page | integer | No | Page number (default: 1) |
| limit | integer | No | Items per page (default: 20, max: 100) |
| category | string | No | Filter by category slug |
| search | string | No | Search query (name, description) |
| min_price | decimal | No | Minimum price filter |
| max_price | decimal | No | Maximum price filter |
| brand | string | No | Filter by brand |
| sort | string | No | Sort order: `price_asc`, `price_desc`, `name`, `created_desc` |
| in_stock | boolean | No | Show only in-stock products |

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Nike Air Max 270",
      "slug": "nike-air-max-270",
      "brand": "Nike",
      "short_description": "Comfortable running shoes with Air cushioning",
      "price_range": {
        "min": 120.00,
        "max": 150.00
      },
      "images": [
        {
          "id": 1,
          "url": "https://cdn.shophub.com/products/nike-air-max-270-1.jpg",
          "alt": "Nike Air Max 270",
          "is_primary": true
        }
      ],
      "is_in_stock": true,
      "categories": [
        {
          "id": 2,
          "name": "Running Shoes",
          "slug": "running-shoes"
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total_items": 156,
    "total_pages": 8,
    "has_next": true,
    "has_prev": false
  }
}
```

---

#### GET /api/v1/products/{id}
Retrieve detailed information about a specific product.

**Path Parameters:**
- `id` (integer): Product ID

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Nike Air Max 270",
  "slug": "nike-air-max-270",
  "sku": "NIKE-AM270",
  "brand": "Nike",
  "description": "The Nike Air Max 270 delivers visible cushioning underfoot...",
  "short_description": "Comfortable running shoes with Air cushioning",
  "variants": [
    {
      "id": 1,
      "sku": "NIKE-AM270-BLK-10",
      "name": "Size 10 / Black",
      "price": 150.00,
      "compare_at_price": 180.00,
      "size": "10",
      "color": "Black",
      "inventory": {
        "quantity_available": 15,
        "is_in_stock": true,
        "is_low_stock": false
      }
    },
    {
      "id": 2,
      "sku": "NIKE-AM270-WHT-10",
      "name": "Size 10 / White",
      "price": 150.00,
      "compare_at_price": null,
      "size": "10",
      "color": "White",
      "inventory": {
        "quantity_available": 8,
        "is_in_stock": true,
        "is_low_stock": true
      }
    }
  ],
  "images": [
    {
      "id": 1,
      "url": "https://cdn.shophub.com/products/nike-air-max-270-1.jpg",
      "alt": "Nike Air Max 270 - Front View",
      "is_primary": true,
      "sort_order": 1
    }
  ],
  "categories": [
    {
      "id": 2,
      "name": "Running Shoes",
      "slug": "running-shoes"
    }
  ],
  "is_active": true,
  "is_featured": true,
  "created_at": "2025-09-15T08:00:00Z"
}
```

**Error Responses:**
- `404 Not Found`: Product does not exist

---

### 5.3 Cart Endpoints

#### GET /api/v1/cart
Retrieve current user's shopping cart.

**Authentication:** Required

**Response (200 OK):**
```json
{
  "id": 123,
  "user_id": 1,
  "items": [
    {
      "id": 1,
      "variant": {
        "id": 5,
        "name": "Size 10 / Black",
        "sku": "NIKE-AM270-BLK-10",
        "price": 150.00,
        "product": {
          "id": 1,
          "name": "Nike Air Max 270",
          "slug": "nike-air-max-270",
          "image": "https://cdn.shophub.com/products/nike-air-max-270-1.jpg"
        }
      },
      "quantity": 2,
      "line_total": 300.00
    }
  ],
  "total_items": 2,
  "subtotal": 300.00,
  "created_at": "2025-10-28T10:00:00Z",
  "updated_at": "2025-10-28T11:00:00Z"
}
```

---

#### POST /api/v1/cart/items
Add item to cart or update quantity if already exists.

**Authentication:** Optional (guest carts supported via session)

**Request Body:**
```json
{
  "variant_id": 5,
  "quantity": 2
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "variant_id": 5,
  "quantity": 2,
  "line_total": 300.00,
  "added_at": "2025-10-28T11:00:00Z"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid variant ID or quantity
- `409 Conflict`: Insufficient inventory

---

#### PUT /api/v1/cart/items/{item_id}
Update cart item quantity.

**Request Body:**
```json
{
  "quantity": 3
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "variant_id": 5,
  "quantity": 3,
  "line_total": 450.00,
  "updated_at": "2025-10-28T11:30:00Z"
}
```

---

#### DELETE /api/v1/cart/items/{item_id}
Remove item from cart.

**Response (204 No Content)**

---

### 5.4 Order Endpoints

#### POST /api/v1/orders
Create new order from cart.

**Authentication:** Required

**Request Body:**
```json
{
  "shipping_address_id": 1,
  "billing_address_id": 1,
  "payment_method": "credit_card",
  "payment_token": "tok_1234567890",
  "coupon_code": "SAVE10",
  "customer_notes": "Please deliver after 5 PM"
}
```

**Response (201 Created):**
```json
{
  "id": 456,
  "order_number": "ORD-20251028-0456",
  "status": "pending",
  "items": [
    {
      "id": 1,
      "variant": {
        "id": 5,
        "name": "Size 10 / Black",
        "product_name": "Nike Air Max 270"
      },
      "quantity": 2,
      "price": 150.00,
      "line_total": 300.00
    }
  ],
  "subtotal": 300.00,
  "tax_amount": 24.00,
  "shipping_amount": 10.00,
  "discount_amount": 30.00,
  "total_amount": 304.00,
  "currency": "USD",
  "shipping_address": {
    "full_name": "John Doe",
    "address_line1": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "US"
  },
  "payment": {
    "id": 789,
    "payment_method": "credit_card",
    "payment_status": "authorized",
    "amount": 304.00
  },
  "created_at": "2025-10-28T12:00:00Z"
}
```

**Error Responses:**
- `400 Bad Request`: Invalid payment token or address
- `402 Payment Required`: Payment failed
- `409 Conflict`: Cart empty or items out of stock

---

#### GET /api/v1/orders
List user's orders.

**Authentication:** Required

**Query Parameters:**
- `page` (integer): Page number
- `limit` (integer): Items per page
- `status` (string): Filter by status

**Response (200 OK):**
```json
{
  "data": [
    {
      "id": 456,
      "order_number": "ORD-20251028-0456",
      "status": "shipped",
      "total_amount": 304.00,
      "currency": "USD",
      "items_count": 2,
      "created_at": "2025-10-28T12:00:00Z",
      "shipped_at": "2025-10-29T10:00:00Z",
      "estimated_delivery": "2025-11-02T23:59:59Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total_items": 5,
    "total_pages": 1
  }
}
```

---

#### GET /api/v1/orders/{order_id}
Get detailed order information with tracking.

**Authentication:** Required (own orders only)

**Response (200 OK):**
```json
{
  "id": 456,
  "order_number": "ORD-20251028-0456",
  "status": "shipped",
  "items": [...],
  "subtotal": 300.00,
  "tax_amount": 24.00,
  "shipping_amount": 10.00,
  "discount_amount": 30.00,
  "total_amount": 304.00,
  "shipping_address": {...},
  "billing_address": {...},
  "payment": {
    "payment_method": "credit_card",
    "payment_status": "captured",
    "card_last_four": "4242",
    "card_brand": "Visa"
  },
  "shipment": {
    "carrier": "UPS",
    "tracking_number": "1Z999AA10123456784",
    "tracking_url": "https://www.ups.com/track?tracknum=1Z999AA10123456784",
    "shipped_at": "2025-10-29T10:00:00Z",
    "estimated_delivery": "2025-11-02T23:59:59Z"
  },
  "status_history": [
    {
      "status": "pending",
      "timestamp": "2025-10-28T12:00:00Z"
    },
    {
      "status": "confirmed",
      "timestamp": "2025-10-28T12:05:00Z"
    },
    {
      "status": "processing",
      "timestamp": "2025-10-29T09:00:00Z"
    },
    {
      "status": "shipped",
      "timestamp": "2025-10-29T10:00:00Z"
    }
  ],
  "created_at": "2025-10-28T12:00:00Z"
}
```

---

### 5.5 Admin Endpoints

#### GET /api/v1/admin/inventory
Get inventory levels across all products.

**Authentication:** Required (Admin role)

**Query Parameters:**
- `low_stock` (boolean): Show only low stock items
- `warehouse_id` (integer): Filter by warehouse

**Response (200 OK):**
```json
{
  "data": [
    {
      "variant_id": 5,
      "product_name": "Nike Air Max 270",
      "variant_name": "Size 10 / Black",
      "sku": "NIKE-AM270-BLK-10",
      "warehouse": "Main Warehouse",
      "quantity_available": 8,
      "quantity_reserved": 5,
      "quantity_on_hand": 13,
      "low_stock_threshold": 10,
      "is_low_stock": true,
      "reorder_point": 20,
      "last_restocked_at": "2025-10-25T08:00:00Z"
    }
  ],
  "pagination": {...}
}
```

---

#### PUT /api/v1/admin/inventory/{variant_id}
Update inventory levels.

**Authentication:** Required (Admin role)

**Request Body:**
```json
{
  "quantity_adjustment": 50,
  "adjustment_reason": "Restock from supplier"
}
```

**Response (200 OK):**
```json
{
  "variant_id": 5,
  "quantity_available": 58,
  "quantity_reserved": 5,
  "quantity_on_hand": 63,
  "updated_at": "2025-10-28T14:00:00Z"
}
```

---

### 5.6 Rate Limiting

All API endpoints are rate-limited to ensure fair usage:

| Endpoint Type | Rate Limit | Window |
|--------------|------------|--------|
| Authentication | 5 requests | 1 minute |
| Read Operations (GET) | 100 requests | 1 minute |
| Write Operations (POST/PUT/DELETE) | 30 requests | 1 minute |
| Admin Operations | 200 requests | 1 minute |
| Search | 20 requests | 1 minute |

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1698500400
```

**Error Response (429 Too Many Requests):**
```json
{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please try again later.",
  "retry_after": 60
}
```

---

## 6. Non-Functional Requirements

### 6.1 Performance Requirements

**Response Time Targets:**
- API endpoint response: < 200ms (p95)
- Page load time: < 2 seconds
- Search results: < 500ms
- Payment processing: < 3 seconds
- Database queries: < 50ms (p95)

**Throughput:**
- Support 10,000 concurrent users
- Handle 100,000 requests per minute
- Process 500 orders per minute during peak

**Resource Utilization:**
- CPU utilization: < 70% average
- Memory utilization: < 80% average
- Database connections: < 80% of pool

### 6.2 Security Requirements

**Authentication & Authorization:**
- JWT tokens with RS256 signing
- Token rotation every 15 minutes
- Refresh token rotation on use
- Multi-factor authentication support
- Role-based access control (RBAC)

**Data Protection:**
- TLS 1.3 for all communications
- Encryption at rest using AES-256
- PCI DSS Level 1 compliance for payment data
- No storage of full credit card numbers
- Password hashing with bcrypt (cost factor 12)

**Security Headers:**
```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
```

**Input Validation:**
- Server-side validation for all inputs
- SQL injection prevention via parameterized queries
- XSS prevention via output encoding
- CSRF protection for state-changing operations
- Request size limits (max 10MB)

**Audit Logging:**
- Log all authentication attempts
- Log all administrative actions
- Log all payment transactions
- Log all data modifications
- Retention period: 7 years for financial data, 90 days for operational logs

### 6.3 Scalability Requirements

**Horizontal Scaling:**
- Stateless application servers
- Auto-scaling based on CPU/memory metrics
- Scale out: Add pod when CPU > 70%
- Scale in: Remove pod when CPU < 30%
- Min pods: 2, Max pods: 10

**Database Scaling:**
- Read replicas for read-heavy operations
- Connection pooling (max 100 connections per pod)
- Query caching for frequently accessed data
- Partitioning for large tables (orders, logs)

**Caching Strategy:**
- L1 Cache: In-memory application cache (5 min TTL)
- L2 Cache: Redis distributed cache (15 min TTL)
- L3 Cache: CDN for static assets (7 days TTL)

### 6.4 Availability & Reliability

**Uptime Target:** 99.9% (43.8 minutes downtime per month)

**High Availability:**
- Multi-AZ deployment
- Database failover: < 60 seconds
- Load balancer health checks every 10 seconds
- Circuit breaker pattern for external services
- Graceful degradation when dependencies fail

**Backup & Recovery:**
- Database backups: Automated daily, retained 30 days
- Point-in-time recovery: 5-minute granularity
- Disaster recovery: RTO 4 hours, RPO 15 minutes
- Regular disaster recovery drills (quarterly)

**Error Handling:**
- Retry logic with exponential backoff
- Dead letter queues for failed messages
- Automatic alerts for error rate > 1%
- Circuit breaker opens after 5 consecutive failures

### 6.5 Monitoring & Observability

**Metrics Collection:**
- Application metrics (requests, latency, errors)
- Infrastructure metrics (CPU, memory, disk, network)
- Business metrics (orders, revenue, conversion rate)
- Custom metrics via Prometheus

**Logging:**
- Structured JSON logging
- Centralized log aggregation (ELK stack)
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Correlation IDs for distributed tracing

**Alerting:**
- Critical: Page immediately (24/7)
  - Service down
  - Payment gateway failure
  - Database connection loss
  
- Warning: Notify during business hours
  - High error rate (> 1%)
  - Slow response times (> 1s)
  - Low inventory alerts
  
- Info: Dashboard only
  - Deployment notifications
  - Scheduled maintenance

**Dashboards:**
- System health overview
- Application performance (APM)
- Business KPIs
- Error tracking
- User activity

### 6.6 Testing Requirements

**Unit Testing:**
- Coverage target: > 80%
- Run on every commit
- Fast execution (< 5 minutes)

**Integration Testing:**
- API endpoint testing
- Database integration
- External service mocks
- Run on pull requests

**End-to-End Testing:**
- Critical user flows
  - User registration and login
  - Product search and browse
  - Add to cart and checkout
  - Order tracking
- Run nightly

**Performance Testing:**
- Load testing: Simulate 10,000 concurrent users
- Stress testing: Find breaking point
- Endurance testing: 24-hour sustained load
- Run before major releases

**Security Testing:**
- OWASP Top 10 vulnerability scanning
- Penetration testing (annual)
- Dependency vulnerability scanning (weekly)
- Static code analysis on every commit

---

## 7. Deployment & Operations

### 7.1 Deployment Strategy

**CI/CD Pipeline:**
```mermaid
graph LR
    A[Git Push] --> B[Run Tests]
    B --> C[Build Docker Image]
    C --> D[Security Scan]
    D --> E[Push to Registry]
    E --> F[Deploy to Staging]
    F --> G[Integration Tests]
    G --> H{Manual Approval}
    H -->|Approved| I[Deploy to Production]
    H -->|Rejected| J[Rollback]
```

**Deployment Process:**
1. Code pushed to main branch
2. Automated tests run (unit, integration)
3. Docker image built and tagged
4. Image scanned for vulnerabilities
5. Deploy to staging environment
6. Run smoke tests
7. Manual approval required
8. Blue-green deployment to production
9. Monitor for 15 minutes
10. Automatic rollback if errors detected

**Environments:**
- **Development:** Local developer machines
- **Staging:** Exact production replica for testing
- **Production:** Live environment serving customers

### 7.2 Infrastructure as Code

All infrastructure managed via Terraform:
- VPC and networking
- Kubernetes clusters
- RDS databases
- ElastiCache Redis
- S3 buckets
- Load balancers
- Security groups
- IAM roles

### 7.3 Operational Procedures

**Incident Response:**
1. Alert triggered
2. On-call engineer paged
3. Triage and assess severity
4. Implement temporary mitigation
5. Fix root cause
6. Post-mortem within 48 hours

**Maintenance Windows:**
- Scheduled: Sundays 2-4 AM UTC
- Advance notice: 7 days
- Emergency maintenance: As needed with 2-hour notice

**Database Migrations:**
- Zero-downtime migrations using backward-compatible changes
- Rollback plan required for all migrations
- Run migrations during maintenance window
- Test on staging first

---

## 8. Success Criteria

### 8.1 Technical Metrics

- API response time p95 < 200ms ✅
- Page load time < 2 seconds ✅
- 99.9% uptime ✅
- Zero critical security vulnerabilities ✅
- Test coverage > 80% ✅
- Build time < 10 minutes ✅
- Deployment frequency: Multiple per day ✅

### 8.2 Business Metrics

- Support 10,000 concurrent users ✅
- Process 500 orders/minute ✅
- Order completion rate > 85% ✅
- Cart abandonment rate < 70% ✅
- Customer satisfaction score > 4.5/5 ✅
- Time to market: 6 months ✅

### 8.3 User Experience Metrics

- Mobile-responsive design ✅
- Accessibility WCAG 2.1 AA compliance ✅
- Search results relevance > 90% ✅
- Checkout completion in < 3 minutes ✅
- Agent response time < 2 seconds ✅

---

## 9. Assumptions & Constraints

### 9.1 Assumptions

- Users have modern web browsers (last 2 versions)
- Average product catalog: 10,000 products
- Average order size: 3-5 items
- Peak traffic: 3x average during sales events
- Customer support available during business hours
- Payment gateways have 99.9% uptime

### 9.2 Technical Constraints

- Must support US, Canada, and UK initially
- Must integrate with existing ERP system via REST API
- Must support Stripe and PayPal (other gateways future)
- Must comply with GDPR, CCPA data regulations
- Budget: $50,000/month for infrastructure
- Team: 2 frontend, 2 backend, 1 DevOps, 1 QA

### 9.3 Out of Scope (Phase 1)

- Mobile native apps (iOS/Android)
- Multi-vendor marketplace
- Subscription/recurring orders
- Loyalty/rewards program
- Product reviews and ratings
- Social media integration
- International shipping zones (beyond US/CA/UK)

---

## 10. Future Enhancements

### Phase 2 (6-12 months):
- Mobile apps (iOS, Android)
- Product reviews and ratings
- Advanced search with filters
- Wishlist functionality
- Social login (Google, Facebook, Apple)
- Email marketing integration
- Advanced analytics dashboard

### Phase 3 (12-18 months):
- Multi-vendor marketplace
- Subscription products
- Loyalty program
- Augmented reality product preview
- Voice commerce integration
- International expansion (EU, Asia)
- B2B wholesale portal

---

## Document Control

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-28 | System Architect | Initial document creation |

**Approvals:**

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | TBD | | |
| Technical Lead | TBD | | |
| Security Lead | TBD | | |
| Operations Lead | TBD | | |

**Document Location:**
- Repository: https://github.com/ticino2024/contract-ed6a85d9
- Path: `/workspace/SERVICE_CONTRACT.md`

---

**END OF DOCUMENT**
