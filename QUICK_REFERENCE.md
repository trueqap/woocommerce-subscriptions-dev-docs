# Quick Reference Guide

Fast reference for the most common WooCommerce Subscriptions operations.

## 📖 Documentation Navigation

- **Main Page:** [README.md](README.md)
- **All Hooks:** [docs/hooks/README.md](docs/hooks/README.md)
- **API Reference:** [docs/api-reference/core-classes.md](docs/api-reference/core-classes.md)
- **Data Queries:** [docs/guides/data-retrieval-queries.md](docs/guides/data-retrieval-queries.md)

---

## 🔍 Getting Data

### Get User's Subscriptions
```php
// All subscriptions
$subscriptions = wcs_get_users_subscriptions( $user_id );

// Active only
$active = wcs_get_users_subscriptions( $user_id );
foreach ( $active as $subscription ) {
    if ( $subscription->has_status( 'active' ) ) {
        // Process active subscription
    }
}
```

### Get Subscription by ID
```php
$subscription = wcs_get_subscription( $subscription_id );

if ( $subscription ) {
    $status = $subscription->get_status();
    $total = $subscription->get_total();
    $next_payment = $subscription->get_date( 'next_payment' );
}
```

### Query Subscriptions
```php
// By status
$subscriptions = wcs_get_subscriptions( array(
    'subscription_status' => 'active',
) );

// By product
$subscriptions = wcs_get_subscriptions( array(
    'product_id' => 123,
) );

// By customer
$subscriptions = wcs_get_subscriptions( array(
    'customer_id' => 456,
) );

// Complex query
$subscriptions = wcs_get_subscriptions( array(
    'subscription_status' => array( 'active', 'pending' ),
    'product_id' => 123,
    'customer_id' => 456,
    'subscriptions_per_page' => 20,
    'offset' => 0,
) );
```

### Get Subscription Items (Products)
```php
$subscription = wcs_get_subscription( $subscription_id );
$items = $subscription->get_items();

foreach ( $items as $item ) {
    $product = $item->get_product();
    $product_name = $product->get_name();
    $quantity = $item->get_quantity();
    $total = $item->get_total();
}
```

### Get Subscription Dates
```php
$subscription = wcs_get_subscription( $subscription_id );

$start_date = $subscription->get_date( 'start' );
$next_payment = $subscription->get_date( 'next_payment' );
$trial_end = $subscription->get_date( 'trial_end' );
$end_date = $subscription->get_date( 'end' );
$last_payment = $subscription->get_date( 'last_order_date_created' );
```

### Get Related Orders
```php
$subscription = wcs_get_subscription( $subscription_id );

// Parent order
$parent_order_id = $subscription->get_parent_id();

// All related orders
$related_orders = $subscription->get_related_orders();

// Renewal orders only
$renewal_orders = $subscription->get_related_orders( 'renewal' );

// Switch orders only
$switch_orders = $subscription->get_related_orders( 'switch' );
```

---

## 🔄 Common Hooks

### Subscription Status Changes
```php
// Any status change
add_action( 'woocommerce_subscription_status_updated', function( $subscription, $new_status, $old_status ) {
    // Your code here
}, 10, 3 );

// Specific status (active, cancelled, on-hold, expired, etc.)
add_action( 'woocommerce_subscription_status_active', function( $subscription ) {
    // Subscription activated
}, 10, 1 );

// Status transitions
add_action( 'woocommerce_subscription_status_pending_to_active', function( $subscription ) {
    // Moved from pending to active
}, 10, 1 );
```

### Payment Events
```php
// Payment completed
add_action( 'woocommerce_subscription_payment_complete', function( $subscription ) {
    // Payment successful
}, 10, 1 );

// Payment failed
add_action( 'woocommerce_subscription_payment_failed', function( $subscription ) {
    // Payment failed
}, 10, 1 );

// Renewal payment completed
add_action( 'woocommerce_subscription_renewal_payment_complete', function( $subscription, $order ) {
    // Renewal payment successful
}, 10, 2 );
```

### Subscription Lifecycle
```php
// New subscription created
add_action( 'woocommerce_new_subscription', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );
}, 10, 1 );

// Subscription deleted
add_action( 'woocommerce_subscription_deleted', function( $subscription_id ) {
    // Subscription was deleted
}, 10, 1 );
```

