# Guides

Step-by-step tutorials and best practices for working with WooCommerce Subscriptions.

## 🎯 Featured Guide

### **[Data Retrieval & Queries](data-retrieval-queries.md)** ⭐ NEW!
**Complete guide to extracting and querying subscription data**

Learn how to retrieve ANY data from subscriptions with 180+ working code examples:

#### What's Covered:

1. **Getting User Subscriptions**
   - Get all subscriptions for a user
   - Filter by status (active, cancelled, pending, etc.)
   - Get subscription count
   - Check if user has subscriptions

2. **Getting Subscription Data**
   - Get subscription by ID
   - Get all subscription details (dates, status, totals)
   - Get subscription items (products)
   - Get meta data and custom fields
   - Get payment methods and billing info

3. **Querying Subscriptions**
   - Query by date range
   - Query by status
   - Query by product
   - Query by customer
   - Complex multi-criteria queries
   - Performance-optimized queries

4. **Getting Related Orders**
   - Get parent orders
   - Get renewal orders
   - Get switch orders
   - Get all related orders

5. **Product & Item Data**
   - Get products in subscription
   - Get item quantities and totals
   - Get item meta data
   - Check if product is subscription type

6. **Customer/User Data**
   - Get user's active subscriptions
   - Get subscription history
   - Check permissions
   - Get payment methods

7. **Date & Schedule Data**
   - Get next payment date
   - Get trial end date
   - Get expiration date
   - Calculate dates
   - Check date conditions

8. **Financial Data**
   - Get recurring totals
   - Get sign-up fees
   - Calculate next payment amount
   - Get total paid to date
   - Calculate proration
   - Get payment counts

**Perfect for:** Developers building custom subscription features, reports, integrations, or admin tools.

---

## Available Guides

### Basic Guides (Coming Soon)
- `creating-subscription-products.md` - How to create and configure subscription products
- `managing-subscriptions.md` - Managing subscription lifecycle
- `subscription-payments.md` - Working with recurring payments
- `customer-management.md` - Managing subscription customers

### Integration Guides (Coming Soon)
- `payment-gateway-integration.md` - Integrating payment gateways
- `custom-product-types.md` - Creating custom subscription product types
- `third-party-integration.md` - Integrating with third-party services

### Best Practices (Coming Soon)
- `error-handling.md` - Proper error handling techniques
- `testing-subscriptions.md` - Testing subscription workflows
- `security-best-practices.md` - Security considerations
- `performance-optimization.md` - Optimizing subscription performance

---

## How to Use These Guides

Each guide is self-contained and includes:
- Clear objectives
- Prerequisites
- Step-by-step instructions
- Code examples
- Common pitfalls to avoid
- Related resources

---

## Quick Examples from Data Retrieval Guide

### Get All Active Subscriptions for a User
```php
$user_id = 123;
$subscriptions = wcs_get_users_subscriptions( $user_id );

foreach ( $subscriptions as $subscription ) {
    if ( $subscription->has_status( 'active' ) ) {
        echo $subscription->get_id();
    }
}
```

### Get Products in a Subscription
```php
$subscription = wcs_get_subscription( $subscription_id );
$items = $subscription->get_items();

foreach ( $items as $item ) {
    $product = $item->get_product();
    echo $product->get_name();
}
```

### Query Subscriptions by Product
```php
$product_id = 456;
$subscriptions = wcs_get_subscriptions( array(
    'product_id' => $product_id,
    'subscription_status' => 'active',
) );
```

See the [Data Retrieval & Queries Guide](data-retrieval-queries.md) for 180+ more examples!
