# Data Retrieval & Queries Guide

A comprehensive guide covering every method to extract and query subscription data in WooCommerce Subscriptions.

---

## Table of Contents

1. [Getting User Subscriptions](#1-getting-user-subscriptions)
2. [Getting Subscription Data](#2-getting-subscription-data)
3. [Querying Subscriptions](#3-querying-subscriptions)
4. [Getting Related Orders](#4-getting-related-orders)
5. [Product & Item Data](#5-product--item-data)
6. [Customer/User Data](#6-customeruser-data)
7. [Date & Schedule Data](#7-date--schedule-data)
8. [Financial Data](#8-financial-data)

---

## 1. Getting User Subscriptions

### Get All Subscriptions for a User

**Function:** `wcs_get_users_subscriptions()`

```php
// Get subscriptions for current user
$subscriptions = wcs_get_users_subscriptions();

// Get subscriptions for specific user
$user_id = 123;
$subscriptions = wcs_get_users_subscriptions( $user_id );

// Returns: Array of WC_Subscription objects keyed by subscription ID
foreach ( $subscriptions as $subscription_id => $subscription ) {
    echo $subscription->get_status();
}
```

**Parameters:**
- `$user_id` (int) - Optional. User ID. Defaults to current user (0).

**Returns:** Array of `WC_Subscription` objects keyed by subscription ID.

**Common Use Cases:**
```php
// Display user's subscriptions on account page
$subscriptions = wcs_get_users_subscriptions( get_current_user_id() );

// Get subscriptions for admin view
$customer_id = 456;
$subscriptions = wcs_get_users_subscriptions( $customer_id );
```

---

### Check if User Has Subscription

**Function:** `wcs_user_has_subscription()`

```php
// Check if user has any subscription
$has_subscription = wcs_user_has_subscription( $user_id );

// Check if user has subscription to specific product
$has_product = wcs_user_has_subscription( $user_id, $product_id );

// Check if user has active subscription
$has_active = wcs_user_has_subscription( $user_id, 0, 'active' );

// Check if user has active subscription to specific product
$has_active_product = wcs_user_has_subscription( $user_id, $product_id, 'active' );

// Check multiple statuses
$has_active_or_pending = wcs_user_has_subscription(
    $user_id,
    $product_id,
    array( 'active', 'pending' )
);
```

**Parameters:**
- `$user_id` (int) - Optional. User ID. Default 0 (current user).
- `$product_id` (int) - Optional. Product ID. Default 0 (any product).
- `$status` (string|array) - Optional. Status or array of statuses. Default 'any'.

**Returns:** `bool` - True if user has matching subscription.

**Common Use Cases:**
```php
// Content restriction
if ( wcs_user_has_subscription( 0, 0, 'active' ) ) {
    // Show premium content
}

// Product-specific access
if ( wcs_user_has_subscription( get_current_user_id(), 789, 'active' ) ) {
    // Grant access to course
}

// Check before allowing action
if ( ! wcs_user_has_subscription( $user_id, 0, array( 'active', 'pending' ) ) ) {
    // Redirect to subscription page
}
```

---

### Get Subscription Count

```php
$user_id = 123;
$subscriptions = wcs_get_users_subscriptions( $user_id );
$count = count( $subscriptions );

// Count by status
$active_count = 0;
foreach ( $subscriptions as $subscription ) {
    if ( $subscription->has_status( 'active' ) ) {
        $active_count++;
    }
}
```

---

### Filter Subscriptions by Status

```php
$user_id = 123;
$all_subscriptions = wcs_get_users_subscriptions( $user_id );

// Get only active subscriptions
$active_subscriptions = array_filter( $all_subscriptions, function( $subscription ) {
    return $subscription->has_status( 'active' );
});

// Get subscriptions by multiple statuses
$valid_subscriptions = array_filter( $all_subscriptions, function( $subscription ) {
    return $subscription->has_status( array( 'active', 'pending', 'on-hold' ) );
});

// Get cancelled or expired
$ended_subscriptions = array_filter( $all_subscriptions, function( $subscription ) {
    return $subscription->has_status( array( 'cancelled', 'expired' ) );
});
```

---

## 2. Getting Subscription Data

### Get Subscription by ID

**Function:** `wcs_get_subscription()`

```php
// Get subscription by ID
$subscription_id = 789;
$subscription = wcs_get_subscription( $subscription_id );

if ( $subscription ) {
    echo $subscription->get_status();
}

// From a WC_Subscription object (ensures fresh data)
$subscription = wcs_get_subscription( $subscription );
```

**Parameters:**
- `$the_subscription` (mixed) - Subscription ID or WC_Subscription object.

**Returns:** `WC_Subscription|false` - Subscription object or false if not found.

**Error Handling:**
```php
$subscription = wcs_get_subscription( $subscription_id );

if ( ! $subscription ) {
    // Handle error: subscription not found
    wp_die( 'Subscription not found' );
}

// Verify it's a subscription
if ( ! wcs_is_subscription( $subscription ) ) {
    // Not a valid subscription
}
```

---

### Get Subscription Details

```php
$subscription = wcs_get_subscription( $subscription_id );

// Basic Information
$status = $subscription->get_status();                    // 'active', 'on-hold', etc.
$customer_id = $subscription->get_user_id();              // User ID
$parent_order_id = $subscription->get_parent_id();        // Parent order ID
$payment_method = $subscription->get_payment_method();    // Gateway ID
$payment_method_title = $subscription->get_payment_method_title();

// Billing Information
$billing_period = $subscription->get_billing_period();    // 'day', 'week', 'month', 'year'
$billing_interval = $subscription->get_billing_interval(); // 1, 2, 3, etc.
$currency = $subscription->get_currency();                // 'USD', 'EUR', etc.

// Trial Information
$trial_period = $subscription->get_trial_period();        // 'day', 'week', 'month', 'year'

// Manual Renewal
$is_manual = $subscription->is_manual();                  // true/false
$requires_manual = $subscription->get_requires_manual_renewal(); // true/false
```

**Advanced Details:**
```php
// Order Information
$order_key = $subscription->get_order_key();
$order_number = $subscription->get_order_number();
$created_via = $subscription->get_created_via();          // 'checkout', 'admin', etc.
$date_created = $subscription->get_date_created();        // WC_DateTime object

// Suspension Count
$suspension_count = $subscription->get_suspension_count();

// Check if subscription needs payment
$needs_payment = $subscription->needs_payment();          // true/false

// Get edit URL (admin)
$edit_url = $subscription->get_edit_order_url();
```

---

### Get Subscription Items (Products)

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get all line items
$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    // Item details
    $product_id = $item->get_product_id();
    $variation_id = $item->get_variation_id();
    $quantity = $item->get_quantity();
    $product_name = $item->get_name();

    // Get product object
    $product = $item->get_product();

    if ( $product ) {
        $product_type = $product->get_type();
        $sku = $product->get_sku();
    }

    // Item totals
    $subtotal = $item->get_subtotal();
    $total = $item->get_total();
    $tax = $item->get_total_tax();
}
```

**Get Specific Item Types:**
```php
// Get line items only
$line_items = $subscription->get_items( 'line_item' );

// Get fees
$fees = $subscription->get_items( 'fee' );

// Get shipping
$shipping = $subscription->get_items( 'shipping' );

// Get taxes
$taxes = $subscription->get_items( 'tax' );

// Get coupons
$coupons = $subscription->get_items( 'coupon' );

// Get multiple types
$items = $subscription->get_items( array( 'line_item', 'fee', 'shipping' ) );
```

---

### Get Subscription Meta Data

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get single meta value
$custom_field = $subscription->get_meta( 'custom_field_key' );

// Get with default if not exists
$custom_field = $subscription->get_meta( 'custom_field_key', true, 'default_value' );

// Get all meta data
$meta_data = $subscription->get_meta_data();

foreach ( $meta_data as $meta ) {
    $key = $meta->key;
    $value = $meta->value;
}

// Check if meta exists
$has_meta = $subscription->meta_exists( 'custom_key' );

// Update meta
$subscription->update_meta_data( 'custom_key', 'new_value' );
$subscription->save();

// Delete meta
$subscription->delete_meta_data( 'custom_key' );
$subscription->save();
```

---

### Get Payment Method Details

```php
$subscription = wcs_get_subscription( $subscription_id );

// Payment method ID (gateway slug)
$payment_method = $subscription->get_payment_method();    // 'stripe', 'paypal', etc.

// Payment method title
$payment_method_title = $subscription->get_payment_method_title();

// Get payment gateway object
$payment_gateway = wc_get_payment_gateway_by_order( $subscription );

if ( $payment_gateway ) {
    $gateway_title = $payment_gateway->get_title();
    $gateway_description = $payment_gateway->get_description();
}

// Check payment method support
$supports_date_changes = $subscription->payment_method_supports( 'subscription_date_changes' );
$supports_amount_changes = $subscription->payment_method_supports( 'subscription_amount_changes' );
$supports_cancellation = $subscription->payment_method_supports( 'subscription_cancellation' );
$supports_suspension = $subscription->payment_method_supports( 'subscription_suspension' );
$supports_reactivation = $subscription->payment_method_supports( 'subscription_reactivation' );

// Get payment method meta
$payment_meta = $subscription->get_payment_method_meta();
```

---

### Get Billing/Shipping Address

```php
$subscription = wcs_get_subscription( $subscription_id );

// Billing Address
$billing_first_name = $subscription->get_billing_first_name();
$billing_last_name = $subscription->get_billing_last_name();
$billing_company = $subscription->get_billing_company();
$billing_address_1 = $subscription->get_billing_address_1();
$billing_address_2 = $subscription->get_billing_address_2();
$billing_city = $subscription->get_billing_city();
$billing_state = $subscription->get_billing_state();
$billing_postcode = $subscription->get_billing_postcode();
$billing_country = $subscription->get_billing_country();
$billing_email = $subscription->get_billing_email();
$billing_phone = $subscription->get_billing_phone();

// Shipping Address
$shipping_first_name = $subscription->get_shipping_first_name();
$shipping_last_name = $subscription->get_shipping_last_name();
$shipping_company = $subscription->get_shipping_company();
$shipping_address_1 = $subscription->get_shipping_address_1();
$shipping_address_2 = $subscription->get_shipping_address_2();
$shipping_city = $subscription->get_shipping_city();
$shipping_state = $subscription->get_shipping_state();
$shipping_postcode = $subscription->get_shipping_postcode();
$shipping_country = $subscription->get_shipping_country();

// Get formatted address
$billing_address = $subscription->get_formatted_billing_address();
$shipping_address = $subscription->get_formatted_shipping_address();

// Get address as array
$billing_array = $subscription->get_address( 'billing' );
$shipping_array = $subscription->get_address( 'shipping' );
```

**Helper Function:**
```php
// Get address using helper function
$billing_address = wcs_get_order_address( $subscription, 'billing' );
$shipping_address = wcs_get_order_address( $subscription, 'shipping' );

// Returns array with keys:
// first_name, last_name, company, address_1, address_2, city, state, postcode, country, email, phone
```

---

## 3. Querying Subscriptions

### Basic Query with wcs_get_subscriptions()

**Function:** `wcs_get_subscriptions()`

```php
// Get all subscriptions
$subscriptions = wcs_get_subscriptions( array() );

// Get 10 most recent subscriptions
$subscriptions = wcs_get_subscriptions( array(
    'subscriptions_per_page' => 10,
    'orderby' => 'start_date',
    'order' => 'DESC',
));

// Get subscriptions with pagination
$subscriptions = wcs_get_subscriptions( array(
    'subscriptions_per_page' => 10,
    'paged' => 2,  // Page 2
));

// Get all subscriptions (no limit)
$subscriptions = wcs_get_subscriptions( array(
    'subscriptions_per_page' => -1,
));
```

**Available Parameters:**
```php
$args = array(
    'subscriptions_per_page' => 10,           // Number to return (-1 for all)
    'paged' => 1,                             // Page number
    'offset' => 0,                            // Number to skip
    'orderby' => 'start_date',                // start_date, trial_end_date, end_date, order_id
    'order' => 'DESC',                        // DESC or ASC
    'customer_id' => 0,                       // Filter by customer
    'product_id' => 0,                        // Filter by product
    'variation_id' => 0,                      // Filter by variation
    'order_id' => 0,                          // Filter by parent order
    'subscription_status' => 'any',           // Status or array of statuses
    'meta_query_relation' => 'AND',           // AND or OR for meta queries
);
```

---

### Query by Status

```php
// Get active subscriptions
$active_subs = wcs_get_subscriptions( array(
    'subscription_status' => 'active',
));

// Get on-hold subscriptions
$on_hold_subs = wcs_get_subscriptions( array(
    'subscription_status' => 'on-hold',
));

// Get multiple statuses
$valid_subs = wcs_get_subscriptions( array(
    'subscription_status' => array( 'active', 'pending' ),
));

// Get cancelled or expired
$ended_subs = wcs_get_subscriptions( array(
    'subscription_status' => array( 'cancelled', 'expired', 'switched' ),
));

// All statuses
$all_subs = wcs_get_subscriptions( array(
    'subscription_status' => 'any',
));
```

**Available Statuses:**
- `active` - Active subscription
- `pending` - Pending activation
- `on-hold` - Suspended/on hold
- `cancelled` - Cancelled by customer or admin
- `expired` - Reached end date
- `pending-cancel` - Pending cancellation at end of prepaid term
- `switched` - Switched to different subscription
- `trash` - In trash

---

### Query by Customer

```php
// Get subscriptions for specific customer
$customer_id = 123;
$subscriptions = wcs_get_subscriptions( array(
    'customer_id' => $customer_id,
));

// Get active subscriptions for customer
$subscriptions = wcs_get_subscriptions( array(
    'customer_id' => $customer_id,
    'subscription_status' => 'active',
));

// Get customer's most recent subscription
$subscriptions = wcs_get_subscriptions( array(
    'customer_id' => $customer_id,
    'subscriptions_per_page' => 1,
    'orderby' => 'start_date',
    'order' => 'DESC',
));
```

---

### Query by Product

```php
// Get subscriptions containing specific product
$product_id = 456;
$subscriptions = wcs_get_subscriptions( array(
    'product_id' => $product_id,
));

// Get active subscriptions for product
$subscriptions = wcs_get_subscriptions( array(
    'product_id' => $product_id,
    'subscription_status' => 'active',
));

// Get subscriptions for specific variation
$variation_id = 789;
$subscriptions = wcs_get_subscriptions( array(
    'variation_id' => $variation_id,
));

// Alternative: wcs_get_subscriptions_for_product()
$subscriptions = wcs_get_subscriptions_for_product( $product_id );

// Get only IDs
$subscription_ids = wcs_get_subscriptions_for_product( $product_id, 'ids' );

// With additional args
$subscriptions = wcs_get_subscriptions_for_product(
    $product_id,
    'subscription', // or 'ids'
    array(
        'subscription_status' => 'active',
        'limit' => 10,
        'offset' => 0,
    )
);
```

---

### Query by Parent Order

```php
// Get subscriptions created from specific order
$order_id = 999;
$subscriptions = wcs_get_subscriptions( array(
    'order_id' => $order_id,
));

// Alternative: wcs_get_subscriptions_for_order()
$subscriptions = wcs_get_subscriptions_for_order( $order_id );

// Get with specific order types
$subscriptions = wcs_get_subscriptions_for_order( $order_id, array(
    'order_type' => array( 'parent', 'switch' ),
));

// Order types:
// 'parent' - Original order that created subscription
// 'renewal' - Renewal orders
// 'resubscribe' - Resubscribe orders
// 'switch' - Switch orders
// 'any' - All types
```

---

### Query by Date Range

```php
// Get subscriptions starting in date range
$subscriptions = wcs_get_subscriptions( array(
    'date_query' => array(
        array(
            'after' => '2024-01-01',
            'before' => '2024-12-31',
            'inclusive' => true,
        ),
    ),
));

// Using meta_query for custom date queries
$subscriptions = wcs_get_subscriptions( array(
    'meta_query' => array(
        array(
            'key' => '_schedule_next_payment',
            'value' => array(
                date( 'Y-m-d H:i:s', strtotime( 'today' ) ),
                date( 'Y-m-d H:i:s', strtotime( '+7 days' ) ),
            ),
            'compare' => 'BETWEEN',
            'type' => 'DATETIME',
        ),
    ),
));
```

---

### Complex Queries with Multiple Criteria

```php
// Active subscriptions for customer with specific product
$subscriptions = wcs_get_subscriptions( array(
    'customer_id' => 123,
    'product_id' => 456,
    'subscription_status' => 'active',
    'orderby' => 'start_date',
    'order' => 'DESC',
));

// Subscriptions needing payment in next 7 days
$next_week = date( 'Y-m-d H:i:s', strtotime( '+7 days' ) );
$subscriptions = wcs_get_subscriptions( array(
    'subscription_status' => 'active',
    'meta_query' => array(
        array(
            'key' => '_schedule_next_payment',
            'value' => $next_week,
            'compare' => '<=',
            'type' => 'DATETIME',
        ),
        array(
            'key' => '_schedule_next_payment',
            'value' => 0,
            'compare' => '>',
        ),
    ),
    'meta_query_relation' => 'AND',
));

// Subscriptions with custom meta
$subscriptions = wcs_get_subscriptions( array(
    'meta_query' => array(
        array(
            'key' => 'custom_field',
            'value' => 'custom_value',
            'compare' => '=',
        ),
    ),
));
```

---

### Performance-Optimized Queries

```php
// Get only IDs for better performance
$subscription_ids = wcs_get_subscriptions( array(
    'subscription_status' => 'active',
    'return' => 'ids',
));

// Use offset for large datasets
$batch_size = 100;
$offset = 0;

do {
    $subscriptions = wcs_get_subscriptions( array(
        'subscriptions_per_page' => $batch_size,
        'offset' => $offset,
        'orderby' => 'ID',
        'order' => 'ASC',
    ));

    // Process batch
    foreach ( $subscriptions as $subscription ) {
        // Process subscription
    }

    $offset += $batch_size;

} while ( ! empty( $subscriptions ) );

// For large sites, use direct queries
if ( wcs_is_large_site() ) {
    // Implement custom optimized query
}
```

---

### Search Subscriptions

```php
// Search by term (searches multiple fields)
$search_term = 'john@example.com';
$subscription_ids = wcs_subscription_search( $search_term );

// Search fields include:
// - Billing/shipping email
// - Billing/shipping name
// - Billing/shipping address
// - Order key
// - Product names
// - Subscription ID

foreach ( $subscription_ids as $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );
    // Process subscription
}
```

---

## 4. Getting Related Orders

### Get Parent Order

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get parent order ID
$parent_id = $subscription->get_parent_id();

// Get parent order object
$parent_order = $subscription->get_parent();

if ( $parent_order ) {
    $parent_status = $parent_order->get_status();
    $parent_total = $parent_order->get_total();
    $parent_date = $parent_order->get_date_created();
}

// Check if order is a parent order
$is_parent = wcs_order_contains_parent( $parent_order );
```

---

### Get Renewal Orders

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get all renewal orders
$renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );

foreach ( $renewal_orders as $order_id => $order ) {
    $order_status = $order->get_status();
    $order_total = $order->get_total();
    $date_paid = $order->get_date_paid();
}

// Get renewal order IDs only
$renewal_order_ids = $subscription->get_related_orders( 'ids', 'renewal' );

// Get last renewal order
$last_renewal = wcs_get_last_renewal_order( $subscription );

if ( $last_renewal ) {
    $last_renewal_total = $last_renewal->get_total();
}

// Get last non-early renewal order
$last_regular_renewal = wcs_get_last_non_early_renewal_order( $subscription );

// Get renewals sorted by date
$renewal_orders = wcs_get_renewal_orders_sorted_by( $subscription, 'date_created', 'descending' );

// Check if order is renewal
$is_renewal = wcs_order_contains_renewal( $order );

// Get subscriptions from renewal order
$subscriptions = wcs_get_subscriptions_for_renewal_order( $order );
```

---

### Get Switch Orders

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get switch orders
$switch_orders = $subscription->get_related_orders( 'all', 'switch' );

// Get switch order IDs
$switch_order_ids = $subscription->get_related_orders( 'ids', 'switch' );

// Check if order contains switch
$is_switch = wcs_order_contains_switch( $order );

// Get subscriptions from switch order
$subscriptions = wcs_get_subscriptions_for_switch_order( $order );
```

---

### Get Resubscribe Orders

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get resubscribe orders
$resubscribe_orders = $subscription->get_related_orders( 'all', 'resubscribe' );

// Check if order contains resubscribe
$is_resubscribe = wcs_order_contains_resubscribe( $order );

// Get subscriptions from resubscribe order
$subscriptions = wcs_get_subscriptions_for_resubscribe_order( $order );
```

---

### Get All Related Orders

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get all related orders (parent, renewals, switches, resubscribes)
$all_orders = $subscription->get_related_orders();

// Get specific types
$parent_and_renewals = $subscription->get_related_orders( 'all', array( 'parent', 'renewal' ) );

// Get all as IDs
$all_order_ids = $subscription->get_related_orders( 'ids' );

// Using helper function
$order_id = 123;
$subscriptions = wcs_get_subscriptions_for_order( $order_id, array(
    'order_type' => 'any', // or array( 'parent', 'renewal', 'switch', 'resubscribe' )
));
```

---

### Order Relationship Checks

```php
$order = wc_get_order( $order_id );

// Check what type of subscription order this is
$contains_subscription = wcs_order_contains_subscription( $order );
$contains_parent = wcs_order_contains_parent( $order );
$contains_renewal = wcs_order_contains_renewal( $order );
$contains_switch = wcs_order_contains_switch( $order );
$contains_resubscribe = wcs_order_contains_resubscribe( $order );
$contains_early_renewal = wcs_order_contains_early_renewal( $order );

// Check specific types
$contains_renewal_or_switch = wcs_order_contains_subscription( $order, array( 'renewal', 'switch' ) );

// Get subscription IDs for order
$subscription_ids = wcs_get_subscription_ids_for_order( $order, array( 'renewal', 'switch' ) );
```

---

## 5. Product & Item Data

### Get Products in Subscription

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get all line items
$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    $product_id = $item->get_product_id();
    $variation_id = $item->get_variation_id();
    $product_name = $item->get_name();

    // Get product object
    $product = $item->get_product();

    if ( $product ) {
        // Product details
        $sku = $product->get_sku();
        $price = $product->get_price();
        $regular_price = $product->get_regular_price();
        $sale_price = $product->get_sale_price();

        // Subscription product details
        if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
            $period = WC_Subscriptions_Product::get_period( $product );
            $interval = WC_Subscriptions_Product::get_interval( $product );
            $length = WC_Subscriptions_Product::get_length( $product );
            $trial_length = WC_Subscriptions_Product::get_trial_length( $product );
            $trial_period = WC_Subscriptions_Product::get_trial_period( $product );
            $sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );
        }
    }
}
```

---

### Get Item Quantities

```php
$subscription = wcs_get_subscription( $subscription_id );

$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    $quantity = $item->get_quantity();
    $product_id = $item->get_product_id();

    echo "Product #{$product_id}: Quantity {$quantity}";
}

// Get total quantity for a product
$product = wc_get_product( $product_id );
$total_quantity = wcs_get_total_line_item_product_quantity( $subscription, $product );
```

---

### Get Item Meta

```php
$subscription = wcs_get_subscription( $subscription_id );

$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    // Get all item meta
    $meta_data = $item->get_meta_data();

    foreach ( $meta_data as $meta ) {
        $key = $meta->key;
        $value = $meta->value;
        $display_key = $meta->display_key;
        $display_value = $meta->display_value;
    }

    // Get specific meta
    $custom_value = $item->get_meta( 'custom_key' );

    // Get formatted meta (for display)
    $formatted_meta = $item->get_formatted_meta_data();
}
```

---

### Get Item Totals

```php
$subscription = wcs_get_subscription( $subscription_id );

$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    // Item prices
    $subtotal = $item->get_subtotal();           // Subtotal (before discounts)
    $total = $item->get_total();                 // Total (after discounts)

    // Taxes
    $subtotal_tax = $item->get_subtotal_tax();
    $total_tax = $item->get_total_tax();
    $taxes = $item->get_taxes();

    // Calculate per-unit prices
    $quantity = $item->get_quantity();
    $price_per_unit = $total / $quantity;
}

// Get subscription totals
$subtotal = $subscription->get_subtotal();
$total = $subscription->get_total();
$total_tax = $subscription->get_total_tax();
$total_discount = $subscription->get_total_discount();
$shipping_total = $subscription->get_shipping_total();
$shipping_tax = $subscription->get_shipping_tax();
```

---

### Check if Product is Subscription

```php
$product = wc_get_product( $product_id );

// Check if product is a subscription
$is_subscription = WC_Subscriptions_Product::is_subscription( $product );

// Check specific product types
$is_simple_subscription = $product->is_type( 'subscription' );
$is_variable_subscription = $product->is_type( 'variable-subscription' );
$is_subscription_variation = $product->is_type( 'subscription_variation' );

// Get subscription properties
if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    $period = WC_Subscriptions_Product::get_period( $product );
    $interval = WC_Subscriptions_Product::get_interval( $product );
    $length = WC_Subscriptions_Product::get_length( $product );
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );
    $trial_period = WC_Subscriptions_Product::get_trial_period( $product );
    $sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );
}
```

---

### Check if Subscription Has Product

```php
$subscription = wcs_get_subscription( $subscription_id );
$product_id = 456;

// Check if subscription contains product
$has_product = $subscription->has_product( $product_id );

// Check order contains product
$order = wc_get_order( $order_id );
$product = wc_get_product( $product_id );
$has_product = wcs_order_contains_product( $order, $product );
```

---

## 6. Customer/User Data

### Get User's Active Subscriptions

```php
$user_id = 123;

// Get all subscriptions
$subscriptions = wcs_get_users_subscriptions( $user_id );

// Filter for active only
$active_subscriptions = array_filter( $subscriptions, function( $subscription ) {
    return $subscription->has_status( 'active' );
});

// Using wcs_get_subscriptions()
$active_subscriptions = wcs_get_subscriptions( array(
    'customer_id' => $user_id,
    'subscription_status' => 'active',
));
```

---

### Get Subscription History

```php
$user_id = 123;

// Get all subscriptions
$all_subscriptions = wcs_get_users_subscriptions( $user_id );

// Organize by status
$history = array(
    'active' => array(),
    'on-hold' => array(),
    'cancelled' => array(),
    'expired' => array(),
    'pending' => array(),
);

foreach ( $all_subscriptions as $subscription ) {
    $status = $subscription->get_status();
    if ( isset( $history[ $status ] ) ) {
        $history[ $status ][] = $subscription;
    }
}

// Get subscription with all related orders
$subscription = wcs_get_subscription( $subscription_id );
$parent_order = $subscription->get_parent();
$renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
$switch_orders = $subscription->get_related_orders( 'all', 'switch' );
```

---

### Check Subscription Permissions

```php
$user_id = get_current_user_id();
$subscription = wcs_get_subscription( $subscription_id );

// Check if user can edit subscription
$can_edit = user_can( $user_id, 'edit_shop_subscription_status', $subscription->get_id() );

// Check if user can change payment method
$can_change_payment = user_can( $user_id, 'edit_shop_subscription_payment_method', $subscription->get_id() );

// Check if user can switch subscription
$can_switch = user_can( $user_id, 'switch_shop_subscription', $subscription->get_id() );

// Check if user can resubscribe
$can_resubscribe = user_can( $user_id, 'subscribe_again', $subscription->get_id() );

// Check if user owns subscription
$owns_subscription = $subscription->get_user_id() === $user_id;

// Check if user can suspend
$can_suspend = wcs_can_user_put_subscription_on_hold( $subscription, $user_id );

// Get available user actions
$actions = wcs_get_all_user_actions_for_subscription( $subscription, $user_id );
// Returns array with keys: reactivate, resubscribe, cancel
```

---

### Get Payment Methods

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get payment method
$payment_method = $subscription->get_payment_method();
$payment_method_title = $subscription->get_payment_method_title();

// Get payment gateway
$gateway = wc_get_payment_gateway_by_order( $subscription );

// Check if payment method is available
$gateways_handler = WC_Subscriptions_Core_Plugin::instance()->get_gateways_handler_class();
$has_available_method = $gateways_handler::has_available_payment_method( $subscription );
```

---

## 7. Date & Schedule Data

### Get Next Payment Date

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get next payment date (returns timestamp)
$next_payment_timestamp = $subscription->get_time( 'next_payment' );

// Get as formatted string
$next_payment_date = $subscription->get_date( 'next_payment' );

// Get as WC_DateTime object
$next_payment_datetime = $subscription->get_date( 'next_payment', 'gmt' );

// Check if there is a next payment
if ( $next_payment_timestamp > 0 ) {
    // Format for display
    $formatted_date = date_i18n( get_option( 'date_format' ), $next_payment_timestamp );

    // Calculate days until next payment
    $days_until = floor( ( $next_payment_timestamp - time() ) / DAY_IN_SECONDS );
}

// Using helper
$next_payment_mysql = $subscription->get_date( 'next_payment' );
```

---

### Get Trial End Date

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get trial end timestamp
$trial_end_timestamp = $subscription->get_time( 'trial_end' );

// Get trial end date string
$trial_end_date = $subscription->get_date( 'trial_end' );

// Check if subscription has trial
if ( $trial_end_timestamp > 0 ) {
    $has_trial = true;

    // Check if trial is active
    if ( $trial_end_timestamp > time() ) {
        $trial_active = true;
        $days_remaining = floor( ( $trial_end_timestamp - time() ) / DAY_IN_SECONDS );
    }
}

// Check if trial has passed
$trial_has_passed = wcs_trial_has_passed( $subscription );
```

---

### Get All Important Dates

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get all date types
$date_types = wcs_get_subscription_date_types();
// Returns: array(
//     'start' => 'Start Date',
//     'trial_end' => 'Trial End',
//     'next_payment' => 'Next Payment',
//     'last_payment' => 'Last Order Date',
//     'cancelled' => 'Cancelled Date',
//     'end' => 'End Date',
// )

// Get all dates
$dates = array();
foreach ( $date_types as $date_type => $date_label ) {
    $dates[ $date_type ] = array(
        'timestamp' => $subscription->get_time( $date_type ),
        'date' => $subscription->get_date( $date_type ),
        'formatted' => $subscription->get_date_to_display( $date_type ),
    );
}

// Specific dates
$start_date = $subscription->get_date( 'start' );              // Start date
$trial_end = $subscription->get_date( 'trial_end' );           // Trial end
$next_payment = $subscription->get_date( 'next_payment' );     // Next payment
$end_date = $subscription->get_date( 'end' );                  // End/expiration date
$cancelled_date = $subscription->get_date( 'cancelled' );      // Cancelled date

// Last order date (calculated from orders)
$last_order_date_created = $subscription->get_date( 'last_order_date_created' );
```

---

### Calculate Dates

```php
$subscription = wcs_get_subscription( $subscription_id );

// Calculate next payment date
$next_payment = $subscription->calculate_date( 'next_payment' );

// Calculate end of prepaid term
$end_of_prepaid = $subscription->calculate_date( 'end_of_prepaid_term' );

// Calculate end date
$end_date = $subscription->calculate_date( 'end' );

// Calculate trial end
$trial_end = $subscription->calculate_date( 'trial_end' );

// Using helper functions
// Add time to timestamp
$billing_period = $subscription->get_billing_period();
$billing_interval = $subscription->get_billing_interval();
$from_timestamp = time();

$next_timestamp = wcs_add_time( $billing_interval, $billing_period, $from_timestamp );

// Add months (handles end-of-month correctly)
$next_month = wcs_add_months( time(), 1 );

// Estimate periods between dates
$periods = wcs_estimate_periods_between( $start_timestamp, $end_timestamp, 'month' );
```

---

### Check Date Conditions

```php
$subscription = wcs_get_subscription( $subscription_id );

// Check if trial is active
$trial_end = $subscription->get_time( 'trial_end' );
$trial_active = ( $trial_end > 0 && $trial_end > time() );

// Check if subscription has expired
$end_time = $subscription->get_time( 'end' );
$has_expired = ( $end_time > 0 && $end_time < time() );

// Check if subscription has no expiration
$no_expiration = ( 0 === $subscription->get_time( 'end' ) );

// Check if next payment is due soon
$next_payment = $subscription->get_time( 'next_payment' );
$due_in_days = floor( ( $next_payment - time() ) / DAY_IN_SECONDS );
$due_soon = ( $next_payment > 0 && $due_in_days <= 7 );

// Check if subscription is one payment
$is_one_payment = $subscription->is_one_payment();
```

---

## 8. Financial Data

### Get Recurring Totals

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get recurring total (main subscription amount)
$recurring_total = $subscription->get_total();

// Get subtotal (before tax)
$subtotal = $subscription->get_subtotal();

// Get tax
$total_tax = $subscription->get_total_tax();

// Get shipping
$shipping_total = $subscription->get_shipping_total();
$shipping_tax = $subscription->get_shipping_tax();

// Get discount
$total_discount = $subscription->get_total_discount();

// Get cart tax
$cart_tax = $subscription->get_cart_tax();

// Get formatted prices
$formatted_total = wc_price( $recurring_total, array( 'currency' => $subscription->get_currency() ) );
```

---

### Get Sign-Up Fee

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get sign-up fee from items
$sign_up_fee = 0;

foreach ( $subscription->get_items() as $item ) {
    $product = $item->get_product();

    if ( $product && WC_Subscriptions_Product::is_subscription( $product ) ) {
        $item_sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );
        $sign_up_fee += $item_sign_up_fee * $item->get_quantity();
    }
}

// For product directly
$product = wc_get_product( $product_id );
$sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );
```

---

### Get Initial Payment Amount

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get initial payment from parent order
$initial_payment = $subscription->get_total_initial_payment();

// Calculate initial payment from subscription data
$parent_order = $subscription->get_parent();
if ( $parent_order ) {
    $initial_total = $parent_order->get_total();
}
```

---

### Get Total Paid

```php
$subscription = wcs_get_subscription( $subscription_id );

// Calculate total paid from all completed orders
$total_paid = 0;

// Add parent order if paid
$parent_order = $subscription->get_parent();
if ( $parent_order && $parent_order->get_date_paid() ) {
    $total_paid += $parent_order->get_total();
}

// Add renewal orders
$renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
foreach ( $renewal_orders as $order ) {
    if ( $order->get_date_paid() ) {
        $total_paid += $order->get_total();
    }
}

// Using payment count
$payment_count = $subscription->get_payment_count( 'completed' );
$net_payment_count = $subscription->get_payment_count( 'net' ); // Completed - refunded
$refunded_count = $subscription->get_payment_count( 'refunded' );
$failed_count = $subscription->get_failed_payment_count();
```

---

### Get Outstanding Balance

```php
$subscription = wcs_get_subscription( $subscription_id );

// Check if there's an unpaid renewal order
$outstanding_balance = 0;

$renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
foreach ( $renewal_orders as $order ) {
    if ( ! $order->get_date_paid() && $order->has_status( array( 'pending', 'failed', 'on-hold' ) ) ) {
        $outstanding_balance += $order->get_total();
    }
}

// Or check if subscription needs payment
if ( $subscription->needs_payment() ) {
    // There's an outstanding balance
    $outstanding_balance = $subscription->get_total();
}
```

---

### Calculate Proration

```php
// Calculate prorated amount for mid-cycle changes
$subscription = wcs_get_subscription( $subscription_id );

$old_recurring_total = $subscription->get_total();
$new_recurring_total = 150.00; // New amount after change

// Get time until next payment
$next_payment_timestamp = $subscription->get_time( 'next_payment' );
$now = time();
$time_until_next_payment = $next_payment_timestamp - $now;

// Get billing cycle length
$billing_period = $subscription->get_billing_period();
$billing_interval = $subscription->get_billing_interval();
$billing_cycle_seconds = wcs_get_days_in_cycle( $billing_period, $billing_interval ) * DAY_IN_SECONDS;

// Calculate prorated difference
$time_ratio = $time_until_next_payment / $billing_cycle_seconds;
$amount_difference = $new_recurring_total - $old_recurring_total;
$prorated_amount = $amount_difference * $time_ratio;

// For upgrade (customer pays now)
if ( $prorated_amount > 0 ) {
    $amount_to_charge = $prorated_amount;
}

// For downgrade (credit for next payment)
if ( $prorated_amount < 0 ) {
    $amount_to_credit = abs( $prorated_amount );
}
```

---

### Get Payment Counts

```php
$subscription = wcs_get_subscription( $subscription_id );

// Get completed payment count (parent + renewals)
$completed_count = $subscription->get_payment_count( 'completed' );

// Get refunded payment count
$refunded_count = $subscription->get_payment_count( 'refunded' );

// Get net payment count (completed - refunded)
$net_count = $subscription->get_payment_count( 'net' );

// Get failed payment count
$failed_count = $subscription->get_failed_payment_count();

// Get payment count for specific order types
$renewal_count = $subscription->get_payment_count( 'completed', 'renewal' );
$parent_count = $subscription->get_payment_count( 'completed', 'parent' );
$all_count = $subscription->get_payment_count( 'completed', array( 'parent', 'renewal' ) );
```

---

### Get Order Totals

```php
// For any order (parent or renewal)
$order = wc_get_order( $order_id );

$order_total = $order->get_total();
$order_subtotal = $order->get_subtotal();
$order_tax = $order->get_total_tax();
$order_shipping = $order->get_shipping_total();
$order_discount = $order->get_total_discount();

// Get refunded amount
$refunded_amount = $order->get_total_refunded();

// Get remaining amount
$amount_paid = $order->get_total() - $refunded_amount;
```

---

## Performance Tips

### 1. Use Caching for Repeated Queries

```php
// Cache subscription data
$subscription_data = wp_cache_get( "subscription_data_{$subscription_id}", 'subscriptions' );

if ( false === $subscription_data ) {
    $subscription = wcs_get_subscription( $subscription_id );
    $subscription_data = array(
        'status' => $subscription->get_status(),
        'total' => $subscription->get_total(),
        'next_payment' => $subscription->get_time( 'next_payment' ),
    );

    wp_cache_set( "subscription_data_{$subscription_id}", $subscription_data, 'subscriptions', HOUR_IN_SECONDS );
}
```

---

### 2. Limit Query Results

```php
// Get only what you need
$subscription_ids = wcs_get_subscriptions( array(
    'subscriptions_per_page' => 10,
    'return' => 'ids',
    'fields' => 'ids',
));

// Use pagination for large datasets
$paged = 1;
$per_page = 50;

do {
    $subscriptions = wcs_get_subscriptions( array(
        'subscriptions_per_page' => $per_page,
        'paged' => $paged,
    ));

    // Process batch

    $paged++;
} while ( count( $subscriptions ) === $per_page );
```

---

### 3. Avoid Loading Full Objects When Not Needed

```php
// Get IDs instead of objects when possible
$subscription_ids = wcs_get_subscriptions_for_product( $product_id, 'ids' );

// Only load full object when needed
foreach ( $subscription_ids as $subscription_id ) {
    // Only load if condition is met
    if ( some_condition() ) {
        $subscription = wcs_get_subscription( $subscription_id );
    }
}
```

---

### 4. Use Efficient Queries on Large Sites

```php
// Check if site is large
if ( wcs_is_large_site() ) {
    // Use more efficient queries
    // Avoid getting all subscriptions at once
    // Use direct database queries when appropriate
}

// Use HPOS-aware queries
if ( wcs_is_custom_order_tables_usage_enabled() ) {
    // HPOS is enabled, queries use custom tables
}
```

---

## Error Handling

### Check Before Accessing

```php
// Always verify subscription exists
$subscription = wcs_get_subscription( $subscription_id );

if ( ! $subscription ) {
    // Handle error: subscription not found
    return new WP_Error( 'invalid_subscription', 'Subscription not found' );
}

// Verify it's a subscription
if ( ! wcs_is_subscription( $subscription ) ) {
    return new WP_Error( 'not_subscription', 'Invalid subscription object' );
}

// Check user permissions
if ( $subscription->get_user_id() !== get_current_user_id() ) {
    return new WP_Error( 'no_permission', 'You do not have permission to access this subscription' );
}
```

---

### Try-Catch for Operations

```php
try {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        throw new Exception( 'Subscription not found' );
    }

    // Perform operations
    $total = $subscription->get_total();

} catch ( Exception $e ) {
    // Log error
    wc_get_logger()->error( 'Subscription error: ' . $e->getMessage() );

    // Handle error gracefully
    return false;
}
```

---

### Validate Data

```php
// Validate date formats
$date_string = '2024-01-15 10:30:00';
if ( ! wcs_is_datetime_mysql_format( $date_string ) ) {
    // Invalid date format
}

// Validate subscription status
$status = 'active';
$valid_statuses = wcs_get_subscription_statuses();
if ( ! isset( $valid_statuses[ 'wc-' . $status ] ) ) {
    // Invalid status
}

// Validate user ID
$user_id = 123;
if ( ! get_userdata( $user_id ) ) {
    // User doesn't exist
}
```

---

## Common Code Patterns

### Display Subscription Details

```php
$subscription = wcs_get_subscription( $subscription_id );

if ( $subscription ) {
    ?>
    <div class="subscription-details">
        <h3>Subscription #<?php echo $subscription->get_order_number(); ?></h3>

        <p><strong>Status:</strong> <?php echo wcs_get_subscription_status_name( $subscription->get_status() ); ?></p>

        <p><strong>Total:</strong> <?php echo $subscription->get_formatted_order_total(); ?></p>

        <p><strong>Billing:</strong>
            <?php echo sprintf(
                '%s %s',
                wcs_get_subscription_period_interval_strings( $subscription->get_billing_interval() ),
                wcs_get_subscription_period_strings( $subscription->get_billing_interval(), $subscription->get_billing_period() )
            ); ?>
        </p>

        <?php if ( $subscription->get_time( 'next_payment' ) > 0 ) : ?>
            <p><strong>Next Payment:</strong> <?php echo $subscription->get_date_to_display( 'next_payment' ); ?></p>
        <?php endif; ?>

        <h4>Products:</h4>
        <ul>
            <?php foreach ( $subscription->get_items() as $item ) : ?>
                <li><?php echo $item->get_name(); ?> x <?php echo $item->get_quantity(); ?></li>
            <?php endforeach; ?>
        </ul>
    </div>
    <?php
}
```

---

### Process Subscriptions in Batch

```php
function process_subscriptions_batch() {
    $batch_size = 50;
    $offset = 0;

    do {
        $subscriptions = wcs_get_subscriptions( array(
            'subscriptions_per_page' => $batch_size,
            'offset' => $offset,
            'subscription_status' => 'active',
            'orderby' => 'ID',
            'order' => 'ASC',
        ));

        foreach ( $subscriptions as $subscription ) {
            // Process each subscription
            process_single_subscription( $subscription );
        }

        $offset += $batch_size;

        // Prevent timeout
        if ( $offset > 500 ) {
            // Schedule next batch via WP Cron
            break;
        }

    } while ( count( $subscriptions ) === $batch_size );
}

function process_single_subscription( $subscription ) {
    // Your processing logic
    $next_payment = $subscription->get_time( 'next_payment' );

    // Update custom meta
    $subscription->update_meta_data( 'processed', current_time( 'mysql' ) );
    $subscription->save();
}
```

---

### Get Subscription Summary

```php
function get_subscription_summary( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return array();
    }

    return array(
        'id' => $subscription->get_id(),
        'order_number' => $subscription->get_order_number(),
        'status' => $subscription->get_status(),
        'status_name' => wcs_get_subscription_status_name( $subscription->get_status() ),
        'customer_id' => $subscription->get_user_id(),
        'total' => $subscription->get_total(),
        'currency' => $subscription->get_currency(),
        'billing_period' => $subscription->get_billing_period(),
        'billing_interval' => $subscription->get_billing_interval(),
        'start_date' => $subscription->get_date( 'start' ),
        'next_payment' => $subscription->get_date( 'next_payment' ),
        'end_date' => $subscription->get_date( 'end' ),
        'payment_method' => $subscription->get_payment_method_title(),
        'payment_count' => $subscription->get_payment_count(),
        'failed_count' => $subscription->get_failed_payment_count(),
        'is_manual' => $subscription->is_manual(),
        'needs_payment' => $subscription->needs_payment(),
    );
}
```

---

## Additional Resources

- [WooCommerce Subscriptions Developer Documentation](https://woocommerce.com/document/subscriptions/develop/)
- [Subscriptions Code Reference](https://woocommerce.github.io/subscriptions/)
- [WooCommerce Subscriptions GitHub](https://github.com/Prospress/woocommerce-subscriptions)

---

**Last Updated:** 2024-01-15
**Version:** WooCommerce Subscriptions 6.0+