### Renewal Orders
```php
// Renewal order created
add_filter( 'wcs_renewal_order_created', function( $order, $subscription ) {
    // Customize renewal order
    return $order;
}, 10, 2 );

// Before renewal setup in cart
add_action( 'wcs_before_renewal_setup_cart_subscriptions', function() {
    // Runs before renewal items added to cart
}, 10 );
```

### Product Prices
```php
// Modify subscription price string
add_filter( 'woocommerce_subscriptions_product_price_string', function( $price_string, $product, $include ) {
    // Customize price display
    return $price_string;
}, 10, 3 );

// Modify product price
add_filter( 'woocommerce_subscriptions_product_price', function( $price, $product ) {
    // Modify price
    return $price;
}, 10, 2 );
```

---

## 🛠️ Common Operations

### Check if Product is Subscription
```php
if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    // It's a subscription product
}
```

### Check if Order Contains Subscriptions
```php
if ( wcs_order_contains_subscription( $order ) ) {
    // Order contains subscriptions
}
```

### Get Product Subscription Details
```php
$product_id = 123;
$product = wc_get_product( $product_id );

$price = WC_Subscriptions_Product::get_price( $product );
$sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );
$period = WC_Subscriptions_Product::get_period( $product ); // day, week, month, year
$interval = WC_Subscriptions_Product::get_interval( $product ); // 1, 2, 3, etc.
$length = WC_Subscriptions_Product::get_length( $product ); // 0 = never expires
$trial_length = WC_Subscriptions_Product::get_trial_length( $product );
$trial_period = WC_Subscriptions_Product::get_trial_period( $product );
```

### Update Subscription
```php
$subscription = wcs_get_subscription( $subscription_id );

// Update status
$subscription->update_status( 'on-hold', 'Customer requested pause' );

// Update dates
$subscription->update_dates( array(
    'next_payment' => '2024-12-01 00:00:00',
) );

// Update meta
$subscription->update_meta_data( 'custom_field', 'value' );
$subscription->save();
```

### Create Manual Subscription
```php
$subscription = wcs_create_subscription( array(
    'customer_id' => $user_id,
    'billing_period' => 'month',
    'billing_interval' => 1,
    'start_date' => current_time( 'mysql' ),
) );

// Add product
$product_id = 123;
$subscription->add_product( wc_get_product( $product_id ), 1 );

// Calculate totals
$subscription->calculate_totals();
```

---

## 🎯 Useful Helper Functions

### User Functions
```php
// Check if user has any subscriptions
$has_subscription = wcs_user_has_subscription( $user_id );

// Check if user has subscription to product
$has_product = wcs_user_has_subscription( $user_id, $product_id, 'active' );

// Get subscription count
$subscriptions = wcs_get_users_subscriptions( $user_id );
$count = count( $subscriptions );
```

### Date Functions
```php
// Format date for display
$formatted = wcs_get_date_to_display( $date, $format );

// Check if subscription has trial
if ( $subscription->get_trial_period() ) {
    // Has trial
}

// Check if payment is due
$next_payment = $subscription->get_time( 'next_payment' );
if ( $next_payment && $next_payment < time() ) {
    // Payment is overdue
}
```

### Cart Functions
```php
// Check if cart contains subscription
if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
    // Cart has subscription products
}

// Get recurring cart totals
$recurring_carts = WC()->cart->recurring_carts;
foreach ( $recurring_carts as $recurring_cart ) {
    $recurring_total = $recurring_cart->get_total();
}
```

---

## 📚 Where to Find More

### Need to Extract Specific Data?
➡️ See [docs/guides/data-retrieval-queries.md](docs/guides/data-retrieval-queries.md)
- 180+ query examples
- All getter methods
- Complex queries
- Performance tips

### Need a Specific Hook?
➡️ See [docs/hooks/README.md](docs/hooks/README.md)
- 800+ hooks documented
- Organized by category
- File locations
- Working examples

### Need API Documentation?
➡️ See [docs/api-reference/core-classes.md](docs/api-reference/core-classes.md)
- 6 core classes
- 150+ methods
- Complete parameter docs
- Usage examples

---

## 🔗 Official Resources

- [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/)
- [Official Documentation](https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/)
- [REST API Docs](https://woocommerce.github.io/subscriptions-rest-api-docs/)

---

**Version:** WooCommerce Subscriptions 8.1.0
**Last Updated:** 2025-11-21
