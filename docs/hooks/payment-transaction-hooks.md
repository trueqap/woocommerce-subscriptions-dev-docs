# WooCommerce Subscriptions - Payment & Transaction Hooks

Complete documentation for all payment and transaction-related hooks in WooCommerce Subscriptions.

## Table of Contents

1. [Payment Complete Hooks](#payment-complete-hooks)
2. [Payment Failed Hooks](#payment-failed-hooks)
3. [Payment Processing Hooks](#payment-processing-hooks)
4. [Payment Method Hooks](#payment-method-hooks)
5. [Payment Retry System Hooks](#payment-retry-system-hooks)
6. [Payment Gateway Hooks](#payment-gateway-hooks)

---

## Payment Complete Hooks

### woocommerce_subscription_payment_complete

**Type:** Action

**Description:** Fires when a subscription payment is marked as complete. This is the primary hook for tracking successful subscription payments.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object that received payment

**Fires When:** Called in the `WC_Subscription::payment_complete()` method when a payment is successfully processed and the subscription is activated.

**Source:** `includes/core/class-wc-subscription.php:2049`

**Code Example:**
```php
/**
 * Track successful subscription payments
 *
 * @param WC_Subscription $subscription The subscription that received payment
 */
add_action( 'woocommerce_subscription_payment_complete', function( $subscription ) {
    $subscription_id = $subscription->get_id();
    $customer_id = $subscription->get_customer_id();
    $total = $subscription->get_total();

    // Log the successful payment
    error_log( sprintf(
        'Payment complete for subscription #%d (Customer: %d, Amount: %s)',
        $subscription_id,
        $customer_id,
        $total
    ) );

    // Update custom meta or trigger third-party integrations
    update_post_meta( $subscription_id, '_last_successful_payment', current_time( 'mysql' ) );

    // Award loyalty points
    if ( function_exists( 'award_loyalty_points' ) ) {
        award_loyalty_points( $customer_id, $total );
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_payment_complete`
- `woocommerce_renewal_order_payment_complete`

**Usage Notes:**
- This hook fires for both initial and renewal payments
- The subscription status will be set to 'active' before this hook fires
- Use this for tracking, analytics, or triggering third-party integrations
- This hook fires AFTER the subscription status has been updated

---

### woocommerce_subscription_renewal_payment_complete

**Type:** Action

**Description:** Fires when a renewal order payment is successfully completed. This is more specific than `woocommerce_subscription_payment_complete` and only fires for renewal payments.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$last_order` (WC_Order) - The renewal order that was successfully paid

**Fires When:** Called in `WC_Subscription::payment_complete()` when the related order is a renewal order.

**Source:** `includes/core/class-wc-subscription.php:2054`

**Code Example:**
```php
/**
 * Handle successful renewal payment completion
 *
 * @param WC_Subscription $subscription The subscription object
 * @param WC_Order        $last_order   The renewal order that was paid
 */
add_action( 'woocommerce_subscription_renewal_payment_complete', function( $subscription, $last_order ) {
    $order_id = $last_order->get_id();
    $subscription_id = $subscription->get_id();

    // Remove failed renewal marker if it exists
    delete_post_meta( $order_id, '_renewal_payment_failed' );

    // Send custom notification
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription Renewed Successfully',
        sprintf(
            'Your subscription #%d has been renewed. Order #%d',
            $subscription_id,
            $order_id
        )
    );

    // Update subscription analytics
    $renewal_count = (int) get_post_meta( $subscription_id, '_successful_renewal_count', true );
    update_post_meta( $subscription_id, '_successful_renewal_count', $renewal_count + 1 );

    // Trigger webhook
    do_action( 'custom_renewal_webhook', $subscription, $last_order );
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_complete`
- `woocommerce_renewal_order_payment_complete`
- `woocommerce_subscription_renewal_payment_failed`

**Usage Notes:**
- Only fires for renewal payments, not initial payments
- The renewal order will have a 'processing' or 'completed' status
- Fires after the subscription is activated
- Best used for renewal-specific logic like counting successful renewals

---

### woocommerce_renewal_order_payment_complete

**Type:** Action

**Description:** Fires when payment is complete on a renewal order. This is triggered at the order level, before subscription status is updated.

**Parameters:**
- `$order_id` (int) - The renewal order ID

**Fires When:** Called in `WC_Subscriptions_Renewal_Order::trigger_renewal_payment_complete()` when a renewal order payment is marked complete.

**Source:** `includes/core/class-wc-subscriptions-renewal-order.php:46`

**Code Example:**
```php
/**
 * Process renewal order payment completion
 *
 * @param int $order_id The renewal order ID that received payment
 */
add_action( 'woocommerce_renewal_order_payment_complete', function( $order_id ) {
    $order = wc_get_order( $order_id );

    if ( ! $order ) {
        return;
    }

    // Get related subscriptions
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );

    foreach ( $subscriptions as $subscription ) {
        // Add custom order note
        $subscription->add_order_note(
            sprintf( 'Renewal order #%d payment completed via gateway: %s',
                $order_id,
                $order->get_payment_method_title()
            )
        );

        // Track payment method success rate
        $gateway_id = $order->get_payment_method();
        $success_count = (int) get_option( "gateway_{$gateway_id}_success_count", 0 );
        update_option( "gateway_{$gateway_id}_success_count", $success_count + 1 );
    }

    // Custom fulfillment process
    do_action( 'trigger_fulfillment_process', $order_id );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_payment_complete`

**Usage Notes:**
- Fires at the order level, not subscription level
- Use this when you need to act on the order before subscription updates
- One renewal order can be associated with multiple subscriptions

---

### subscriptions_activated_for_order

**Type:** Action

**Description:** Fires when one or more subscriptions are activated after a renewal order payment is completed.

**Parameters:**
- `$order_id` (int) - The renewal order ID that activated the subscriptions

**Fires When:** Called in `WC_Subscriptions_Renewal_Order::maybe_record_subscription_payment()` after subscriptions are activated.

**Source:** `includes/core/class-wc-subscriptions-renewal-order.php:133`

**Code Example:**
```php
/**
 * Handle subscriptions activation for an order
 *
 * @param int $order_id The order ID that activated subscriptions
 */
add_action( 'subscriptions_activated_for_order', function( $order_id ) {
    $order = wc_get_order( $order_id );
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );

    foreach ( $subscriptions as $subscription ) {
        // Send reactivation email
        $customer_id = $subscription->get_customer_id();
        $customer = get_userdata( $customer_id );

        if ( $customer ) {
            wp_mail(
                $customer->user_email,
                'Subscription Reactivated',
                sprintf(
                    'Your subscription #%d has been reactivated after payment.',
                    $subscription->get_id()
                )
            );
        }

        // Reset failure counters
        delete_post_meta( $subscription->get_id(), '_payment_failure_count' );
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_complete`
- `woocommerce_renewal_order_payment_complete`

**Usage Notes:**
- Can fire for multiple subscriptions at once
- Useful for bulk operations after payment success

---

## Payment Failed Hooks

### woocommerce_subscription_payment_failed

**Type:** Action

**Description:** Fires when a subscription payment fails. This is the primary hook for handling failed subscription payments.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$new_status` (string) - The new status being set for the subscription (typically 'on-hold' or 'cancelled')

**Fires When:** Called in `WC_Subscription::payment_failed_for_related_order()` when a payment fails.

**Source:** `includes/core/class-wc-subscription.php:2116`

**Code Example:**
```php
/**
 * Handle subscription payment failures
 *
 * @param WC_Subscription $subscription The subscription with failed payment
 * @param string          $new_status   The new status being set
 */
add_action( 'woocommerce_subscription_payment_failed', function( $subscription, $new_status ) {
    $subscription_id = $subscription->get_id();
    $customer_id = $subscription->get_customer_id();

    // Track failure count
    $failure_count = (int) get_post_meta( $subscription_id, '_payment_failure_count', true );
    update_post_meta( $subscription_id, '_payment_failure_count', $failure_count + 1 );

    // Log the failure
    error_log( sprintf(
        'Payment failed for subscription #%d (Customer: %d, New Status: %s, Failures: %d)',
        $subscription_id,
        $customer_id,
        $new_status,
        $failure_count + 1
    ) );

    // Send to CRM
    if ( function_exists( 'send_to_crm' ) ) {
        send_to_crm( array(
            'customer_id' => $customer_id,
            'subscription_id' => $subscription_id,
            'event' => 'payment_failed',
            'status' => $new_status,
            'failure_count' => $failure_count + 1
        ) );
    }

    // Notify admin if this is the 3rd failure
    if ( $failure_count + 1 >= 3 ) {
        wp_mail(
            get_option( 'admin_email' ),
            'Subscription Payment Failed Multiple Times',
            sprintf( 'Subscription #%d has failed %d times', $subscription_id, $failure_count + 1 )
        );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_failed`
- `woocommerce_subscription_max_failed_payments_exceeded`
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Usage Notes:**
- Fires for both initial and renewal payment failures
- The subscription status is updated before this hook fires
- Use this to track failures, send notifications, or trigger recovery flows
- Check the `$new_status` to determine if subscription was cancelled or put on-hold

---

### woocommerce_subscription_renewal_payment_failed

**Type:** Action

**Description:** Fires when a renewal payment specifically fails. More specific than the general payment failed hook.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$related_order` (WC_Order) - The renewal order that failed

**Fires When:** Called in `WC_Subscription::payment_failed_for_related_order()` when the related order is a renewal order.

**Source:** `includes/core/class-wc-subscription.php:2119`

**Code Example:**
```php
/**
 * Handle failed renewal payment
 *
 * @param WC_Subscription $subscription   The subscription object
 * @param WC_Order        $related_order  The failed renewal order
 */
add_action( 'woocommerce_subscription_renewal_payment_failed', function( $subscription, $related_order ) {
    $order_id = $related_order->get_id();
    $subscription_id = $subscription->get_id();
    $customer_email = $subscription->get_billing_email();

    // Mark the order as failed renewal
    $related_order->update_meta_data( '_is_failed_renewal', 'yes' );
    $related_order->save();

    // Get payment method that failed
    $payment_method = $subscription->get_payment_method_title();

    // Send detailed failure notification
    $email_content = sprintf(
        "Your renewal payment for subscription #%d has failed.\n\n" .
        "Order: #%d\n" .
        "Payment Method: %s\n" .
        "Amount: %s\n\n" .
        "Please update your payment method to continue your subscription.",
        $subscription_id,
        $order_id,
        $payment_method,
        wc_price( $related_order->get_total() )
    );

    wp_mail( $customer_email, 'Renewal Payment Failed', $email_content );

    // Create a recovery URL
    $change_payment_url = $subscription->get_change_payment_method_url();
    update_post_meta( $order_id, '_payment_recovery_url', $change_payment_url );

    // Trigger retry system (if not already triggered)
    if ( class_exists( 'WCS_Retry_Manager' ) && WCS_Retry_Manager::is_retry_enabled() ) {
        // Retry system will handle automatically
    } else {
        // Custom recovery logic
        do_action( 'custom_payment_recovery', $subscription, $related_order );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_failed`
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_subscriptions_paid_for_failed_renewal_order`

**Usage Notes:**
- Only fires for renewal payment failures
- The failed renewal order is available for inspection
- Payment retry system may trigger after this hook
- Use for renewal-specific recovery logic

---

### woocommerce_subscriptions_paid_for_failed_renewal_order

**Type:** Action

**Description:** Fires when a previously failed renewal order is successfully paid.

**Parameters:**
- `$order` (WC_Order) - The renewal order that was paid
- `$subscription` (WC_Subscription) - The subscription object

**Fires When:** Called in `WC_Subscriptions_Renewal_Order::maybe_record_subscription_payment()` when a failed renewal order is paid.

**Source:** `includes/core/class-wc-subscriptions-renewal-order.php:124`

**Code Example:**
```php
/**
 * Handle payment for previously failed renewal
 *
 * @param WC_Order        $order        The renewal order that was paid
 * @param WC_Subscription $subscription The subscription object
 */
add_action( 'woocommerce_subscriptions_paid_for_failed_renewal_order', function( $order, $subscription ) {
    $order_id = $order->get_id();
    $subscription_id = $subscription->get_id();

    // Clear failure flags
    delete_post_meta( $order_id, '_is_failed_renewal' );
    delete_post_meta( $subscription_id, '_payment_failure_count' );

    // Log the recovery
    $order->add_order_note(
        'Customer successfully paid for this previously failed renewal order.'
    );

    $subscription->add_order_note( sprintf(
        'Failed renewal order #%d was successfully paid by customer.',
        $order_id
    ) );

    // Send success notification
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription Payment Received',
        sprintf(
            'Thank you for your payment! Your subscription #%d has been reactivated.',
            $subscription_id
        )
    );

    // Track recovery metrics
    $recovery_count = (int) get_option( 'failed_renewal_recovery_count', 0 );
    update_option( 'failed_renewal_recovery_count', $recovery_count + 1 );

    // Notify admin of recovery
    wp_mail(
        get_option( 'admin_email' ),
        'Failed Renewal Recovered',
        sprintf(
            'Customer paid for failed renewal order #%d for subscription #%d',
            $order_id,
            $subscription_id
        )
    );
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_subscription_renewal_payment_failed`

**Usage Notes:**
- Useful for tracking payment recovery success rates
- Can be used to clean up failure markers and notifications
- The order was previously in 'failed' status

---

## Payment Processing Hooks

### woocommerce_scheduled_subscription_payment

**Type:** Action

**Description:** Main action that triggers scheduled subscription payment processing. This is the entry point for automatic renewal payments.

**Parameters:**
- `$subscription_id` (int|WC_Subscription) - The subscription ID or object to process payment for

**Fires When:** Triggered by Action Scheduler when a subscription renewal payment is due.

**Source:** `includes/gateways/class-wc-subscriptions-payment-gateways.php:23`

**Code Example:**
```php
/**
 * Hook into scheduled payment processing
 *
 * @param int|WC_Subscription $subscription_id Subscription ID or object
 */
add_action( 'woocommerce_scheduled_subscription_payment', function( $subscription_id ) {
    if ( ! is_object( $subscription_id ) ) {
        $subscription = wcs_get_subscription( $subscription_id );
    } else {
        $subscription = $subscription_id;
    }

    if ( ! $subscription ) {
        return;
    }

    // Log the payment attempt
    $subscription->add_order_note(
        sprintf( 'Automatic payment processing started at %s', current_time( 'mysql' ) )
    );

    // Pre-payment validation
    $payment_method = $subscription->get_payment_method();

    if ( empty( $payment_method ) ) {
        $subscription->add_order_note( 'Automatic payment cancelled: No payment method set.' );
        return;
    }

    // Track payment attempt
    $attempt_count = (int) get_post_meta( $subscription->get_id(), '_payment_attempts', true );
    update_post_meta( $subscription->get_id(), '_payment_attempts', $attempt_count + 1 );

    // Custom pre-payment checks
    $allow_payment = apply_filters( 'custom_allow_scheduled_payment', true, $subscription );

    if ( ! $allow_payment ) {
        $subscription->add_order_note( 'Automatic payment blocked by custom filter.' );
    }
}, 5, 1 ); // Priority 5 to run before the gateway-specific hook
```

**Related Hooks:**
- `woocommerce_scheduled_subscription_payment_{gateway_id}`
- `woocommerce_scheduled_subscription_payment_retry`

**Usage Notes:**
- This is the main entry point for all scheduled payments
- Fires before gateway-specific payment hooks
- Does not fire for manual subscriptions or gateway-scheduled payments
- The actual payment processing happens in gateway-specific hooks

---

### woocommerce_scheduled_subscription_payment_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook for processing scheduled subscription payments. The `{gateway_id}` is replaced with the actual payment gateway ID (e.g., `stripe`, `paypal`, `authorize_net`).

**Parameters:**
- `$amount` (float) - The payment amount
- `$renewal_order` (WC_Order) - The renewal order to process payment for

**Fires When:** Called by `WC_Subscriptions_Payment_Gateways::trigger_gateway_renewal_payment_hook()` when a renewal payment needs to be processed.

**Source:** `includes/gateways/class-wc-subscriptions-payment-gateways.php:120`

**Code Example:**
```php
/**
 * Process scheduled payment for Stripe gateway
 *
 * @param float    $amount        The payment amount
 * @param WC_Order $renewal_order The renewal order
 */
add_action( 'woocommerce_scheduled_subscription_payment_stripe', function( $amount, $renewal_order ) {
    $order_id = $renewal_order->get_id();

    // Get subscriptions for this renewal
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );

    if ( empty( $subscriptions ) ) {
        return;
    }

    $subscription = array_shift( $subscriptions );

    // Log payment attempt
    $renewal_order->add_order_note( sprintf(
        'Processing scheduled payment of %s via Stripe',
        wc_price( $amount )
    ) );

    // Get payment token
    $token_id = $subscription->get_meta( '_stripe_customer_id' );

    if ( empty( $token_id ) ) {
        $renewal_order->update_status( 'failed', 'No payment token found for Stripe.' );
        return;
    }

    // Custom pre-processing
    do_action( 'before_stripe_renewal_payment', $renewal_order, $subscription, $amount );

    // Note: Actual payment processing would be handled by the Stripe gateway
    // This is just for adding custom logic around the payment

    // Track payment metrics
    update_post_meta( $order_id, '_payment_attempt_time', current_time( 'timestamp' ) );
    update_post_meta( $order_id, '_payment_amount', $amount );
}, 10, 2 );

/**
 * Example for PayPal
 */
add_action( 'woocommerce_scheduled_subscription_payment_paypal', function( $amount, $renewal_order ) {
    // Custom PayPal renewal payment logic
    error_log( sprintf(
        'PayPal renewal payment of %s for order #%d',
        $amount,
        $renewal_order->get_id()
    ) );
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_scheduled_subscription_payment`
- `woocommerce_subscription_payment_complete`
- `woocommerce_subscription_payment_failed`

**Usage Notes:**
- This is where payment gateways actually process the payment
- Hook name is dynamic based on payment gateway ID
- Gateway must be installed and active for this to fire
- Use priority < 10 to run before gateway processing, > 10 to run after

---

### woocommerce_scheduled_subscription_payment_retry

**Type:** Action

**Description:** Fires when a scheduled payment retry is attempted after a previous failure.

**Parameters:**
- `$order_id` (int|WC_Order) - The renewal order ID or object being retried

**Fires When:** Called by the payment retry system when a scheduled retry attempt is due.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:72`

**Code Example:**
```php
/**
 * Handle scheduled payment retry
 *
 * @param int|WC_Order $order_id Renewal order being retried
 */
add_action( 'woocommerce_scheduled_subscription_payment_retry', function( $order_id ) {
    $order = is_object( $order_id ) ? $order_id : wc_get_order( $order_id );

    if ( ! $order ) {
        return;
    }

    // Get retry information
    if ( class_exists( 'WCS_Retry_Manager' ) ) {
        $last_retry = WCS_Retry_Manager::store()->get_last_retry_for_order( $order->get_id() );

        if ( $last_retry ) {
            $retry_count = WCS_Retry_Manager::store()->get_retry_count_for_order( $order->get_id() );

            // Log retry attempt
            $order->add_order_note( sprintf(
                'Payment retry attempt #%d scheduled at %s',
                $retry_count,
                current_time( 'mysql' )
            ) );

            // Get subscriptions
            $subscriptions = wcs_get_subscriptions_for_renewal_order( $order->get_id() );

            foreach ( $subscriptions as $subscription ) {
                $subscription->add_order_note( sprintf(
                    'Automatic payment retry #%d for order #%d',
                    $retry_count,
                    $order->get_id()
                ) );

                // Track retry metrics
                update_post_meta(
                    $subscription->get_id(),
                    '_last_retry_attempt',
                    current_time( 'mysql' )
                );
            }

            // Send admin notification for multiple retries
            if ( $retry_count >= 2 ) {
                wp_mail(
                    get_option( 'admin_email' ),
                    'Multiple Payment Retry Attempts',
                    sprintf(
                        'Retry attempt #%d for order #%d',
                        $retry_count,
                        $order->get_id()
                    )
                );
            }
        }
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscriptions_before_payment_retry`
- `woocommerce_subscriptions_after_payment_retry`
- `woocommerce_scheduled_subscription_payment`

**Usage Notes:**
- Only fires when retry system is enabled
- Fires before the actual payment retry processing
- Can fire multiple times for the same order
- Use to track retry attempts or modify retry behavior

---

### processed_subscription_payments_for_order

**Type:** Action

**Description:** Legacy hook that fires after subscription payments are processed for an order.

**Parameters:**
- `$order` (WC_Order) - The order object

**Fires When:** Called in legacy subscription processing code after payments are completed.

**Source:** `includes/core/class-wc-subscriptions-manager.php:299`

**Code Example:**
```php
/**
 * Handle processed subscription payments
 *
 * @param WC_Order $order The order with processed payments
 */
add_action( 'processed_subscription_payments_for_order', function( $order ) {
    $order_id = $order->get_id();

    // Legacy compatibility logging
    error_log( sprintf(
        'Subscription payments processed for order #%d',
        $order_id
    ) );

    // Update legacy metrics
    update_post_meta( $order_id, '_subscription_payments_processed', 'yes' );
    update_post_meta( $order_id, '_payments_processed_at', current_time( 'mysql' ) );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_complete`

**Usage Notes:**
- This is a legacy hook and may be deprecated
- Use `woocommerce_subscription_payment_complete` for new implementations

---

### processed_subscription_payment_failure_for_order

**Type:** Action

**Description:** Legacy hook that fires after subscription payment failure is processed for an order.

**Parameters:**
- `$order` (WC_Order) - The order object

**Fires When:** Called in legacy subscription processing code after payment failure.

**Source:** `includes/core/class-wc-subscriptions-manager.php:323`

**Code Example:**
```php
/**
 * Handle processed subscription payment failure
 *
 * @param WC_Order $order The order with payment failure
 */
add_action( 'processed_subscription_payment_failure_for_order', function( $order ) {
    $order_id = $order->get_id();

    // Legacy compatibility logging
    error_log( sprintf(
        'Subscription payment failure processed for order #%d',
        $order_id
    ) );

    // Update legacy metrics
    update_post_meta( $order_id, '_subscription_payment_failed', 'yes' );
    update_post_meta( $order_id, '_payment_failed_at', current_time( 'mysql' ) );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_failed`

**Usage Notes:**
- This is a legacy hook and may be deprecated
- Use `woocommerce_subscription_payment_failed` for new implementations

---

## Payment Method Hooks

### woocommerce_subscriptions_pre_update_payment_method

**Type:** Action

**Description:** Fires before a subscription's payment method is updated. Use this to perform checks or prepare for the payment method change.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being updated
- `$new_payment_method` (string) - The new payment method ID
- `$old_payment_method` (string) - The current/old payment method ID

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::update_payment_method()` before the payment method is changed.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:529`

**Code Example:**
```php
/**
 * Pre-process payment method update
 *
 * @param WC_Subscription $subscription         The subscription object
 * @param string          $new_payment_method   New payment method ID
 * @param string          $old_payment_method   Old payment method ID
 */
add_action( 'woocommerce_subscriptions_pre_update_payment_method', function( $subscription, $new_payment_method, $old_payment_method ) {
    $subscription_id = $subscription->get_id();

    // Log the change attempt
    error_log( sprintf(
        'Payment method change initiated for subscription #%d: %s -> %s',
        $subscription_id,
        $old_payment_method,
        $new_payment_method
    ) );

    // Validate the new payment method
    $available_gateways = WC()->payment_gateways->get_available_payment_gateways();

    if ( ! isset( $available_gateways[ $new_payment_method ] ) ) {
        $subscription->add_order_note( sprintf(
            'Payment method change blocked: %s is not available',
            $new_payment_method
        ) );
    }

    // Store old payment method for rollback if needed
    update_post_meta( $subscription_id, '_previous_payment_method', $old_payment_method );
    update_post_meta( $subscription_id, '_payment_method_change_date', current_time( 'mysql' ) );

    // Custom validation
    if ( $new_payment_method === 'bacs' && $subscription->get_total() > 1000 ) {
        // Add note for manual review of high-value bank transfer subscriptions
        $subscription->add_order_note(
            'High-value subscription changing to bank transfer - requires review'
        );
    }
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_to_{gateway_id}`
- `woocommerce_subscription_payment_method_updated_from_{gateway_id}`

**Usage Notes:**
- Fires before any changes are made
- Use for validation or logging
- Cannot prevent the update (use filters on the change process instead)
- Old gateway's cancellation hook will fire after this

---

### woocommerce_subscription_payment_method_updated

**Type:** Action

**Description:** Fires after a subscription's payment method has been successfully updated. This is the main hook for tracking payment method changes.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$new_payment_method` (string) - The new payment method ID
- `$old_payment_method` (string) - The old payment method ID

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::update_payment_method()` after the payment method is successfully changed.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:566`

**Code Example:**
```php
/**
 * Handle payment method update completion
 *
 * @param WC_Subscription $subscription         The subscription object
 * @param string          $new_payment_method   New payment method ID
 * @param string          $old_payment_method   Old payment method ID
 */
add_action( 'woocommerce_subscription_payment_method_updated', function( $subscription, $new_payment_method, $old_payment_method ) {
    $subscription_id = $subscription->get_id();
    $customer_id = $subscription->get_customer_id();

    // Track payment method changes
    $change_history = get_post_meta( $subscription_id, '_payment_method_history', true );
    if ( ! is_array( $change_history ) ) {
        $change_history = array();
    }

    $change_history[] = array(
        'date' => current_time( 'mysql' ),
        'from' => $old_payment_method,
        'to' => $new_payment_method,
        'customer_id' => $customer_id
    );

    update_post_meta( $subscription_id, '_payment_method_history', $change_history );

    // Get gateway titles for notification
    $available_gateways = WC()->payment_gateways->get_available_payment_gateways();
    $old_title = isset( $available_gateways[ $old_payment_method ] )
        ? $available_gateways[ $old_payment_method ]->get_title()
        : $old_payment_method;
    $new_title = isset( $available_gateways[ $new_payment_method ] )
        ? $available_gateways[ $new_payment_method ]->get_title()
        : $new_payment_method;

    // Send confirmation email
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Payment Method Updated',
        sprintf(
            "Your payment method for subscription #%d has been updated.\n\n" .
            "From: %s\n" .
            "To: %s\n\n" .
            "Next payment date: %s",
            $subscription_id,
            $old_title,
            $new_title,
            $subscription->get_date( 'next_payment' )
        )
    );

    // Sync to CRM
    if ( function_exists( 'sync_to_crm' ) ) {
        sync_to_crm( array(
            'customer_id' => $customer_id,
            'subscription_id' => $subscription_id,
            'event' => 'payment_method_updated',
            'old_method' => $old_payment_method,
            'new_method' => $new_payment_method
        ) );
    }

    // Clear previous failure markers if changing after failures
    delete_post_meta( $subscription_id, '_payment_failure_count' );
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_pre_update_payment_method`
- `woocommerce_subscription_payment_method_updated_to_{gateway_id}`
- `woocommerce_subscription_payment_method_updated_from_{gateway_id}`

**Usage Notes:**
- Fires after the update is complete and saved
- Use for tracking, notifications, or syncing to external systems
- Both old and new payment methods are provided
- The subscription object has the new payment method set

---

### woocommerce_subscription_payment_method_updated_to_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription's payment method is updated TO a specific gateway. The `{gateway_id}` is replaced with the actual gateway ID.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$old_payment_method` (string) - The old payment method ID

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::update_payment_method()` after payment method is updated to the specified gateway.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:567`

**Code Example:**
```php
/**
 * Handle subscription updated to Stripe
 *
 * @param WC_Subscription $subscription       The subscription object
 * @param string          $old_payment_method Old payment method ID
 */
add_action( 'woocommerce_subscription_payment_method_updated_to_stripe', function( $subscription, $old_payment_method ) {
    $subscription_id = $subscription->get_id();

    // Stripe-specific setup
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    $stripe_source_id = $subscription->get_meta( '_stripe_source_id' );

    // Verify Stripe tokens are set
    if ( empty( $stripe_customer_id ) || empty( $stripe_source_id ) ) {
        $subscription->add_order_note(
            'Warning: Stripe tokens may be missing after payment method update'
        );
    } else {
        $subscription->add_order_note( sprintf(
            'Stripe payment setup complete. Customer: %s, Source: %s',
            substr( $stripe_customer_id, 0, 10 ) . '...',
            substr( $stripe_source_id, 0, 10 ) . '...'
        ) );
    }

    // Log gateway switch
    error_log( sprintf(
        'Subscription #%d switched to Stripe from %s',
        $subscription_id,
        $old_payment_method
    ) );
}, 10, 2 );

/**
 * Handle subscription updated to PayPal
 */
add_action( 'woocommerce_subscription_payment_method_updated_to_paypal', function( $subscription, $old_payment_method ) {
    // PayPal-specific processing
    $subscription->add_order_note( 'Subscription payment method changed to PayPal' );
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_from_{gateway_id}`

**Usage Notes:**
- Use for gateway-specific setup after payment method change
- Hook name is dynamic based on the NEW gateway ID
- Fires after the main update hook

---

### woocommerce_subscription_payment_method_updated_from_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription's payment method is updated FROM a specific gateway. The `{gateway_id}` is replaced with the actual gateway ID.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$new_payment_method` (string) - The new payment method ID

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::update_payment_method()` when payment method is changed from the specified gateway.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:570`

**Code Example:**
```php
/**
 * Handle subscription updated from Stripe
 *
 * @param WC_Subscription $subscription       The subscription object
 * @param string          $new_payment_method New payment method ID
 */
add_action( 'woocommerce_subscription_payment_method_updated_from_stripe', function( $subscription, $new_payment_method ) {
    $subscription_id = $subscription->get_id();

    // Stripe cleanup - preserve data but mark as inactive
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );

    if ( $stripe_customer_id ) {
        // Store for potential rollback
        update_post_meta(
            $subscription_id,
            '_previous_stripe_customer_id',
            $stripe_customer_id
        );

        $subscription->add_order_note( sprintf(
            'Switched from Stripe to %s. Previous Stripe customer ID preserved.',
            $new_payment_method
        ) );

        // Don't delete Stripe meta in case of rollback
        // Just log the change
        error_log( sprintf(
            'Subscription #%d left Stripe, switched to %s',
            $subscription_id,
            $new_payment_method
        ) );
    }
}, 10, 2 );

/**
 * Handle subscription updated from PayPal
 */
add_action( 'woocommerce_subscription_payment_method_updated_from_paypal', function( $subscription, $new_payment_method ) {
    // PayPal-specific cleanup
    $billing_agreement_id = $subscription->get_meta( '_paypal_billing_agreement_id' );

    if ( $billing_agreement_id ) {
        // Store for records
        update_post_meta(
            $subscription->get_id(),
            '_previous_paypal_agreement',
            $billing_agreement_id
        );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_to_{gateway_id}`

**Usage Notes:**
- Use for gateway-specific cleanup when leaving that gateway
- Hook name is dynamic based on the OLD gateway ID
- Fires after the main update hook
- Useful for preserving gateway-specific data or cleaning up external resources

---

### woocommerce_subscription_failing_payment_method_updated

**Type:** Action

**Description:** Fires when a payment method is updated for a subscription with a failed renewal order.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$renewal_order` (WC_Order) - The failed renewal order

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::change_failing_payment_method()` after payment method is updated for a failed renewal.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:693`

**Code Example:**
```php
/**
 * Handle payment method update for failing subscription
 *
 * @param WC_Subscription $subscription   The subscription object
 * @param WC_Order        $renewal_order  The failed renewal order
 */
add_action( 'woocommerce_subscription_failing_payment_method_updated', function( $subscription, $renewal_order ) {
    $subscription_id = $subscription->get_id();
    $order_id = $renewal_order->get_id();

    // Clear failure markers
    delete_post_meta( $subscription_id, '_payment_failure_count' );
    delete_post_meta( $order_id, '_is_failed_renewal' );

    // Update renewal order with new payment method
    $new_payment_method = $subscription->get_payment_method();
    $renewal_order->set_payment_method( $new_payment_method );
    $renewal_order->set_payment_method_title( $subscription->get_payment_method_title() );
    $renewal_order->save();

    // Add notes
    $subscription->add_order_note( sprintf(
        'Payment method updated to recover failed renewal order #%d',
        $order_id
    ) );

    $renewal_order->add_order_note(
        'Payment method updated. Order is ready for payment retry.'
    );

    // Send notification to customer
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Payment Method Updated - Retry Scheduled',
        sprintf(
            "Your payment method has been updated for subscription #%d.\n\n" .
            "The failed payment for order #%d will be retried automatically.\n\n" .
            "Amount: %s\n" .
            "New Payment Method: %s",
            $subscription_id,
            $order_id,
            wc_price( $renewal_order->get_total() ),
            $subscription->get_payment_method_title()
        )
    );

    // Trigger immediate retry if retry system is available
    if ( class_exists( 'WCS_Retry_Manager' ) && WCS_Retry_Manager::is_retry_enabled() ) {
        // Schedule immediate retry
        $subscription->add_order_note( 'Payment retry scheduled after method update' );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_failing_payment_method_updated_{gateway_id}`
- `woocommerce_subscription_payment_method_updated`

**Usage Notes:**
- Specific to failed renewal recovery scenarios
- The renewal order is in 'failed' status
- Often followed by automatic payment retry
- Use to coordinate recovery workflows

---

### woocommerce_subscription_failing_payment_method_updated_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a payment method is updated to a specific gateway for a subscription with a failed renewal.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$renewal_order` (WC_Order) - The failed renewal order

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::change_failing_payment_method()` after payment method is updated to the specified gateway for a failed renewal.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:694`

**Code Example:**
```php
/**
 * Handle failing payment update to Stripe
 *
 * @param WC_Subscription $subscription   The subscription object
 * @param WC_Order        $renewal_order  The failed renewal order
 */
add_action( 'woocommerce_subscription_failing_payment_method_updated_stripe', function( $subscription, $renewal_order ) {
    // Stripe-specific recovery setup
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    $stripe_source_id = $subscription->get_meta( '_stripe_source_id' );

    if ( $stripe_customer_id && $stripe_source_id ) {
        // Validate Stripe tokens are active
        $subscription->add_order_note( 'Stripe tokens validated for payment recovery' );

        // Copy Stripe meta to renewal order
        $renewal_order->update_meta_data( '_stripe_customer_id', $stripe_customer_id );
        $renewal_order->update_meta_data( '_stripe_source_id', $stripe_source_id );
        $renewal_order->save();

        // Schedule immediate Stripe payment attempt
        error_log( sprintf(
            'Failed order #%d ready for Stripe retry on subscription #%d',
            $renewal_order->get_id(),
            $subscription->get_id()
        ) );
    } else {
        $subscription->add_order_note(
            'Warning: Stripe tokens incomplete for recovery attempt'
        );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_failing_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_to_{gateway_id}`

**Usage Notes:**
- Gateway-specific recovery logic
- Use to validate gateway tokens/credentials before retry
- Hook name is dynamic based on NEW gateway ID

---

### woocommerce_subscription_change_payment_method_via_pay_shortcode

**Type:** Action

**Description:** Fires when a payment method change is initiated via the pay shortcode (e.g., from the My Account page).

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being updated

**Fires When:** Called in `WC_Subscriptions_Change_Payment_Gateway::change_payment_method_via_pay_shortcode()` when processing payment method change.

**Source:** `includes/core/class-wc-subscriptions-change-payment-gateway.php:296`

**Code Example:**
```php
/**
 * Track payment method changes via shortcode
 *
 * @param WC_Subscription $subscription The subscription being updated
 */
add_action( 'woocommerce_subscription_change_payment_method_via_pay_shortcode', function( $subscription ) {
    $subscription_id = $subscription->get_id();
    $customer_id = $subscription->get_customer_id();

    // Log the change source
    update_post_meta( $subscription_id, '_payment_method_change_source', 'pay_shortcode' );
    update_post_meta( $subscription_id, '_payment_method_change_time', current_time( 'mysql' ) );

    // Track user-initiated changes
    $change_count = (int) get_user_meta( $customer_id, '_payment_method_changes', true );
    update_user_meta( $customer_id, '_payment_method_changes', $change_count + 1 );

    error_log( sprintf(
        'Customer %d changing payment method for subscription #%d via shortcode',
        $customer_id,
        $subscription_id
    ) );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscriptions_pre_update_payment_method`
- `woocommerce_subscription_payment_method_updated`

**Usage Notes:**
- Customer-initiated change from My Account area
- Fires before payment method validation and update
- Use to track change sources or implement custom validations

---

## Payment Retry System Hooks

### woocommerce_subscriptions_before_apply_retry_rule

**Type:** Action

**Description:** Fires before a payment retry rule is applied to a failed payment.

**Parameters:**
- `$retry_rule` (WCS_Retry_Rule) - The retry rule being applied
- `$last_order` (WC_Order) - The order that failed payment
- `$subscription` (WC_Subscription) - The subscription object

**Fires When:** Called in `WCS_Retry_Manager::maybe_apply_retry_rule()` before applying a retry rule.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:242`

**Code Example:**
```php
/**
 * Pre-process retry rule application
 *
 * @param WCS_Retry_Rule  $retry_rule   The retry rule
 * @param WC_Order        $last_order   Failed order
 * @param WC_Subscription $subscription Subscription object
 */
add_action( 'woocommerce_subscriptions_before_apply_retry_rule', function( $retry_rule, $last_order, $subscription ) {
    $retry_interval = $retry_rule->get_retry_interval();
    $subscription_id = $subscription->get_id();
    $order_id = $last_order->get_id();

    // Log retry rule application
    error_log( sprintf(
        'Applying retry rule to subscription #%d, order #%d. Retry in %d seconds.',
        $subscription_id,
        $order_id,
        $retry_interval
    ) );

    // Get raw rule data for analysis
    $rule_data = $retry_rule->get_raw_data();

    // Add detailed order note
    $subscription->add_order_note( sprintf(
        'Payment retry scheduled: Will retry in %s. Rule details: %s',
        human_time_diff( 0, $retry_interval ),
        json_encode( $rule_data )
    ) );

    // Track retry application
    $retry_count = (int) get_post_meta( $subscription_id, '_retry_rule_applications', true );
    update_post_meta( $subscription_id, '_retry_rule_applications', $retry_count + 1 );

    // Send admin notification for first retry
    if ( $retry_count === 0 ) {
        wp_mail(
            get_option( 'admin_email' ),
            'First Payment Retry Scheduled',
            sprintf(
                'Subscription #%d has failed payment. First retry scheduled in %s',
                $subscription_id,
                human_time_diff( 0, $retry_interval )
            )
        );
    }
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_after_apply_retry_rule`
- `woocommerce_subscription_renewal_payment_failed`

**Usage Notes:**
- Fires only when retry system is enabled
- Use to customize retry behavior or add logging
- Cannot prevent rule application (it's already been determined)
- Access to full retry rule data

---

### woocommerce_subscriptions_after_apply_retry_rule

**Type:** Action

**Description:** Fires after a payment retry rule has been applied to a failed payment.

**Parameters:**
- `$retry_rule` (WCS_Retry_Rule) - The retry rule that was applied
- `$last_order` (WC_Order) - The order that failed payment
- `$subscription` (WC_Subscription) - The subscription object

**Fires When:** Called in `WCS_Retry_Manager::maybe_apply_retry_rule()` after applying a retry rule.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:265`

**Code Example:**
```php
/**
 * Post-process retry rule application
 *
 * @param WCS_Retry_Rule  $retry_rule   The retry rule
 * @param WC_Order        $last_order   Failed order
 * @param WC_Subscription $subscription Subscription object
 */
add_action( 'woocommerce_subscriptions_after_apply_retry_rule', function( $retry_rule, $last_order, $subscription ) {
    $subscription_id = $subscription->get_id();
    $order_id = $last_order->get_id();
    $retry_interval = $retry_rule->get_retry_interval();

    // Calculate retry date
    $retry_date = gmdate( 'Y-m-d H:i:s', gmdate( 'U' ) + $retry_interval );

    // Store retry information
    update_post_meta( $subscription_id, '_next_retry_date', $retry_date );
    update_post_meta( $order_id, '_has_pending_retry', 'yes' );

    // Check if email should be sent
    if ( $retry_rule->has_email_template( 'customer' ) ) {
        $subscription->add_order_note( 'Retry notification email will be sent to customer' );
    }

    // Get subscription and order statuses set by rule
    $subscription_status = $retry_rule->get_status_to_apply( 'subscription' );
    $order_status = $retry_rule->get_status_to_apply( 'order' );

    // Verify statuses were applied correctly
    if ( ! empty( $subscription_status ) && ! $subscription->has_status( $subscription_status ) ) {
        error_log( sprintf(
            'Warning: Subscription #%d expected status %s but has %s',
            $subscription_id,
            $subscription_status,
            $subscription->get_status()
        ) );
    }

    // Custom notification
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Payment Failed - Retry Scheduled',
        sprintf(
            "Your payment for subscription #%d failed.\n\n" .
            "We will automatically retry the payment on %s.\n\n" .
            "No action is needed from you.",
            $subscription_id,
            date_i18n( get_option( 'date_format' ) . ' ' . get_option( 'time_format' ), strtotime( $retry_date ) )
        )
    );
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_before_apply_retry_rule`
- `woocommerce_scheduled_subscription_payment_retry`

**Usage Notes:**
- Rule has been applied and saved
- Statuses have been updated
- Payment retry date has been set on subscription
- Use for notifications or post-processing

---

### woocommerce_subscriptions_before_payment_retry

**Type:** Action

**Description:** Fires immediately before a payment retry attempt is processed.

**Parameters:**
- `$last_retry` (WCS_Retry) - The retry object being processed
- `$last_order` (WC_Order) - The renewal order being retried

**Fires When:** Called in `WCS_Retry_Manager::maybe_retry_payment()` before attempting payment retry.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:319`

**Code Example:**
```php
/**
 * Pre-process payment retry attempt
 *
 * @param WCS_Retry $last_retry The retry object
 * @param WC_Order  $last_order The renewal order
 */
add_action( 'woocommerce_subscriptions_before_payment_retry', function( $last_retry, $last_order ) {
    $retry_id = $last_retry->get_id();
    $order_id = $last_order->get_id();
    $retry_rule = $last_retry->get_rule();

    // Log retry attempt
    error_log( sprintf(
        'Starting payment retry #%d for order #%d',
        $retry_id,
        $order_id
    ) );

    // Get subscriptions for this order
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );

    foreach ( $subscriptions as $subscription ) {
        // Validate payment method is still valid
        $payment_method = $subscription->get_payment_method();
        $gateway = wc_get_payment_gateway_by_order( $subscription );

        if ( ! $gateway || ! $gateway->is_available() ) {
            $subscription->add_order_note( sprintf(
                'Payment retry attempted but gateway %s is not available',
                $payment_method
            ) );
            continue;
        }

        // Check if payment method has changed since failure
        $order_payment_method = $last_order->get_payment_method();
        if ( $order_payment_method !== $payment_method ) {
            $last_order->add_order_note( sprintf(
                'Payment method updated from %s to %s before retry',
                $order_payment_method,
                $payment_method
            ) );
        }

        // Track retry metrics
        $retry_attempts = (int) get_post_meta( $subscription->get_id(), '_total_retry_attempts', true );
        update_post_meta( $subscription->get_id(), '_total_retry_attempts', $retry_attempts + 1 );
        update_post_meta( $subscription->get_id(), '_last_retry_time', current_time( 'mysql' ) );
    }

    // Update retry status
    if ( method_exists( $last_retry, 'get_status' ) ) {
        error_log( sprintf( 'Retry status before processing: %s', $last_retry->get_status() ) );
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscriptions_after_payment_retry`
- `woocommerce_scheduled_subscription_payment_retry`

**Usage Notes:**
- Fires before payment gateway is called
- Retry status is 'pending' at this point
- Use to validate conditions or update payment data
- Subscriptions are set to 'on-hold' status

---

### woocommerce_subscriptions_after_payment_retry

**Type:** Action

**Description:** Fires after a payment retry attempt has been processed (whether successful or failed).

**Parameters:**
- `$last_retry` (WCS_Retry) - The retry object that was processed
- `$last_order` (WC_Order) - The renewal order that was retried

**Fires When:** Called in `WCS_Retry_Manager::maybe_retry_payment()` after payment retry processing is complete.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:398`

**Code Example:**
```php
/**
 * Post-process payment retry attempt
 *
 * @param WCS_Retry $last_retry The retry object
 * @param WC_Order  $last_order The renewal order
 */
add_action( 'woocommerce_subscriptions_after_payment_retry', function( $last_retry, $last_order ) {
    $retry_id = $last_retry->get_id();
    $order_id = $last_order->get_id();
    $retry_status = $last_retry->get_status();

    // Determine retry outcome
    $was_successful = ( $retry_status === 'complete' );
    $still_needs_payment = $last_order->needs_payment();

    // Log outcome
    error_log( sprintf(
        'Payment retry #%d completed for order #%d. Status: %s, Needs payment: %s',
        $retry_id,
        $order_id,
        $retry_status,
        $still_needs_payment ? 'yes' : 'no'
    ) );

    // Get subscriptions
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );

    foreach ( $subscriptions as $subscription ) {
        $subscription_id = $subscription->get_id();

        if ( $was_successful ) {
            // Successful retry
            $subscription->add_order_note( sprintf(
                'Payment retry successful for order #%d',
                $order_id
            ) );

            // Clear failure markers
            delete_post_meta( $subscription_id, '_payment_failure_count' );
            delete_post_meta( $subscription_id, '_retry_rule_applications' );

            // Track success
            $success_count = (int) get_option( 'retry_success_count', 0 );
            update_option( 'retry_success_count', $success_count + 1 );

            // Send success notification
            wp_mail(
                $subscription->get_billing_email(),
                'Payment Successful',
                sprintf(
                    'Your payment for subscription #%d has been processed successfully.',
                    $subscription_id
                )
            );

        } elseif ( $retry_status === 'failed' ) {
            // Failed retry
            $subscription->add_order_note( sprintf(
                'Payment retry failed for order #%d',
                $order_id
            ) );

            // Increment failure count
            $failure_count = (int) get_post_meta( $subscription_id, '_payment_failure_count', true );
            update_post_meta( $subscription_id, '_payment_failure_count', $failure_count + 1 );

            // Check if more retries are available
            $retry_count = WCS_Retry_Manager::store()->get_retry_count_for_order( $order_id );

            if ( WCS_Retry_Manager::rules()->has_rule( $retry_count, $order_id ) ) {
                $subscription->add_order_note( 'Additional payment retry will be scheduled' );
            } else {
                $subscription->add_order_note( 'No more automatic retries available' );

                // Notify admin
                wp_mail(
                    get_option( 'admin_email' ),
                    'Subscription Retry Exhausted',
                    sprintf(
                        'All payment retries failed for subscription #%d',
                        $subscription_id
                    )
                );
            }

        } elseif ( $retry_status === 'cancelled' ) {
            // Cancelled retry
            $subscription->add_order_note( 'Payment retry was cancelled' );
        }
    }

    // Update analytics
    $total_retries = (int) get_option( 'total_retry_attempts', 0 );
    update_option( 'total_retry_attempts', $total_retries + 1 );
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscriptions_before_payment_retry`
- `woocommerce_subscription_payment_complete`
- `woocommerce_subscription_payment_failed`

**Usage Notes:**
- Retry status can be 'complete', 'failed', or 'cancelled'
- Use to track outcomes and send notifications
- If retry failed, another retry rule may be applied
- Check `$last_order->needs_payment()` for actual payment status

---

### woocommerce_subscriptions_retry_status_updated

**Type:** Action

**Description:** Fires when a retry object's status is updated.

**Parameters:**
- `$retry` (WCS_Retry) - The retry object
- `$new_status` (string) - The new retry status
- `$old_status` (string) - The previous retry status

**Fires When:** Called in `WCS_Retry::update_status()` when the retry status changes.

**Source:** `includes/payment-retry/class-wcs-retry.php:90`

**Code Example:**
```php
/**
 * Track retry status changes
 *
 * @param WCS_Retry $retry      The retry object
 * @param string    $new_status New status
 * @param string    $old_status Old status
 */
add_action( 'woocommerce_subscriptions_retry_status_updated', function( $retry, $new_status, $old_status ) {
    $retry_id = $retry->get_id();
    $order_id = $retry->get_order_id();

    // Log status change
    error_log( sprintf(
        'Retry #%d status changed: %s -> %s (Order: #%d)',
        $retry_id,
        $old_status,
        $new_status,
        $order_id
    ) );

    // Get retry details
    $retry_date = $retry->get_date();
    $retry_rule = $retry->get_rule();

    // Track status transitions
    $transitions = get_option( 'retry_status_transitions', array() );
    $transitions[] = array(
        'retry_id' => $retry_id,
        'order_id' => $order_id,
        'from' => $old_status,
        'to' => $new_status,
        'date' => current_time( 'mysql' )
    );
    update_option( 'retry_status_transitions', $transitions );

    // Handle specific status changes
    switch ( $new_status ) {
        case 'pending':
            // Retry scheduled
            $order = wc_get_order( $order_id );
            if ( $order ) {
                $order->add_order_note( sprintf(
                    'Payment retry scheduled for %s',
                    $retry_date
                ) );
            }
            break;

        case 'processing':
            // Retry in progress
            error_log( sprintf( 'Retry #%d now processing', $retry_id ) );
            break;

        case 'complete':
            // Retry succeeded
            $order = wc_get_order( $order_id );
            if ( $order ) {
                $order->add_order_note( 'Payment retry completed successfully' );
            }
            break;

        case 'failed':
            // Retry failed
            $order = wc_get_order( $order_id );
            if ( $order ) {
                $order->add_order_note( 'Payment retry failed' );
            }
            break;

        case 'cancelled':
            // Retry cancelled
            $order = wc_get_order( $order_id );
            if ( $order ) {
                $order->add_order_note( 'Payment retry cancelled' );
            }
            break;
    }
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_retry_date_updated`

**Usage Notes:**
- Status can be: 'pending', 'processing', 'complete', 'failed', or 'cancelled'
- Use for detailed retry tracking and monitoring
- Fires whenever retry status changes programmatically

---

### woocommerce_subscriptions_retry_date_updated

**Type:** Action

**Description:** Fires when a retry object's scheduled date is updated.

**Parameters:**
- `$retry` (WCS_Retry) - The retry object
- `$new_date` (string) - The new retry date (MySQL format)
- `$old_date` (string) - The previous retry date (MySQL format)

**Fires When:** Called in `WCS_Retry::update_date_gmt()` when the retry date changes.

**Source:** `includes/payment-retry/class-wcs-retry.php:129`

**Code Example:**
```php
/**
 * Track retry date changes
 *
 * @param WCS_Retry $retry    The retry object
 * @param string    $new_date New retry date
 * @param string    $old_date Old retry date
 */
add_action( 'woocommerce_subscriptions_retry_date_updated', function( $retry, $new_date, $old_date ) {
    $retry_id = $retry->get_id();
    $order_id = $retry->get_order_id();

    // Log date change
    error_log( sprintf(
        'Retry #%d date changed: %s -> %s (Order: #%d)',
        $retry_id,
        $old_date,
        $new_date,
        $order_id
    ) );

    // Add note to order
    $order = wc_get_order( $order_id );
    if ( $order ) {
        $order->add_order_note( sprintf(
            'Payment retry rescheduled from %s to %s',
            date_i18n( get_option( 'date_format' ) . ' ' . get_option( 'time_format' ), strtotime( $old_date ) ),
            date_i18n( get_option( 'date_format' ) . ' ' . get_option( 'time_format' ), strtotime( $new_date ) )
        ) );
    }

    // Update subscriptions
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order_id );
    foreach ( $subscriptions as $subscription ) {
        $subscription->add_order_note( sprintf(
            'Payment retry date updated to %s',
            date_i18n( get_option( 'date_format' ) . ' ' . get_option( 'time_format' ), strtotime( $new_date ) )
        ) );
    }
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_retry_status_updated`

**Usage Notes:**
- Dates are in MySQL/GMT format
- Use for tracking retry schedule changes
- Useful for notification systems

---

## Payment Gateway Hooks

### woocommerce_subscription_activated_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription using that gateway is activated. The `{gateway_id}` is replaced with the actual gateway ID.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being activated

**Fires When:** Called in `WC_Subscriptions_Core_Payment_Gateways::trigger_gateway_status_updated_hook()` when a subscription is activated.

**Source:** `includes/core/gateways/class-wc-subscriptions-core-payment-gateways.php:217`

**Code Example:**
```php
/**
 * Handle Stripe subscription activation
 *
 * @param WC_Subscription $subscription The subscription being activated
 */
add_action( 'woocommerce_subscription_activated_stripe', function( $subscription ) {
    $subscription_id = $subscription->get_id();

    // Validate Stripe payment method is set up
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    $stripe_source_id = $subscription->get_meta( '_stripe_source_id' );

    if ( empty( $stripe_customer_id ) || empty( $stripe_source_id ) ) {
        $subscription->add_order_note(
            'Warning: Subscription activated but Stripe payment method may not be properly configured'
        );

        // Send admin alert
        wp_mail(
            get_option( 'admin_email' ),
            'Stripe Subscription Activated Without Valid Payment Method',
            sprintf( 'Subscription #%d activated but may be missing Stripe tokens', $subscription_id )
        );
    } else {
        $subscription->add_order_note( 'Stripe subscription activated successfully' );

        // Sync with Stripe (if using custom integration)
        // stripe_sync_subscription( $subscription_id, $stripe_customer_id );
    }

    // Log activation
    error_log( sprintf(
        'Stripe subscription #%d activated',
        $subscription_id
    ) );
}, 10, 1 );

/**
 * Handle PayPal subscription activation
 */
add_action( 'woocommerce_subscription_activated_paypal', function( $subscription ) {
    // PayPal-specific activation logic
    $billing_agreement_id = $subscription->get_meta( '_paypal_billing_agreement_id' );

    if ( $billing_agreement_id ) {
        $subscription->add_order_note( sprintf(
            'PayPal subscription activated. Agreement ID: %s',
            $billing_agreement_id
        ) );
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_payment_complete`

**Usage Notes:**
- Only fires for non-manual subscriptions
- Use for gateway-specific activation logic
- Hook name is dynamic based on gateway ID
- Fires when subscription status changes to 'active'

---

### woocommerce_subscription_on-hold_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription using that gateway is put on hold.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being put on hold

**Fires When:** Called in `WC_Subscriptions_Core_Payment_Gateways::trigger_gateway_status_updated_hook()` when a subscription is put on hold.

**Source:** `includes/core/gateways/class-wc-subscriptions-core-payment-gateways.php:217`

**Code Example:**
```php
/**
 * Handle Stripe subscription on-hold
 *
 * @param WC_Subscription $subscription The subscription on hold
 */
add_action( 'woocommerce_subscription_on-hold_stripe', function( $subscription ) {
    $subscription_id = $subscription->get_id();
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );

    // Log the hold
    error_log( sprintf(
        'Stripe subscription #%d put on hold',
        $subscription_id
    ) );

    // Optionally pause Stripe subscription (if using Stripe Billing)
    // This is useful if you're using Stripe's subscription management
    if ( $stripe_customer_id && function_exists( 'stripe_pause_subscription' ) ) {
        try {
            // stripe_pause_subscription( $stripe_customer_id );
            $subscription->add_order_note( 'Stripe subscription paused' );
        } catch ( Exception $e ) {
            $subscription->add_order_note( sprintf(
                'Failed to pause Stripe subscription: %s',
                $e->getMessage()
            ) );
        }
    }

    // Send notification
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription On Hold',
        sprintf(
            'Your subscription #%d has been temporarily placed on hold. ' .
            'Automatic payments are paused until the subscription is reactivated.',
            $subscription_id
        )
    );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_payment_failed`

**Usage Notes:**
- Fires when payment fails or subscription is manually put on hold
- Use to pause gateway-level subscriptions
- Gateway can implement custom hold logic

---

### woocommerce_subscription_cancelled_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription using that gateway is cancelled.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription being cancelled

**Fires When:** Called in `WC_Subscriptions_Core_Payment_Gateways::trigger_gateway_status_updated_hook()` when a subscription is cancelled.

**Source:** `includes/core/gateways/class-wc-subscriptions-core-payment-gateways.php:217`

**Code Example:**
```php
/**
 * Handle Stripe subscription cancellation
 *
 * @param WC_Subscription $subscription The subscription being cancelled
 */
add_action( 'woocommerce_subscription_cancelled_stripe', function( $subscription ) {
    $subscription_id = $subscription->get_id();
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    $stripe_subscription_id = $subscription->get_meta( '_stripe_subscription_id' );

    // Cancel at Stripe level if needed
    if ( $stripe_subscription_id && function_exists( 'stripe_cancel_subscription' ) ) {
        try {
            // stripe_cancel_subscription( $stripe_subscription_id );
            $subscription->add_order_note( 'Stripe subscription cancelled at gateway level' );

            error_log( sprintf(
                'Stripe subscription %s cancelled for WC subscription #%d',
                $stripe_subscription_id,
                $subscription_id
            ) );
        } catch ( Exception $e ) {
            $subscription->add_order_note( sprintf(
                'Failed to cancel Stripe subscription: %s',
                $e->getMessage()
            ) );

            // Notify admin of cancellation failure
            wp_mail(
                get_option( 'admin_email' ),
                'Failed to Cancel Stripe Subscription',
                sprintf(
                    'Could not cancel Stripe subscription %s for WC subscription #%d: %s',
                    $stripe_subscription_id,
                    $subscription_id,
                    $e->getMessage()
                )
            );
        }
    }

    // Clean up payment method tokens if desired
    $delete_tokens = apply_filters( 'delete_tokens_on_subscription_cancel', false, $subscription );
    if ( $delete_tokens ) {
        // Delete saved payment methods
        $tokens = WC_Payment_Tokens::get_customer_tokens( $subscription->get_customer_id(), 'stripe' );
        foreach ( $tokens as $token ) {
            if ( $token->get_token() === $stripe_customer_id ) {
                WC_Payment_Tokens::delete( $token->get_id() );
            }
        }
    }

    // Send cancellation confirmation
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription Cancelled',
        sprintf(
            'Your subscription #%d has been cancelled. You will not be charged again.',
            $subscription_id
        )
    );
}, 10, 1 );

/**
 * Handle PayPal subscription cancellation
 */
add_action( 'woocommerce_subscription_cancelled_paypal', function( $subscription ) {
    $billing_agreement_id = $subscription->get_meta( '_paypal_billing_agreement_id' );

    if ( $billing_agreement_id ) {
        // Cancel PayPal billing agreement
        $subscription->add_order_note( sprintf(
            'PayPal billing agreement %s should be cancelled',
            $billing_agreement_id
        ) );
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_expired_{gateway_id}`

**Usage Notes:**
- Use to cancel gateway-level subscriptions or billing agreements
- Clean up gateway-specific data if needed
- Send confirmation notifications
- Consider whether to delete payment tokens

---

### woocommerce_subscription_expired_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription using that gateway expires.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription that expired

**Fires When:** Called in `WC_Subscriptions_Core_Payment_Gateways::trigger_gateway_status_updated_hook()` when a subscription expires.

**Source:** `includes/core/gateways/class-wc-subscriptions-core-payment-gateways.php:217`

**Code Example:**
```php
/**
 * Handle Stripe subscription expiration
 *
 * @param WC_Subscription $subscription The expired subscription
 */
add_action( 'woocommerce_subscription_expired_stripe', function( $subscription ) {
    $subscription_id = $subscription->get_id();
    $stripe_subscription_id = $subscription->get_meta( '_stripe_subscription_id' );

    // Mark as expired at Stripe level
    if ( $stripe_subscription_id ) {
        $subscription->add_order_note( sprintf(
            'Stripe subscription %s marked as expired',
            $stripe_subscription_id
        ) );

        error_log( sprintf(
            'Stripe subscription %s expired for WC subscription #%d',
            $stripe_subscription_id,
            $subscription_id
        ) );
    }

    // Archive Stripe data
    $stripe_data = array(
        'customer_id' => $subscription->get_meta( '_stripe_customer_id' ),
        'subscription_id' => $stripe_subscription_id,
        'source_id' => $subscription->get_meta( '_stripe_source_id' ),
        'expired_date' => current_time( 'mysql' )
    );
    update_post_meta( $subscription_id, '_archived_stripe_data', $stripe_data );

    // Track expiration
    $expiration_count = (int) get_option( 'stripe_subscription_expirations', 0 );
    update_option( 'stripe_subscription_expirations', $expiration_count + 1 );
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_cancelled_{gateway_id}`

**Usage Notes:**
- Fires when subscription reaches its end date
- Different from cancellation (this is natural end of term)
- Use for cleanup and archival
- Subscription cannot be reactivated after expiration

---

### woocommerce_subscription_pending-cancel_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific hook that fires when a subscription using that gateway is set to pending-cancel status.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription in pending-cancel status

**Fires When:** Called in `WC_Subscriptions_Core_Payment_Gateways::trigger_gateway_status_updated_hook()` when a subscription is set to pending-cancel.

**Source:** `includes/core/gateways/class-wc-subscriptions-core-payment-gateways.php:217`

**Code Example:**
```php
/**
 * Handle Stripe subscription pending cancellation
 *
 * @param WC_Subscription $subscription The subscription in pending-cancel
 */
add_action( 'woocommerce_subscription_pending-cancel_stripe', function( $subscription ) {
    $subscription_id = $subscription->get_id();

    // Calculate when the subscription will actually cancel
    $end_date = $subscription->get_date( 'end' );

    // Log pending cancellation
    error_log( sprintf(
        'Stripe subscription #%d set to pending cancel. Will end on %s',
        $subscription_id,
        $end_date
    ) );

    $subscription->add_order_note( sprintf(
        'Subscription set to cancel at end of paid term: %s',
        date_i18n( get_option( 'date_format' ), strtotime( $end_date ) )
    ) );

    // Send notification to customer
    $customer_email = $subscription->get_billing_email();
    wp_mail(
        $customer_email,
        'Subscription Cancellation Scheduled',
        sprintf(
            "Your subscription #%d is scheduled to cancel on %s.\n\n" .
            "You will continue to have access until this date.\n\n" .
            "You can reactivate your subscription anytime before this date.",
            $subscription_id,
            date_i18n( get_option( 'date_format' ) . ' ' . get_option( 'time_format' ), strtotime( $end_date ) )
        )
    );

    // Optionally schedule Stripe cancellation at term end
    // This ensures Stripe is in sync with WooCommerce
    $stripe_subscription_id = $subscription->get_meta( '_stripe_subscription_id' );
    if ( $stripe_subscription_id ) {
        // Schedule Stripe cancellation at period end
        // stripe_schedule_cancel( $stripe_subscription_id );
    }
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscription_cancelled_{gateway_id}`
- `woocommerce_subscription_status_updated`

**Usage Notes:**
- Subscription will cancel at end of prepaid term
- Customer still has access until end date
- Can be reactivated before end date
- Use to schedule gateway-level cancellation

---

### woocommerce_receipt_{gateway_id}

**Type:** Action (Dynamic)

**Description:** Gateway-specific receipt page hook that fires when displaying a subscription receipt page.

**Parameters:**
- `$subscription_id` (int) - The subscription ID

**Fires When:** Called in subscription receipt template when displaying payment gateway receipt information.

**Source:** `templates/checkout/subscription-receipt.php:43`

**Code Example:**
```php
/**
 * Display Stripe receipt information
 *
 * @param int $subscription_id The subscription ID
 */
add_action( 'woocommerce_receipt_stripe', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return;
    }

    // Display Stripe-specific information
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    $stripe_charge_id = $subscription->get_meta( '_stripe_charge_id' );

    if ( $stripe_customer_id ) {
        echo '<div class="stripe-receipt-info">';
        echo '<h3>' . esc_html__( 'Stripe Payment Information', 'text-domain' ) . '</h3>';
        echo '<p>' . sprintf(
            esc_html__( 'Stripe Customer ID: %s', 'text-domain' ),
            esc_html( $stripe_customer_id )
        ) . '</p>';

        if ( $stripe_charge_id ) {
            echo '<p>' . sprintf(
                esc_html__( 'Charge ID: %s', 'text-domain' ),
                esc_html( $stripe_charge_id )
            ) . '</p>';
        }

        // Link to Stripe dashboard for admins
        if ( current_user_can( 'manage_woocommerce' ) ) {
            $stripe_dashboard_url = sprintf(
                'https://dashboard.stripe.com/customers/%s',
                $stripe_customer_id
            );
            echo '<p><a href="' . esc_url( $stripe_dashboard_url ) . '" target="_blank">' .
                esc_html__( 'View in Stripe Dashboard', 'text-domain' ) .
                '</a></p>';
        }

        echo '</div>';
    }
}, 10, 1 );
```

**Related Hooks:**
- Template hooks for receipt page customization

**Usage Notes:**
- Only fires on receipt page display
- Use to show gateway-specific payment information
- Can display transaction IDs, payment confirmations, etc.

---

## Filter Hooks

### woocommerce_subscription_needs_payment

**Type:** Filter

**Description:** Filters whether a subscription needs payment. Can be used to override the default payment requirement logic.

**Parameters:**
- `$needs_payment` (bool) - Whether the subscription needs payment
- `$subscription` (WC_Subscription) - The subscription object

**Returns:** (bool) Whether the subscription needs payment

**Fires When:** Called in `WC_Subscription::needs_payment()` to determine if subscription requires payment.

**Source:** `includes/core/class-wc-subscription.php:305`

**Code Example:**
```php
/**
 * Customize subscription payment requirement logic
 *
 * @param bool            $needs_payment Whether subscription needs payment
 * @param WC_Subscription $subscription  The subscription object
 * @return bool
 */
add_filter( 'woocommerce_subscription_needs_payment', function( $needs_payment, $subscription ) {
    // Don't require payment for complimentary subscriptions
    if ( $subscription->get_meta( '_is_complimentary' ) === 'yes' ) {
        return false;
    }

    // Always require payment for high-value subscriptions on hold
    if ( $subscription->has_status( 'on-hold' ) && $subscription->get_total() > 500 ) {
        return true;
    }

    // Custom payment requirement for trialing subscriptions
    if ( $subscription->has_status( 'active' ) && $subscription->get_date( 'trial_end' ) > current_time( 'mysql' ) ) {
        // Trial subscriptions don't need immediate payment
        return false;
    }

    return $needs_payment;
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_gateway_supports`
- `woocommerce_order_needs_payment`

**Usage Notes:**
- Return false to bypass payment requirement
- Use carefully as it affects checkout and renewal processing
- Consider subscription status and context

---

### woocommerce_subscription_payment_gateway_supports

**Type:** Filter

**Description:** Filters whether a subscription's payment gateway supports a specific feature.

**Parameters:**
- `$payment_gateway_supports` (bool) - Whether gateway supports the feature
- `$payment_gateway_feature` (string) - The feature being checked
- `$subscription` (WC_Subscription) - The subscription object

**Returns:** (bool) Whether the gateway supports the feature

**Fires When:** Called in `WC_Subscription::payment_method_supports()` when checking gateway feature support.

**Source:** `includes/core/class-wc-subscription.php:331`

**Code Example:**
```php
/**
 * Customize payment gateway feature support
 *
 * @param bool            $supports  Whether gateway supports feature
 * @param string          $feature   Feature being checked
 * @param WC_Subscription $subscription The subscription
 * @return bool
 */
add_filter( 'woocommerce_subscription_payment_gateway_supports', function( $supports, $feature, $subscription ) {
    $gateway_id = $subscription->get_payment_method();

    // Enable date changes for specific gateway
    if ( $feature === 'subscription_date_changes' && $gateway_id === 'custom_gateway' ) {
        return true;
    }

    // Disable payment method changes for high-risk subscriptions
    if ( $feature === 'subscription_payment_method_change' && $subscription->get_meta( '_high_risk' ) === 'yes' ) {
        return false;
    }

    // Enable gateway scheduled payments for specific gateway
    if ( $feature === 'gateway_scheduled_payments' && $gateway_id === 'stripe' ) {
        return true;
    }

    return $supports;
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_payment_gateway_features_list`

**Usage Notes:**
- Controls what subscription features are available for each gateway
- Common features: `subscription_date_changes`, `subscription_payment_method_change`, `gateway_scheduled_payments`
- Return false to disable features for specific scenarios

---

### woocommerce_subscription_payment_meta

**Type:** Filter

**Description:** Filters the payment method metadata fields for a subscription. Used to define custom gateway data that should be displayed and editable.

**Parameters:**
- `$payment_meta` (array) - Array of payment metadata fields
- `$subscription` (WC_Subscription) - The subscription object

**Returns:** (array) Payment metadata fields array

**Fires When:** Called when displaying or validating subscription payment method metadata.

**Source:** `includes/core/class-wc-subscription.php:3003`

**Code Example:**
```php
/**
 * Add custom payment metadata fields
 *
 * @param array           $payment_meta  Payment metadata fields
 * @param WC_Subscription $subscription  The subscription
 * @return array
 */
add_filter( 'woocommerce_subscription_payment_meta', function( $payment_meta, $subscription ) {
    $gateway_id = $subscription->get_payment_method();

    // Add Stripe metadata
    if ( $gateway_id === 'stripe' ) {
        $payment_meta[ $gateway_id ] = array(
            'post_meta' => array(
                '_stripe_customer_id' => array(
                    'value' => $subscription->get_meta( '_stripe_customer_id' ),
                    'label' => 'Stripe Customer ID',
                ),
                '_stripe_source_id' => array(
                    'value' => $subscription->get_meta( '_stripe_source_id' ),
                    'label' => 'Stripe Source ID',
                ),
            ),
        );
    }

    // Add PayPal metadata
    if ( $gateway_id === 'paypal' ) {
        $payment_meta[ $gateway_id ] = array(
            'post_meta' => array(
                '_paypal_billing_agreement_id' => array(
                    'value' => $subscription->get_meta( '_paypal_billing_agreement_id' ),
                    'label' => 'PayPal Billing Agreement ID',
                ),
            ),
        );
    }

    return $payment_meta;
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_validate_payment_meta`
- `woocommerce_subscription_validate_payment_meta_{gateway_id}`

**Usage Notes:**
- Defines payment metadata that can be displayed and edited
- Used in admin subscription edit screen
- Format: `array( gateway_id => array( 'post_meta' => array( meta_key => array( 'value' => ..., 'label' => ... ) ) ) )`

---

### woocommerce_subscription_max_failed_payments_exceeded

**Type:** Filter

**Description:** Filters whether the maximum number of failed payments has been exceeded for a subscription. When true, the subscription will be cancelled.

**Parameters:**
- `$max_exceeded` (bool) - Whether max failed payments is exceeded
- `$subscription` (WC_Subscription) - The subscription object

**Returns:** (bool) Whether to cancel the subscription due to failed payments

**Fires When:** Called in `WC_Subscription::payment_failed_for_related_order()` when a payment fails.

**Source:** `includes/core/class-wc-subscription.php:2105`

**Code Example:**
```php
/**
 * Customize max failed payment logic
 *
 * @param bool            $max_exceeded Whether max is exceeded
 * @param WC_Subscription $subscription The subscription
 * @return bool
 */
add_filter( 'woocommerce_subscription_max_failed_payments_exceeded', function( $max_exceeded, $subscription ) {
    // Get failure count
    $failure_count = $subscription->get_failed_payment_count();

    // Different limits based on subscription value
    $subscription_total = $subscription->get_total();

    if ( $subscription_total < 50 ) {
        // Lower value subscriptions: 2 failures
        $max_exceeded = $failure_count >= 2;
    } elseif ( $subscription_total < 200 ) {
        // Medium value subscriptions: 3 failures
        $max_exceeded = $failure_count >= 3;
    } else {
        // High value subscriptions: 5 failures
        $max_exceeded = $failure_count >= 5;
    }

    // Never auto-cancel VIP subscriptions
    if ( $subscription->get_meta( '_is_vip' ) === 'yes' ) {
        $max_exceeded = false;
    }

    // Log when max is exceeded
    if ( $max_exceeded ) {
        error_log( sprintf(
            'Max failed payments exceeded for subscription #%d (%d failures)',
            $subscription->get_id(),
            $failure_count
        ) );
    }

    return $max_exceeded;
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscription_payment_failed`
- `woocommerce_subscription_renewal_payment_failed`

**Usage Notes:**
- Return true to force subscription cancellation
- Default WooCommerce doesn't have a built-in limit
- Use to implement custom failure tolerance policies
- Consider subscription value, customer loyalty, etc.

---

### wcs_is_retry_enabled

**Type:** Filter

**Description:** Filters whether the automatic payment retry system is enabled.

**Parameters:**
- `$is_enabled` (bool) - Whether retry is enabled

**Returns:** (bool) Whether to enable automatic payment retries

**Fires When:** Called in `WCS_Retry_Manager::is_retry_enabled()` to check if retry system should be active.

**Source:** `includes/payment-retry/class-wcs-retry-manager.php:136`

**Code Example:**
```php
/**
 * Conditionally enable/disable retry system
 *
 * @param bool $is_enabled Whether retry is enabled
 * @return bool
 */
add_filter( 'wcs_is_retry_enabled', function( $is_enabled ) {
    // Disable retries during maintenance
    if ( defined( 'MAINTENANCE_MODE' ) && MAINTENANCE_MODE ) {
        return false;
    }

    // Disable retries for specific payment gateways
    $disabled_gateways = array( 'bacs', 'cheque', 'cod' );
    $current_gateway = isset( $_REQUEST['payment_method'] ) ? $_REQUEST['payment_method'] : '';

    if ( in_array( $current_gateway, $disabled_gateways ) ) {
        return false;
    }

    // Enable retries only during business hours
    $current_hour = (int) current_time( 'H' );
    if ( $current_hour < 8 || $current_hour > 18 ) {
        return false;
    }

    return $is_enabled;
}, 10, 1 );
```

**Related Hooks:**
- `wcs_retry_rules_class`
- `wcs_retry_store_class`

**Usage Notes:**
- Controls entire retry system enable/disable
- Return false to completely disable automatic retries
- Consider business requirements and gateway capabilities

---

## Best Practices

### General Guidelines

1. **Always Check Object Validity**
   ```php
   add_action( 'woocommerce_subscription_payment_complete', function( $subscription ) {
       if ( ! $subscription || ! is_a( $subscription, 'WC_Subscription' ) ) {
           return;
       }
       // Your code here
   });
   ```

2. **Use Appropriate Priority**
   - Use priority < 10 to run before core processing
   - Use priority > 10 to run after core processing
   - Default priority (10) runs with core functionality

3. **Log Errors and Events**
   ```php
   add_action( 'woocommerce_subscription_payment_failed', function( $subscription, $new_status ) {
       error_log( sprintf(
           'Payment failed for subscription #%d, new status: %s',
           $subscription->get_id(),
           $new_status
       ) );
   }, 10, 2 );
   ```

4. **Handle Exceptions Gracefully**
   ```php
   add_action( 'woocommerce_subscription_payment_method_updated', function( $subscription, $new_method, $old_method ) {
       try {
           // Your code that might fail
           external_api_call( $subscription );
       } catch ( Exception $e ) {
           error_log( 'Payment method update API call failed: ' . $e->getMessage() );
           // Don't break the subscription update process
       }
   }, 10, 3 );
   ```

5. **Don't Modify Order/Subscription Objects Unnecessarily**
   - Be careful when updating subscription data in hooks
   - Can cause infinite loops or unexpected behavior
   - Use conditional checks before modifications

6. **Test with Real Payment Gateways**
   - Different gateways may trigger hooks in different orders
   - Test both successful and failed payment scenarios
   - Verify retry system behavior

### Performance Considerations

1. **Avoid Heavy Processing in Hooks**
   - Use Action Scheduler for time-consuming tasks
   - Don't make synchronous external API calls
   - Cache data when possible

2. **Limit Database Queries**
   ```php
   // Bad: Queries in loop
   add_action( 'woocommerce_subscription_payment_complete', function( $subscription ) {
       $related_orders = $subscription->get_related_orders();
       foreach ( $related_orders as $order_id ) {
           $order = wc_get_order( $order_id ); // Multiple queries
       }
   });

   // Good: Batch queries
   add_action( 'woocommerce_subscription_payment_complete', function( $subscription ) {
       $order_ids = $subscription->get_related_orders( 'ids' );
       // Process IDs without loading full order objects
   });
   ```

### Security Best Practices

1. **Validate User Permissions**
   ```php
   add_action( 'woocommerce_subscription_payment_method_updated', function( $subscription ) {
       if ( ! current_user_can( 'edit_shop_orders' ) && is_admin() ) {
           return;
       }
       // Admin-only code
   });
   ```

2. **Sanitize and Validate Data**
   ```php
   add_action( 'woocommerce_subscriptions_pre_update_payment_method', function( $subscription, $new_method, $old_method ) {
       // Validate gateway exists
       $available_gateways = WC()->payment_gateways->get_available_payment_gateways();
       if ( ! isset( $available_gateways[ $new_method ] ) ) {
           throw new Exception( 'Invalid payment gateway' );
       }
   }, 10, 3 );
   ```

3. **Use Nonces for Form Submissions**
   - Always verify nonces when processing forms
   - Check user capabilities before sensitive operations

---

## Troubleshooting

### Common Issues

**Problem:** Hooks not firing
- Verify plugin is active and up to date
- Check that you're using correct hook names
- Ensure function is added before hook fires
- Check for PHP errors in debug log

**Problem:** Hook fires multiple times
- Check for duplicate `add_action()` calls
- Verify conditions before processing
- Use `remove_action()` if needed

**Problem:** Infinite loops
- Don't update subscription/order status within status change hooks
- Use `doing_action()` or `did_action()` to prevent recursion
- Add flags to track processing

**Problem:** Payment retry not working
- Verify retry system is enabled
- Check retry rules are configured
- Ensure gateway supports automatic payments
- Review retry logs in database

### Debug Helpers

```php
// Log all subscription payment hooks
add_action( 'woocommerce_subscription_payment_complete', 'log_hook', 1 );
add_action( 'woocommerce_subscription_payment_failed', 'log_hook', 1 );
add_action( 'woocommerce_subscription_renewal_payment_complete', 'log_hook', 1 );
add_action( 'woocommerce_subscription_renewal_payment_failed', 'log_hook', 1 );

function log_hook() {
    $hook = current_action();
    $args = func_get_args();
    error_log( sprintf( 'Hook: %s | Args: %s', $hook, print_r( $args, true ) ) );
}
```

---

## Additional Resources

- [WooCommerce Subscriptions Documentation](https://woocommerce.com/document/subscriptions/)
- [Payment Gateway Integration Guide](https://woocommerce.com/document/subscriptions/payment-gateways/)
- [Action Scheduler Documentation](https://actionscheduler.org/)
- [WooCommerce Developer Resources](https://github.com/woocommerce/woocommerce/wiki)

---

**Document Version:** 1.0
**Last Updated:** 2025-01-21
**Plugin Compatibility:** WooCommerce Subscriptions 4.0+
