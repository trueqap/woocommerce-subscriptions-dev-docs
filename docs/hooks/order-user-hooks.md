# Order and User/Customer Hooks Reference

Comprehensive documentation for all order and user/customer hooks in WooCommerce Subscriptions.

## Table of Contents

- [Order Hooks](#order-hooks)
  - [Order Creation & Relationships](#order-creation--relationships)
  - [Order Data Hooks](#order-data-hooks)
  - [Order Meta Hooks](#order-meta-hooks)
  - [Order Item Hooks](#order-item-hooks)
  - [Order Status Hooks](#order-status-hooks)
- [User/Customer Hooks](#usercustomer-hooks)
  - [User Actions Hooks](#user-actions-hooks)
  - [Customer Data Hooks](#customer-data-hooks)
  - [Customer Permissions Hooks](#customer-permissions-hooks)
  - [User Interface Hooks (My Account)](#user-interface-hooks-my-account)
  - [Customer Notifications Hooks](#customer-notifications-hooks)

---

## Order Hooks

### Order Creation & Relationships

#### `wcs_new_order_created`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:299`

**Description:**
Filters the new order created from a subscription (renewal or resubscribe order). This hook fires after the order has been created and provides an opportunity to modify the order before it's returned.

**Parameters:**
- `WC_Order $order` - The new order object
- `WC_Subscription $subscription` - The subscription the order was created from
- `string $type` - The type of order being created ('renewal_order' or 'resubscribe_order')

**Usage:**
```php
add_filter( 'wcs_new_order_created', 'custom_modify_new_order', 10, 3 );
function custom_modify_new_order( $order, $subscription, $type ) {
    if ( 'renewal_order' === $type ) {
        // Add custom meta to renewal orders
        $order->update_meta_data( '_custom_renewal_flag', 'yes' );
        $order->save();
    }
    return $order;
}
```

**Related Hooks:**
- `wcs_renewal_order_created`
- `wcs_resubscribe_order_created`
- `wcs_new_order_items`
- `wcs_new_order_item_name`

---

#### `wcs_renewal_order_created`

**Type:** Filter
**File:** `includes/core/wcs-renewal-functions.php:45`

**Description:**
Provides an opportunity to monitor, interact with and replace renewal orders when they are first created. This filter is specifically for renewal orders and fires after basic order creation.

**Parameters:**
- `WC_Order $renewal_order` - The renewal order object
- `WC_Subscription $subscription` - The subscription the renewal is related to

**Usage:**
```php
add_filter( 'wcs_renewal_order_created', 'track_renewal_order_creation', 10, 2 );
function track_renewal_order_creation( $renewal_order, $subscription ) {
    // Log renewal order creation
    $subscription->add_order_note( sprintf(
        'Renewal order #%d created automatically',
        $renewal_order->get_id()
    ) );

    return $renewal_order;
}
```

**Related Hooks:**
- `wcs_new_order_created`
- `wcs_failed_to_create_renewal_order`
- `woocommerce_renewal_order_payment_complete`

---

#### `wcs_failed_to_create_renewal_order`

**Type:** Action
**File:** `includes/core/wcs-renewal-functions.php:32`

**Description:**
Fires when there's an error creating a renewal order. Useful for logging and error handling.

**Parameters:**
- `WP_Error $renewal_order` - The error object containing error details
- `WC_Subscription $subscription` - The subscription for which renewal order creation failed

**Usage:**
```php
add_action( 'wcs_failed_to_create_renewal_order', 'log_renewal_order_failure', 10, 2 );
function log_renewal_order_failure( $error, $subscription ) {
    error_log( sprintf(
        'Failed to create renewal order for subscription #%d: %s',
        $subscription->get_id(),
        $error->get_error_message()
    ) );

    // Notify admin
    wp_mail(
        get_option( 'admin_email' ),
        'Renewal Order Creation Failed',
        sprintf( 'Error: %s', $error->get_error_message() )
    );
}
```

**Related Hooks:**
- `wcs_renewal_order_created`

---

#### `wcs_resubscribe_order_created`

**Type:** Action
**File:** `includes/core/wcs-resubscribe-functions.php:59`

**Description:**
Fires after a resubscribe order is created when a customer resubscribes to a cancelled/expired subscription.

**Parameters:**
- `WC_Order $resubscribe_order` - The newly created resubscribe order
- `WC_Subscription $subscription` - The original subscription being resubscribed to

**Usage:**
```php
add_action( 'wcs_resubscribe_order_created', 'track_resubscribe_orders', 10, 2 );
function track_resubscribe_orders( $resubscribe_order, $subscription ) {
    // Add custom tracking meta
    $resubscribe_order->update_meta_data( '_original_subscription_id', $subscription->get_id() );
    $resubscribe_order->update_meta_data( '_resubscribe_date', current_time( 'mysql' ) );
    $resubscribe_order->save();

    // Log the resubscription
    $subscription->add_order_note( sprintf(
        'Customer resubscribed via order #%d',
        $resubscribe_order->get_id()
    ) );
}
```

**Related Hooks:**
- `wcs_new_order_created`
- `wcs_can_user_resubscribe_to_subscription`

---

#### `wcs_orders_add_relation`

**Type:** Action
**File:** `includes/core/data-stores/class-wcs-related-order-store-cpt.php:107`

**Description:**
Fires when a relationship is added between an order and a subscription. This is useful for tracking order relationships.

**Parameters:**
- `WC_Order $order` - The order being related
- `WC_Subscription $subscription` - The subscription being related to
- `string $relation_type` - The type of relation ('renewal', 'switch', 'resubscribe')

**Usage:**
```php
add_action( 'wcs_orders_add_relation', 'track_order_relationships', 10, 3 );
function track_order_relationships( $order, $subscription, $relation_type ) {
    // Track in custom analytics
    do_action( 'custom_analytics_order_relation', array(
        'order_id'        => $order->get_id(),
        'subscription_id' => $subscription->get_id(),
        'relation_type'   => $relation_type,
        'date'            => current_time( 'mysql' )
    ) );
}
```

**Related Hooks:**
- `wcs_orders_delete_relation`
- `wcs_orders_related_subscription_ids`

---

#### `woocommerce_subscriptions_copy_order_address`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:183`

**Description:**
Filters the order after addresses have been copied from one order to another. Allows modification of the copied address data.

**Parameters:**
- `WC_Order $to_order` - The order that received the copied addresses
- `WC_Order $from_order` - The order addresses were copied from
- `string $address_type` - Type of address copied ('shipping', 'billing', or 'all')

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_copy_order_address', 'modify_copied_address', 10, 3 );
function modify_copied_address( $to_order, $from_order, $address_type ) {
    // Add a note when billing address is copied
    if ( 'billing' === $address_type || 'all' === $address_type ) {
        $to_order->add_order_note( 'Billing address copied from previous order' );
    }

    return $to_order;
}
```

**Related Hooks:**
- `wcs_get_order_address`

---

### Order Data Hooks

#### `woocommerce_subscriptions_order_non_subscription_total`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:128`

**Description:**
Filters the total amount to be charged for non-subscription products in an order containing subscriptions.

**Parameters:**
- `float $non_subscription_total` - The calculated total for non-subscription items
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_order_non_subscription_total', 'adjust_non_subscription_total', 10, 2 );
function adjust_non_subscription_total( $total, $order ) {
    // Apply a discount to non-subscription items when order contains subscriptions
    if ( wcs_order_contains_subscription( $order, 'parent' ) ) {
        $total = $total * 0.9; // 10% discount
    }
    return $total;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_sign_up_fee`
- `woocommerce_subscriptions_total_initial_payment`

---

#### `woocommerce_subscriptions_sign_up_fee`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:164`

**Description:**
Filters the total sign-up fee for all subscriptions in an order.

**Parameters:**
- `float $sign_up_fee` - The calculated sign-up fee total
- `WC_Order $order` - The order object
- `int $product_id` - The product ID (0 for all products)

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_sign_up_fee', 'modify_signup_fee', 10, 3 );
function modify_signup_fee( $sign_up_fee, $order, $product_id ) {
    // Waive sign-up fee for VIP customers
    if ( $order->get_meta( '_customer_vip' ) === 'yes' ) {
        return 0;
    }
    return $sign_up_fee;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_order_non_subscription_total`
- `woocommerce_subscriptions_total_initial_payment`

---

#### `woocommerce_subscriptions_total_initial_payment`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:1660`

**Description:**
Filters the total initial payment amount for a subscription order, including sign-up fees and first period costs.

**Parameters:**
- `float $initial_payment` - The calculated initial payment total
- `WC_Order $order` - The order object
- `int $product_id` - The product ID (optional)

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_total_initial_payment', 'adjust_initial_payment', 10, 3 );
function adjust_initial_payment( $initial_payment, $order, $product_id ) {
    // Add a processing fee to initial payment
    if ( $order->get_payment_method() === 'cheque' ) {
        $initial_payment += 5.00;
    }
    return $initial_payment;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_sign_up_fee`
- `woocommerce_subscriptions_calculated_next_payment_date`

---

#### `woocommerce_subscriptions_calculated_next_payment_date`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:2253`

**Description:**
Filters the calculated next payment date for a subscription in an order.

**Parameters:**
- `string $next_payment` - The calculated next payment date (MySQL format)
- `WC_Order $order` - The order object
- `int $product_id` - The product ID
- `string $type` - Date type ('mysql', 'timestamp', or 'site')
- `string $from_date` - The date to calculate from
- `string $timezone` - The timezone for calculation

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_calculated_next_payment_date', 'adjust_next_payment_date', 10, 6 );
function adjust_next_payment_date( $next_payment, $order, $product_id, $type, $from_date, $timezone ) {
    // Push next payment to first of next month for monthly subscriptions
    if ( $type === 'mysql' ) {
        $timestamp = strtotime( $next_payment );
        $first_of_next_month = strtotime( 'first day of next month', $timestamp );
        return date( 'Y-m-d H:i:s', $first_of_next_month );
    }
    return $next_payment;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_total_initial_payment`

---

#### `woocommerce_subscriptions_is_early_renewal_order`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:1051`

**Description:**
Filters whether an order is considered an early renewal order.

**Parameters:**
- `bool $is_early_renewal` - Whether the order is an early renewal
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_early_renewal_order', 'custom_early_renewal_check', 10, 2 );
function custom_early_renewal_check( $is_early_renewal, $order ) {
    // Add custom logic to determine early renewal
    $early_days = $order->get_meta( '_custom_early_days' );
    if ( $early_days && $early_days > 7 ) {
        return true;
    }
    return $is_early_renewal;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_renewal_order`
- `woocommerce_subscriptions_is_parent_order`

---

#### `woocommerce_subscriptions_is_parent_order`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:1157`

**Description:**
Filters whether an order should be considered a parent/initial subscription order.

**Parameters:**
- `bool $is_parent_order` - Whether the order is a parent order
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_parent_order', 'custom_parent_order_check', 10, 2 );
function custom_parent_order_check( $is_parent_order, $order ) {
    // Custom logic to identify parent orders
    if ( $order->get_meta( '_custom_parent_flag' ) === 'yes' ) {
        return true;
    }
    return $is_parent_order;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_renewal_order`
- `woocommerce_subscriptions_is_resubscribe_order`

---

#### `woocommerce_subscriptions_is_renewal_order`

**Type:** Filter
**File:** `includes/core/wcs-renewal-functions.php:70`

**Description:**
Filters whether an order is considered a renewal order.

**Parameters:**
- `bool $is_renewal_order` - Whether the order is a renewal order
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_renewal_order', 'mark_custom_renewals', 10, 2 );
function mark_custom_renewals( $is_renewal_order, $order ) {
    // Check for custom renewal identifier
    if ( $order->get_meta( '_custom_renewal_type' ) === 'manual_renewal' ) {
        return true;
    }
    return $is_renewal_order;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_parent_order`
- `wcs_renewal_order_created`

---

#### `woocommerce_subscriptions_is_resubscribe_order`

**Type:** Filter
**File:** `includes/core/wcs-resubscribe-functions.php:35`

**Description:**
Filters whether an order is a resubscribe order.

**Parameters:**
- `bool $is_resubscribe_order` - Whether the order is a resubscribe order
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_resubscribe_order', 'identify_resubscribe_orders', 10, 2 );
function identify_resubscribe_orders( $is_resubscribe_order, $order ) {
    // Add custom resubscribe identification
    if ( $order->get_meta( '_resubscribed_from' ) ) {
        return true;
    }
    return $is_resubscribe_order;
}
```

**Related Hooks:**
- `wcs_resubscribe_order_created`
- `woocommerce_subscriptions_is_renewal_order`

---

#### `woocommerce_subscriptions_is_switch_order`

**Type:** Filter
**File:** `includes/core/wcs-switch-functions.php:33`

**Description:**
Filters whether an order is a subscription switch order.

**Parameters:**
- `bool $is_switch_order` - Whether the order is a switch order
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_switch_order', 'track_switch_orders', 10, 2 );
function track_switch_orders( $is_switch_order, $order ) {
    if ( $is_switch_order ) {
        // Log switch order creation
        $order->update_meta_data( '_switch_tracked', current_time( 'mysql' ) );
        $order->save();
    }
    return $is_switch_order;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_renewal_order`

---

#### `woocommerce_subscriptions_is_failed_renewal_order`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-renewal-order.php:115`

**Description:**
Filters whether a renewal order is considered a failed renewal order.

**Parameters:**
- `bool $is_failed_renewal_order` - Whether the order is a failed renewal
- `int $order_id` - The order ID
- `string $old_status` - The previous order status

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_failed_renewal_order', 'custom_failed_renewal_check', 10, 3 );
function custom_failed_renewal_check( $is_failed, $order_id, $old_status ) {
    // Consider orders stuck in pending for 7+ days as failed
    $order = wc_get_order( $order_id );
    if ( $order && 'pending' === $old_status ) {
        $created = $order->get_date_created();
        $days_old = ( time() - $created->getTimestamp() ) / DAY_IN_SECONDS;
        if ( $days_old > 7 ) {
            return true;
        }
    }
    return $is_failed;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

---

### Order Meta Hooks

#### `woocommerce_subscriptions_item_meta`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:301`

**Description:**
Filters order item metadata for subscription products.

**Parameters:**
- `mixed $meta_value` - The meta value
- `string $meta_key` - The meta key
- `WC_Order $order` - The order object
- `int $product_id` - The product ID

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_item_meta', 'modify_subscription_item_meta', 10, 4 );
function modify_subscription_item_meta( $meta_value, $meta_key, $order, $product_id ) {
    // Modify specific meta values
    if ( '_subscription_period' === $meta_key ) {
        // Translate period for display
        $periods = array( 'day' => 'Daily', 'month' => 'Monthly', 'year' => 'Yearly' );
        return isset( $periods[ $meta_value ] ) ? $periods[ $meta_value ] : $meta_value;
    }
    return $meta_value;
}
```

**Related Hooks:**
- `wcs_get_order_item_name`
- `woocommerce_hidden_order_itemmeta`

---

#### `wcs_copy_payment_meta_to_order`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:930`

**Description:**
Filters the payment meta to copy from subscription to order.

**Parameters:**
- `array $payment_meta` - Array of payment meta to copy
- `WC_Order $order` - The order receiving the meta
- `WC_Subscription $subscription` - The subscription providing the meta

**Usage:**
```php
add_filter( 'wcs_copy_payment_meta_to_order', 'customize_payment_meta_copy', 10, 3 );
function customize_payment_meta_copy( $payment_meta, $order, $subscription ) {
    // Add custom payment meta
    if ( $subscription->get_payment_method() === 'stripe' ) {
        $payment_meta['post_meta']['_stripe_customer_id'] =
            $subscription->get_meta( '_stripe_customer_id' );
    }
    return $payment_meta;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_copy_order_address`

---

### Order Item Hooks

#### `wcs_new_order_items`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:245` and `246`

**Description:**
Filters the order items to be copied from subscription to a new order (renewal or resubscribe). This hook fires twice with different filter names depending on the order type.

**Parameters:**
- `array $items` - Array of WC_Order_Item objects to copy
- `WC_Order $new_order` - The new order being created
- `WC_Subscription $subscription` - The subscription being copied from

**Usage:**
```php
add_filter( 'wcs_new_order_items', 'modify_renewal_order_items', 10, 3 );
function modify_renewal_order_items( $items, $new_order, $subscription ) {
    // Remove certain item types from renewal orders
    foreach ( $items as $key => $item ) {
        if ( $item->get_type() === 'fee' && $item->get_name() === 'One-time Setup Fee' ) {
            unset( $items[ $key ] );
        }
    }
    return $items;
}

// Also available with dynamic filter based on order type
add_filter( 'wcs_renewal_order_items', 'modify_specific_renewal_items', 10, 3 );
function modify_specific_renewal_items( $items, $new_order, $subscription ) {
    // Modifications specific to renewal orders only
    return $items;
}
```

**Related Hooks:**
- `wcs_new_order_item_name`
- `wcs_{$type}_items` (dynamic based on order type)

---

#### `wcs_new_order_item_name`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:249` and `250`

**Description:**
Filters the name of an item being copied to a new order. Also has a dynamic version based on order type.

**Parameters:**
- `string $item_name` - The item name
- `WC_Order_Item $item` - The order item object
- `WC_Subscription $subscription` - The subscription the item is from

**Usage:**
```php
add_filter( 'wcs_new_order_item_name', 'customize_renewal_item_names', 10, 3 );
function customize_renewal_item_names( $item_name, $item, $subscription ) {
    // Add "Renewal:" prefix to product names in renewal orders
    if ( $item->is_type( 'line_item' ) ) {
        $item_name = 'Renewal: ' . $item_name;
    }
    return $item_name;
}

// Type-specific version
add_filter( 'wcs_renewal_order_item_name', 'renewal_item_name_only', 10, 3 );
function renewal_item_name_only( $item_name, $item, $subscription ) {
    // Only affects renewal orders
    return $item_name;
}
```

**Related Hooks:**
- `wcs_new_order_items`
- `wcs_get_order_item_name`

---

#### `wcs_get_order_item_name`

**Type:** Filter
**File:** `includes/core/wcs-order-functions.php:711`

**Description:**
Filters the formatted name of an order item, optionally including attributes.

**Parameters:**
- `string $order_item_name` - The formatted item name
- `array $order_item` - The order item array
- `array $include` - Array of what to include (e.g., 'attributes')

**Usage:**
```php
add_filter( 'wcs_get_order_item_name', 'format_item_name_with_sku', 10, 3 );
function format_item_name_with_sku( $item_name, $order_item, $include ) {
    // Add SKU to item name
    if ( isset( $order_item['product_id'] ) ) {
        $product = wc_get_product( $order_item['product_id'] );
        if ( $product && $product->get_sku() ) {
            $item_name .= ' (SKU: ' . $product->get_sku() . ')';
        }
    }
    return $item_name;
}
```

**Related Hooks:**
- `wcs_new_order_item_name`
- `woocommerce_order_item_name`

---

#### `woocommerce_order_item_name`

**Type:** Filter
**File:** `includes/core/admin/class-wcs-admin-post-types.php:1258`

**Description:**
WooCommerce core filter for order item names, also used in Subscriptions.

**Parameters:**
- `string $item_name` - The item name
- `array $item` - The item data array
- `bool $is_visible` - Whether the item is visible

**Usage:**
```php
add_filter( 'woocommerce_order_item_name', 'add_subscription_badge_to_item', 10, 3 );
function add_subscription_badge_to_item( $item_name, $item, $is_visible ) {
    // Add badge for subscription products
    if ( isset( $item['product_id'] ) ) {
        $product = wc_get_product( $item['product_id'] );
        if ( $product && WC_Subscriptions_Product::is_subscription( $product ) ) {
            $item_name .= ' <span class="subscription-badge">Subscription</span>';
        }
    }
    return $item_name;
}
```

**Related Hooks:**
- `wcs_get_order_item_name`

---

#### `woocommerce_admin_order_item_class`

**Type:** Filter
**File:** `includes/core/admin/class-wcs-admin-post-types.php:1287`

**Description:**
Filters the CSS class for order item rows in the admin.

**Parameters:**
- `string $class` - The CSS class string
- `array $item` - The order item data

**Usage:**
```php
add_filter( 'woocommerce_admin_order_item_class', 'highlight_subscription_items', 10, 2 );
function highlight_subscription_items( $class, $item ) {
    // Add special class to subscription items
    if ( isset( $item['product_id'] ) ) {
        $product = wc_get_product( $item['product_id'] );
        if ( $product && WC_Subscriptions_Product::is_subscription( $product ) ) {
            $class .= ' subscription-item';
        }
    }
    return $class;
}
```

**Related Hooks:**
- `woocommerce_order_item_name`

---

#### `woocommerce_admin_order_item_count`

**Type:** Filter
**File:** `includes/core/admin/class-wcs-admin-post-types.php:631`

**Description:**
Filters the displayed item count for an order/subscription in admin lists.

**Parameters:**
- `string $count_text` - The formatted count text (e.g., "3 items")
- `WC_Abstract_Order $order` - The order or subscription object

**Usage:**
```php
add_filter( 'woocommerce_admin_order_item_count', 'customize_item_count_display', 10, 2 );
function customize_item_count_display( $count_text, $order ) {
    // Add subscription count for parent orders
    if ( wcs_order_contains_subscription( $order, 'parent' ) ) {
        $sub_count = count( wcs_get_subscriptions_for_order( $order ) );
        $count_text .= sprintf( ' (%d subscription%s)', $sub_count, $sub_count > 1 ? 's' : '' );
    }
    return $count_text;
}
```

**Related Hooks:**
- `woocommerce_order_item_name`

---

### Order Status Hooks

#### `subscriptions_activated_for_order`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-order.php:585` and `class-wc-subscriptions-renewal-order.php:133`

**Description:**
Fires when one or more subscriptions are activated due to an order payment being completed.

**Parameters:**
- `int $order_id` - The ID of the order that triggered the activation

**Usage:**
```php
add_action( 'subscriptions_activated_for_order', 'notify_on_subscription_activation', 10, 1 );
function notify_on_subscription_activation( $order_id ) {
    $subscriptions = wcs_get_subscriptions_for_order( $order_id );

    foreach ( $subscriptions as $subscription ) {
        // Send custom notification
        $customer_email = $subscription->get_billing_email();
        wp_mail(
            $customer_email,
            'Your Subscription is Now Active',
            sprintf( 'Subscription #%d has been activated.', $subscription->get_id() )
        );

        // Log activation
        $subscription->add_order_note( 'Customer notified of activation' );
    }
}
```

**Related Hooks:**
- `wcs_is_subscription_order_completed`
- `woocommerce_subscription_renewal_payment_complete`

---

#### `wcs_is_subscription_order_completed`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:515`

**Description:**
Filters whether a subscription order is considered completed, allowing custom completion logic.

**Parameters:**
- `bool $order_completed` - Whether the order is considered completed
- `string $new_order_status` - The new order status
- `string $old_order_status` - The old order status
- `WC_Subscription[] $subscriptions` - Array of subscriptions in the order
- `WC_Order $order` - The order object

**Usage:**
```php
add_filter( 'wcs_is_subscription_order_completed', 'custom_order_completion_check', 10, 5 );
function custom_order_completion_check( $completed, $new_status, $old_status, $subscriptions, $order ) {
    // Don't consider order completed if it requires manual verification
    if ( $order->get_meta( '_requires_verification' ) === 'yes' && 'verified' !== $new_status ) {
        return false;
    }
    return $completed;
}
```

**Related Hooks:**
- `subscriptions_activated_for_order`
- `woocommerce_payment_complete_order_status`

---

#### `woocommerce_renewal_order_payment_complete`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-renewal-order.php:46`

**Description:**
Fires when payment is completed on a renewal order.

**Parameters:**
- `int $order_id` - The renewal order ID

**Usage:**
```php
add_action( 'woocommerce_renewal_order_payment_complete', 'process_renewal_payment_complete', 10, 1 );
function process_renewal_payment_complete( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Award loyalty points for renewal payment
        $points = floor( $order->get_total() * 10 );
        update_user_meta( $subscription->get_user_id(), '_loyalty_points',
            get_user_meta( $subscription->get_user_id(), '_loyalty_points', true ) + $points );

        // Log the points award
        $subscription->add_order_note( sprintf(
            'Customer awarded %d loyalty points for renewal payment',
            $points
        ) );
    }
}
```

**Related Hooks:**
- `woocommerce_subscriptions_paid_for_failed_renewal_order`
- `woocommerce_subscription_renewal_payment_complete`

---

#### `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-renewal-order.php:124`

**Description:**
Fires when a customer successfully pays for a previously failed renewal order.

**Parameters:**
- `WC_Order $order` - The renewal order that was paid
- `WC_Subscription $subscription` - The subscription the renewal is for

**Usage:**
```php
add_action( 'woocommerce_subscriptions_paid_for_failed_renewal_order', 'handle_recovered_payment', 10, 2 );
function handle_recovered_payment( $order, $subscription ) {
    // Track payment recovery
    $subscription->update_meta_data( '_payment_recovered', 'yes' );
    $subscription->update_meta_data( '_recovery_date', current_time( 'mysql' ) );
    $subscription->save();

    // Send thank you email
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Thank You for Updating Your Payment',
        'Your subscription has been reactivated after payment recovery.'
    );

    // Add note
    $subscription->add_order_note( sprintf(
        'Failed renewal payment recovered via order #%d',
        $order->get_id()
    ) );
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`
- `woocommerce_subscriptions_is_failed_renewal_order`

---

#### `wcs_renewal_order_payment_update_date_created`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-renewal-order.php:102`

**Description:**
Determines whether to update the renewal order's created date when payment is completed.

**Parameters:**
- `bool $update` - Whether to update the date created
- `WC_Order $order` - The renewal order
- `WC_Subscription[] $subscriptions` - Array of related subscriptions

**Usage:**
```php
add_filter( 'wcs_renewal_order_payment_update_date_created', 'update_renewal_date_created', 10, 3 );
function update_renewal_date_created( $update, $order, $subscriptions ) {
    // Always update date for manual payment methods
    if ( in_array( $order->get_payment_method(), array( 'cheque', 'bacs' ) ) ) {
        return true;
    }
    return $update;
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`

---

#### `woocommerce_subscription_renewal_payment_complete`

**Type:** Action
**File:** `includes/core/class-wc-subscription.php:2054`

**Description:**
Fires when a renewal payment is completed on the subscription itself.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `WC_Order $last_order` - The last/latest order for the subscription

**Usage:**
```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'track_successful_renewals', 10, 2 );
function track_successful_renewals( $subscription, $last_order ) {
    // Increment successful renewal counter
    $renewal_count = (int) $subscription->get_meta( '_successful_renewals' );
    $subscription->update_meta_data( '_successful_renewals', $renewal_count + 1 );

    // Reward long-term customers
    if ( $renewal_count >= 12 ) {
        $subscription->update_meta_data( '_loyal_customer', 'yes' );
        // Send reward email
        wp_mail(
            $subscription->get_billing_email(),
            'Thank You for Your Loyalty!',
            'You have been a subscriber for 12+ payments. Here is a special discount code...'
        );
    }

    $subscription->save();
}
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_failed`
- `woocommerce_renewal_order_payment_complete`

---

#### `woocommerce_subscription_renewal_payment_failed`

**Type:** Action
**File:** `includes/core/class-wc-subscription.php:2119`

**Description:**
Fires when a renewal payment fails for a subscription.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `WC_Order $related_order` - The failed renewal order

**Usage:**
```php
add_action( 'woocommerce_subscription_renewal_payment_failed', 'handle_failed_renewal', 10, 2 );
function handle_failed_renewal( $subscription, $related_order ) {
    // Track failed payment attempts
    $failed_count = (int) $subscription->get_meta( '_failed_payment_count' );
    $subscription->update_meta_data( '_failed_payment_count', $failed_count + 1 );
    $subscription->save();

    // Alert customer service for high-value subscriptions
    if ( $subscription->get_total() > 500 ) {
        wp_mail(
            get_option( 'admin_email' ),
            'High-Value Subscription Payment Failed',
            sprintf(
                'Subscription #%d (value: %s) failed payment. Order #%d',
                $subscription->get_id(),
                $subscription->get_total(),
                $related_order->get_id()
            )
        );
    }
}
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

---

#### `woocommerce_subscriptions_related_orders_meta_box`

**Type:** Action
**File:** `includes/core/admin/meta-boxes/class-wcs-meta-box-related-orders.php:46`

**Description:**
Fires in the related orders meta box, allowing custom content to be added.

**Parameters:**
- `WC_Abstract_Order $order` - The order or subscription object
- `WP_Post $post` - The post object

**Usage:**
```php
add_action( 'woocommerce_subscriptions_related_orders_meta_box', 'add_custom_related_orders_info', 10, 2 );
function add_custom_related_orders_info( $order, $post ) {
    // Add custom statistics
    if ( wcs_is_subscription( $order ) ) {
        $renewal_count = count( $order->get_related_orders( 'ids', 'renewal' ) );
        echo '<div class="custom-stats">';
        echo '<p><strong>Total Renewals:</strong> ' . $renewal_count . '</p>';
        echo '<p><strong>Customer Lifetime Value:</strong> ' .
             wc_price( $order->get_total() * ( $renewal_count + 1 ) ) . '</p>';
        echo '</div>';
    }
}
```

**Related Hooks:**
- `wcs_related_orders_meta_box`
- `woocommerce_subscriptions_related_orders_meta_box_rows`

---

## User/Customer Hooks

### User Actions Hooks

#### `woocommerce_before_customer_changed_subscription_to_{$new_status}`

**Type:** Action
**File:** `includes/core/class-wcs-user-change-status-handler.php:52`

**Description:**
Fires before a customer changes their subscription status. This is a dynamic hook where `{$new_status}` is replaced with the target status (e.g., 'active', 'cancelled', 'on-hold').

**Parameters:**
- `WC_Subscription $subscription` - The subscription being changed

**Usage:**
```php
// Before cancellation
add_action( 'woocommerce_before_customer_changed_subscription_to_cancelled', 'prevent_cancellation_if_active_discount', 10, 1 );
function prevent_cancellation_if_active_discount( $subscription ) {
    // Check if customer has active discount code
    if ( $subscription->get_meta( '_has_active_discount' ) === 'yes' ) {
        // Log the attempt
        $subscription->add_order_note( 'Customer attempted cancellation but has active discount' );

        // Could potentially redirect or show message
        // (actual prevention would need to happen in validation)
    }
}

// Before reactivation
add_action( 'woocommerce_before_customer_changed_subscription_to_active', 'check_payment_method_before_reactivation', 10, 1 );
function check_payment_method_before_reactivation( $subscription ) {
    // Verify payment method is still valid
    if ( ! $subscription->get_payment_method() ) {
        $subscription->add_order_note( 'Reactivation attempted without valid payment method' );
    }
}
```

**Related Hooks:**
- `woocommerce_customer_changed_subscription_to_{$new_status}`

---

#### `woocommerce_customer_changed_subscription_to_{$new_status}`

**Type:** Action
**File:** `includes/core/class-wcs-user-change-status-handler.php:84`

**Description:**
Fires after a customer successfully changes their subscription status. Dynamic hook where `{$new_status}` is the new status.

**Parameters:**
- `WC_Subscription $subscription` - The subscription that was changed

**Usage:**
```php
// After cancellation
add_action( 'woocommerce_customer_changed_subscription_to_cancelled', 'handle_customer_cancellation', 10, 1 );
function handle_customer_cancellation( $subscription ) {
    // Track cancellation reason via survey
    $user_id = $subscription->get_user_id();
    update_user_meta( $user_id, '_last_cancellation_date', current_time( 'mysql' ) );

    // Send to marketing automation for win-back campaign
    do_action( 'send_to_crm', array(
        'event' => 'subscription_cancelled',
        'user_id' => $user_id,
        'subscription_id' => $subscription->get_id(),
        'products' => $subscription->get_items()
    ) );

    // Offer feedback survey
    $survey_url = add_query_arg( array(
        'subscription' => $subscription->get_id(),
        'action' => 'cancellation_survey'
    ), home_url( '/survey' ) );

    wp_mail(
        $subscription->get_billing_email(),
        'We\'re Sorry to See You Go',
        sprintf( 'Please help us improve by taking this survey: %s', $survey_url )
    );
}

// After reactivation
add_action( 'woocommerce_customer_changed_subscription_to_active', 'reward_reactivation', 10, 1 );
function reward_reactivation( $subscription ) {
    // Apply discount to next renewal
    $subscription->update_meta_data( '_reactivation_discount', '10' );
    $subscription->save();

    $subscription->add_order_note( '10% discount applied to next renewal for reactivation' );
}

// After putting on hold
add_action( 'woocommerce_customer_changed_subscription_to_on-hold', 'track_subscription_pause', 10, 1 );
function track_subscription_pause( $subscription ) {
    // Track how many times customer has paused
    $pause_count = (int) $subscription->get_meta( '_pause_count' );
    $subscription->update_meta_data( '_pause_count', $pause_count + 1 );
    $subscription->update_meta_data( '_last_pause_date', current_time( 'mysql' ) );
    $subscription->save();
}
```

**Related Hooks:**
- `woocommerce_before_customer_changed_subscription_to_{$new_status}`

---

#### `wcs_user_removed_item`

**Type:** Action
**File:** `includes/core/class-wcs-remove-item.php:142`

**Description:**
Fires when a customer removes an item from their subscription.

**Parameters:**
- `array $line_item` - The line item that was removed
- `WC_Subscription $subscription` - The subscription the item was removed from

**Usage:**
```php
add_action( 'wcs_user_removed_item', 'track_item_removal', 10, 2 );
function track_item_removal( $line_item, $subscription ) {
    // Log item removal for analytics
    $product_id = wcs_get_canonical_product_id( $line_item );
    $product = wc_get_product( $product_id );

    // Add detailed note
    $subscription->add_order_note( sprintf(
        'Customer removed "%s" (Product ID: #%d, Qty: %d) from subscription',
        $line_item['name'],
        $product_id,
        $line_item['qty']
    ) );

    // Send to analytics
    if ( function_exists( 'custom_analytics_track' ) ) {
        custom_analytics_track( 'subscription_item_removed', array(
            'subscription_id' => $subscription->get_id(),
            'product_id' => $product_id,
            'product_name' => $line_item['name'],
            'user_id' => $subscription->get_user_id()
        ) );
    }

    // Check if subscription is now empty
    if ( 0 === count( $subscription->get_items() ) ) {
        $subscription->add_order_note( 'Warning: Subscription now has no items' );
    }
}
```

**Related Hooks:**
- `wcs_user_readded_item`

---

#### `wcs_user_readded_item`

**Type:** Action
**File:** `includes/core/class-wcs-remove-item.php:116`

**Description:**
Fires when a customer re-adds a previously removed item to their subscription (undo action).

**Parameters:**
- `array $line_item` - The line item that was re-added
- `WC_Subscription $subscription` - The subscription the item was re-added to

**Usage:**
```php
add_action( 'wcs_user_readded_item', 'track_item_readd', 10, 2 );
function track_item_readd( $line_item, $subscription ) {
    $product_id = wcs_get_canonical_product_id( $line_item );

    // Log the restoration
    $subscription->add_order_note( sprintf(
        'Customer re-added "%s" (Product ID: #%d) to subscription',
        $line_item['name'],
        $product_id
    ) );

    // Track undo action
    if ( function_exists( 'custom_analytics_track' ) ) {
        custom_analytics_track( 'subscription_item_restored', array(
            'subscription_id' => $subscription->get_id(),
            'product_id' => $product_id,
            'user_id' => $subscription->get_user_id()
        ) );
    }
}
```

**Related Hooks:**
- `wcs_user_removed_item`

---

#### `woocommerce_subscriptions_updated_users_role`

**Type:** Action
**File:** `includes/core/wcs-user-functions.php:93`

**Description:**
Fires after a user's role is updated based on their subscription status.

**Parameters:**
- `string $new_role` - The new role assigned to the user
- `WP_User $user` - The user object
- `string $old_role` - The previous role

**Usage:**
```php
add_action( 'woocommerce_subscriptions_updated_users_role', 'track_role_changes', 10, 3 );
function track_role_changes( $new_role, $user, $old_role ) {
    // Log role change
    update_user_meta( $user->ID, '_last_role_change', array(
        'from' => $old_role,
        'to' => $new_role,
        'date' => current_time( 'mysql' )
    ) );

    // Send notification based on role
    if ( 'subscriber' === $new_role && 'customer' === $old_role ) {
        // User gained active subscription
        wp_mail(
            $user->user_email,
            'Welcome to Our Subscription Service',
            'Your subscription is now active and you have access to all member benefits.'
        );
    } elseif ( 'customer' === $new_role && 'subscriber' === $old_role ) {
        // User lost active subscription
        wp_mail(
            $user->user_email,
            'Your Subscription Has Ended',
            'Your subscription is no longer active. To regain access, please resubscribe.'
        );
    }
}
```

**Related Hooks:**
- `woocommerce_subscriptions_update_users_role`

---

### Customer Data Hooks

#### `wcs_user_has_subscription`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:161`

**Description:**
Filters whether a user has a subscription, optionally checking for a specific product and/or status.

**Parameters:**
- `bool $has_subscription` - Whether the user has a subscription
- `int $user_id` - The user ID being checked
- `int $product_id` - The product ID (0 for any product)
- `mixed $status` - The status to check ('any' for any status)

**Usage:**
```php
add_filter( 'wcs_user_has_subscription', 'check_subscription_custom_conditions', 10, 4 );
function check_subscription_custom_conditions( $has_subscription, $user_id, $product_id, $status ) {
    // Also check for trial subscriptions
    if ( ! $has_subscription && 'active' === $status ) {
        $trial_subs = wcs_get_users_subscriptions( $user_id );
        foreach ( $trial_subs as $subscription ) {
            if ( $subscription->has_status( 'active' ) &&
                 $subscription->get_time( 'trial_end' ) > time() ) {
                $has_subscription = true;
                break;
            }
        }
    }
    return $has_subscription;
}
```

**Related Hooks:**
- `wcs_get_users_subscriptions`

---

#### `wcs_get_users_subscriptions`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:200`

**Description:**
Filters the subscriptions retrieved for a user.

**Parameters:**
- `array $subscriptions` - Array of WC_Subscription objects indexed by subscription ID
- `int $user_id` - The user ID

**Usage:**
```php
add_filter( 'wcs_get_users_subscriptions', 'sort_subscriptions_by_status', 10, 2 );
function sort_subscriptions_by_status( $subscriptions, $user_id ) {
    // Sort subscriptions with active first
    uasort( $subscriptions, function( $a, $b ) {
        $status_order = array( 'active' => 1, 'on-hold' => 2, 'pending' => 3, 'cancelled' => 4, 'expired' => 5 );
        $a_order = isset( $status_order[ $a->get_status() ] ) ? $status_order[ $a->get_status() ] : 99;
        $b_order = isset( $status_order[ $b->get_status() ] ) ? $status_order[ $b->get_status() ] : 99;
        return $a_order - $b_order;
    });

    return $subscriptions;
}
```

**Related Hooks:**
- `wcs_user_has_subscription`
- `wcs_pre_get_users_subscriptions` (deprecated)

---

#### `users_subscription_orders`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:705`

**Description:**
Filters the subscription orders for a user (parent orders that created subscriptions).

**Parameters:**
- `array $order_ids` - Array of order IDs
- `int $user_id` - The user ID

**Usage:**
```php
add_filter( 'users_subscription_orders', 'exclude_test_orders', 10, 2 );
function exclude_test_orders( $order_ids, $user_id ) {
    // Remove test orders from list
    foreach ( $order_ids as $key => $order_id ) {
        $order = wc_get_order( $order_id );
        if ( $order && $order->get_meta( '_test_order' ) === 'yes' ) {
            unset( $order_ids[ $key ] );
        }
    }
    return array_values( $order_ids );
}
```

**Related Hooks:**
- `wcs_get_users_subscriptions`

---

#### `woocommerce_subscriptions_paid_order_statuses`

**Type:** Filter
**File:** `includes/core/class-wc-subscription.php:740`

**Description:**
Filters the order statuses considered as "paid" for subscription purposes.

**Parameters:**
- `array $paid_statuses` - Array of status strings
- `WC_Subscription $subscription` - The subscription object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_paid_order_statuses', 'add_custom_paid_status', 10, 2 );
function add_custom_paid_status( $paid_statuses, $subscription ) {
    // Add custom 'verified' status as paid
    $paid_statuses[] = 'verified';
    return $paid_statuses;
}
```

**Related Hooks:**
- `woocommerce_payment_complete_order_status`

---

### Customer Permissions Hooks

#### `wcs_can_user_put_subscription_on_hold`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:288`

**Description:**
Filters whether a user can put a subscription on hold.

**Parameters:**
- `bool $user_can_suspend` - Whether the user can suspend the subscription
- `WC_Subscription $subscription` - The subscription object
- `WP_User $user` - The user object

**Usage:**
```php
add_filter( 'wcs_can_user_put_subscription_on_hold', 'limit_suspension_frequency', 10, 3 );
function limit_suspension_frequency( $can_suspend, $subscription, $user ) {
    // Limit suspensions to once per 60 days
    $last_suspension = $subscription->get_meta( '_last_suspension_date' );

    if ( $last_suspension ) {
        $days_since = ( time() - strtotime( $last_suspension ) ) / DAY_IN_SECONDS;
        if ( $days_since < 60 ) {
            wc_add_notice(
                sprintf(
                    'You can only suspend your subscription once every 60 days. Please wait %d more days.',
                    ceil( 60 - $days_since )
                ),
                'error'
            );
            return false;
        }
    }

    // Track suspension
    if ( $can_suspend ) {
        $subscription->update_meta_data( '_last_suspension_date', current_time( 'mysql' ) );
        $subscription->save();
    }

    return $can_suspend;
}
```

**Related Hooks:**
- `wcs_view_subscription_actions`

---

#### `wcs_can_user_resubscribe_to_subscription`

**Type:** Filter
**File:** `includes/core/wcs-resubscribe-functions.php:231`

**Description:**
Filters whether a user can resubscribe to a cancelled/expired subscription.

**Parameters:**
- `bool $can_user_resubscribe` - Whether the user can resubscribe
- `WC_Subscription $subscription` - The subscription object
- `int $user_id` - The user ID

**Usage:**
```php
add_filter( 'wcs_can_user_resubscribe_to_subscription', 'prevent_resubscribe_if_banned', 10, 3 );
function prevent_resubscribe_if_banned( $can_resubscribe, $subscription, $user_id ) {
    // Check if user is banned from resubscribing
    $is_banned = get_user_meta( $user_id, '_resubscribe_banned', true );

    if ( $is_banned === 'yes' ) {
        wc_add_notice(
            'Your account is not eligible for resubscription. Please contact support.',
            'error'
        );
        return false;
    }

    // Limit resubscribes to once per subscription
    if ( $subscription->get_meta( '_has_resubscribed' ) === 'yes' ) {
        wc_add_notice(
            'This subscription has already been resubscribed to. Please create a new subscription instead.',
            'error'
        );
        return false;
    }

    return $can_resubscribe;
}
```

**Related Hooks:**
- `wcs_resubscribe_order_created`
- `wcs_users_resubscribe_link`

---

#### `woocommerce_subscriptions_update_users_role`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:78`

**Description:**
Filters whether Subscriptions should update a user's role based on subscription status.

**Parameters:**
- `bool $update_role` - Whether to update the user's role
- `WP_User $user` - The user object
- `string $new_role` - The new role to be assigned

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_update_users_role', 'prevent_role_change_for_special_users', 10, 3 );
function prevent_role_change_for_special_users( $update_role, $user, $new_role ) {
    // Don't change roles for users with special flag
    if ( get_user_meta( $user->ID, '_preserve_role', true ) === 'yes' ) {
        return false;
    }

    // Don't downgrade contributors, authors, editors
    $protected_roles = array( 'contributor', 'author', 'editor', 'shop_manager', 'administrator' );
    foreach ( $protected_roles as $role ) {
        if ( in_array( $role, $user->roles ) ) {
            return false;
        }
    }

    return $update_role;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_updated_users_role`

---

### User Interface Hooks (My Account)

#### `wcs_view_subscription_actions`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:335`

**Description:**
Filters the available actions a user can take on their subscription from the My Account page.

**Parameters:**
- `array $actions` - Array of action arrays with 'url', 'name', and 'block_ui' keys
- `WC_Subscription $subscription` - The subscription object
- `int $user_id` - The user ID

**Usage:**
```php
add_filter( 'wcs_view_subscription_actions', 'customize_subscription_actions', 10, 3 );
function customize_subscription_actions( $actions, $subscription, $user_id ) {
    // Add custom "Request Cancellation" action instead of direct cancel
    if ( isset( $actions['cancel'] ) ) {
        unset( $actions['cancel'] );

        $actions['request_cancel'] = array(
            'url'      => add_query_arg( array(
                'subscription_id' => $subscription->get_id(),
                'action' => 'request_cancellation'
            ), wc_get_account_endpoint_url( 'subscriptions' ) ),
            'name'     => __( 'Request Cancellation', 'text-domain' ),
            'block_ui' => false,
        );
    }

    // Add "Change Delivery Date" action for active subscriptions
    if ( $subscription->has_status( 'active' ) ) {
        $actions['change_delivery_date'] = array(
            'url'      => add_query_arg( array(
                'subscription_id' => $subscription->get_id(),
                'action' => 'change_delivery_date'
            ), wc_get_account_endpoint_url( 'subscriptions' ) ),
            'name'     => __( 'Change Delivery Date', 'text-domain' ),
            'block_ui' => false,
        );
    }

    // Remove reactivate for subscriptions with overdue payments
    if ( $subscription->get_total_outstanding() > 0 ) {
        unset( $actions['reactivate'] );
    }

    return $actions;
}
```

**Related Hooks:**
- `wcs_can_user_put_subscription_on_hold`
- `wcs_users_change_status_link`

---

#### `wcs_users_change_status_link`

**Type:** Filter
**File:** `includes/core/wcs-user-functions.php:264`

**Description:**
Filters the URL for changing a subscription's status from the My Account page.

**Parameters:**
- `string $action_link` - The URL for the status change action
- `int $subscription_id` - The subscription ID
- `string $status` - The target status

**Usage:**
```php
add_filter( 'wcs_users_change_status_link', 'customize_status_change_link', 10, 3 );
function customize_status_change_link( $action_link, $subscription_id, $status ) {
    // Redirect cancellations through a survey page
    if ( 'cancelled' === $status ) {
        $action_link = add_query_arg( array(
            'subscription_id' => $subscription_id,
            'next_status' => $status,
            'show_survey' => 'yes'
        ), home_url( '/cancellation-survey' ) );
    }

    return $action_link;
}
```

**Related Hooks:**
- `wcs_view_subscription_actions`

---

#### `wcs_users_resubscribe_link`

**Type:** Filter
**File:** `includes/core/wcs-resubscribe-functions.php:78`

**Description:**
Filters the resubscribe link for a subscription.

**Parameters:**
- `string $resubscribe_link` - The resubscribe URL
- `int $subscription_id` - The subscription ID

**Usage:**
```php
add_filter( 'wcs_users_resubscribe_link', 'add_tracking_to_resubscribe_link', 10, 2 );
function add_tracking_to_resubscribe_link( $resubscribe_link, $subscription_id ) {
    // Add UTM parameters for tracking
    $resubscribe_link = add_query_arg( array(
        'utm_source' => 'my_account',
        'utm_medium' => 'resubscribe_link',
        'utm_campaign' => 'subscription_' . $subscription_id
    ), $resubscribe_link );

    return $resubscribe_link;
}
```

**Related Hooks:**
- `wcs_can_user_resubscribe_to_subscription`
- `wcs_resubscribe_order_created`

---

#### `woocommerce_subscriptions_thank_you_message`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-order.php:371`

**Description:**
Filters the thank you message displayed after completing a subscription order.

**Parameters:**
- `string $thank_you_message` - The thank you message HTML
- `int $order_id` - The order ID

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_thank_you_message', 'customize_subscription_thank_you', 10, 2 );
function customize_subscription_thank_you( $message, $order_id ) {
    $subscriptions = wcs_get_subscriptions_for_order( $order_id );

    if ( ! empty( $subscriptions ) ) {
        $subscription = reset( $subscriptions );

        // Add custom message based on subscription type
        if ( $subscription->get_time( 'trial_end' ) > 0 ) {
            $trial_end = date( 'F j, Y', $subscription->get_time( 'trial_end' ) );
            $message .= '<p class="trial-info">';
            $message .= sprintf(
                'Your free trial ends on %s. Your first payment will be processed on that date.',
                $trial_end
            );
            $message .= '</p>';
        }

        // Add onboarding steps
        $message .= '<div class="onboarding-steps">';
        $message .= '<h3>Next Steps:</h3>';
        $message .= '<ol>';
        $message .= '<li>Check your email for account activation instructions</li>';
        $message .= '<li>Download our mobile app for easy subscription management</li>';
        $message .= '<li>Visit your account dashboard to set up your preferences</li>';
        $message .= '</ol>';
        $message .= '</div>';
    }

    return $message;
}
```

**Related Hooks:**
- `subscriptions_created_for_order`

---

### Customer Notifications Hooks

#### `woocommerce_subscription_customer_notification_time_offset`

**Type:** Filter
**File:** `includes/core/class-wcs-action-scheduler-customer-notifications.php:98`

**Description:**
Filters the time offset for customer notifications (e.g., how many days before renewal to send reminder).

**Parameters:**
- `int $time_offset` - The time offset in seconds
- `WC_Subscription $subscription` - The subscription object
- `string $notification_type` - The type of notification ('auto_renewal', 'manual_renewal', 'trial_expiration', 'expiration')

**Usage:**
```php
add_filter( 'woocommerce_subscription_customer_notification_time_offset', 'adjust_notification_timing', 10, 3 );
function adjust_notification_timing( $time_offset, $subscription, $notification_type ) {
    // Send reminder 7 days before for high-value subscriptions
    if ( 'auto_renewal' === $notification_type && $subscription->get_total() > 100 ) {
        return 7 * DAY_IN_SECONDS;
    }

    // Send trial expiration reminder 3 days before for all subscriptions
    if ( 'trial_expiration' === $notification_type ) {
        return 3 * DAY_IN_SECONDS;
    }

    return $time_offset;
}
```

**Related Hooks:**
- `woocommerce_subscription_valid_customer_notification_types`

---

#### `woocommerce_subscription_valid_customer_notification_types`

**Type:** Filter
**File:** `includes/core/class-wcs-action-scheduler-customer-notifications.php:518`

**Description:**
Filters the valid customer notification types.

**Parameters:**
- `array $notifications` - Array of notification type strings
- `WC_Subscription $subscription` - The subscription object

**Usage:**
```php
add_filter( 'woocommerce_subscription_valid_customer_notification_types', 'add_custom_notification_types', 10, 2 );
function add_custom_notification_types( $notifications, $subscription ) {
    // Add custom notification types
    $notifications[] = 'payment_method_expiring';
    $notifications[] = 'subscription_anniversary';

    // Remove certain notifications for manual subscriptions
    if ( $subscription->is_manual() ) {
        $key = array_search( 'auto_renewal', $notifications );
        if ( false !== $key ) {
            unset( $notifications[ $key ] );
        }
    }

    return $notifications;
}
```

**Related Hooks:**
- `woocommerce_subscription_customer_notification_time_offset`

---

#### `woocommerce_subscriptions_email_subject_customer_completed_renewal_order`

**Type:** Filter
**File:** `includes/core/emails/class-wcs-email-completed-renewal-order.php:109`

**Description:**
Filters the subject line for the completed renewal order customer email.

**Parameters:**
- `string $subject` - The email subject
- `WC_Order $order` - The renewal order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_email_subject_customer_completed_renewal_order', 'personalize_renewal_email_subject', 10, 2 );
function personalize_renewal_email_subject( $subject, $order ) {
    // Add customer name to subject
    $customer_name = $order->get_billing_first_name();
    if ( $customer_name ) {
        $subject = sprintf( '%s, %s', $customer_name, $subject );
    }

    // Add subscription details
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );
    if ( ! empty( $subscriptions ) ) {
        $subscription = reset( $subscriptions );
        $subject .= sprintf( ' - Subscription #%d', $subscription->get_id() );
    }

    return $subject;
}
```

**Related Hooks:**
- `woocommerce_email_heading_customer_renewal_order`
- `woocommerce_subscriptions_email_subject_customer_processing_renewal_order`

---

#### `woocommerce_subscriptions_email_subject_new_renewal_order`

**Type:** Filter
**File:** `includes/core/emails/class-wcs-email-customer-renewal-invoice.php:130`

**Description:**
Filters the subject for the customer renewal invoice email.

**Parameters:**
- `string $subject` - The email subject
- `WC_Order $order` - The renewal order object

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_email_subject_new_renewal_order', 'customize_renewal_invoice_subject', 10, 2 );
function customize_renewal_invoice_subject( $subject, $order ) {
    // Add urgency for failed payments
    if ( $order->has_status( 'failed' ) ) {
        $subject = '[ACTION REQUIRED] ' . $subject;
    }

    // Add payment method to subject
    $payment_method_title = $order->get_payment_method_title();
    if ( $payment_method_title ) {
        $subject .= sprintf( ' - Pay via %s', $payment_method_title );
    }

    return $subject;
}
```

**Related Hooks:**
- `woocommerce_email_heading_customer_renewal_order`

---

## Additional Order Hooks

#### `subscriptions_created_for_order`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-checkout.php:110`

**Description:**
Backward compatibility hook that fires when subscriptions are created for an order. Fires after all subscriptions have been created during checkout.

**Parameters:**
- `WC_Order $order` - The parent order that created the subscriptions

**Usage:**
```php
add_action( 'subscriptions_created_for_order', 'setup_subscription_integrations', 10, 1 );
function setup_subscription_integrations( $order ) {
    $subscriptions = wcs_get_subscriptions_for_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Set up third-party integrations
        do_action( 'setup_crm_subscription', $subscription );
        do_action( 'setup_email_automation', $subscription );

        // Add custom meta
        $subscription->update_meta_data( '_signup_source', 'checkout' );
        $subscription->update_meta_data( '_signup_date', current_time( 'mysql' ) );
        $subscription->save();
    }
}
```

**Related Hooks:**
- `woocommerce_checkout_subscription_created`

---

#### `woocommerce_checkout_subscription_created`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-checkout.php:107`

**Description:**
Fires when an individual subscription is created during checkout.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `WC_Order $order` - The parent order
- `WC_Cart $recurring_cart` - The cart object for the subscription's recurring items

**Usage:**
```php
add_action( 'woocommerce_checkout_subscription_created', 'customize_new_subscription', 10, 3 );
function customize_new_subscription( $subscription, $order, $recurring_cart ) {
    // Copy custom order meta to subscription
    $custom_field = $order->get_meta( '_custom_delivery_instructions' );
    if ( $custom_field ) {
        $subscription->update_meta_data( '_custom_delivery_instructions', $custom_field );
    }

    // Set custom next payment date for specific products
    foreach ( $subscription->get_items() as $item ) {
        $product = $item->get_product();
        if ( $product && $product->get_meta( '_custom_billing_day' ) ) {
            $billing_day = $product->get_meta( '_custom_billing_day' );
            // Calculate next payment on specific day of month
            $next_payment = strtotime( "next month" );
            $next_payment = strtotime( date( 'Y-m-' . $billing_day, $next_payment ) );
            $subscription->update_dates( array(
                'next_payment' => date( 'Y-m-d H:i:s', $next_payment )
            ) );
        }
    }

    $subscription->save();
}
```

**Related Hooks:**
- `subscriptions_created_for_order`
- `woocommerce_checkout_create_subscription`

---

#### `woocommerce_checkout_create_subscription`

**Type:** Action
**File:** `includes/core/class-wc-subscriptions-checkout.php:248`

**Description:**
Fires when creating a subscription during checkout, before items are added.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `array $posted_data` - Posted checkout data
- `WC_Order $order` - The parent order
- `WC_Cart $cart` - The cart object

**Usage:**
```php
add_action( 'woocommerce_checkout_create_subscription', 'set_subscription_custom_fields', 10, 4 );
function set_subscription_custom_fields( $subscription, $posted_data, $order, $cart ) {
    // Add custom fields from checkout
    if ( isset( $posted_data['subscription_start_preference'] ) ) {
        $subscription->update_meta_data(
            '_start_preference',
            sanitize_text_field( $posted_data['subscription_start_preference'] )
        );
    }

    // Set custom billing schedule if selected
    if ( isset( $posted_data['billing_day_preference'] ) ) {
        $subscription->update_meta_data(
            '_billing_day_preference',
            absint( $posted_data['billing_day_preference'] )
        );
    }

    $subscription->save();
}
```

**Related Hooks:**
- `woocommerce_checkout_subscription_created`

---

#### `wcs_place_subscription_order_text`

**Type:** Filter
**File:** `includes/core/class-wc-subscriptions-checkout.php:665`

**Description:**
Filters the "Place Order" button text on checkout for subscription orders.

**Parameters:**
- `string $button_text` - The button text

**Usage:**
```php
add_filter( 'wcs_place_subscription_order_text', 'customize_checkout_button_text' );
function customize_checkout_button_text( $button_text ) {
    // Change button text to be more subscription-specific
    if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
        if ( WC_Subscriptions_Cart::cart_contains_free_trial() ) {
            return __( 'Start Free Trial', 'text-domain' );
        } else {
            return __( 'Subscribe Now', 'text-domain' );
        }
    }
    return $button_text;
}
```

**Related Hooks:**
- `woocommerce_order_button_text`

---

## Usage Notes and Best Practices

### General Guidelines

1. **Always check object validity**: Before accessing methods or properties, ensure the object exists and is the correct type
2. **Use proper escaping**: When outputting data, always use appropriate escaping functions
3. **Save after updates**: When modifying subscription or order meta, remember to call `save()` method
4. **Performance**: Be mindful of performance when hooking into frequently-fired hooks
5. **Error handling**: Wrap database queries and external API calls in try-catch blocks

### Common Patterns

#### Adding Custom Meta to Orders/Subscriptions

```php
add_action( 'wcs_renewal_order_created', 'add_custom_renewal_meta', 10, 2 );
function add_custom_renewal_meta( $renewal_order, $subscription ) {
    // Always check object validity
    if ( ! $renewal_order || ! $subscription ) {
        return;
    }

    // Add meta
    $renewal_order->update_meta_data( '_custom_key', 'custom_value' );

    // Save changes
    $renewal_order->save();
}
```

#### Preventing Actions Based on Conditions

```php
add_filter( 'wcs_can_user_put_subscription_on_hold', 'prevent_hold_for_condition', 10, 3 );
function prevent_hold_for_condition( $can_suspend, $subscription, $user ) {
    // Check condition
    if ( $subscription->get_meta( '_no_suspension' ) === 'yes' ) {
        // Show user-friendly error
        wc_add_notice(
            __( 'This subscription cannot be put on hold.', 'text-domain' ),
            'error'
        );
        return false;
    }

    return $can_suspend;
}
```

#### Tracking Customer Actions

```php
add_action( 'woocommerce_customer_changed_subscription_to_cancelled', 'track_cancellation', 10, 1 );
function track_cancellation( $subscription ) {
    // Get customer data
    $user_id = $subscription->get_user_id();
    $user = get_user_by( 'ID', $user_id );

    // Track in your analytics
    if ( function_exists( 'your_analytics_track' ) ) {
        your_analytics_track( 'subscription_cancelled', array(
            'subscription_id' => $subscription->get_id(),
            'user_email' => $user->user_email,
            'products' => wp_list_pluck( $subscription->get_items(), 'name' ),
            'total_value' => $subscription->get_total(),
        ) );
    }
}
```

### Hook Priority Guidelines

- Use priority `10` for most hooks (default)
- Use priority `5` or lower to run before Subscriptions core processing
- Use priority `15` or higher to run after Subscriptions core processing
- Use priority `100+` for final modifications or cleanup

### Testing Your Hooks

Always test your custom hooks with:
- Different subscription statuses
- Different payment gateways
- Manual and automatic subscriptions
- Trial subscriptions
- Synchronized subscriptions
- Multiple subscriptions in one order

---

## Related Documentation

- [Subscription Lifecycle Hooks](subscription-lifecycle-hooks.md)
- [Payment Hooks](payment-hooks.md)
- [Admin Hooks](admin-hooks.md)

---

**Last Updated:** 2025-01-21
**Plugin Version:** 7.9.0+
