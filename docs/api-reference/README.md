# API Reference

Complete API documentation for WooCommerce Subscriptions extension (v8.1.0).

## 📋 Content Overview

### ✨ Core Classes Documentation
**File:** [core-classes.md](core-classes.md)

Detailed documentation for 6 core classes with **150+ methods** total:

#### 1. **WC_Subscription** (50+ methods)
The main subscription object class. Extends WC_Order.

**Main areas:**
- Constructor and basic operations
- Date management (get/update/calculate dates)
- Payment handling (payment methods, tokens)
- Status management (status transitions)
- Related orders (renewals, switches)
- Meta data and properties
- Validation and helper methods

**Example methods:**
- `get_date()` - Get any date
- `update_dates()` - Update dates
- `update_status()` - Change status
- `calculate_date()` - Calculate next date
- `get_related_orders()` - Get related orders

#### 2. **WC_Subscriptions_Manager** (20+ methods)
Subscription lifecycle and operations management.

**Main areas:**
- Subscription queries (get subscriptions)
- User subscriptions
- Status transitions (activation, cancellation, etc.)
- Payment processing
- Scheduled actions

**Example methods:**
- `get_users_subscriptions()` - Get user subscriptions
- `activate_subscriptions_for_order()` - Activate based on order
- `process_subscription_payment_failure_on_order()` - Handle payment failure

#### 3. **WC_Subscriptions_Product** (15+ methods)
Subscription product management - static methods.

**Main areas:**
- Product validation (is subscription?)
- Price getters (regular, sale, sign-up fee)
- Period getters (interval, period, length)
- Trial getters (trial length, period)
- Product metadata
- Price string formatting

**Example methods:**
- `is_subscription()` - Check product type
- `get_price()` - Get product price
- `get_period()` - Get billing period
- `get_sign_up_fee()` - Get sign-up fee
- `get_price_string()` - Get formatted price string

#### 4. **WC_Subscriptions_Cart** (30+ methods)
Cart and checkout subscription operations - static methods.

**Main areas:**
- Cart detection (contains subscription?)
- Recurring total calculations
- Trial period handling
- Sign-up fee calculations
- Shipping management
- Cart display methods

**Example methods:**
- `cart_contains_subscription()` - Is subscription in cart?
- `get_recurring_cart_key()` - Get recurring cart identifier
- `calculate_subscription_totals()` - Calculate totals
- `get_cart_subscription_string()` - Get display string

#### 5. **WC_Subscriptions_Order** (20+ methods)
Order and subscription relationships - static methods.

**Main areas:**
- Order validation (is renewal, is switch?)
- Subscription data extraction from orders
- Total calculations
- User order queries
- Order-subscription relationships

**Example methods:**
- `get_subscriptions_for_order()` - Get order subscriptions
- `get_total_initial_payment()` - Get initial payment
- `get_meta()` - Get subscription meta from order

#### 6. **WC_Subscriptions_Renewal_Order** (8 methods)
Renewal order processing and lifecycle.

**Main areas:**
- Renewal payment processing
- Order lifecycle management
- Subscription synchronization
- Date management

**Example methods:**
- `create_renewal_order()` - Create renewal order
- `process_renewal_payment()` - Process payment

---

### REST API Documentation
**File:** [rest-api.md](rest-api.md)

Complete REST API documentation with cURL, JavaScript, and PHP examples.

#### Endpoints
- **POST** `/wp-json/wc/v3/subscriptions` - Create subscription
- **GET** `/wp-json/wc/v3/subscriptions` - List subscriptions
- **GET** `/wp-json/wc/v3/subscriptions/<id>` - Get subscription
- **PUT** `/wp-json/wc/v3/subscriptions/<id>` - Update subscription
- **DELETE** `/wp-json/wc/v3/subscriptions/<id>` - Delete subscription
- **POST** `/wp-json/wc/v3/subscriptions/batch` - Batch operations
- **POST** `/wp-json/wc/v3/subscriptions/<id>/notes` - Create note
- **GET** `/wp-json/wc/v3/subscriptions/<id>/orders` - Get related orders

#### Authentication
- API Key-based authentication
- Standard WordPress REST API methods
- Generate credentials via WooCommerce account settings

#### Requirements
- WooCommerce Subscriptions 3.1+
- WooCommerce 3.7+
- WordPress 4.4+
- Pretty permalinks enabled
- HTTPS recommended

---

## 📚 Related Documentation

### Hooks Reference
The [Hooks](../hooks/) section contains detailed documentation of **800+ hooks**:
- Lifecycle hooks
- Payment hooks
- Product hooks
- Cart hooks
- Date hooks
- And many more...

### Data Retrieval Guide
The [Data Retrieval Guide](../guides/data-retrieval-queries.md) contains **180+ query examples**:
- Get user subscriptions
- Query by status, product, customer
- Get subscription items
- Access financial data
- Work with dates

---

## 🎯 API Conventions

### Naming Conventions
- **Classes:** `WC_Subscription*` or `WCS_*` prefix
- **Methods:** `snake_case` format
- **Properties:** `snake_case` format
- **Hooks:** `woocommerce_subscription_*` or `wcs_*` prefix

### Coding Standards
- Follow WordPress Coding Standards
- WooCommerce coding conventions
- Type hints where possible (PHP 7.4+)
- DocBlock comments for all public methods

### Return Values
- **Boolean** - Success/failure operations
- **Object** - Subscription, Order objects
- **Array** - Multiple results
- **null** - Not found
- **WP_Error** - Error cases (in some scenarios)

### Error Handling
- Exceptions for critical errors
- WP_Error objects for validation errors
- Minimize silent failures
- Use proper logging

---

## 💡 Usage Tips

### Object-Oriented Approach
```php
// Get subscription object
$subscription = wcs_get_subscription( $subscription_id );

// Call methods
if ( $subscription && $subscription->has_status( 'active' ) ) {
    $next_payment = $subscription->get_date( 'next_payment' );
}
```

### Static Methods
```php
// Use static helpers
if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    $price = WC_Subscriptions_Product::get_price( $product );
}
```

### Hooks Integration
```php
// Use hooks with API methods
add_action( 'woocommerce_subscription_status_updated', function( $subscription, $new_status, $old_status ) {
    // Use API methods
    $user_id = $subscription->get_user_id();
    $next_payment = $subscription->get_date( 'next_payment' );
}, 10, 3 );
```

### REST API Usage
```php
// Create subscription via REST API
$response = wp_remote_post( 'https://example.com/wp-json/wc/v3/subscriptions', array(
    'headers' => array(
        'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' ),
        'Content-Type' => 'application/json'
    ),
    'body' => json_encode( array(
        'customer_id' => 1,
        'billing_period' => 'month',
        'line_items' => array(
            array( 'product_id' => 123, 'quantity' => 1 )
        )
    ) )
) );
```

---

## 🔗 Sources

- [Official Documentation](https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/)
- [REST API Documentation](https://woocommerce.github.io/subscriptions-rest-api-docs/)
- [WooCommerce API](https://woocommerce.github.io/code-reference/)
- [WordPress Developer Resources](https://developer.wordpress.org/)

---

**Version:** WooCommerce Subscriptions 8.1.0
**PHP Minimum:** 7.4
**WooCommerce Minimum:** 10.2.0
**WordPress Minimum:** 5.6+
