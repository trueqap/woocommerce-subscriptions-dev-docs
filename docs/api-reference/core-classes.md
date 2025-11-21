# Core Classes API Reference

Complete API documentation for WooCommerce Subscriptions core classes.

## Table of Contents

1. [WC_Subscription](#wc_subscription)
2. [WC_Subscriptions_Manager](#wc_subscriptions_manager)
3. [WC_Subscriptions_Product](#wc_subscriptions_product)
4. [WC_Subscriptions_Cart](#wc_subscriptions_cart)
5. [WC_Subscriptions_Order](#wc_subscriptions_order)
6. [WC_Subscriptions_Renewal_Order](#wc_subscriptions_renewal_order)

---

## WC_Subscription

**File:** `/includes/core/class-wc-subscription.php`

### Overview

The `WC_Subscription` class extends `WC_Order` and represents an individual subscription in WooCommerce. It manages subscription-specific data including billing schedules, trial periods, payment status, and lifecycle management.

This is the primary class for working with subscriptions and provides methods for:
- Managing subscription dates (start, trial end, next payment, end)
- Processing payments and payment failures
- Handling subscription status changes
- Managing related orders (parent, renewal, switch)
- Accessing subscription-specific meta data

### Constructor

```php
public function __construct( $subscription = 0 )
```

**Parameters:**
- `$subscription` (int|WC_Subscription): Subscription ID or subscription object

**Description:** Creates a new subscription instance. If an ID is provided, loads the subscription data from the database.

**Example:**
```php
// Create from ID
$subscription = new WC_Subscription( 123 );

// Create new subscription
$subscription = new WC_Subscription();
$subscription->set_customer_id( 1 );
$subscription->set_billing_period( 'month' );
$subscription->set_billing_interval( 1 );
$subscription->save();
```

---

### Core Methods

#### get_type()

```php
public function get_type(): string
```

**Returns:** `string` - Always returns 'shop_subscription'

**Description:** Returns the subscription object type identifier.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$type = $subscription->get_type(); // 'shop_subscription'
```

---

#### get_billing_period()

```php
public function get_billing_period( $context = 'view' ): string
```

**Parameters:**
- `$context` (string): 'view' or 'edit' - Context for getting the value

**Returns:** `string` - The billing period ('day', 'week', 'month', or 'year')

**Description:** Gets the subscription's billing period.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$period = $subscription->get_billing_period(); // 'month'
```

**Related Methods:**
- `set_billing_period()`
- `get_billing_interval()`

---

#### set_billing_period()

```php
public function set_billing_period( $value )
```

**Parameters:**
- `$value` (string): The billing period ('day', 'week', 'month', or 'year')

**Description:** Sets the subscription's billing period.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$subscription->set_billing_period( 'month' );
$subscription->save();
```

**Related Methods:**
- `get_billing_period()`

---

#### get_billing_interval()

```php
public function get_billing_interval( $context = 'view' ): int
```

**Parameters:**
- `$context` (string): 'view' or 'edit'

**Returns:** `int` - The billing interval (e.g., 1, 2, 3)

**Description:** Gets how often the subscription bills (e.g., every 1 month, every 2 weeks).

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$interval = $subscription->get_billing_interval(); // 1

// Example: Bill every 3 months
if ( $interval === 3 && $subscription->get_billing_period() === 'month' ) {
    echo 'Bills every 3 months';
}
```

**Related Methods:**
- `set_billing_interval()`
- `get_billing_period()`

---

#### set_billing_interval()

```php
public function set_billing_interval( $value )
```

**Parameters:**
- `$value` (int): The billing interval

**Description:** Sets the billing interval for the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$subscription->set_billing_interval( 3 ); // Every 3 periods
$subscription->save();
```

---

#### get_date()

```php
public function get_date( $date_type, $timezone = 'gmt', $exclude_statuses = array() )
```

**Parameters:**
- `$date_type` (string): Type of date ('start', 'trial_end', 'next_payment', 'last_order_date_created', 'cancelled', 'end', 'payment_retry')
- `$timezone` (string): 'gmt', 'site', or valid timezone string
- `$exclude_statuses` (array): Statuses to exclude when calculating dates

**Returns:** `string|int` - MySQL formatted date string or 0 if not set

**Description:** Gets a specific date from the subscription in the specified timezone.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Get next payment date in GMT
$next_payment = $subscription->get_date( 'next_payment' ); // '2025-12-21 10:00:00'

// Get next payment in site timezone
$next_payment_local = $subscription->get_date( 'next_payment', 'site' );

// Get trial end date
$trial_end = $subscription->get_date( 'trial_end' );

// Check if subscription has ended
$end_date = $subscription->get_date( 'end' );
if ( $end_date && strtotime( $end_date ) < time() ) {
    echo 'Subscription has ended';
}
```

**Related Methods:**
- `get_time()`
- `update_dates()`
- `set_start_date()`
- `set_next_payment_date()`
- `set_trial_end_date()`
- `set_end_date()`

**Notes:**
- Dates are stored in GMT in the database
- Always returns MySQL formatted strings (Y-m-d H:i:s)
- Returns 0 if date is not set

---

#### get_time()

```php
public function get_time( $date_type, $timezone = 'gmt', $exclude_statuses = array() ): int
```

**Parameters:**
- `$date_type` (string): Type of date
- `$timezone` (string): Timezone for the timestamp
- `$exclude_statuses` (array): Statuses to exclude

**Returns:** `int` - Unix timestamp or 0 if not set

**Description:** Gets a specific date as a Unix timestamp.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

$next_payment_timestamp = $subscription->get_time( 'next_payment' );

// Check if payment is due in next 24 hours
if ( $next_payment_timestamp > 0 && $next_payment_timestamp < ( time() + DAY_IN_SECONDS ) ) {
    echo 'Payment due within 24 hours';
}
```

**Related Methods:**
- `get_date()`

---

#### update_dates()

```php
public function update_dates( $dates, $timezone = 'gmt' ): bool
```

**Parameters:**
- `$dates` (array): Associative array of date types and values
- `$timezone` (string): Timezone of the provided dates

**Returns:** `bool` - True on success, false on failure

**Description:** Updates multiple subscription dates at once. Validates dates before updating.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Update multiple dates
$dates = array(
    'start'        => '2025-01-01 00:00:00',
    'trial_end'    => '2025-02-01 00:00:00',
    'next_payment' => '2025-02-01 00:00:00',
    'end'          => '2026-01-01 00:00:00',
);

$updated = $subscription->update_dates( $dates, 'gmt' );

if ( $updated ) {
    echo 'Dates updated successfully';
}
```

**Related Methods:**
- `get_date()`
- `update_valid_dates()`
- `validate_date_updates()`
- `can_date_be_updated()`

**Notes:**
- Automatically validates date logic (e.g., trial_end must be after start)
- Will save the subscription after updating
- Use `update_valid_dates()` if you don't want validation errors

---

#### set_next_payment_date()

```php
public function set_next_payment_date( $schedule_next_payment )
```

**Parameters:**
- `$schedule_next_payment` (string|int): MySQL date string or Unix timestamp

**Description:** Sets the next payment date for the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Set next payment to 30 days from now
$next_payment = gmdate( 'Y-m-d H:i:s', strtotime( '+30 days' ) );
$subscription->set_next_payment_date( $next_payment );
$subscription->save();

// Set using timestamp
$subscription->set_next_payment_date( strtotime( '+1 month' ) );
$subscription->save();
```

**Related Methods:**
- `get_date( 'next_payment' )`
- `calculate_date()`

---

#### payment_complete()

```php
public function payment_complete( $transaction_id = '' ): bool
```

**Parameters:**
- `$transaction_id` (string): Optional transaction ID

**Returns:** `bool` - True on success

**Description:** Marks the subscription payment as complete, updates the status to 'active', and schedules the next payment.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Process successful payment
$subscription->payment_complete( 'txn_123456' );

// This will:
// - Update status to 'active'
// - Record the payment date
// - Schedule the next payment
// - Trigger 'woocommerce_subscription_payment_complete' action
```

**Related Methods:**
- `payment_failed()`
- `needs_payment()`
- `get_payment_count()`

**Notes:**
- Automatically schedules the next payment
- Updates the subscription status to 'active'
- Triggers WooCommerce and Subscription-specific hooks

---

#### payment_failed()

```php
public function payment_failed( $new_status = 'on-hold' ): bool
```

**Parameters:**
- `$new_status` (string): The status to set (default: 'on-hold')

**Returns:** `bool` - True on success

**Description:** Marks a subscription payment as failed and updates the subscription status.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Mark payment as failed
$subscription->payment_failed(); // Sets to 'on-hold'

// Or specify custom status
$subscription->payment_failed( 'pending-cancel' );

// Get failed payment count
$failed_count = $subscription->get_failed_payment_count();
if ( $failed_count >= 3 ) {
    $subscription->update_status( 'cancelled' );
}
```

**Related Methods:**
- `payment_complete()`
- `get_failed_payment_count()`
- `payment_failed_for_related_order()`

**Notes:**
- Increments the failed payment counter
- May trigger dunning/retry logic
- Triggers 'woocommerce_subscription_payment_failed' action

---

#### get_payment_count()

```php
public function get_payment_count( $payment_type = 'completed', $order_types = '' ): int
```

**Parameters:**
- `$payment_type` (string): 'completed' or 'failed'
- `$order_types` (string|array): Order types to include ('parent', 'renewal', 'switch')

**Returns:** `int` - Number of payments

**Description:** Gets the count of completed or failed payments for the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Get completed payment count
$completed = $subscription->get_payment_count( 'completed' );

// Get failed payment count
$failed = $subscription->get_payment_count( 'failed' );

// Get renewal order payment count only
$renewals = $subscription->get_payment_count( 'completed', 'renewal' );

echo "Payments: $completed completed, $failed failed";
```

**Related Methods:**
- `get_completed_payment_count()`
- `get_failed_payment_count()`

---

#### get_failed_payment_count()

```php
public function get_failed_payment_count(): int
```

**Returns:** `int` - Number of failed payments

**Description:** Gets the total number of failed payment attempts.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$failed_count = $subscription->get_failed_payment_count();

if ( $failed_count >= 3 ) {
    // Implement custom logic for multiple failures
    $subscription->add_order_note( 'Multiple payment failures detected' );
}
```

---

#### get_related_orders()

```php
public function get_related_orders( $return_fields = 'ids', $order_types = array( 'parent', 'renewal', 'switch' ) ): array
```

**Parameters:**
- `$return_fields` (string): 'ids' or 'all' (full WC_Order objects)
- `$order_types` (array): Types of orders to include

**Returns:** `array` - Array of order IDs or WC_Order objects

**Description:** Gets all orders related to the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Get all related order IDs
$order_ids = $subscription->get_related_orders();

// Get full order objects
$orders = $subscription->get_related_orders( 'all' );

// Get only renewal orders
$renewal_order_ids = $subscription->get_related_orders( 'ids', array( 'renewal' ) );

// Get only parent order
$parent_orders = $subscription->get_related_orders( 'ids', array( 'parent' ) );

foreach ( $orders as $order ) {
    echo 'Order #' . $order->get_order_number() . ' - ' . $order->get_status();
}
```

**Related Methods:**
- `get_last_order()`
- `get_parent()`
- `get_paginated_related_orders()`

**Notes:**
- Order types: 'parent' (initial), 'renewal', 'switch'
- Returns empty array if no related orders exist

---

#### get_last_order()

```php
public function get_last_order( $return_fields = 'ids', $order_types = array( 'parent', 'renewal' ), $exclude_statuses = [] )
```

**Parameters:**
- `$return_fields` (string): 'ids' or 'all'
- `$order_types` (array): Order types to consider
- `$exclude_statuses` (array): Order statuses to exclude

**Returns:** `int|WC_Order|false` - Order ID, order object, or false

**Description:** Gets the most recent order related to the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Get last order ID
$last_order_id = $subscription->get_last_order();

// Get last order object
$last_order = $subscription->get_last_order( 'all' );

// Get last renewal order only
$last_renewal = $subscription->get_last_order( 'ids', array( 'renewal' ) );

if ( $last_order ) {
    echo 'Last order: #' . $last_order->get_order_number();
    echo 'Status: ' . $last_order->get_status();
    echo 'Total: ' . $last_order->get_total();
}
```

**Related Methods:**
- `get_related_orders()`
- `get_parent()`

---

#### get_total_initial_payment()

```php
public function get_total_initial_payment(): float
```

**Returns:** `float` - The initial payment amount

**Description:** Calculates the total amount due for the first payment (recurring amount + sign-up fee).

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$initial_payment = $subscription->get_total_initial_payment();

// Compare with recurring total
$recurring_total = $subscription->get_total();

if ( $initial_payment > $recurring_total ) {
    $signup_fee = $initial_payment - $recurring_total;
    echo "Sign-up fee: $" . number_format( $signup_fee, 2 );
}
```

**Related Methods:**
- `get_sign_up_fee()`
- `get_total()`

---

#### get_sign_up_fee()

```php
public function get_sign_up_fee(): float
```

**Returns:** `float` - The total sign-up fee amount

**Description:** Gets the total sign-up fee for all items in the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$signup_fee = $subscription->get_sign_up_fee();

if ( $signup_fee > 0 ) {
    echo 'Sign-up fee: $' . number_format( $signup_fee, 2 );
}
```

**Related Methods:**
- `get_total_initial_payment()`
- `get_items_sign_up_fee()`

---

#### needs_payment()

```php
public function needs_payment(): bool
```

**Returns:** `bool` - True if payment is needed

**Description:** Checks if the subscription requires payment.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

if ( $subscription->needs_payment() ) {
    // Display payment form
    echo 'Payment required for this subscription';
    $payment_url = $subscription->get_checkout_payment_url();
}
```

**Related Methods:**
- `payment_complete()`
- `get_checkout_payment_url()`

---

#### is_manual()

```php
public function is_manual(): bool
```

**Returns:** `bool` - True if subscription requires manual renewal

**Description:** Checks if the subscription is set to manual renewal (no automatic payments).

**Example:**
```php
$subscription = new WC_Subscription( 123 );

if ( $subscription->is_manual() ) {
    echo 'Manual renewal subscription - customer must pay manually';
} else {
    echo 'Automatic renewal enabled';
}
```

**Related Methods:**
- `get_requires_manual_renewal()`
- `set_requires_manual_renewal()`

---

#### update_status()

```php
public function update_status( $new_status, $note = '', $manual = false ): bool
```

**Parameters:**
- `$new_status` (string): New status ('active', 'on-hold', 'cancelled', 'expired', 'pending-cancel')
- `$note` (string): Optional note to add
- `$manual` (bool): Whether this is a manual status change

**Returns:** `bool` - True on success

**Description:** Updates the subscription status and handles related logic.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Activate subscription
$subscription->update_status( 'active', 'Manually activated by admin' );

// Put on hold
$subscription->update_status( 'on-hold', 'Payment failed' );

// Cancel subscription
$subscription->update_status( 'cancelled', 'Cancelled by customer request', true );

// Expire subscription
$subscription->update_status( 'expired' );
```

**Related Methods:**
- `can_be_updated_to()`
- `get_valid_statuses()`

**Notes:**
- Valid statuses: pending, active, on-hold, cancelled, pending-cancel, expired
- Triggers status transition hooks
- May schedule/unschedule future payments

---

#### can_be_updated_to()

```php
public function can_be_updated_to( $new_status ): bool
```

**Parameters:**
- `$new_status` (string): The status to check

**Returns:** `bool` - True if the status change is allowed

**Description:** Checks if the subscription can be updated to a specific status.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

if ( $subscription->can_be_updated_to( 'active' ) ) {
    $subscription->update_status( 'active' );
} else {
    echo 'Cannot activate this subscription';
}

// Check before attempting to cancel
if ( $subscription->can_be_updated_to( 'cancelled' ) ) {
    $subscription->update_status( 'cancelled' );
}
```

**Related Methods:**
- `update_status()`
- `get_valid_statuses()`

---

#### get_payment_method_to_display()

```php
public function get_payment_method_to_display( $context = 'admin' ): string
```

**Parameters:**
- `$context` (string): Display context ('admin' or 'customer')

**Returns:** `string` - Payment method display name

**Description:** Gets the payment method name for display.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Display in admin
$payment_method = $subscription->get_payment_method_to_display( 'admin' );
echo 'Payment method: ' . $payment_method; // e.g., "Credit Card (Visa ending in 4242)"

// Display to customer
$customer_display = $subscription->get_payment_method_to_display( 'customer' );
```

**Related Methods:**
- `set_payment_method()`
- `get_payment_method()`

---

#### set_payment_method()

```php
public function set_payment_method( $payment_method = '', $payment_meta = array() )
```

**Parameters:**
- `$payment_method` (string): Payment gateway ID
- `$payment_meta` (array): Payment method metadata

**Description:** Sets the payment method for the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Set payment method
$subscription->set_payment_method( 'stripe' );
$subscription->save();

// Set with metadata
$payment_meta = array(
    'post_meta' => array(
        '_stripe_customer_id' => 'cus_123456',
        '_stripe_source_id' => 'src_789012',
    ),
);
$subscription->set_payment_method( 'stripe', $payment_meta );
$subscription->save();
```

**Related Methods:**
- `get_payment_method()`
- `get_payment_method_to_display()`

---

#### has_status()

```php
public function has_status( $status ): bool
```

**Parameters:**
- `$status` (string|array): Status or array of statuses to check

**Returns:** `bool` - True if subscription has one of the statuses

**Description:** Checks if the subscription has a specific status.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Check single status
if ( $subscription->has_status( 'active' ) ) {
    echo 'Subscription is active';
}

// Check multiple statuses
if ( $subscription->has_status( array( 'active', 'pending' ) ) ) {
    echo 'Subscription is active or pending';
}

// Check if subscription has ended
if ( $subscription->has_status( wcs_get_subscription_ended_statuses() ) ) {
    echo 'Subscription has ended';
}
```

**Related Methods:**
- `get_status()`
- `update_status()`

---

#### add_product()

```php
public function add_product( $product, $qty = 1, $args = array() ): int|false
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID
- `$qty` (int): Quantity
- `$args` (array): Additional arguments (subtotal, total, etc.)

**Returns:** `int|false` - Item ID on success, false on failure

**Description:** Adds a product to the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Add simple product
$product_id = 456;
$item_id = $subscription->add_product( wc_get_product( $product_id ), 1 );

// Add with custom pricing
$args = array(
    'subtotal' => 25.00,
    'total'    => 20.00, // Discounted price
);
$item_id = $subscription->add_product( wc_get_product( $product_id ), 2, $args );

$subscription->calculate_totals();
$subscription->save();
```

**Related Methods:**
- `remove_item()`
- `calculate_totals()`

**Notes:**
- Must call `calculate_totals()` after adding products
- Must call `save()` to persist changes

---

#### calculate_totals()

```php
public function calculate_totals( $and_taxes = true ): float
```

**Parameters:**
- `$and_taxes` (bool): Whether to calculate taxes

**Returns:** `float` - The calculated total

**Description:** Calculates and updates the subscription totals.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Add/modify items
$subscription->add_product( wc_get_product( 456 ), 1 );

// Recalculate totals
$total = $subscription->calculate_totals();

// Save the subscription
$subscription->save();

echo 'New total: $' . number_format( $total, 2 );
```

**Related Methods:**
- `add_product()`
- `get_total()`

---

#### get_view_order_url()

```php
public function get_view_order_url(): string
```

**Returns:** `string` - URL to view the subscription

**Description:** Gets the URL for customers to view the subscription details.

**Example:**
```php
$subscription = new WC_Subscription( 123 );
$view_url = $subscription->get_view_order_url();

echo '<a href="' . esc_url( $view_url ) . '">View Subscription</a>';
```

---

#### get_change_payment_method_url()

```php
public function get_change_payment_method_url(): string
```

**Returns:** `string` - URL to change payment method

**Description:** Gets the URL where customers can change their payment method.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

if ( $subscription->has_status( 'active' ) && ! $subscription->is_manual() ) {
    $change_url = $subscription->get_change_payment_method_url();
    echo '<a href="' . esc_url( $change_url ) . '">Change Payment Method</a>';
}
```

---

#### get_items()

```php
public function get_items( $types = 'line_item' ): array
```

**Parameters:**
- `$types` (string|array): Item types to get ('line_item', 'fee', 'shipping', 'tax')

**Returns:** `array` - Array of WC_Order_Item objects

**Description:** Gets items from the subscription.

**Example:**
```php
$subscription = new WC_Subscription( 123 );

// Get line items (products)
$items = $subscription->get_items();

foreach ( $items as $item_id => $item ) {
    echo $item->get_name() . ' x ' . $item->get_quantity();
    echo ' - $' . $item->get_total();
}

// Get shipping items
$shipping_items = $subscription->get_items( 'shipping' );

// Get fees
$fees = $subscription->get_items( 'fee' );
```

**Related Methods:**
- `add_product()`
- `remove_item()`

---

### Common Usage Patterns

#### Creating a New Subscription

```php
// Create subscription
$subscription = new WC_Subscription();

// Set customer
$subscription->set_customer_id( 1 );

// Set billing details
$subscription->set_billing_period( 'month' );
$subscription->set_billing_interval( 1 );

// Add product
$product = wc_get_product( 456 );
$subscription->add_product( $product, 1 );

// Calculate totals
$subscription->calculate_totals();

// Set dates
$subscription->set_start_date( gmdate( 'Y-m-d H:i:s' ) );
$subscription->set_next_payment_date( gmdate( 'Y-m-d H:i:s', strtotime( '+1 month' ) ) );

// Set status
$subscription->update_status( 'active' );

// Save
$subscription->save();
```

#### Processing a Payment

```php
$subscription = new WC_Subscription( 123 );

// Create renewal order
$renewal_order = wcs_create_renewal_order( $subscription );

// Process payment with gateway
$payment_result = $gateway->process_payment( $renewal_order->get_id() );

if ( $payment_result ) {
    // Mark payment complete
    $subscription->payment_complete( 'txn_123456' );
} else {
    // Mark payment failed
    $subscription->payment_failed();
}
```

#### Checking Subscription Status

```php
$subscription = new WC_Subscription( 123 );

// Check if active
if ( $subscription->has_status( 'active' ) ) {
    // Process active subscription logic
}

// Check if needs payment
if ( $subscription->needs_payment() ) {
    $payment_url = $subscription->get_checkout_payment_url();
}

// Check payment method
if ( $subscription->is_manual() ) {
    // Manual renewal logic
} else {
    // Automatic renewal logic
}
```

#### Managing Dates

```php
$subscription = new WC_Subscription( 123 );

// Get next payment date
$next_payment = $subscription->get_date( 'next_payment' );
$next_payment_timestamp = $subscription->get_time( 'next_payment' );

// Update multiple dates
$dates = array(
    'next_payment' => gmdate( 'Y-m-d H:i:s', strtotime( '+1 month' ) ),
    'end'          => gmdate( 'Y-m-d H:i:s', strtotime( '+1 year' ) ),
);
$subscription->update_dates( $dates );
```

---

## WC_Subscriptions_Manager

**File:** `/includes/core/class-wc-subscriptions-manager.php`

### Overview

The `WC_Subscriptions_Manager` class is a static utility class that manages subscription lifecycle events, scheduled actions, and provides backward compatibility with pre-2.0 subscription data structures. It handles subscription renewals, expirations, status changes, and coordinates between subscriptions and their related orders.

**Key Responsibilities:**
- Processing subscription renewals and expirations
- Managing subscription status transitions
- Handling subscription payment success/failure
- Coordinating scheduled subscription events
- Backward compatibility for legacy subscription data

### Static Methods

#### init()

```php
public static function init()
```

**Description:** Initializes the class by hooking into WordPress and WooCommerce actions/filters.

**Example:**
```php
// Called automatically during plugin initialization
WC_Subscriptions_Manager::init();
```

---

#### prepare_renewal()

```php
public static function prepare_renewal( $subscription_id )
```

**Parameters:**
- `$subscription_id` (int): The subscription ID

**Description:** Prepares a subscription for renewal processing.

**Example:**
```php
$subscription_id = 123;
WC_Subscriptions_Manager::prepare_renewal( $subscription_id );
```

**Related Methods:**
- `process_renewal()`

---

#### process_renewal()

```php
public static function process_renewal( $subscription_id, $required_status, $order_note )
```

**Parameters:**
- `$subscription_id` (int): Subscription ID
- `$required_status` (string): Required status to process renewal
- `$order_note` (string): Note to add to renewal order

**Description:** Processes a scheduled renewal payment for a subscription.

**Example:**
```php
$subscription_id = 123;
WC_Subscriptions_Manager::process_renewal(
    $subscription_id,
    'active',
    'Scheduled renewal payment'
);
```

**Related Methods:**
- `prepare_renewal()`
- `expire_subscription()`

---

#### expire_subscription()

```php
public static function expire_subscription( $subscription_id, $deprecated = null )
```

**Parameters:**
- `$subscription_id` (int): The subscription ID to expire

**Description:** Expires a subscription when it reaches its end date.

**Example:**
```php
$subscription_id = 123;
WC_Subscriptions_Manager::expire_subscription( $subscription_id );

// This will:
// - Change status to 'expired'
// - Add order note
// - Clear scheduled events
// - Trigger 'woocommerce_scheduled_subscription_expiration' hook
```

**Related Methods:**
- `process_renewal()`
- `cancel_subscription()`

---

#### activate_subscriptions_for_order()

```php
public static function activate_subscriptions_for_order( $order )
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID

**Description:** Activates all subscriptions associated with an order when payment is complete.

**Example:**
```php
// After successful payment
$order_id = 456;
$order = wc_get_order( $order_id );
WC_Subscriptions_Manager::activate_subscriptions_for_order( $order );
```

**Related Methods:**
- `process_subscriptions_on_checkout()`
- `cancel_subscriptions_for_order()`

---

#### cancel_subscriptions_for_order()

```php
public static function cancel_subscriptions_for_order( $order )
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID

**Description:** Cancels all subscriptions related to an order.

**Example:**
```php
$order = wc_get_order( 456 );
WC_Subscriptions_Manager::cancel_subscriptions_for_order( $order );
```

**Related Methods:**
- `activate_subscriptions_for_order()`
- `cancel_users_subscriptions()`

---

#### put_subscription_on_hold_for_order()

```php
public static function put_subscription_on_hold_for_order( $order )
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID

**Description:** Puts subscriptions related to an order on hold.

**Example:**
```php
// When order is put on hold
$order = wc_get_order( 456 );
WC_Subscriptions_Manager::put_subscription_on_hold_for_order( $order );
```

**Related Methods:**
- `activate_subscriptions_for_order()`

---

#### user_has_subscription()

```php
public static function user_has_subscription( $user_id = 0, $product_id = 0, $status = 'any' ): bool
```

**Parameters:**
- `$user_id` (int): User ID (0 for current user)
- `$product_id` (int): Product ID to check (0 for any product)
- `$status` (string): Subscription status to check ('any', 'active', etc.)

**Returns:** `bool` - True if user has matching subscription

**Description:** Checks if a user has a subscription for a specific product.

**Example:**
```php
$user_id = 1;
$product_id = 456;

// Check if user has any active subscription
if ( WC_Subscriptions_Manager::user_has_subscription( $user_id, 0, 'active' ) ) {
    echo 'User has active subscriptions';
}

// Check for specific product
if ( WC_Subscriptions_Manager::user_has_subscription( $user_id, $product_id, 'active' ) ) {
    echo 'User has active subscription for this product';
}

// Check for any status
if ( WC_Subscriptions_Manager::user_has_subscription( $user_id, $product_id, 'any' ) ) {
    echo 'User has subscription for this product (any status)';
}
```

**Related Methods:**
- `get_users_subscriptions()`

---

#### get_users_subscriptions()

```php
public static function get_users_subscriptions( $user_id = 0, $order_ids = array() ): array
```

**Parameters:**
- `$user_id` (int): User ID (0 for current user)
- `$order_ids` (array): Filter by specific order IDs

**Returns:** `array` - Array of WC_Subscription objects

**Description:** Gets all subscriptions for a user.

**Example:**
```php
$user_id = 1;

// Get all subscriptions for user
$subscriptions = WC_Subscriptions_Manager::get_users_subscriptions( $user_id );

foreach ( $subscriptions as $subscription ) {
    echo 'Subscription #' . $subscription->get_order_number();
    echo ' - Status: ' . $subscription->get_status();
}

// Get subscriptions for specific orders
$order_ids = array( 100, 101, 102 );
$filtered_subscriptions = WC_Subscriptions_Manager::get_users_subscriptions( $user_id, $order_ids );
```

**Related Methods:**
- `user_has_subscription()`
- `get_all_users_subscriptions()`

---

#### get_subscription_period_strings()

```php
public static function get_subscription_period_strings( $number = 1, $period = '' ): string
```

**Parameters:**
- `$number` (int): The interval number
- `$period` (string): The period ('day', 'week', 'month', 'year')

**Returns:** `string` - Formatted period string

**Description:** Returns a formatted period string for display.

**Example:**
```php
// Get period strings
$period1 = WC_Subscriptions_Manager::get_subscription_period_strings( 1, 'month' );
echo $period1; // "month"

$period2 = WC_Subscriptions_Manager::get_subscription_period_strings( 3, 'month' );
echo $period2; // "3 months"

$period3 = WC_Subscriptions_Manager::get_subscription_period_strings( 1, 'year' );
echo $period3; // "year"
```

**Related Methods:**
- `get_subscription_trial_period_strings()`
- `get_available_time_periods()`

---

#### get_subscription_ranges()

```php
public static function get_subscription_ranges( $subscription_period = '' ): array
```

**Parameters:**
- `$subscription_period` (string): The billing period

**Returns:** `array` - Array of subscription length options

**Description:** Gets available subscription length ranges for a given period.

**Example:**
```php
// Get ranges for monthly subscriptions
$ranges = WC_Subscriptions_Manager::get_subscription_ranges( 'month' );
// Returns: array( 0 => 'Never expire', 1 => '1 month', 2 => '2 months', ... )

// Use in a select field
foreach ( $ranges as $key => $label ) {
    echo '<option value="' . $key . '">' . $label . '</option>';
}
```

---

### Common Usage Patterns

#### Processing Subscription Events

```php
// Process renewal
WC_Subscriptions_Manager::process_renewal( $subscription_id, 'active', 'Scheduled renewal' );

// Expire subscription
WC_Subscriptions_Manager::expire_subscription( $subscription_id );

// Handle order payment
$order = wc_get_order( $order_id );
WC_Subscriptions_Manager::activate_subscriptions_for_order( $order );
```

#### User Subscription Checks

```php
$user_id = get_current_user_id();
$product_id = 456;

// Check if user can purchase
if ( WC_Subscriptions_Manager::user_has_subscription( $user_id, $product_id, 'active' ) ) {
    // User already has active subscription
    wc_add_notice( 'You already have an active subscription for this product.', 'error' );
} else {
    // Allow purchase
}
```

---

## WC_Subscriptions_Product

**File:** `/includes/core/class-wc-subscriptions-product.php`

### Overview

The `WC_Subscriptions_Product` class provides static methods for working with subscription products. It handles product-level subscription data including pricing, billing periods, trials, sign-up fees, and synchronization settings.

**Key Features:**
- Determining if a product is a subscription
- Getting subscription-specific meta data
- Calculating subscription pricing strings
- Managing product variations
- Handling grouped subscription products

### Static Methods

#### is_subscription()

```php
public static function is_subscription( $product ): bool
```

**Parameters:**
- `$product` (WC_Product|int): Product object or product ID

**Returns:** `bool` - True if product is a subscription

**Description:** Checks if a product is a subscription type.

**Example:**
```php
$product_id = 456;
$product = wc_get_product( $product_id );

if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    echo 'This is a subscription product';

    // Get subscription details
    $price = WC_Subscriptions_Product::get_price( $product );
    $period = WC_Subscriptions_Product::get_period( $product );
}

// Can also pass product ID
if ( WC_Subscriptions_Product::is_subscription( $product_id ) ) {
    echo 'Product is a subscription';
}
```

**Related Methods:**
- `is_variable_subscription()`
- `get_price()`

**Notes:**
- Works with 'subscription', 'subscription_variation', and 'variable-subscription' product types

---

#### is_variable_subscription()

```php
public static function is_variable_subscription( $product ): bool
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `bool` - True if product is a variable subscription

**Description:** Checks if a product is a variable subscription.

**Example:**
```php
$product = wc_get_product( 456 );

if ( WC_Subscriptions_Product::is_variable_subscription( $product ) ) {
    // Get variations
    $variations = $product->get_children();

    foreach ( $variations as $variation_id ) {
        $variation = wc_get_product( $variation_id );
        echo $variation->get_name();
    }
}
```

**Related Methods:**
- `is_subscription()`

---

#### get_price()

```php
public static function get_price( $product ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `string` - The subscription price per period

**Description:** Gets the active recurring price for a subscription product.

**Example:**
```php
$product = wc_get_product( 456 );

$price = WC_Subscriptions_Product::get_price( $product );
echo 'Subscription price: $' . number_format( $price, 2 );

// Compare regular and sale prices
$regular_price = WC_Subscriptions_Product::get_regular_price( $product );
$sale_price = WC_Subscriptions_Product::get_sale_price( $product );

if ( $sale_price ) {
    echo 'Regular: $' . $regular_price . ', Sale: $' . $sale_price;
}
```

**Related Methods:**
- `get_regular_price()`
- `get_sale_price()`
- `get_sign_up_fee()`

---

#### get_period()

```php
public static function get_period( $product ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `string` - The billing period ('day', 'week', 'month', 'year')

**Description:** Gets the subscription billing period.

**Example:**
```php
$product = wc_get_product( 456 );

$period = WC_Subscriptions_Product::get_period( $product );
$interval = WC_Subscriptions_Product::get_interval( $product );

echo "Bills every $interval $period";
// Output: "Bills every 1 month" or "Bills every 3 months"
```

**Related Methods:**
- `get_interval()`
- `get_length()`

---

#### get_interval()

```php
public static function get_interval( $product ): int
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `int` - The billing interval (e.g., 1, 2, 3)

**Description:** Gets how often the subscription bills.

**Example:**
```php
$product = wc_get_product( 456 );

$interval = WC_Subscriptions_Product::get_interval( $product );
$period = WC_Subscriptions_Product::get_period( $product );

if ( $interval === 1 ) {
    echo "Bills every $period";
} else {
    echo "Bills every $interval {$period}s";
}
```

**Related Methods:**
- `get_period()`

---

#### get_length()

```php
public static function get_length( $product ): int
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `int` - Subscription length (0 = never expires)

**Description:** Gets the total subscription length.

**Example:**
```php
$product = wc_get_product( 456 );

$length = WC_Subscriptions_Product::get_length( $product );
$period = WC_Subscriptions_Product::get_period( $product );

if ( $length === 0 ) {
    echo 'Never expires';
} else {
    echo "Subscription runs for $length {$period}s";
}
```

**Related Methods:**
- `get_period()`
- `get_interval()`

---

#### get_trial_length()

```php
public static function get_trial_length( $product ): int
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `int` - Trial length (0 = no trial)

**Description:** Gets the length of the free trial period.

**Example:**
```php
$product = wc_get_product( 456 );

$trial_length = WC_Subscriptions_Product::get_trial_length( $product );
$trial_period = WC_Subscriptions_Product::get_trial_period( $product );

if ( $trial_length > 0 ) {
    echo "$trial_length $trial_period free trial";
}
```

**Related Methods:**
- `get_trial_period()`
- `get_trial_expiration_date()`

---

#### get_trial_period()

```php
public static function get_trial_period( $product ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `string` - The trial period ('day', 'week', 'month', 'year')

**Description:** Gets the trial period unit.

**Example:**
```php
$product = wc_get_product( 456 );

$trial_length = WC_Subscriptions_Product::get_trial_length( $product );
$trial_period = WC_Subscriptions_Product::get_trial_period( $product );

if ( $trial_length > 0 ) {
    echo "Free trial: $trial_length $trial_period";
}
```

**Related Methods:**
- `get_trial_length()`

---

#### get_sign_up_fee()

```php
public static function get_sign_up_fee( $product ): float
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `float` - The sign-up fee amount

**Description:** Gets the one-time sign-up fee for the subscription.

**Example:**
```php
$product = wc_get_product( 456 );

$signup_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );

if ( $signup_fee > 0 ) {
    echo 'Sign-up fee: $' . number_format( $signup_fee, 2 );

    // Calculate total initial payment
    $recurring_price = WC_Subscriptions_Product::get_price( $product );
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );

    if ( $trial_length > 0 ) {
        $initial_payment = $signup_fee; // Only sign-up fee during trial
    } else {
        $initial_payment = $recurring_price + $signup_fee;
    }

    echo 'Initial payment: $' . number_format( $initial_payment, 2 );
}
```

**Related Methods:**
- `get_price()`
- `get_trial_length()`

---

#### get_price_string()

```php
public static function get_price_string( $product, $include = array() ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID
- `$include` (array): Options for what to include in the string

**Returns:** `string` - Formatted price string (e.g., "$10 / month with $5 sign-up fee")

**Description:** Returns a formatted string describing the subscription pricing.

**Example:**
```php
$product = wc_get_product( 456 );

// Default price string
$price_string = WC_Subscriptions_Product::get_price_string( $product );
echo $price_string; // "$20 / month"

// Custom options
$price_string = WC_Subscriptions_Product::get_price_string(
    $product,
    array(
        'subscription_length' => false, // Don't show length
        'sign_up_fee'         => true,  // Show sign-up fee
        'trial_length'        => true,  // Show trial
    )
);
echo $price_string; // "$20 / month with 7 days free trial and a $10 sign-up fee"

// Exclude tax
$price_string = WC_Subscriptions_Product::get_price_string(
    $product,
    array(
        'tax_calculation' => 'exclude_tax',
    )
);
```

**Related Methods:**
- `get_price()`
- `get_period()`
- `get_interval()`

**Notes:**
- Include array options:
  - `tax_calculation`: 'include_tax', 'exclude_tax', or false
  - `subscription_price`: bool
  - `subscription_period`: bool
  - `subscription_length`: bool
  - `sign_up_fee`: bool
  - `trial_length`: bool

---

#### get_expiration_date()

```php
public static function get_expiration_date( $product, $from_date = '' ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID
- `$from_date` (string): Start date (default: current date)

**Returns:** `string` - MySQL formatted expiration date or 0 if no expiration

**Description:** Calculates when a subscription for this product will expire.

**Example:**
```php
$product = wc_get_product( 456 );

// Get expiration from today
$expiration = WC_Subscriptions_Product::get_expiration_date( $product );

if ( $expiration !== 0 ) {
    echo 'Subscription will expire on: ' . date( 'F j, Y', strtotime( $expiration ) );
} else {
    echo 'Subscription never expires';
}

// Get expiration from specific date
$start_date = '2025-01-01 00:00:00';
$expiration = WC_Subscriptions_Product::get_expiration_date( $product, $start_date );
```

**Related Methods:**
- `get_length()`
- `get_trial_expiration_date()`
- `get_first_renewal_payment_date()`

---

#### get_trial_expiration_date()

```php
public static function get_trial_expiration_date( $product, $from_date = '' ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID
- `$from_date` (string): Start date (default: current date)

**Returns:** `string` - Trial expiration date or 0 if no trial

**Description:** Calculates when the free trial period will end.

**Example:**
```php
$product = wc_get_product( 456 );

$trial_end = WC_Subscriptions_Product::get_trial_expiration_date( $product );

if ( $trial_end !== 0 ) {
    echo 'Trial ends on: ' . date( 'F j, Y', strtotime( $trial_end ) );

    // Calculate days remaining
    $days_remaining = ceil( ( strtotime( $trial_end ) - time() ) / DAY_IN_SECONDS );
    echo "$days_remaining days remaining in trial";
} else {
    echo 'No trial period';
}
```

**Related Methods:**
- `get_trial_length()`
- `get_trial_period()`
- `get_first_renewal_payment_date()`

---

#### get_first_renewal_payment_date()

```php
public static function get_first_renewal_payment_date( $product, $from_date = '', $timezone = 'gmt' ): string
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID
- `$from_date` (string): Start date (default: current date)
- `$timezone` (string): 'gmt' or 'site'

**Returns:** `string` - First renewal date or 0

**Description:** Gets the date of the first renewal payment.

**Example:**
```php
$product = wc_get_product( 456 );

$first_renewal = WC_Subscriptions_Product::get_first_renewal_payment_date( $product );

if ( $first_renewal !== 0 ) {
    echo 'First renewal on: ' . date( 'F j, Y', strtotime( $first_renewal ) );
}

// Check if trial affects first payment
$trial_length = WC_Subscriptions_Product::get_trial_length( $product );
if ( $trial_length > 0 ) {
    echo 'First payment after trial period';
}
```

**Related Methods:**
- `get_trial_expiration_date()`
- `get_period()`
- `get_interval()`

---

#### needs_one_time_shipping()

```php
public static function needs_one_time_shipping( $product ): bool
```

**Parameters:**
- `$product` (WC_Product|int): Product object or ID

**Returns:** `bool` - True if product only ships once

**Description:** Checks if the subscription product requires shipping only on the first order.

**Example:**
```php
$product = wc_get_product( 456 );

if ( WC_Subscriptions_Product::needs_one_time_shipping( $product ) ) {
    echo 'Ships once at signup';
} else {
    echo 'Ships with each renewal';
}
```

---

### Common Usage Patterns

#### Displaying Product Subscription Details

```php
$product = wc_get_product( $product_id );

if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    // Get all subscription details
    $price = WC_Subscriptions_Product::get_price( $product );
    $period = WC_Subscriptions_Product::get_period( $product );
    $interval = WC_Subscriptions_Product::get_interval( $product );
    $length = WC_Subscriptions_Product::get_length( $product );
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );
    $trial_period = WC_Subscriptions_Product::get_trial_period( $product );
    $signup_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );

    // Display formatted
    echo 'Price: $' . $price . ' every ' . $interval . ' ' . $period;

    if ( $trial_length > 0 ) {
        echo ' with ' . $trial_length . ' ' . $trial_period . ' free trial';
    }

    if ( $signup_fee > 0 ) {
        echo ' and $' . $signup_fee . ' sign-up fee';
    }

    if ( $length > 0 ) {
        echo ' for ' . $length . ' ' . $period . 's';
    }

    // Or use built-in formatter
    echo WC_Subscriptions_Product::get_price_string( $product );
}
```

#### Product Eligibility Checks

```php
$product = wc_get_product( $product_id );

// Check if subscription
if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
    return; // Not a subscription
}

// Check trial
$has_trial = WC_Subscriptions_Product::get_trial_length( $product ) > 0;

// Check sign-up fee
$has_signup_fee = WC_Subscriptions_Product::get_sign_up_fee( $product ) > 0;

// Calculate initial payment
if ( $has_trial ) {
    $initial_payment = $has_signup_fee ? $signup_fee : 0;
} else {
    $initial_payment = WC_Subscriptions_Product::get_price( $product );
    if ( $has_signup_fee ) {
        $initial_payment += $signup_fee;
    }
}
```

---

## WC_Subscriptions_Cart

**File:** `/includes/core/class-wc-subscriptions-cart.php`

### Overview

The `WC_Subscriptions_Cart` class manages subscription products in the shopping cart. It handles cart calculations, recurring totals, shipping, taxes, and displays subscription information during checkout.

**Key Features:**
- Calculating recurring cart totals
- Managing subscription shipping
- Handling trial periods in cart
- Cart validation for subscription products
- Displaying subscription details in cart/checkout

### Static Methods

#### cart_contains_subscription()

```php
public static function cart_contains_subscription(): bool
```

**Returns:** `bool` - True if cart contains any subscription products

**Description:** Checks if the cart contains any subscription products.

**Example:**
```php
if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
    echo 'Your cart contains subscription products';

    // Get recurring totals
    $recurring_total = WC_Subscriptions_Cart::get_recurring_total();
    echo 'Recurring total: $' . number_format( $recurring_total, 2 );
}
```

**Related Methods:**
- `cart_contains_free_trial()`
- `get_recurring_total()`

---

#### cart_contains_free_trial()

```php
public static function cart_contains_free_trial(): bool
```

**Returns:** `bool` - True if cart contains products with free trials

**Description:** Checks if any subscription in the cart has a free trial.

**Example:**
```php
if ( WC_Subscriptions_Cart::cart_contains_free_trial() ) {
    echo 'Start your free trial today!';

    $trial_length = WC_Subscriptions_Cart::get_cart_subscription_trial_length();
    $trial_period = WC_Subscriptions_Cart::get_cart_subscription_trial_period();

    echo "$trial_length $trial_period free trial included";
}
```

**Related Methods:**
- `get_cart_subscription_trial_length()`
- `get_cart_subscription_trial_period()`

---

#### get_recurring_total()

```php
public static function get_recurring_total(): float
```

**Returns:** `float` - The recurring total amount

**Description:** Gets the total recurring amount for subscriptions in the cart.

**Example:**
```php
$recurring_total = WC_Subscriptions_Cart::get_recurring_total();
$initial_total = WC()->cart->get_total( 'edit' );

echo 'Today: $' . number_format( $initial_total, 2 );
echo 'Recurring: $' . number_format( $recurring_total, 2 );

// Show savings
if ( $initial_total != $recurring_total ) {
    $difference = abs( $initial_total - $recurring_total );
    echo 'Save $' . number_format( $difference, 2 ) . ' on renewals';
}
```

**Related Methods:**
- `get_recurring_total_ex_tax()`
- `get_recurring_subtotal()`
- `get_recurring_shipping_total()`
- `get_recurring_total_tax()`

---

#### get_recurring_subtotal()

```php
public static function get_recurring_subtotal(): float
```

**Returns:** `float` - Recurring subtotal (products only, before discounts/shipping/tax)

**Description:** Gets the recurring subtotal for subscription items.

**Example:**
```php
$subtotal = WC_Subscriptions_Cart::get_recurring_subtotal();
$total = WC_Subscriptions_Cart::get_recurring_total();
$discount = WC_Subscriptions_Cart::get_recurring_discount_total();

echo 'Subtotal: $' . number_format( $subtotal, 2 );
echo 'Discount: -$' . number_format( $discount, 2 );
echo 'Total: $' . number_format( $total, 2 );
```

**Related Methods:**
- `get_recurring_total()`
- `get_recurring_subtotal_ex_tax()`

---

#### get_recurring_shipping_total()

```php
public static function get_recurring_shipping_total(): float
```

**Returns:** `float` - Recurring shipping cost

**Description:** Gets the shipping cost that will be charged on renewals.

**Example:**
```php
$shipping = WC_Subscriptions_Cart::get_recurring_shipping_total();

if ( $shipping > 0 ) {
    echo 'Recurring shipping: $' . number_format( $shipping, 2 );
}

// Check if one-time shipping
if ( WC_Subscriptions_Cart::charge_shipping_up_front() ) {
    echo 'Shipping charged once at signup';
}
```

**Related Methods:**
- `get_recurring_shipping_tax_total()`
- `charge_shipping_up_front()`

---

#### get_recurring_total_tax()

```php
public static function get_recurring_total_tax(): float
```

**Returns:** `float` - Total recurring tax amount

**Description:** Gets the total tax for recurring payments.

**Example:**
```php
$total_tax = WC_Subscriptions_Cart::get_recurring_total_tax();
$total_ex_tax = WC_Subscriptions_Cart::get_recurring_total_ex_tax();
$total = WC_Subscriptions_Cart::get_recurring_total();

echo 'Subtotal: $' . number_format( $total_ex_tax, 2 );
echo 'Tax: $' . number_format( $total_tax, 2 );
echo 'Total: $' . number_format( $total, 2 );
```

**Related Methods:**
- `get_recurring_taxes()`
- `get_recurring_total_ex_tax()`

---

#### get_cart_subscription_string()

```php
public static function get_cart_subscription_string( $initial_amount, $recurring_amount, $args = array() ): string
```

**Parameters:**
- `$initial_amount` (string): Initial payment amount
- `$recurring_amount` (string): Recurring payment amount
- `$args` (array): Additional display arguments

**Returns:** `string` - Formatted subscription string

**Description:** Creates a formatted string describing the subscription in the cart.

**Example:**
```php
$initial = wc_price( WC()->cart->get_total( 'edit' ) );
$recurring = wc_price( WC_Subscriptions_Cart::get_recurring_total() );

$subscription_string = WC_Subscriptions_Cart::get_cart_subscription_string(
    $initial,
    $recurring
);

echo $subscription_string;
// Output: "$29.99 now then $19.99 every month"

// With custom args
$args = array(
    'subscription_length' => true,
    'trial_length' => true,
);
$subscription_string = WC_Subscriptions_Cart::get_cart_subscription_string(
    $initial,
    $recurring,
    $args
);
```

**Related Methods:**
- `get_recurring_total()`

---

#### get_cart_subscription_period()

```php
public static function get_cart_subscription_period(): string
```

**Returns:** `string` - Billing period ('day', 'week', 'month', 'year')

**Description:** Gets the billing period for subscriptions in the cart.

**Example:**
```php
$period = WC_Subscriptions_Cart::get_cart_subscription_period();
$interval = WC_Subscriptions_Cart::get_cart_subscription_interval();

echo "Bills every $interval $period";
// Output: "Bills every 1 month" or "Bills every 3 months"
```

**Related Methods:**
- `get_cart_subscription_interval()`
- `get_cart_subscription_length()`

---

#### get_cart_subscription_interval()

```php
public static function get_cart_subscription_interval(): int
```

**Returns:** `int` - Billing interval

**Description:** Gets the billing interval for cart subscriptions.

**Example:**
```php
$interval = WC_Subscriptions_Cart::get_cart_subscription_interval();
$period = WC_Subscriptions_Cart::get_cart_subscription_period();

if ( $interval === 1 ) {
    echo "Billed every $period";
} else {
    echo "Billed every $interval {$period}s";
}
```

**Related Methods:**
- `get_cart_subscription_period()`

---

#### get_cart_subscription_length()

```php
public static function get_cart_subscription_length(): int
```

**Returns:** `int` - Subscription length (0 = never expires)

**Description:** Gets the subscription length for products in the cart.

**Example:**
```php
$length = WC_Subscriptions_Cart::get_cart_subscription_length();
$period = WC_Subscriptions_Cart::get_cart_subscription_period();

if ( $length === 0 ) {
    echo 'Subscription never expires';
} else {
    echo "Subscription runs for $length {$period}s";
}
```

**Related Methods:**
- `get_cart_subscription_period()`

---

#### get_cart_subscription_trial_length()

```php
public static function get_cart_subscription_trial_length(): int
```

**Returns:** `int` - Trial length (0 = no trial)

**Description:** Gets the trial length for subscriptions in the cart.

**Example:**
```php
$trial_length = WC_Subscriptions_Cart::get_cart_subscription_trial_length();
$trial_period = WC_Subscriptions_Cart::get_cart_subscription_trial_period();

if ( $trial_length > 0 ) {
    echo "Includes $trial_length $trial_period free trial";
}
```

**Related Methods:**
- `get_cart_subscription_trial_period()`
- `cart_contains_free_trial()`

---

#### get_cart_subscription_trial_period()

```php
public static function get_cart_subscription_trial_period(): string
```

**Returns:** `string` - Trial period ('day', 'week', 'month', 'year')

**Description:** Gets the trial period for cart subscriptions.

**Example:**
```php
$trial_period = WC_Subscriptions_Cart::get_cart_subscription_trial_period();
$trial_length = WC_Subscriptions_Cart::get_cart_subscription_trial_length();

if ( $trial_length > 0 ) {
    echo "Free trial: $trial_length $trial_period";
}
```

**Related Methods:**
- `get_cart_subscription_trial_length()`

---

#### display_recurring_totals()

```php
public static function display_recurring_totals()
```

**Description:** Displays the recurring totals table in the cart/checkout.

**Example:**
```php
// Automatically called by WooCommerce during cart display
// You can also manually trigger it:

if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
    WC_Subscriptions_Cart::display_recurring_totals();
}
```

**Related Methods:**
- `get_recurring_total()`
- `get_cart_subscription_string()`

---

### Common Usage Patterns

#### Displaying Cart Subscription Information

```php
if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
    // Get cart subscription details
    $period = WC_Subscriptions_Cart::get_cart_subscription_period();
    $interval = WC_Subscriptions_Cart::get_cart_subscription_interval();
    $recurring_total = WC_Subscriptions_Cart::get_recurring_total();

    // Display
    echo 'Recurring total: $' . number_format( $recurring_total, 2 );
    echo ' every ' . $interval . ' ' . $period;

    // Check for trial
    if ( WC_Subscriptions_Cart::cart_contains_free_trial() ) {
        $trial_length = WC_Subscriptions_Cart::get_cart_subscription_trial_length();
        $trial_period = WC_Subscriptions_Cart::get_cart_subscription_trial_period();
        echo ' with ' . $trial_length . ' ' . $trial_period . ' free trial';
    }
}
```

#### Custom Cart Total Display

```php
if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
    $initial_total = WC()->cart->get_total( 'edit' );
    $recurring_total = WC_Subscriptions_Cart::get_recurring_total();
    $recurring_subtotal = WC_Subscriptions_Cart::get_recurring_subtotal();
    $recurring_shipping = WC_Subscriptions_Cart::get_recurring_shipping_total();
    $recurring_tax = WC_Subscriptions_Cart::get_recurring_total_tax();

    echo '<div class="subscription-totals">';
    echo '<h3>Today\'s Total</h3>';
    echo '<p>$' . number_format( $initial_total, 2 ) . '</p>';

    echo '<h3>Recurring Total</h3>';
    echo '<p>Subtotal: $' . number_format( $recurring_subtotal, 2 ) . '</p>';
    echo '<p>Shipping: $' . number_format( $recurring_shipping, 2 ) . '</p>';
    echo '<p>Tax: $' . number_format( $recurring_tax, 2 ) . '</p>';
    echo '<p><strong>Total: $' . number_format( $recurring_total, 2 ) . '</strong></p>';
    echo '</div>';
}
```

---

## WC_Subscriptions_Order

**File:** `/includes/core/class-wc-subscriptions-order.php`

### Overview

The `WC_Subscriptions_Order` class provides static methods for working with orders that contain subscriptions. It handles the relationship between orders and subscriptions, order meta data, and order-level subscription information.

**Key Features:**
- Detecting subscription orders
- Getting subscription data from orders
- Managing order-subscription relationships
- Order-level subscription calculations
- Order display customization

### Static Methods

#### order_contains_subscription()

```php
public static function order_contains_subscription( $order ): bool
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID

**Returns:** `bool` - True if order contains subscription

**Description:** Checks if an order contains any subscription products.

**Example:**
```php
$order_id = 456;
$order = wc_get_order( $order_id );

if ( WC_Subscriptions_Order::order_contains_subscription( $order ) ) {
    echo 'This order contains subscriptions';

    // Get related subscriptions
    $subscriptions = wcs_get_subscriptions_for_order( $order_id );
    foreach ( $subscriptions as $subscription ) {
        echo 'Subscription #' . $subscription->get_order_number();
    }
}
```

**Related Methods:**
- `get_recurring_total()`
- `get_users_subscription_orders()`

---

#### get_recurring_total()

```php
public static function get_recurring_total( $order, $product_id = 0 ): float
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `float` - Recurring total amount

**Description:** Gets the recurring total for subscription items in an order.

**Example:**
```php
$order = wc_get_order( 456 );

$recurring_total = WC_Subscriptions_Order::get_recurring_total( $order );
echo 'Recurring total: $' . number_format( $recurring_total, 2 );

// Get for specific product
$product_id = 789;
$product_recurring = WC_Subscriptions_Order::get_recurring_total( $order, $product_id );
```

**Related Methods:**
- `get_recurring_total_ex_tax()`
- `get_total_initial_payment()`

---

#### get_total_initial_payment()

```php
public static function get_total_initial_payment( $order, $product_id = 0 ): float
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `float` - Initial payment amount

**Description:** Gets the total initial payment (including sign-up fees).

**Example:**
```php
$order = wc_get_order( 456 );

$initial_payment = WC_Subscriptions_Order::get_total_initial_payment( $order );
$recurring_total = WC_Subscriptions_Order::get_recurring_total( $order );

echo 'Initial payment: $' . number_format( $initial_payment, 2 );
echo 'Recurring payment: $' . number_format( $recurring_total, 2 );

if ( $initial_payment > $recurring_total ) {
    $signup_fee = $initial_payment - $recurring_total;
    echo 'Sign-up fee: $' . number_format( $signup_fee, 2 );
}
```

**Related Methods:**
- `get_sign_up_fee()`
- `get_recurring_total()`

---

#### get_sign_up_fee()

```php
public static function get_sign_up_fee( $order, $product_id = 0 ): float
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `float` - Sign-up fee amount

**Description:** Gets the sign-up fee from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$signup_fee = WC_Subscriptions_Order::get_sign_up_fee( $order );

if ( $signup_fee > 0 ) {
    echo 'Sign-up fee: $' . number_format( $signup_fee, 2 );
}
```

**Related Methods:**
- `get_total_initial_payment()`

---

#### get_subscription_period()

```php
public static function get_subscription_period( $order, $product_id = 0 ): string
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `string` - Billing period ('day', 'week', 'month', 'year')

**Description:** Gets the subscription billing period from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$period = WC_Subscriptions_Order::get_subscription_period( $order );
$interval = WC_Subscriptions_Order::get_subscription_interval( $order );

echo "Bills every $interval $period";
```

**Related Methods:**
- `get_subscription_interval()`
- `get_subscription_length()`

---

#### get_subscription_interval()

```php
public static function get_subscription_interval( $order, $product_id = 0 ): int
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `int` - Billing interval

**Description:** Gets the billing interval from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$interval = WC_Subscriptions_Order::get_subscription_interval( $order );
$period = WC_Subscriptions_Order::get_subscription_period( $order );

echo "Subscription: every $interval $period";
```

**Related Methods:**
- `get_subscription_period()`

---

#### get_subscription_length()

```php
public static function get_subscription_length( $order, $product_id = 0 ): int
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `int` - Subscription length (0 = never expires)

**Description:** Gets the subscription length from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$length = WC_Subscriptions_Order::get_subscription_length( $order );
$period = WC_Subscriptions_Order::get_subscription_period( $order );

if ( $length === 0 ) {
    echo 'Never expires';
} else {
    echo "Length: $length {$period}s";
}
```

**Related Methods:**
- `get_subscription_period()`

---

#### get_subscription_trial_length()

```php
public static function get_subscription_trial_length( $order, $product_id = 0 ): int
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `int` - Trial length (0 = no trial)

**Description:** Gets the trial length from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$trial_length = WC_Subscriptions_Order::get_subscription_trial_length( $order );
$trial_period = WC_Subscriptions_Order::get_subscription_trial_period( $order );

if ( $trial_length > 0 ) {
    echo "Trial: $trial_length $trial_period";
}
```

**Related Methods:**
- `get_subscription_trial_period()`

---

#### get_subscription_trial_period()

```php
public static function get_subscription_trial_period( $order, $product_id = 0 ): string
```

**Parameters:**
- `$order` (WC_Order|int): Order object or ID
- `$product_id` (int): Optional specific product ID

**Returns:** `string` - Trial period ('day', 'week', 'month', 'year')

**Description:** Gets the trial period from an order.

**Example:**
```php
$order = wc_get_order( 456 );

$trial_period = WC_Subscriptions_Order::get_subscription_trial_period( $order );
$trial_length = WC_Subscriptions_Order::get_subscription_trial_length( $order );

if ( $trial_length > 0 ) {
    echo "Free trial: $trial_length $trial_period";
}
```

**Related Methods:**
- `get_subscription_trial_length()`

---

#### get_users_subscription_orders()

```php
public static function get_users_subscription_orders( $user_id = 0 ): array
```

**Parameters:**
- `$user_id` (int): User ID (0 for current user)

**Returns:** `array` - Array of order objects

**Description:** Gets all orders containing subscriptions for a user.

**Example:**
```php
$user_id = 1;

$orders = WC_Subscriptions_Order::get_users_subscription_orders( $user_id );

foreach ( $orders as $order ) {
    echo 'Order #' . $order->get_order_number();
    echo ' - ' . $order->get_status();
    echo ' - $' . $order->get_total();
}
```

**Related Methods:**
- `order_contains_subscription()`

---

### Common Usage Patterns

#### Order Information Display

```php
$order = wc_get_order( $order_id );

if ( WC_Subscriptions_Order::order_contains_subscription( $order ) ) {
    // Get subscription details
    $period = WC_Subscriptions_Order::get_subscription_period( $order );
    $interval = WC_Subscriptions_Order::get_subscription_interval( $order );
    $length = WC_Subscriptions_Order::get_subscription_length( $order );
    $trial_length = WC_Subscriptions_Order::get_subscription_trial_length( $order );
    $trial_period = WC_Subscriptions_Order::get_subscription_trial_period( $order );

    // Get totals
    $initial_payment = WC_Subscriptions_Order::get_total_initial_payment( $order );
    $recurring_total = WC_Subscriptions_Order::get_recurring_total( $order );
    $signup_fee = WC_Subscriptions_Order::get_sign_up_fee( $order );

    // Display
    echo '<div class="subscription-details">';
    echo '<p>Initial payment: $' . number_format( $initial_payment, 2 ) . '</p>';
    echo '<p>Recurring: $' . number_format( $recurring_total, 2 ) . ' every ' . $interval . ' ' . $period . '</p>';

    if ( $signup_fee > 0 ) {
        echo '<p>Sign-up fee: $' . number_format( $signup_fee, 2 ) . '</p>';
    }

    if ( $trial_length > 0 ) {
        echo '<p>Trial: ' . $trial_length . ' ' . $trial_period . ' free</p>';
    }

    if ( $length > 0 ) {
        echo '<p>Length: ' . $length . ' ' . $period . 's</p>';
    }
    echo '</div>';
}
```

---

## WC_Subscriptions_Renewal_Order

**File:** `/includes/core/class-wc-subscriptions-renewal-order.php`

### Overview

The `WC_Subscriptions_Renewal_Order` class handles renewal orders - orders automatically or manually created for subscription renewals. It manages the renewal order lifecycle, payment processing, and coordination between renewal orders and their parent subscriptions.

**Key Features:**
- Processing renewal order payments
- Managing renewal order lifecycle
- Preventing customer cancellation of renewal orders
- Syncing renewal payment status with subscriptions

### Static Methods

#### trigger_renewal_payment_complete()

```php
public static function trigger_renewal_payment_complete( $order_id )
```

**Parameters:**
- `$order_id` (int): Renewal order ID

**Description:** Triggers special hook when payment is completed on renewal orders.

**Example:**
```php
// Automatically called by WooCommerce when renewal payment completes
// You can also call it manually:
$renewal_order_id = 456;
WC_Subscriptions_Renewal_Order::trigger_renewal_payment_complete( $renewal_order_id );

// Hook into renewal payment complete
add_action( 'woocommerce_renewal_order_payment_complete', function( $order_id ) {
    $order = wc_get_order( $order_id );
    // Custom logic after renewal payment
}, 10, 1 );
```

**Related Methods:**
- `maybe_record_subscription_payment()`

**Notes:**
- Fires 'woocommerce_renewal_order_payment_complete' action
- Only triggered for renewal orders

---

#### maybe_record_subscription_payment()

```php
public static function maybe_record_subscription_payment( $order_id, $orders_old_status, $orders_new_status )
```

**Parameters:**
- `$order_id` (int): Order ID
- `$orders_old_status` (string): Previous order status
- `$orders_new_status` (string): New order status

**Description:** Records subscription payment when renewal order status changes to completed/processing.

**Example:**
```php
// Automatically called when order status changes
// Handles the subscription status update when renewal payment succeeds

$order_id = 456;
WC_Subscriptions_Renewal_Order::maybe_record_subscription_payment(
    $order_id,
    'pending',
    'processing'
);

// This will:
// - Check if order is a renewal order
// - Get related subscriptions
// - Call $subscription->payment_complete()
// - Update subscription status to active
```

**Related Methods:**
- `trigger_renewal_payment_complete()`
- `get_failed_order_replaced_by()`

**Notes:**
- Only processes renewal orders
- Activates subscription when payment completes
- Handles failed renewal orders

---

#### get_failed_order_replaced_by()

```php
public static function get_failed_order_replaced_by( $renewal_order_id )
```

**Parameters:**
- `$renewal_order_id` (int): The renewal order ID to check

**Returns:** `int|false` - The failed order ID or false

**Description:** Checks if a renewal order was created to replace a failed order.

**Example:**
```php
$renewal_order_id = 456;
$failed_order_id = WC_Subscriptions_Renewal_Order::get_failed_order_replaced_by( $renewal_order_id );

if ( $failed_order_id ) {
    $failed_order = wc_get_order( $failed_order_id );
    echo 'This renewal order replaced failed order #' . $failed_order->get_order_number();
}
```

**Related Methods:**
- `maybe_record_subscription_payment()`

---

#### add_order_note()

```php
public static function add_order_note( $renewal_order, $subscription )
```

**Parameters:**
- `$renewal_order` (WC_Order|int): Renewal order object or ID
- `$subscription` (WC_Subscription|int): Subscription object or ID

**Returns:** `WC_Order` - The renewal order object

**Description:** Adds an order note to the subscription recording the renewal order.

**Example:**
```php
$renewal_order = wc_get_order( 456 );
$subscription = wcs_get_subscription( 123 );

WC_Subscriptions_Renewal_Order::add_order_note( $renewal_order, $subscription );

// This adds a note like: "Order #456 created to record renewal."
```

**Related Methods:**
- `trigger_renewal_payment_complete()`

---

#### prevent_cancelling_renewal_orders()

```php
public static function prevent_cancelling_renewal_orders()
```

**Description:** Prevents customers from canceling renewal orders directly.

**Example:**
```php
// Automatically called during WordPress init
// Hooks into 'wp_loaded' at priority 19

// When customer tries to cancel a renewal order:
// - Removes WooCommerce's cancel order handler
// - Shows notice: "Subscription renewal orders cannot be cancelled."
// - Redirects customer back
```

**Notes:**
- Customers should cancel subscriptions, not renewal orders
- Canceling the subscription will handle related orders

---

#### remove_switch_item_meta_keys()

```php
public static function remove_switch_item_meta_keys( $order_items ): array
```

**Parameters:**
- `$order_items` (array): Array of order items

**Returns:** `array` - Filtered order items

**Description:** Removes switch-related metadata from renewal order items.

**Example:**
```php
// Automatically called when creating renewal orders
// Prevents switch metadata from being copied to renewals

// Switch metadata removed:
// - _switched_subscription_sign_up_fee_prorated
// - _switched_subscription_price_prorated
// - _switched_subscription_item_id
```

**Notes:**
- Called automatically during renewal order creation
- Ensures clean renewal order data

---

### Common Usage Patterns

#### Monitoring Renewal Payment Success

```php
// Hook into successful renewal payment
add_action( 'woocommerce_renewal_order_payment_complete', function( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Custom logic after successful renewal
        $customer_email = $subscription->get_billing_email();

        // Send custom notification
        // Log to analytics
        // Update custom fields
    }
}, 10, 1 );
```

#### Handling Renewal Order Status Changes

```php
add_action( 'woocommerce_order_status_changed', function( $order_id, $old_status, $new_status ) {
    if ( ! wcs_order_contains_renewal( $order_id ) ) {
        return; // Not a renewal order
    }

    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    if ( 'completed' === $new_status || 'processing' === $new_status ) {
        // Payment successful
        foreach ( $subscriptions as $subscription ) {
            // Subscription will be automatically activated
            // by WC_Subscriptions_Renewal_Order::maybe_record_subscription_payment()
        }
    } elseif ( 'failed' === $new_status ) {
        // Payment failed
        foreach ( $subscriptions as $subscription ) {
            // Subscription will be automatically suspended
            // by WC_Subscriptions_Renewal_Order::maybe_record_subscription_payment()
        }
    }
}, 10, 3 );
```

---

## Additional Resources

### Related Functions

The following global functions work with these core classes:

#### Subscription Functions
- `wcs_get_subscription( $id )` - Get subscription by ID
- `wcs_create_subscription( $args )` - Create new subscription
- `wcs_get_subscriptions( $args )` - Query subscriptions
- `wcs_get_subscriptions_for_order( $order )` - Get subscriptions for order
- `wcs_get_subscriptions_for_renewal_order( $order )` - Get subscriptions for renewal
- `wcs_get_subscriptions_for_product( $product_id )` - Get subscriptions with product

#### Order Functions
- `wcs_create_renewal_order( $subscription )` - Create renewal order
- `wcs_order_contains_subscription( $order )` - Check if order has subscriptions
- `wcs_order_contains_renewal( $order )` - Check if order is renewal

#### Status Functions
- `wcs_get_subscription_statuses()` - Get all subscription statuses
- `wcs_get_subscription_ended_statuses()` - Get ended statuses
- `wcs_is_subscription( $subscription )` - Validate subscription object

### Hooks Reference

#### Subscription Lifecycle Hooks
- `woocommerce_subscription_status_updated` - When status changes
- `woocommerce_subscription_payment_complete` - Payment successful
- `woocommerce_subscription_payment_failed` - Payment failed
- `woocommerce_scheduled_subscription_payment` - Scheduled payment due
- `woocommerce_scheduled_subscription_expiration` - Subscription expires

#### Order Hooks
- `woocommerce_renewal_order_payment_complete` - Renewal payment complete
- `subscriptions_activated_for_order` - Subscriptions activated
- `woocommerce_subscriptions_paid_for_failed_renewal_order` - Failed renewal paid

### Best Practices

1. **Always validate subscription objects**
   ```php
   $subscription = wcs_get_subscription( $id );
   if ( ! wcs_is_subscription( $subscription ) ) {
       return;
   }
   ```

2. **Use try-catch for critical operations**
   ```php
   try {
       $subscription->payment_complete();
       $subscription->save();
   } catch ( Exception $e ) {
       wc_get_logger()->error( 'Subscription payment error: ' . $e->getMessage() );
   }
   ```

3. **Check permissions before modifying**
   ```php
   if ( ! current_user_can( 'edit_shop_subscription', $subscription->get_id() ) ) {
       return;
   }
   ```

4. **Always save after making changes**
   ```php
   $subscription->set_billing_period( 'month' );
   $subscription->set_billing_interval( 1 );
   $subscription->save(); // Don't forget!
   ```

5. **Use status checks before operations**
   ```php
   if ( $subscription->has_status( 'active' ) ) {
       // Perform active subscription operations
   }
   ```

---

## Version Information

- **WooCommerce Subscriptions Version:** 7.8.0+
- **WooCommerce Version:** 8.0+
- **PHP Version:** 7.4+

---

## Support

For additional help:
- [WooCommerce Subscriptions Documentation](https://woocommerce.com/document/subscriptions/)
- [Developer Documentation](https://github.com/woocommerce/woocommerce-subscriptions/wiki)
- [Support Forum](https://woocommerce.com/my-account/create-a-ticket/)

---

*Last Updated: 2025-01-21*
