# WooCommerce Subscriptions - Renewal Hooks

Complete documentation for all renewal-related hooks in WooCommerce Subscriptions.

## Table of Contents

1. [Renewal Order Creation Hooks](#renewal-order-creation-hooks)
2. [Renewal Order Processing Hooks](#renewal-order-processing-hooks)
3. [Renewal Cart Hooks](#renewal-cart-hooks)
4. [Manual Renewal Hooks](#manual-renewal-hooks)
5. [Early Renewal Hooks](#early-renewal-hooks)

---

## Renewal Order Creation Hooks

### `wcs_renewal_order_created`

**Type:** Filter
**Location:** `includes/core/wcs-renewal-functions.php:45`

Filters the renewal order after it's been created but before being returned.

**Parameters:**
- `$renewal_order` (WC_Order) - The renewal order that was created
- `$subscription` (WC_Subscription) - The subscription the renewal order is related to

**When it fires:**
After a renewal order is created via `wcs_create_renewal_order()`, but before the function returns the order.

**Usage:**
```php
add_filter( 'wcs_renewal_order_created', 'customize_renewal_order', 10, 2 );

function customize_renewal_order( $renewal_order, $subscription ) {
    // Add custom meta to the renewal order
    $renewal_order->update_meta_data( '_custom_renewal_flag', 'yes' );
    $renewal_order->save();

    return $renewal_order;
}
```

**Related Hooks:**
- `wcs_failed_to_create_renewal_order`
- `wc_subscriptions_renewal_order_data`

**Notes:**
- The return value must be a WC_Order object or it will fall back to the original order
- This hook fires for all renewal orders, including manual, automatic, and early renewals
- Order has already been linked to subscription via WCS_Related_Order_Store

---

### `wcs_failed_to_create_renewal_order`

**Type:** Action
**Location:** `includes/core/wcs-renewal-functions.php:32`

Fires when renewal order creation fails.

**Parameters:**
- `$renewal_order` (WP_Error) - The error object with failure details
- `$subscription` (WC_Subscription) - The subscription that was being renewed

**When it fires:**
When `wcs_create_order_from_subscription()` returns a WP_Error during renewal order creation.

**Usage:**
```php
add_action( 'wcs_failed_to_create_renewal_order', 'log_renewal_creation_failure', 10, 2 );

function log_renewal_creation_failure( $error, $subscription ) {
    error_log( sprintf(
        'Failed to create renewal for subscription #%s: %s',
        $subscription->get_id(),
        $error->get_error_message()
    ) );

    // Notify admin
    wp_mail(
        get_option( 'admin_email' ),
        'Renewal Order Creation Failed',
        sprintf( 'Subscription #%s failed to renew: %s',
            $subscription->get_id(),
            $error->get_error_message()
        )
    );
}
```

**Related Hooks:**
- `wcs_renewal_order_created`

**Notes:**
- Use this to implement custom error handling or notifications
- The renewal process will not continue after this hook fires

---

### `woocommerce_generated_manual_renewal_order`

**Type:** Action
**Location:** `includes/core/class-wc-subscriptions-manager.php:159`

Fires after a manual renewal order is generated.

**Parameters:**
- `$order_id` (int) - The ID of the renewal order that was generated
- `$subscription` (WC_Subscription) - The subscription being renewed

**When it fires:**
After a manual renewal order is successfully created during the scheduled subscription payment processing.

**Usage:**
```php
add_action( 'woocommerce_generated_manual_renewal_order', 'handle_manual_renewal_order', 10, 2 );

function handle_manual_renewal_order( $order_id, $subscription ) {
    $order = wc_get_order( $order_id );

    // Send custom notification to customer
    $customer_email = $order->get_billing_email();
    wp_mail(
        $customer_email,
        'Action Required: Manual Renewal Payment',
        sprintf( 'Please pay for your renewal order #%s to continue your subscription.', $order->get_order_number() )
    );

    // Add custom order note
    $order->add_order_note( 'Manual renewal order generated for subscription #' . $subscription->get_id() );
}
```

**Related Hooks:**
- `woocommerce_scheduled_subscription_payment_{$payment_method}`
- `wcs_renewal_order_created`

**Notes:**
- Only fires for manual subscriptions
- Order will be in pending status waiting for customer payment

---

### `woocommerce_scheduled_subscription_payment_{$payment_method}`

**Type:** Action
**Location:** `includes/gateways/class-wc-subscriptions-payment-gateways.php:120`

Dynamic hook that fires for the specific payment gateway to process renewal payment.

**Parameters:**
- `$amount_to_charge` (float) - The total amount to be charged
- `$renewal_order` (WC_Order) - The renewal order being processed

**When it fires:**
When a scheduled subscription payment is being processed and the payment gateway needs to charge the customer.

**Usage:**
```php
// For Stripe gateway
add_action( 'woocommerce_scheduled_subscription_payment_stripe', 'process_stripe_renewal', 10, 2 );

function process_stripe_renewal( $amount_to_charge, $renewal_order ) {
    try {
        // Custom Stripe processing logic
        $subscription_id = wcs_get_subscriptions_for_renewal_order( $renewal_order );
        $stripe_customer_id = get_post_meta( $subscription_id, '_stripe_customer_id', true );

        // Process payment with Stripe
        // ... your Stripe API calls here

        if ( $payment_successful ) {
            $renewal_order->payment_complete();
        } else {
            $renewal_order->update_status( 'failed' );
        }
    } catch ( Exception $e ) {
        $renewal_order->update_status( 'failed', $e->getMessage() );
    }
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`

**Notes:**
- The `{$payment_method}` is replaced with the actual gateway ID (e.g., 'stripe', 'paypal')
- Payment gateways should process payment and call `$renewal_order->payment_complete()` on success
- This is the primary hook payment gateways use to process automatic renewal payments

---

## Renewal Order Processing Hooks

### `woocommerce_renewal_order_payment_complete`

**Type:** Action
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:46`

Fires after a renewal order payment is marked as complete.

**Parameters:**
- `$order_id` (int) - The ID of the renewal order that was paid

**When it fires:**
After `WC_Order::payment_complete()` is called on a renewal order, inside the `woocommerce_payment_complete` hook.

**Usage:**
```php
add_action( 'woocommerce_renewal_order_payment_complete', 'handle_renewal_payment', 10, 1 );

function handle_renewal_payment( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Grant access to premium content
        update_user_meta( $subscription->get_user_id(), '_premium_access_renewed', time() );

        // Log the successful renewal
        error_log( sprintf(
            'Renewal payment complete for subscription #%s via order #%s',
            $subscription->get_id(),
            $order_id
        ) );
    }
}
```

**Related Hooks:**
- `woocommerce_payment_complete`
- `woocommerce_subscription_renewal_payment_complete`
- `subscriptions_activated_for_order`

**Notes:**
- This is a specialized hook that only fires for renewal orders
- The subscription status has not been updated yet when this hook fires
- Use this for renewal-specific actions that should happen before subscription reactivation

---

### `woocommerce_subscription_renewal_payment_complete`

**Type:** Action
**Location:** `includes/core/class-wc-subscription.php:2054`

Fires after a subscription's renewal payment is recorded as complete.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription that was renewed
- `$last_order` (WC_Order) - The renewal order that was paid

**When it fires:**
After `WC_Subscription::payment_complete()` is called and the subscription's payment has been recorded, suspension counts reset, and user roles updated.

**Usage:**
```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'extend_subscription_access', 10, 2 );

function extend_subscription_access( $subscription, $last_order ) {
    $user_id = $subscription->get_user_id();

    // Extend API access
    $api_key = get_user_meta( $user_id, '_api_key', true );
    if ( $api_key ) {
        // Update API key expiration
        update_user_meta( $user_id, '_api_key_expires', $subscription->get_time( 'next_payment' ) );
    }

    // Sync with external service
    do_action( 'sync_subscription_with_external_service', $subscription, $last_order );

    // Add note to subscription
    $subscription->add_order_note(
        sprintf( 'Access extended through %s',
            $subscription->get_date( 'next_payment' )
        )
    );
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`
- `woocommerce_subscription_renewal_payment_failed`

**Notes:**
- Fires for all renewal types: automatic, manual, and early renewals
- Subscription dates and status have already been updated
- User roles have been restored if they were removed during suspension
- Suspension count has been reset to 0

---

### `woocommerce_subscription_renewal_payment_failed`

**Type:** Action
**Location:** `includes/core/class-wc-subscription.php:2119`

Fires after a subscription renewal payment fails.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription with failed renewal
- `$renewal_order` (WC_Order|false) - The renewal order that failed, or false if no order

**When it fires:**
After `WC_Subscription::payment_failed()` is called and the subscription's payment failure has been recorded.

**Usage:**
```php
add_action( 'woocommerce_subscription_renewal_payment_failed', 'handle_failed_renewal', 10, 2 );

function handle_failed_renewal( $subscription, $renewal_order ) {
    $user_id = $subscription->get_user_id();

    // Revoke API access
    delete_user_meta( $user_id, '_api_key' );

    // Send custom notification
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription Payment Failed',
        sprintf(
            'Your subscription #%s payment failed. Please update your payment method.',
            $subscription->get_order_number()
        )
    );

    // Log the failure
    if ( $renewal_order ) {
        error_log( sprintf(
            'Renewal payment failed: Subscription #%s, Order #%s, Amount: %s',
            $subscription->get_id(),
            $renewal_order->get_id(),
            $renewal_order->get_total()
        ) );
    }

    // Sync failure with external service
    do_action( 'sync_subscription_failure_with_crm', $subscription );
}
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Notes:**
- Subscription status may be changed to 'on-hold' depending on failed payment settings
- Suspension count has been incremented
- Use this to revoke access or trigger dunning emails

---

### `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Type:** Action
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:124`

Fires when a previously failed renewal order is successfully paid.

**Parameters:**
- `$order` (WC_Order) - The renewal order that was just paid
- `$subscription` (WC_Subscription) - The subscription being renewed

**When it fires:**
When a renewal order transitions from a failed/pending status to paid/processing/completed, and it was marked as a failed renewal.

**Usage:**
```php
add_action( 'woocommerce_subscriptions_paid_for_failed_renewal_order', 'restore_after_failed_payment', 10, 2 );

function restore_after_failed_payment( $order, $subscription ) {
    $user_id = $subscription->get_user_id();

    // Restore access
    update_user_meta( $user_id, '_premium_access', 'active' );

    // Generate new API key
    $api_key = wp_generate_password( 32, false );
    update_user_meta( $user_id, '_api_key', $api_key );

    // Send success notification
    wp_mail(
        $subscription->get_billing_email(),
        'Subscription Restored',
        sprintf(
            'Thank you for your payment! Your subscription #%s has been restored.',
            $subscription->get_order_number()
        )
    );

    // Log the recovery
    $subscription->add_order_note(
        sprintf( 'Failed renewal recovered with order #%s', $order->get_order_number() )
    );
}
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_failed`
- `subscriptions_activated_for_order`

**Notes:**
- Only fires for orders that were previously marked as failed renewals
- Subscription will be reactivated after this hook fires
- Perfect for "dunning recovery" scenarios

---

### `subscriptions_activated_for_order`

**Type:** Action
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:133`

Fires after subscriptions are activated due to a renewal order payment.

**Parameters:**
- `$order_id` (int) - The renewal order ID that activated the subscriptions

**When it fires:**
After one or more subscriptions have been activated due to a renewal order being paid and processed.

**Usage:**
```php
add_action( 'subscriptions_activated_for_order', 'track_subscription_activation', 10, 1 );

function track_subscription_activation( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Track activation in analytics
        if ( function_exists( 'gtag' ) ) {
            ?>
            <script>
            gtag('event', 'subscription_renewed', {
                'subscription_id': '<?php echo esc_js( $subscription->get_id() ); ?>',
                'order_id': '<?php echo esc_js( $order_id ); ?>',
                'value': <?php echo esc_js( $order->get_total() ); ?>,
                'currency': '<?php echo esc_js( $order->get_currency() ); ?>'
            });
            </script>
            <?php
        }

        // Sync with CRM
        do_action( 'sync_subscription_activation', $subscription, $order );
    }
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`
- `woocommerce_subscription_renewal_payment_complete`

**Notes:**
- Only fires when subscriptions are actually activated (status changed to active)
- May activate multiple subscriptions if the renewal order contains multiple subscriptions
- Subscriptions are fully activated before this hook fires

---

### `wcs_renewal_order_payment_update_date_created`

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:102`

Filters whether to update the renewal order's created date when payment is completed.

**Parameters:**
- `$update` (bool) - Whether to update the date. Default: false
- `$order` (WC_Order) - The renewal order
- `$subscriptions` (array) - Array of WC_Subscription objects being renewed

**When it fires:**
When a renewal order transitions from pending/failed to processing/completed and payment is being recorded.

**Usage:**
```php
add_filter( 'wcs_renewal_order_payment_update_date_created', 'update_renewal_date_on_payment', 10, 3 );

function update_renewal_date_on_payment( $update, $order, $subscriptions ) {
    // Always update the date created to reflect actual payment time
    return true;

    // Or conditionally update based on criteria
    $hours_since_creation = ( time() - $order->get_date_created()->getTimestamp() ) / HOUR_IN_SECONDS;

    // Only update if payment took more than 24 hours
    if ( $hours_since_creation > 24 ) {
        return true;
    }

    return $update;
}
```

**Related Hooks:**
- `woocommerce_renewal_order_payment_complete`

**Notes:**
- In WC 2.x this was necessary for reliable paid date tracking
- In WC 3.0+ the date_paid property exists, but some plugins still rely on date_created
- Use this if you need accurate "when was this actually paid" tracking

---

### `woocommerce_subscriptions_is_failed_renewal_order`

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:115`
Also: `includes/core/wcs-renewal-functions.php:122`

Filters whether an order is considered a failed renewal order.

**Parameters:**
- `$is_failed` (bool) - Whether the order is a failed renewal
- `$order_id` (int) - The order ID being checked
- `$old_status` (string) - The order's previous status

**When it fires:**
When determining if an order is a failed renewal that's being recovered during order status changes.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_failed_renewal_order', 'custom_failed_renewal_check', 10, 3 );

function custom_failed_renewal_check( $is_failed, $order_id, $old_status ) {
    // Consider on-hold orders as failed for recovery purposes
    if ( 'on-hold' === $old_status ) {
        return true;
    }

    // Check for custom meta flag
    $order = wc_get_order( $order_id );
    if ( $order->get_meta( '_custom_failed_renewal' ) ) {
        return true;
    }

    return $is_failed;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Notes:**
- Helps determine when to fire the `woocommerce_subscriptions_paid_for_failed_renewal_order` hook
- Default checks if old status was 'failed' or order has the failed renewal meta key
- Useful for custom failed payment handling workflows

---

## Renewal Cart Hooks

### `wcs_before_renewal_setup_cart_subscriptions`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:207`

Fires before setting up the cart with renewal items from subscriptions.

**Parameters:**
- `$subscriptions` (array) - Array of WC_Subscription objects being added to cart
- `$order` (WC_Order) - The renewal order being paid for

**When it fires:**
At the start of the renewal cart setup process, before any items are added to the cart.

**Usage:**
```php
add_action( 'wcs_before_renewal_setup_cart_subscriptions', 'prepare_renewal_cart', 10, 2 );

function prepare_renewal_cart( $subscriptions, $order ) {
    // Clear any existing cart data
    WC()->cart->empty_cart();

    // Store original order ID for reference
    WC()->session->set( 'renewal_order_id', $order->get_id() );

    // Set custom session flags
    foreach ( $subscriptions as $subscription ) {
        WC()->session->set( 'renewing_subscription_' . $subscription->get_id(), true );
    }

    // Log the renewal attempt
    error_log( sprintf(
        'Starting renewal cart setup for %d subscription(s)',
        count( $subscriptions )
    ) );
}
```

**Related Hooks:**
- `wcs_after_renewal_setup_cart_subscriptions`
- `wcs_before_renewal_setup_cart_subscription`

**Notes:**
- Fires once per renewal cart setup, even if multiple subscriptions
- Cart is typically empty at this point
- Perfect for clearing session data or setting up custom cart flags

---

### `wcs_before_renewal_setup_cart_subscription`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:211`

Fires before setting up cart for a single subscription renewal.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being added to cart
- `$order` (WC_Order) - The renewal order being paid for

**When it fires:**
Inside the loop of setting up renewal cart items, once per subscription, before items are added.

**Usage:**
```php
add_action( 'wcs_before_renewal_setup_cart_subscription', 'validate_renewal_subscription', 10, 2 );

function validate_renewal_subscription( $subscription, $order ) {
    // Check if subscription can be renewed
    if ( ! $subscription->has_status( array( 'on-hold', 'pending' ) ) ) {
        wc_add_notice(
            sprintf(
                'Subscription #%s cannot be renewed at this time.',
                $subscription->get_order_number()
            ),
            'error'
        );
        return;
    }

    // Verify subscription products still exist
    foreach ( $subscription->get_items() as $item ) {
        $product = $item->get_product();
        if ( ! $product || ! $product->is_purchasable() ) {
            wc_add_notice(
                sprintf(
                    'Product "%s" is no longer available for renewal.',
                    $item->get_name()
                ),
                'error'
            );
        }
    }
}
```

**Related Hooks:**
- `wcs_after_renewal_setup_cart_subscription`
- `wcs_before_renewal_setup_cart_subscriptions`

**Notes:**
- Fires for each subscription in the renewal order
- Use for per-subscription validation or setup
- Items have not been added to cart yet

---

### `wcs_after_renewal_setup_cart_subscription`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:228`

Fires after setting up cart for a single subscription renewal.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription that was added to cart
- `$order` (WC_Order) - The renewal order being paid for

**When it fires:**
After all items from a subscription have been successfully added to the cart.

**Usage:**
```php
add_action( 'wcs_after_renewal_setup_cart_subscription', 'customize_renewal_cart_items', 10, 2 );

function customize_renewal_cart_items( $subscription, $order ) {
    // Apply loyalty discount to renewal
    $customer_id = $subscription->get_user_id();
    $subscription_count = wcs_get_users_subscriptions( $customer_id );

    if ( count( $subscription_count ) > 3 ) {
        // Apply 10% loyalty discount
        WC()->cart->add_discount( 'LOYALTY10' );
    }

    // Add custom cart item data
    foreach ( WC()->cart->get_cart() as $cart_item_key => $cart_item ) {
        if ( isset( $cart_item['subscription_renewal']['subscription_id'] ) &&
             $cart_item['subscription_renewal']['subscription_id'] == $subscription->get_id() ) {
            // Mark as loyalty renewal
            WC()->cart->cart_contents[ $cart_item_key ]['is_loyalty_renewal'] = true;
        }
    }
}
```

**Related Hooks:**
- `wcs_before_renewal_setup_cart_subscription`
- `wcs_after_renewal_setup_cart_subscriptions`
- `woocommerce_setup_cart_for_subscription_renewal`

**Notes:**
- Cart now contains the subscription's items
- Perfect for applying discounts or modifying cart item data
- Fires inside the loop, once per subscription

---

### `wcs_after_renewal_setup_cart_subscriptions`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:231`

Fires after all subscriptions have been added to the renewal cart.

**Parameters:**
- `$subscriptions` (array) - Array of WC_Subscription objects that were added
- `$order` (WC_Order) - The renewal order being paid for

**When it fires:**
After the complete renewal cart setup process, when all subscriptions' items have been added.

**Usage:**
```php
add_action( 'wcs_after_renewal_setup_cart_subscriptions', 'finalize_renewal_cart', 10, 2 );

function finalize_renewal_cart( $subscriptions, $order ) {
    // Calculate cart totals
    WC()->cart->calculate_totals();

    // Add custom fee for multiple subscription renewal
    if ( count( $subscriptions ) > 1 ) {
        WC()->cart->add_fee(
            __( 'Multi-subscription discount', 'your-textdomain' ),
            -5.00 // $5 off
        );
    }

    // Store renewal information in session
    $subscription_ids = array_map( function( $sub ) {
        return $sub->get_id();
    }, $subscriptions );

    WC()->session->set( 'renewal_subscription_ids', $subscription_ids );

    // Redirect to custom renewal checkout page
    if ( apply_filters( 'use_custom_renewal_checkout', false ) ) {
        wp_safe_redirect( home_url( '/custom-renewal-checkout/' ) );
        exit;
    }
}
```

**Related Hooks:**
- `wcs_before_renewal_setup_cart_subscriptions`
- `woocommerce_setup_cart_for_subscription_renewal`

**Notes:**
- Cart is fully populated with all renewal items
- Perfect for applying bulk discounts or cart-wide modifications
- Called just before redirect to checkout

---

### `woocommerce_setup_cart_for_subscription_renewal`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:379`

Fires after the cart has been set up for a subscription renewal.

**Parameters:**
- `$subscription` (WC_Order|WC_Subscription) - The order/subscription the cart was set up from
- `$cart_item_data` (array) - The cart item data that was used

**When it fires:**
At the end of `WCS_Cart_Renewal::setup_cart()` after all items have been added to cart.

**Usage:**
```php
add_action( 'woocommerce_setup_cart_for_subscription_renewal', 'apply_renewal_discounts', 10, 2 );

function apply_renewal_discounts( $subscription, $cart_item_data ) {
    // Apply subscription-specific coupons
    if ( wcs_is_subscription( $subscription ) ) {
        $coupons = $subscription->get_items( 'coupon' );

        foreach ( $coupons as $coupon_item ) {
            $coupon_code = $coupon_item->get_code();

            // Only apply recurring coupons
            $coupon = new WC_Coupon( $coupon_code );
            if ( in_array( $coupon->get_discount_type(), array( 'recurring_percent', 'recurring_fee' ) ) ) {
                WC()->cart->apply_coupon( $coupon_code );
            }
        }
    }

    // Apply renewal pricing adjustments
    foreach ( WC()->cart->get_cart() as $cart_item_key => $cart_item ) {
        if ( isset( $cart_item['subscription_renewal'] ) ) {
            // Lock in original pricing
            WC()->cart->cart_contents[ $cart_item_key ]['locked_price'] = true;
        }
    }
}
```

**Related Hooks:**
- `wcs_after_renewal_setup_cart_subscriptions`
- `woocommerce_subscriptions_renewal_product_title`

**Notes:**
- The `$subscription` parameter can be either an order or subscription depending on context
- Cart items have the `subscription_renewal` flag set
- This is the final hook in the cart setup process

---

### `wcs_cart_contains_renewal`

**Type:** Filter
**Location:** `includes/core/wcs-renewal-functions.php:104`

Filters whether the cart contains a renewal item.

**Parameters:**
- `$contains_renewal` (bool|array) - The cart item containing renewal, or false

**When it fires:**
When checking if the cart contains any renewal items via `wcs_cart_contains_renewal()`.

**Usage:**
```php
add_filter( 'wcs_cart_contains_renewal', 'custom_renewal_cart_check', 10, 1 );

function custom_renewal_cart_check( $contains_renewal ) {
    // Always treat cart as renewal during specific flow
    if ( isset( $_GET['force_renewal_flow'] ) ) {
        // Return mock cart item structure
        return array(
            'subscription_renewal' => array(
                'subscription_id' => absint( $_GET['subscription_id'] ),
            )
        );
    }

    // Allow custom renewal cart items
    foreach ( WC()->cart->get_cart() as $cart_item ) {
        if ( isset( $cart_item['custom_renewal'] ) ) {
            return $cart_item;
        }
    }

    return $contains_renewal;
}
```

**Related Hooks:**
- `wcs_cart_contains_failed_renewal_order_payment`
- `wcs_cart_contains_early_renewal`

**Notes:**
- Returns the cart item array if renewal found, false otherwise
- Used throughout the plugin to check renewal cart context
- Can be used to force renewal-specific behavior

---

### `wcs_cart_contains_failed_renewal_order_payment`

**Type:** Filter
**Location:** `includes/core/wcs-renewal-functions.php:130`

Filters whether the cart contains a failed renewal order payment.

**Parameters:**
- `$contains_renewal` (bool|array) - The cart item containing failed renewal, or false

**When it fires:**
When checking if cart contains a renewal item for a failed order via `wcs_cart_contains_failed_renewal_order_payment()`.

**Usage:**
```php
add_filter( 'wcs_cart_contains_failed_renewal_order_payment', 'track_failed_renewal_retry', 10, 1 );

function track_failed_renewal_retry( $contains_renewal ) {
    if ( $contains_renewal && isset( $contains_renewal['subscription_renewal']['renewal_order_id'] ) ) {
        $order_id = $contains_renewal['subscription_renewal']['renewal_order_id'];
        $order = wc_get_order( $order_id );

        // Track retry attempt
        $retry_count = (int) $order->get_meta( '_renewal_retry_count' );
        $order->update_meta_data( '_renewal_retry_count', $retry_count + 1 );
        $order->save();

        // Add notice if this is a retry
        if ( $retry_count > 0 ) {
            wc_add_notice(
                sprintf(
                    'Retry #%d for failed payment. Please complete checkout to resume your subscription.',
                    $retry_count + 1
                ),
                'notice'
            );
        }
    }

    return $contains_renewal;
}
```

**Related Hooks:**
- `wcs_cart_contains_renewal`
- `woocommerce_subscriptions_is_failed_renewal_order`

**Notes:**
- More specific than `wcs_cart_contains_renewal`
- Checks for renewal order ID and that order has failed status
- Perfect for implementing retry limits or special failed payment handling

---

### `woocommerce_subscriptions_renewal_product_title`

**Type:** Filter
**Location:** `includes/core/class-wcs-cart-renewal.php:498`

Filters the product title/name in the renewal cart.

**Parameters:**
- `$product_name` (string) - The product name from the subscription line item
- `$product` (WC_Product) - The product object

**When it fires:**
When loading subscription line items into the renewal cart from session.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_renewal_product_title', 'customize_renewal_product_title', 10, 2 );

function customize_renewal_product_title( $product_name, $product ) {
    // Add "Renewal:" prefix
    $product_name = sprintf( 'Renewal: %s', $product_name );

    // Add renewal badge for variable products
    if ( $product->is_type( 'variation' ) ) {
        $product_name .= ' <span class="renewal-badge">♻️</span>';
    }

    // Preserve original subscription pricing info in name
    $original_price = WC()->cart->get_cart_item_from_session_data['data']->get_price();
    if ( $original_price ) {
        $product_name .= sprintf(
            ' <small>(Original: %s)</small>',
            wc_price( $original_price )
        );
    }

    return $product_name;
}
```

**Related Hooks:**
- `woocommerce_cart_item_name`
- `woocommerce_order_item_name`

**Notes:**
- Changes display name in cart and checkout only
- Original product name unchanged
- Useful for adding renewal context or badges

---

### `woocommerce_subscriptions_disable_manual_renewal_stock_validation`

**Type:** Filter
**Location:** `includes/core/class-wcs-cart-renewal.php:1554`

Filters whether to disable stock validation for manual renewal carts.

**Parameters:**
- `$disable` (bool) - Whether to disable validation. Default: false

**When it fires:**
During `WCS_Cart_Renewal` initialization when determining if stock validation should be disabled.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_disable_manual_renewal_stock_validation', 'allow_renewal_without_stock' );

function allow_renewal_without_stock( $disable ) {
    // Always allow renewals even if out of stock
    return true;

    // Or conditionally based on subscription status
    if ( wcs_cart_contains_renewal() ) {
        $cart_item = wcs_cart_contains_renewal();
        $subscription = wcs_get_subscription( $cart_item['subscription_renewal']['subscription_id'] );

        // Allow if subscription is active (grandfathered)
        if ( $subscription && $subscription->has_status( 'active' ) ) {
            return true;
        }
    }

    return $disable;
}
```

**Related Hooks:**
- None directly related

**Notes:**
- When true, renewal orders can be created even if products are out of stock
- Useful for honoring existing subscriptions when products are discontinued
- Stock levels are not decreased for renewals when this is enabled

---

### `woocommerce_adjust_order_fees_for_setup_cart_for_subscription_renewal`

**Type:** Action
**Location:** `includes/core/class-wcs-cart-renewal.php:940`

Allows modification of order fees before they're added to the renewal cart.

**Parameters:**
- `$order` (WC_Order) - The order/subscription being renewed (passed by reference)
- `$cart` (WC_Cart) - The cart object

**When it fires:**
Before fees from the subscription/order are added to the renewal cart.

**Usage:**
```php
add_action( 'woocommerce_adjust_order_fees_for_setup_cart_for_subscription_renewal', 'adjust_renewal_fees', 10, 2 );

function adjust_renewal_fees( $order, $cart ) {
    // Remove payment gateway fees
    $fees = $order->get_fees();

    foreach ( $fees as $item_id => $fee ) {
        if ( false !== strpos( $fee->get_name(), 'Gateway Fee' ) ) {
            $order->remove_item( $item_id );
        }
    }

    // Or modify fee amounts
    foreach ( $fees as $item_id => $fee ) {
        // Increase handling fee by 10%
        if ( 'Handling Fee' === $fee->get_name() ) {
            $new_total = $fee->get_total() * 1.10;
            $fee->set_total( $new_total );
        }
    }

    $order->save();
}
```

**Related Hooks:**
- `woocommerce_cart_calculate_fees`

**Notes:**
- The order parameter is passed by reference, changes affect the fee application
- Changes here don't modify the original subscription/order
- Perfect for payment gateway-specific fee handling

---

### `woocommerce_subscriptions_is_recurring_fee`

**Type:** Filter
**Location:** `includes/core/class-wcs-cart-renewal.php:1350`

Filters whether a fee should be applied to renewal carts.

**Parameters:**
- `$is_recurring` (bool) - Whether the fee is recurring
- `$fee` (object) - The fee object
- `$cart` (WC_Cart) - The cart object

**When it fires:**
When filtering fees in the renewal cart to determine which should be kept.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_recurring_fee', 'control_recurring_fees', 10, 3 );

function control_recurring_fees( $is_recurring, $fee, $cart ) {
    // Make setup fees non-recurring
    if ( false !== strpos( strtolower( $fee->name ), 'setup' ) ) {
        return false;
    }

    // Always include processing fees
    if ( 'Processing Fee' === $fee->name ) {
        return true;
    }

    // Include custom fees only on first renewal
    if ( isset( $fee->custom_fee ) ) {
        $renewal_order = wcs_get_subscriptions_for_renewal_order( WC()->session->get( 'order_awaiting_payment' ) );
        $renewal_count = count( $renewal_order[0]->get_related_orders( 'all', 'renewal' ) );

        return $renewal_count === 0; // Only on first renewal
    }

    return $is_recurring;
}
```

**Related Hooks:**
- `woocommerce_adjust_order_fees_for_setup_cart_for_subscription_renewal`

**Notes:**
- Return true to keep fee in renewal cart
- Return false to remove fee from renewal cart
- Default checks if fee was on the original renewal order

---

## Manual Renewal Hooks

### Manual Renewal Settings

Manual renewals are controlled by two main settings added via `WCS_Manual_Renewal_Manager::add_settings()`:

1. **Accept Manual Renewals** (`woocommerce_subscriptions_accept_manual_renewals`)
2. **Turn off Automatic Payments** (`woocommerce_subscriptions_turn_off_automatic_payments`)

**Helper Functions:**
- `wcs_is_manual_renewal_enabled()` - Check if manual renewals are accepted
- `wcs_is_manual_renewal_required()` - Check if automatic payments are disabled

**Usage:**
```php
// Check if store accepts manual renewals
if ( wcs_is_manual_renewal_enabled() ) {
    add_action( 'woocommerce_subscriptions_renewal_order_created', 'handle_manual_renewal_order' );
}

// Check if automatic payments are disabled (manual required)
if ( wcs_is_manual_renewal_required() ) {
    // All new subscriptions will be manual
    add_filter( 'woocommerce_subscriptions_is_manual', '__return_true' );
}

function handle_manual_renewal_order( $order, $subscription ) {
    if ( $subscription->is_manual() ) {
        // Send manual payment instructions
        $order->add_order_note( 'Manual renewal payment required.' );

        // Email customer with payment link
        wp_mail(
            $order->get_billing_email(),
            'Manual Renewal Payment Required',
            sprintf(
                'Please pay for your renewal: %s',
                $order->get_checkout_payment_url()
            )
        );
    }
}
```

**Notes:**
- Manual renewals require customer to complete payment via checkout
- Automatic payments disabled affects new subscriptions only
- Existing automatic subscriptions continue to renew automatically

---

## Early Renewal Hooks

### `wcs_before_early_renewal_setup_cart_subscription`

**Type:** Action
**Location:** `includes/early-renewal/class-wcs-cart-early-renewal.php:106`

Fires before setting up the cart for an early renewal.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being renewed early

**When it fires:**
After early renewal validation passes, before items are added to cart.

**Usage:**
```php
add_action( 'wcs_before_early_renewal_setup_cart_subscription', 'prepare_early_renewal', 10, 1 );

function prepare_early_renewal( $subscription ) {
    // Log early renewal attempt
    error_log( sprintf(
        'Customer %s initiating early renewal for subscription #%s',
        $subscription->get_user_id(),
        $subscription->get_id()
    ) );

    // Track in analytics
    if ( function_exists( 'ga_send_event' ) ) {
        ga_send_event( 'early_renewal', 'initiated', $subscription->get_id() );
    }

    // Add custom session data
    WC()->session->set( 'early_renewal_initiated', time() );
    WC()->session->set( 'early_renewal_subscription_id', $subscription->get_id() );

    // Check for early renewal discounts
    $days_until_renewal = ( $subscription->get_time( 'next_payment' ) - time() ) / DAY_IN_SECONDS;

    if ( $days_until_renewal > 30 ) {
        WC()->session->set( 'early_renewal_discount_eligible', true );
    }
}
```

**Related Hooks:**
- `wcs_after_early_renewal_setup_cart_subscription`
- `woocommerce_subscriptions_can_user_renew_early`

**Notes:**
- Only fires for early renewals (not regular renewals)
- Subscription must be active and eligible for early renewal
- Perfect for tracking or applying early renewal incentives

---

### `wcs_after_early_renewal_setup_cart_subscription`

**Type:** Action
**Location:** `includes/early-renewal/class-wcs-cart-early-renewal.php:116`

Fires after setting up the cart for an early renewal.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription that was renewed early

**When it fires:**
After early renewal items have been added to cart, before redirect to checkout.

**Usage:**
```php
add_action( 'wcs_after_early_renewal_setup_cart_subscription', 'customize_early_renewal_cart', 10, 1 );

function customize_early_renewal_cart( $subscription ) {
    // Apply early renewal discount
    if ( WC()->session->get( 'early_renewal_discount_eligible' ) ) {
        WC()->cart->apply_coupon( 'EARLYRENEWAL10' );
        wc_add_notice(
            'Early renewal discount applied! Save 10% by renewing now.',
            'success'
        );
    }

    // Add early renewal fee for processing
    WC()->cart->add_fee(
        __( 'Early Renewal Processing', 'your-textdomain' ),
        2.00
    );

    // Mark cart items as early renewal
    foreach ( WC()->cart->get_cart() as $cart_item_key => $cart_item ) {
        WC()->cart->cart_contents[ $cart_item_key ]['is_early_renewal'] = true;
        WC()->cart->cart_contents[ $cart_item_key ]['early_renewal_days_early'] =
            ( $subscription->get_time( 'next_payment' ) - time() ) / DAY_IN_SECONDS;
    }

    // Calculate and store original next payment date
    WC()->session->set(
        'original_next_payment',
        $subscription->get_date( 'next_payment' )
    );
}
```

**Related Hooks:**
- `wcs_before_early_renewal_setup_cart_subscription`
- `woocommerce_checkout_create_order`

**Notes:**
- Cart now contains early renewal items
- Perfect for applying early renewal discounts or fees
- Dates haven't been updated on subscription yet

---

### `woocommerce_subscriptions_can_user_renew_early`

**Type:** Filter
**Location:** `includes/early-renewal/wcs-early-renewal-functions.php:95`

Filters whether a user can renew a subscription early.

**Parameters:**
- `$can_renew_early` (bool) - Whether early renewal is permitted
- `$subscription` (WC_Subscription) - The subscription being checked
- `$user_id` (int) - The user ID
- `$reason` (string) - The reason why early renewal is not permitted (empty if permitted)

**When it fires:**
When checking if a subscription is eligible for early renewal via `wcs_can_user_renew_early()`.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_can_user_renew_early', 'control_early_renewal_eligibility', 10, 4 );

function control_early_renewal_eligibility( $can_renew_early, $subscription, $user_id, $reason ) {
    // Prevent early renewal for new customers
    $subscription_age = time() - $subscription->get_time( 'date_created' );
    if ( $subscription_age < ( 90 * DAY_IN_SECONDS ) ) {
        return false; // Must have subscription for 90 days
    }

    // Allow early renewal only within 30 days of next payment
    if ( $can_renew_early ) {
        $days_until_renewal = ( $subscription->get_time( 'next_payment' ) - time() ) / DAY_IN_SECONDS;

        if ( $days_until_renewal > 30 ) {
            return false; // Too early
        }
    }

    // Require minimum payment history
    $renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
    if ( count( $renewal_orders ) < 2 ) {
        return false; // Need at least 2 successful renewals
    }

    // Check for any failed payments
    foreach ( $renewal_orders as $order ) {
        if ( $order->has_status( 'failed' ) ) {
            return false; // No early renewal if failed payments
        }
    }

    return $can_renew_early;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_can_user_renew_early_via_modal`
- `wcs_is_early_renewal_enabled`

**Notes:**
- The `$reason` parameter provides context for why renewal was blocked
- Built-in checks include: subscription status, zero total, trial period, synced products
- Return false to prevent early renewal button from showing

---

### `wcs_allow_synced_product_early_renewal`

**Type:** Filter
**Location:** `includes/early-renewal/wcs-early-renewal-functions.php:66`

Filters whether subscriptions with synchronized products can be renewed early.

**Parameters:**
- `$allow` (bool) - Whether to allow early renewal. Default: false
- `$subscription` (WC_Subscription) - The subscription containing synced products

**When it fires:**
During early renewal eligibility check when subscription contains synchronized products.

**Usage:**
```php
add_filter( 'wcs_allow_synced_product_early_renewal', 'allow_synced_early_renewal', 10, 2 );

function allow_synced_early_renewal( $allow, $subscription ) {
    // Allow early renewal for annual sync products
    foreach ( $subscription->get_items() as $item ) {
        $product = $item->get_product();

        if ( WC_Subscriptions_Synchroniser::is_product_synced( $product ) ) {
            $sync_type = WC_Subscriptions_Product::get_subscription_period( $product );

            // Allow for yearly sync
            if ( 'year' === $sync_type ) {
                return true;
            }
        }
    }

    return $allow;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_can_user_renew_early`

**Notes:**
- Synced subscriptions renew on specific dates (e.g., 1st of month)
- Early renewal can disrupt synchronization
- Default is false to maintain sync alignment

---

### `woocommerce_subscriptions_get_early_renewal_url`

**Type:** Filter
**Location:** `includes/early-renewal/wcs-early-renewal-functions.php:120`

Filters the URL for early renewal.

**Parameters:**
- `$url` (string) - The early renewal URL
- `$subscription_id` (int) - The subscription ID

**When it fires:**
When generating the early renewal URL via `wcs_get_early_renewal_url()`.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_get_early_renewal_url', 'customize_early_renewal_url', 10, 2 );

function customize_early_renewal_url( $url, $subscription_id ) {
    // Use custom early renewal page
    $url = add_query_arg(
        array(
            'subscription_id' => $subscription_id,
            'action' => 'early_renewal'
        ),
        home_url( '/early-renewal-checkout/' )
    );

    // Add tracking parameters
    $url = add_query_arg(
        array(
            'utm_source' => 'subscription_page',
            'utm_medium' => 'early_renewal_button',
            'utm_campaign' => 'early_renewal'
        ),
        $url
    );

    // Add nonce for security
    $url = wp_nonce_url( $url, 'early_renewal_' . $subscription_id );

    return $url;
}
```

**Related Hooks:**
- `wcs_view_subscription_actions`

**Notes:**
- Default URL is My Account page with early renewal parameters
- URL should trigger the early renewal cart setup
- Add custom parameters for tracking or custom flows

---

### `wcs_is_early_renewal_enabled`

**Type:** Filter
**Location:** `includes/early-renewal/class-wcs-early-renewal-manager.php:98`

Filters whether early renewal feature is enabled store-wide.

**Parameters:**
- `$enabled` (bool) - Whether early renewal is enabled

**When it fires:**
When checking if early renewals are enabled via `WCS_Early_Renewal_Manager::is_early_renewal_enabled()`.

**Usage:**
```php
add_filter( 'wcs_is_early_renewal_enabled', 'conditionally_enable_early_renewal' );

function conditionally_enable_early_renewal( $enabled ) {
    // Disable during maintenance
    if ( get_option( 'site_maintenance_mode' ) ) {
        return false;
    }

    // Only enable for specific user roles
    if ( ! current_user_can( 'premium_subscriber' ) ) {
        return false;
    }

    // Enable only during promotional periods
    $promo_start = strtotime( '2024-12-01' );
    $promo_end = strtotime( '2024-12-31' );
    $now = time();

    if ( $now >= $promo_start && $now <= $promo_end ) {
        return true;
    }

    return $enabled;
}
```

**Related Hooks:**
- `wcs_is_early_renewal_via_modal_enabled`
- `woocommerce_subscriptions_can_user_renew_early`

**Notes:**
- Controls early renewal feature globally
- When false, early renewal buttons/options are hidden
- Checked before per-subscription eligibility

---

### `wcs_is_early_renewal_via_modal_enabled`

**Type:** Filter
**Location:** `includes/early-renewal/class-wcs-early-renewal-manager.php:108`

Filters whether early renewal via modal is enabled.

**Parameters:**
- `$enabled` (bool) - Whether modal early renewal is enabled

**When it fires:**
When checking if modal-based early renewals are enabled via `WCS_Early_Renewal_Manager::is_early_renewal_via_modal_enabled()`.

**Usage:**
```php
add_filter( 'wcs_is_early_renewal_via_modal_enabled', 'customize_modal_early_renewal' );

function customize_modal_early_renewal( $enabled ) {
    // Disable modal for specific payment gateways
    if ( wcs_cart_contains_renewal() ) {
        $cart_item = wcs_cart_contains_renewal();
        $subscription = wcs_get_subscription( $cart_item['subscription_renewal']['subscription_id'] );

        $disabled_gateways = array( 'bacs', 'cheque' );

        if ( in_array( $subscription->get_payment_method(), $disabled_gateways ) ) {
            return false; // Force cart/checkout flow
        }
    }

    // Disable modal on mobile devices
    if ( wp_is_mobile() ) {
        return false;
    }

    return $enabled;
}
```

**Related Hooks:**
- `wcs_is_early_renewal_enabled`
- `woocommerce_subscriptions_can_user_renew_early_via_modal`

**Notes:**
- Modal allows one-click early renewal without cart/checkout
- Requires early renewal to be enabled first
- Only works with payment methods that support saved payment methods

---

### `woocommerce_subscriptions_can_user_renew_early_via_modal`

**Type:** Filter
**Location:** `includes/early-renewal/class-wcs-early-renewal-modal-handler.php:189`

Filters whether a user can use modal for early renewal.

**Parameters:**
- `$can_renew` (bool) - Whether modal early renewal is permitted
- `$subscription` (WC_Subscription) - The subscription being checked
- `$user_id` (int) - The user ID

**When it fires:**
When determining if the early renewal modal should be displayed for a specific subscription.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_can_user_renew_early_via_modal', 'control_modal_access', 10, 3 );

function control_modal_access( $can_renew, $subscription, $user_id ) {
    // Require verified payment method
    $payment_method = $subscription->get_payment_method();
    $payment_tokens = WC_Payment_Tokens::get_customer_tokens( $user_id, $payment_method );

    if ( empty( $payment_tokens ) ) {
        return false; // No saved payment method
    }

    // Check if payment method is verified
    foreach ( $payment_tokens as $token ) {
        if ( ! $token->get_meta( 'verified' ) ) {
            return false; // Unverified payment method
        }
    }

    // Disable modal if recent payment failures
    $failed_orders = wcs_get_orders_with_meta_query( array(
        'subscription' => $subscription->get_id(),
        'status' => 'failed',
        'limit' => 1,
        'date_created' => '>' . ( time() - ( 30 * DAY_IN_SECONDS ) )
    ) );

    if ( ! empty( $failed_orders ) ) {
        return false; // Force checkout for manual entry
    }

    return $can_renew;
}
```

**Related Hooks:**
- `wcs_is_early_renewal_via_modal_enabled`
- `woocommerce_subscriptions_can_user_renew_early`

**Notes:**
- More specific than `wcs_is_early_renewal_via_modal_enabled`
- Checks per-user, per-subscription eligibility
- Default checks: modal enabled, subscription owned by user, general early renewal eligibility

---

### `woocommerce_subscriptions_is_early_renewal_order`

**Type:** Filter
**Location:** `includes/core/wcs-order-functions.php:1051`

Filters whether an order is an early renewal order.

**Parameters:**
- `$is_early_renewal` (bool) - Whether the order is an early renewal
- `$order` (WC_Order) - The order being checked

**When it fires:**
When checking if an order is an early renewal via `wcs_order_contains_early_renewal()`.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_early_renewal_order', 'identify_early_renewals', 10, 2 );

function identify_early_renewals( $is_early_renewal, $order ) {
    // Also consider orders with custom early renewal flag
    if ( $order->get_meta( '_custom_early_renewal' ) ) {
        return true;
    }

    // Check if order was created significantly before next payment
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        $order_date = $order->get_date_created()->getTimestamp();
        $next_payment = $subscription->get_time( 'next_payment' );

        // Consider early if created more than 7 days before next payment
        if ( $next_payment && ( $next_payment - $order_date ) > ( 7 * DAY_IN_SECONDS ) ) {
            return true;
        }
    }

    return $is_early_renewal;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_renewal_order`

**Notes:**
- Default checks for `_subscription_renewal_early` meta key
- Used to apply special handling for early renewal orders
- Early renewal orders can typically be cancelled by customers

---

## Additional Filter Hooks

### `woocommerce_subscriptions_is_renewal_order`

**Type:** Filter
**Location:** `includes/core/wcs-renewal-functions.php:70`

Filters whether an order is a renewal order.

**Parameters:**
- `$is_renewal_order` (bool) - Whether the order is a renewal
- `$order` (WC_Order) - The order being checked

**When it fires:**
When checking if an order contains a subscription renewal via `wcs_order_contains_renewal()`.

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_is_renewal_order', 'customize_renewal_check', 10, 2 );

function customize_renewal_check( $is_renewal_order, $order ) {
    // Also consider orders with custom renewal meta
    if ( $order->get_meta( '_custom_renewal_type' ) ) {
        return true;
    }

    // Check for specific order notes indicating renewal
    $notes = wc_get_order_notes( array(
        'order_id' => $order->get_id(),
        'limit' => 10
    ) );

    foreach ( $notes as $note ) {
        if ( false !== strpos( $note->content, 'renewal' ) ) {
            return true;
        }
    }

    return $is_renewal_order;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_is_early_renewal_order`
- `wcs_cart_contains_renewal`

**Notes:**
- Fundamental check used throughout the plugin
- Default checks for renewal relationship in WCS_Related_Order_Store
- Used to trigger renewal-specific processing

---

### `woocommerce_subscriptions_renewal_order_count`

**Type:** Filter (Deprecated)
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:351`

Filters the count of renewal orders for a parent order.

**Parameters:**
- `$renewal_order_count` (int) - The number of renewal orders
- `$order_id` (int) - The parent order ID

**Status:** Deprecated since 2.0 - Use `WC_Subscription::get_related_orders()` instead

---

### `woocommerce_subscriptions_parent_order`

**Type:** Filter (Deprecated)
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:321`

Filters the parent order for a renewal order.

**Parameters:**
- `$parent_order` (WC_Order|null) - The parent order
- `$renewal_order` (WC_Order) - The renewal order

**Status:** Deprecated since 2.0 - Use `wcs_get_subscriptions_for_renewal_order()` instead

---

### `woocommerce_subscriptions_renewal_orders`

**Type:** Filter (Deprecated)
**Location:** `includes/core/class-wc-subscriptions-renewal-order.php:529`

Filters the renewal orders for a parent order.

**Parameters:**
- `$renewal_orders` (array) - Array of renewal orders (IDs or objects)
- `$order_id` (int) - The parent order ID

**Status:** Deprecated since 2.0 - Use `WC_Subscription::get_related_orders()` instead

---

## Best Practices

### 1. Order of Operations

Understanding when hooks fire in relation to each other:

```php
// Renewal Order Creation Flow
1. wcs_renewal_order_created
2. woocommerce_renewal_order_payment_complete (when paid)
3. woocommerce_subscription_renewal_payment_complete
4. subscriptions_activated_for_order

// Renewal Cart Setup Flow
1. wcs_before_renewal_setup_cart_subscriptions
2. wcs_before_renewal_setup_cart_subscription
3. wcs_after_renewal_setup_cart_subscription
4. wcs_after_renewal_setup_cart_subscriptions
5. woocommerce_setup_cart_for_subscription_renewal
```

### 2. Performance Considerations

```php
// Good - Use direct order checks
add_action( 'woocommerce_renewal_order_payment_complete', 'handle_renewal' );
function handle_renewal( $order_id ) {
    // Order ID is passed directly
    $order = wc_get_order( $order_id );
}

// Avoid - Don't query unnecessarily
add_action( 'woocommerce_renewal_order_payment_complete', 'bad_example' );
function bad_example( $order_id ) {
    // Don't fetch all orders to find one
    $all_orders = wc_get_orders( array( 'limit' => -1 ) );
    foreach ( $all_orders as $order ) {
        if ( $order->get_id() == $order_id ) {
            // Process
        }
    }
}
```

### 3. Error Handling

```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'safe_renewal_handler', 10, 2 );

function safe_renewal_handler( $subscription, $order ) {
    try {
        // Your renewal logic
        update_user_meta( $subscription->get_user_id(), '_last_renewal', time() );

    } catch ( Exception $e ) {
        // Log error
        error_log( sprintf(
            'Renewal handler error for subscription #%s: %s',
            $subscription->get_id(),
            $e->getMessage()
        ) );

        // Don't let exception break renewal process
        return;
    }
}
```

### 4. Testing Renewal Hooks

```php
// Create test renewal order
function test_renewal_hooks() {
    $subscription = wcs_get_subscription( 123 );

    if ( ! $subscription ) {
        return;
    }

    // Create renewal order
    $renewal_order = wcs_create_renewal_order( $subscription );

    if ( is_wp_error( $renewal_order ) ) {
        error_log( 'Renewal creation failed: ' . $renewal_order->get_error_message() );
        return;
    }

    // Complete payment (triggers hooks)
    $renewal_order->payment_complete();

    // Verify hooks fired
    $meta = $renewal_order->get_meta( '_your_custom_meta' );
    if ( ! $meta ) {
        error_log( 'Hook did not fire or meta not set' );
    }
}
```

---

## Common Use Cases

### 1. Sync Renewal with External Service

```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'sync_renewal_to_api', 10, 2 );

function sync_renewal_to_api( $subscription, $order ) {
    $api_endpoint = 'https://api.example.com/renewals';

    $data = array(
        'subscription_id' => $subscription->get_id(),
        'order_id' => $order->get_id(),
        'customer_email' => $subscription->get_billing_email(),
        'amount' => $order->get_total(),
        'next_payment' => $subscription->get_date( 'next_payment' ),
    );

    $response = wp_remote_post( $api_endpoint, array(
        'body' => json_encode( $data ),
        'headers' => array( 'Content-Type' => 'application/json' ),
    ) );

    if ( is_wp_error( $response ) ) {
        error_log( 'API sync failed: ' . $response->get_error_message() );
    }
}
```

### 2. Apply Loyalty Discounts to Renewals

```php
add_action( 'wcs_after_renewal_setup_cart_subscription', 'apply_loyalty_discount', 10, 2 );

function apply_loyalty_discount( $subscription, $order ) {
    // Count successful renewals
    $renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
    $successful_renewals = 0;

    foreach ( $renewal_orders as $renewal ) {
        if ( $renewal->is_paid() ) {
            $successful_renewals++;
        }
    }

    // Apply discount based on loyalty tier
    if ( $successful_renewals >= 12 ) {
        WC()->cart->apply_coupon( 'LOYAL20' ); // 20% off
    } elseif ( $successful_renewals >= 6 ) {
        WC()->cart->apply_coupon( 'LOYAL10' ); // 10% off
    }
}
```

### 3. Send Custom Renewal Notifications

```php
add_action( 'woocommerce_renewal_order_payment_complete', 'send_custom_renewal_email' );

function send_custom_renewal_email( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        $user = $subscription->get_user();

        $message = sprintf(
            'Hi %s, your subscription #%s has been renewed successfully! Next payment: %s',
            $user->display_name,
            $subscription->get_order_number(),
            $subscription->get_date( 'next_payment' )
        );

        wp_mail(
            $subscription->get_billing_email(),
            'Subscription Renewed Successfully',
            $message
        );
    }
}
```

### 4. Track Renewal Analytics

```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'track_renewal_analytics', 10, 2 );

function track_renewal_analytics( $subscription, $order ) {
    global $wpdb;

    $wpdb->insert(
        $wpdb->prefix . 'subscription_renewals',
        array(
            'subscription_id' => $subscription->get_id(),
            'order_id' => $order->get_id(),
            'amount' => $order->get_total(),
            'customer_id' => $subscription->get_user_id(),
            'payment_method' => $order->get_payment_method(),
            'renewal_date' => current_time( 'mysql' ),
        ),
        array( '%d', '%d', '%f', '%d', '%s', '%s' )
    );
}
```

---

## Troubleshooting

### Hook Not Firing

```php
// Add debug logging
add_action( 'woocommerce_renewal_order_payment_complete', 'debug_renewal_hook', 1 );

function debug_renewal_hook( $order_id ) {
    error_log( 'Renewal payment complete hook fired for order: ' . $order_id );
    error_log( 'Call stack: ' . wp_debug_backtrace_summary() );
}
```

### Check Hook Priority

```php
// List all callbacks for a hook
global $wp_filter;
if ( isset( $wp_filter['woocommerce_renewal_order_payment_complete'] ) ) {
    print_r( $wp_filter['woocommerce_renewal_order_payment_complete']->callbacks );
}
```

### Verify Renewal Order Type

```php
add_action( 'woocommerce_payment_complete', 'verify_renewal', 5 );

function verify_renewal( $order_id ) {
    $is_renewal = wcs_order_contains_renewal( $order_id );
    error_log( "Order {$order_id} is renewal: " . ( $is_renewal ? 'YES' : 'NO' ) );

    if ( $is_renewal ) {
        $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );
        error_log( 'Subscriptions: ' . count( $subscriptions ) );
    }
}
```

---

## Summary

This documentation covers all major renewal hooks in WooCommerce Subscriptions:

- **Order Creation**: 5 hooks for creating and tracking renewal orders
- **Order Processing**: 8 hooks for handling payment success/failure
- **Cart Setup**: 11 hooks for managing renewal cart behavior
- **Manual Renewals**: Settings and helper functions
- **Early Renewals**: 10 hooks for early renewal functionality

Always refer to the specific hook location in the codebase for the most up-to-date implementation details.
