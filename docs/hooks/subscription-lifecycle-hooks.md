# WooCommerce Subscriptions Lifecycle Hooks

Complete documentation of all subscription lifecycle hooks in WooCommerce Subscriptions.

**Version:** WooCommerce Subscriptions Core
**Last Updated:** 2025-11-21

---

## Table of Contents

1. [Creation & Initialization Hooks](#1-creation--initialization-hooks)
2. [Status Change Hooks](#2-status-change-hooks)
3. [Activation Hooks](#3-activation-hooks)
4. [Suspension/On-Hold Hooks](#4-suspensionon-hold-hooks)
5. [Cancellation Hooks](#5-cancellation-hooks)
6. [Expiration Hooks](#6-expiration-hooks)
7. [Deletion & Trash Hooks](#7-deletion--trash-hooks)
8. [Update Hooks](#8-update-hooks)

---

## 1. Creation & Initialization Hooks

### `wcs_create_subscription`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:259

#### Description
Fires immediately after a new subscription is created and saved to the database. This hook is triggered after all subscription data has been set and saved, making it ideal for adding custom meta data or performing actions that depend on the subscription ID being available.

#### Parameters
1. `$subscription` (WC_Subscription) - The newly created subscription object

#### Usage Example
```php
add_action( 'wcs_create_subscription', 'my_custom_subscription_created', 10, 1 );
function my_custom_subscription_created( $subscription ) {
    // Add custom meta data to the new subscription
    $subscription->update_meta_data( '_custom_created_flag', 'yes' );
    $subscription->save();

    // Log the creation
    error_log( sprintf( 'New subscription #%d created for customer #%d',
        $subscription->get_id(),
        $subscription->get_customer_id()
    ) );
}
```

#### Related Hooks
- `wcs_created_subscription`
- `woocommerce_new_subscription`

#### Notes
- This hook fires after the subscription is saved, so the subscription ID is available
- Use this for initialization tasks that require a valid subscription ID
- Introduced in WooCommerce Subscriptions v2.2.22

---

### `wcs_created_subscription`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:251

#### Description
Filters the newly created subscription object before the `wcs_create_subscription` action fires. This allows modification of the subscription object immediately after creation but before other systems process it.

#### Parameters
1. `$subscription` (WC_Subscription) - The newly created subscription object

#### Usage Example
```php
add_filter( 'wcs_created_subscription', 'my_modify_new_subscription', 10, 1 );
function my_modify_new_subscription( $subscription ) {
    // Automatically add a note to all new subscriptions
    $subscription->add_order_note(
        'Subscription automatically processed by custom system',
        false,
        true
    );

    return $subscription;
}
```

#### Related Hooks
- `wcs_create_subscription`
- `woocommerce_new_subscription`

#### Notes
- This is a filter, so you must return the subscription object
- Fires before `wcs_create_subscription` action
- Introduced in WooCommerce Subscriptions v2.2.22

---

### `woocommerce_new_subscription`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/data-stores/class-wcs-subscription-data-store-cpt.php:140

#### Description
Fires when a new subscription is created in the database at the data store level. This is a lower-level hook that fires during the subscription creation process, primarily used internally by the plugin.

#### Parameters
1. `$subscription_id` (int) - The ID of the newly created subscription

#### Usage Example
```php
add_action( 'woocommerce_new_subscription', 'my_new_subscription_handler', 10, 1 );
function my_new_subscription_handler( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return;
    }

    // Send notification to admin
    $admin_email = get_option( 'admin_email' );
    wp_mail(
        $admin_email,
        'New Subscription Created',
        sprintf( 'A new subscription #%d has been created.', $subscription_id )
    );
}
```

#### Related Hooks
- `wcs_create_subscription`
- `wcs_created_subscription`

#### Notes
- This hook is called at the data store level during subscription creation
- Use higher-level hooks like `wcs_create_subscription` when possible
- The subscription object is fully created when this fires

---

### `woocommerce_new_subscription_data`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/data-stores/class-wcs-subscription-data-store-cpt.php:134

#### Description
Filters the default subscription data before a subscription post is created in the database. This allows modification of the core subscription properties before they are saved for the first time.

#### Parameters
1. `$args` (array) - Array of subscription post data

#### Usage Example
```php
add_filter( 'woocommerce_new_subscription_data', 'my_modify_subscription_defaults', 10, 1 );
function my_modify_subscription_defaults( $args ) {
    // Force all new subscriptions to have a specific status
    // Be careful with this - it can break the normal subscription flow

    // Add custom post meta defaults
    if ( ! isset( $args['meta_input'] ) ) {
        $args['meta_input'] = array();
    }

    $args['meta_input']['_custom_field'] = 'default_value';

    return $args;
}
```

#### Related Hooks
- `woocommerce_new_subscription`

#### Notes
- This is a low-level filter that modifies post data before database insertion
- Use with caution as it can affect core subscription functionality
- Must return the modified `$args` array

---

## 2. Status Change Hooks

### `woocommerce_subscription_pre_update_status`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:466

#### Description
Fires before a subscription's status is updated. This hook allows you to run code or validation before the status change occurs. Note that status changes may still fail after this hook if the subscription cannot be updated to the requested status.

#### Parameters
1. `$old_status` (string) - The current status of the subscription (without 'wc-' prefix)
2. `$new_status` (string) - The new status being set (without 'wc-' prefix)
3. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_pre_update_status', 'my_before_status_change', 10, 3 );
function my_before_status_change( $old_status, $new_status, $subscription ) {
    // Log status changes for audit purposes
    error_log( sprintf(
        'Subscription #%d status changing from %s to %s',
        $subscription->get_id(),
        $old_status,
        $new_status
    ) );

    // Perform pre-status-change validation
    if ( 'active' === $new_status && $subscription->get_total() <= 0 ) {
        // Add a note about zero-total subscriptions being activated
        $subscription->add_order_note(
            'Zero-total subscription being activated - no payment required'
        );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_status_changed`
- `woocommerce_subscription_unable_to_update_status`

#### Notes
- This hook fires before validation, so the status change may still fail
- Status values are provided without the 'wc-' prefix
- Use for logging or preparing for status changes

---

### `woocommerce_subscription_unable_to_update_status`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:476, 600

#### Description
Fires when a subscription status update fails or is not allowed. This can occur when the requested status transition is invalid or an exception occurs during the update process.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_status` (string) - The requested new status (without 'wc-' prefix)
3. `$old_status` (string) - The current status (without 'wc-' prefix)

#### Usage Example
```php
add_action( 'woocommerce_subscription_unable_to_update_status', 'my_handle_failed_status_change', 10, 3 );
function my_handle_failed_status_change( $subscription, $new_status, $old_status ) {
    // Log failed status changes
    error_log( sprintf(
        'Failed to change subscription #%d from %s to %s',
        $subscription->get_id(),
        $old_status,
        $new_status
    ) );

    // Send notification to admin if critical status change failed
    if ( in_array( $new_status, array( 'cancelled', 'expired' ) ) ) {
        wp_mail(
            get_option( 'admin_email' ),
            'Subscription Status Change Failed',
            sprintf(
                'Could not change subscription #%d to %s status',
                $subscription->get_id(),
                $new_status
            )
        );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_pre_update_status`
- `woocommerce_subscription_status_updated`

#### Notes
- This indicates a status change was attempted but failed
- Use for error logging and notifications
- The subscription's status remains at `$old_status`

---

### `woocommerce_subscription_status_{status}`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:625

#### Description
Dynamic action hook that fires when a subscription transitions to a specific status. The `{status}` portion is replaced with the actual status name (e.g., `woocommerce_subscription_status_active`, `woocommerce_subscription_status_cancelled`).

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
// Hook into when subscription becomes active
add_action( 'woocommerce_subscription_status_active', 'my_subscription_activated', 10, 1 );
function my_subscription_activated( $subscription ) {
    // Grant access to premium content
    $user_id = $subscription->get_customer_id();
    update_user_meta( $user_id, '_has_premium_access', 'yes' );

    // Log activation
    error_log( sprintf( 'Subscription #%d activated for user #%d',
        $subscription->get_id(),
        $user_id
    ) );
}

// Hook into when subscription is cancelled
add_action( 'woocommerce_subscription_status_cancelled', 'my_subscription_cancelled', 10, 1 );
function my_subscription_cancelled( $subscription ) {
    // Revoke premium access
    $user_id = $subscription->get_customer_id();
    delete_user_meta( $user_id, '_has_premium_access' );
}

// Hook into when subscription goes on hold
add_action( 'woocommerce_subscription_status_on-hold', 'my_subscription_on_hold', 10, 1 );
function my_subscription_on_hold( $subscription ) {
    // Suspend premium access but keep user data
    $user_id = $subscription->get_customer_id();
    update_user_meta( $user_id, '_premium_access_suspended', 'yes' );
}
```

#### Related Hooks
- `woocommerce_subscription_status_{from}_to_{to}`
- `woocommerce_subscription_status_updated`
- `woocommerce_subscription_status_changed`

#### Notes
- Available statuses: `active`, `on-hold`, `cancelled`, `expired`, `pending`, `pending-cancel`, `switched`
- This hook fires regardless of the previous status
- Fires before the status transition hook

---

### `woocommerce_subscription_status_{from}_to_{to}`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Dynamic action hook that fires when a subscription transitions from one specific status to another. Both `{from}` and `{to}` are replaced with status names (e.g., `woocommerce_subscription_status_on-hold_to_active`).

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
// When subscription reactivates from on-hold
add_action( 'woocommerce_subscription_status_on-hold_to_active', 'my_subscription_reactivated', 10, 1 );
function my_subscription_reactivated( $subscription ) {
    // Remove suspension flag and restore access
    $user_id = $subscription->get_customer_id();
    delete_user_meta( $user_id, '_premium_access_suspended' );
    update_user_meta( $user_id, '_has_premium_access', 'yes' );

    // Send reactivation email
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'Your Subscription Has Been Reactivated',
        'Your premium access has been restored.'
    );
}

// When subscription goes from active to cancelled
add_action( 'woocommerce_subscription_status_active_to_cancelled', 'my_subscription_active_to_cancelled', 10, 1 );
function my_subscription_active_to_cancelled( $subscription ) {
    // Special handling for active subscriptions being cancelled
    error_log( sprintf(
        'Active subscription #%d was cancelled by %s',
        $subscription->get_id(),
        wp_get_current_user()->user_login
    ) );
}

// When subscription goes from pending-cancel to active (customer reactivated)
add_action( 'woocommerce_subscription_status_pending-cancel_to_active', 'my_subscription_un_cancelled', 10, 1 );
function my_subscription_un_cancelled( $subscription ) {
    // Restore end date and trial end date from pre-cancellation values
    // This happens automatically, but you can run additional custom logic here
    error_log( sprintf( 'Subscription #%d reactivated from pending cancellation',
        $subscription->get_id()
    ) );
}
```

#### Related Hooks
- `woocommerce_subscription_status_{status}`
- `woocommerce_subscription_status_updated`

#### Notes
- Very specific hook for tracking exact status transitions
- Fires after `woocommerce_subscription_status_{status}` hook
- Common transitions: `on-hold_to_active`, `active_to_cancelled`, `pending_to_active`, `pending-cancel_to_active`

---

### `woocommerce_subscription_status_updated`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:638

#### Description
General hook that fires whenever a subscription's status is updated to a new value, regardless of what the previous or new status is. This provides a centralized place to handle any status change.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_status` (string) - The new status (without 'wc-' prefix)
3. `$old_status` (string) - The old status (without 'wc-' prefix)

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_updated', 'my_log_all_status_changes', 10, 3 );
function my_log_all_status_changes( $subscription, $new_status, $old_status ) {
    // Comprehensive logging of all status changes
    $log_entry = sprintf(
        '[%s] Subscription #%d: %s → %s (Customer: #%d)',
        current_time( 'Y-m-d H:i:s' ),
        $subscription->get_id(),
        $old_status,
        $new_status,
        $subscription->get_customer_id()
    );

    error_log( $log_entry );

    // Store in custom database table for reporting
    global $wpdb;
    $wpdb->insert(
        $wpdb->prefix . 'subscription_status_log',
        array(
            'subscription_id' => $subscription->get_id(),
            'old_status'      => $old_status,
            'new_status'      => $new_status,
            'changed_at'      => current_time( 'mysql' ),
        ),
        array( '%d', '%s', '%s', '%s' )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_status_changed`
- `woocommerce_subscription_status_{from}_to_{to}`

#### Notes
- Fires for all status changes
- Use for centralized status change handling
- Fires after the specific status hooks

---

### `woocommerce_subscription_status_changed`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:641

#### Description
Similar to `woocommerce_subscription_status_updated` but with parameters matching WooCommerce's `woocommerce_order_status_changed` hook for better compatibility with existing order status change handlers.

#### Parameters
1. `$subscription_id` (int) - The subscription ID
2. `$old_status` (string) - The old status (without 'wc-' prefix)
3. `$new_status` (string) - The new status (without 'wc-' prefix)
4. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_changed', 'my_status_changed_handler', 10, 4 );
function my_status_changed_handler( $subscription_id, $old_status, $new_status, $subscription ) {
    // This hook signature matches WooCommerce order status changes
    // Makes it easier to adapt order status code to subscriptions

    // Example: Integrate with third-party CRM
    if ( 'active' === $new_status ) {
        my_crm_api_update( array(
            'subscription_id' => $subscription_id,
            'status'          => 'active',
            'customer_email'  => $subscription->get_billing_email(),
        ) );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_status_updated`
- `woocommerce_order_status_changed` (WooCommerce core)

#### Notes
- Parameters match WooCommerce's order status change hook format
- Use when adapting order-related code to subscriptions
- Fires last in the status change sequence

---

### `woocommerce_can_subscription_be_updated_to`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:421

#### Description
Filters whether a subscription can be updated to a specific status. Return `true` to allow the status change, `false` to prevent it.

#### Parameters
1. `$can_be_updated` (bool) - Whether the subscription can be updated (default: false)
2. `$new_status` (string) - The requested new status
3. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_filter( 'woocommerce_can_subscription_be_updated_to', 'my_control_status_updates', 10, 3 );
function my_control_status_updates( $can_be_updated, $new_status, $subscription ) {
    // Prevent cancellation of subscriptions with specific product
    if ( 'cancelled' === $new_status ) {
        foreach ( $subscription->get_items() as $item ) {
            $product_id = $item->get_product_id();

            // Don't allow cancellation of VIP subscriptions
            if ( has_term( 'vip', 'product_cat', $product_id ) ) {
                return false;
            }
        }
    }

    // Only allow activation if payment method is set
    if ( 'active' === $new_status && empty( $subscription->get_payment_method() ) ) {
        return false;
    }

    return $can_be_updated;
}
```

#### Related Hooks
- `woocommerce_can_subscription_be_updated_to_{status}`
- `woocommerce_subscription_pre_update_status`

#### Notes
- Return `false` to prevent status change
- Runs before the status update attempt
- Use for custom status change validation

---

### `woocommerce_can_subscription_be_updated_to_{status}`

**Type:** Filter (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:425

#### Description
Dynamic filter that controls whether a subscription can be updated to a specific status. The `{status}` is replaced with the actual status name.

#### Parameters
1. `$can_be_updated` (bool) - Whether the subscription can be updated
2. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
// Control activation specifically
add_filter( 'woocommerce_can_subscription_be_updated_to_active', 'my_control_activation', 10, 2 );
function my_control_activation( $can_be_updated, $subscription ) {
    // Don't allow activation if customer has pending orders
    $customer_id = $subscription->get_customer_id();
    $pending_orders = wc_get_orders( array(
        'customer_id' => $customer_id,
        'status'      => 'pending',
        'limit'       => 1,
    ) );

    if ( ! empty( $pending_orders ) ) {
        return false;
    }

    return $can_be_updated;
}

// Control cancellation
add_filter( 'woocommerce_can_subscription_be_updated_to_cancelled', 'my_control_cancellation', 10, 2 );
function my_control_cancellation( $can_be_updated, $subscription ) {
    // Require minimum subscription age before cancellation
    $start_timestamp = $subscription->get_time( 'start' );
    $days_active = ( time() - $start_timestamp ) / DAY_IN_SECONDS;

    if ( $days_active < 30 ) {
        return false; // Must be active for 30 days
    }

    return $can_be_updated;
}
```

#### Related Hooks
- `woocommerce_can_subscription_be_updated_to`

#### Notes
- More specific than the general `woocommerce_can_subscription_be_updated_to` filter
- Available for all status values
- Fires after the general filter

---

## 3. Activation Hooks

### `woocommerce_subscription_activation_next_payment_not_recalculated`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:545

#### Description
Fires when a subscription is activated but the next payment date was not recalculated because it was already more than 2 hours in the future (or the threshold set by the filter).

#### Parameters
1. `$stored_next_payment` (int) - The stored next payment timestamp
2. `$old_status` (string) - The previous subscription status
3. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_activation_next_payment_not_recalculated', 'my_activation_no_recalc', 10, 3 );
function my_activation_no_recalc( $stored_next_payment, $old_status, $subscription ) {
    // Log when reactivation keeps the existing payment date
    error_log( sprintf(
        'Subscription #%d reactivated from %s. Next payment kept at %s',
        $subscription->get_id(),
        $old_status,
        date( 'Y-m-d H:i:s', $stored_next_payment )
    ) );

    // Add note to subscription
    $subscription->add_order_note( sprintf(
        'Reactivated from %s status. Next payment scheduled for %s',
        $old_status,
        date_i18n( wc_date_format(), $stored_next_payment )
    ) );
}
```

#### Related Hooks
- `woocommerce_subscription_activation_next_payment_date_threshold`
- `woocommerce_subscription_status_active`

#### Notes
- Only fires when status changes to 'active'
- Indicates the next payment date was not modified during activation
- By default, payment dates less than 2 hours away are recalculated

---

### `woocommerce_subscription_activation_next_payment_date_threshold`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:534

#### Description
Filters the time threshold used to determine whether the next payment date should be recalculated when a subscription is activated. Default is 2 hours (7200 seconds).

#### Parameters
1. `$threshold` (int) - Threshold in seconds (default: 7200)
2. `$stored_next_payment` (int) - The currently stored next payment timestamp
3. `$old_status` (string) - The previous subscription status
4. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_filter( 'woocommerce_subscription_activation_next_payment_date_threshold', 'my_custom_threshold', 10, 4 );
function my_custom_threshold( $threshold, $stored_next_payment, $old_status, $subscription ) {
    // Use a 24-hour threshold instead of 2 hours
    $threshold = 24 * HOUR_IN_SECONDS;

    // Or use different thresholds based on subscription billing period
    $billing_period = $subscription->get_billing_period();

    if ( 'day' === $billing_period ) {
        // For daily subscriptions, use 6 hours
        $threshold = 6 * HOUR_IN_SECONDS;
    } elseif ( 'month' === $billing_period ) {
        // For monthly subscriptions, use 3 days
        $threshold = 3 * DAY_IN_SECONDS;
    }

    return $threshold;
}
```

#### Related Hooks
- `woocommerce_subscription_status_active`

#### Notes
- Only applies when transitioning to 'active' status
- If next payment is within this threshold, it will be recalculated
- Return time in seconds

---

## 4. Suspension/On-Hold Hooks

### `woocommerce_subscription_status_on-hold`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:625

#### Description
Fires when a subscription status changes to 'on-hold'. This is a specific instance of the dynamic `woocommerce_subscription_status_{status}` hook.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_on-hold', 'my_subscription_suspended', 10, 1 );
function my_subscription_suspended( $subscription ) {
    $user_id = $subscription->get_customer_id();

    // Suspend user's premium access
    update_user_meta( $user_id, '_premium_access_suspended', 'yes' );
    update_user_meta( $user_id, '_suspension_date', current_time( 'mysql' ) );

    // Increment suspension counter
    $suspension_count = $subscription->get_suspension_count();

    // Send different emails based on suspension count
    if ( $suspension_count > 3 ) {
        // Multiple suspensions - send warning email
        $user = get_user_by( 'id', $user_id );
        wp_mail(
            $user->user_email,
            'Your Subscription Has Been Suspended Again',
            'This is the ' . $suspension_count . ' time your subscription has been suspended. Please update your payment method.'
        );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_status_{from}_to_on-hold`
- `woocommerce_subscription_status_updated`

#### Notes
- Subscriptions go on-hold due to payment failures or manual suspension
- The suspension count is automatically incremented
- Access to subscription content should typically be restricted when on-hold

---

### `woocommerce_subscription_status_active_to_on-hold`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Fires specifically when a subscription transitions from 'active' to 'on-hold' status.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_active_to_on-hold', 'my_active_to_suspended', 10, 1 );
function my_active_to_suspended( $subscription ) {
    // Handle active subscriptions being suspended
    error_log( sprintf(
        'Active subscription #%d suspended. Payment method: %s',
        $subscription->get_id(),
        $subscription->get_payment_method()
    ) );

    // Check if this is payment-related
    $last_order = $subscription->get_last_order( 'all', 'renewal' );
    if ( $last_order && $last_order->has_status( 'failed' ) ) {
        // This suspension was due to a failed renewal
        $subscription->add_order_note(
            'Subscription suspended due to failed renewal payment'
        );

        // Send dunning email
        do_action( 'my_send_dunning_email', $subscription );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_status_on-hold`
- `woocommerce_subscription_payment_failed`

#### Notes
- Commonly occurs due to failed renewal payments
- Use to track when active subscriptions encounter issues
- Consider implementing dunning management here

---

### `woocommerce_subscription_status_on-hold_to_active`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Fires specifically when a subscription transitions from 'on-hold' to 'active' status, indicating a reactivation.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_on-hold_to_active', 'my_subscription_reactivated', 10, 1 );
function my_subscription_reactivated( $subscription ) {
    $user_id = $subscription->get_customer_id();

    // Restore premium access
    delete_user_meta( $user_id, '_premium_access_suspended' );
    update_user_meta( $user_id, '_has_premium_access', 'yes' );
    update_user_meta( $user_id, '_reactivation_date', current_time( 'mysql' ) );

    // Calculate how long it was suspended
    $suspension_date = get_user_meta( $user_id, '_suspension_date', true );
    if ( $suspension_date ) {
        $suspended_days = ( strtotime( current_time( 'mysql' ) ) - strtotime( $suspension_date ) ) / DAY_IN_SECONDS;

        // Add note about suspension duration
        $subscription->add_order_note( sprintf(
            'Subscription reactivated after %.1f days on hold',
            $suspended_days
        ) );
    }

    // Send reactivation confirmation
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'Your Subscription Has Been Reactivated',
        'Your premium access has been restored.'
    );
}
```

#### Related Hooks
- `woocommerce_subscription_status_active`
- `woocommerce_subscription_payment_complete`

#### Notes
- This is a reactivation after suspension
- Access should be restored at this point
- Next payment date is automatically recalculated if needed

---

## 5. Cancellation Hooks

### `woocommerce_subscription_status_cancelled`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:625

#### Description
Fires when a subscription status changes to 'cancelled'. This permanently ends the subscription.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_cancelled', 'my_subscription_cancelled', 10, 1 );
function my_subscription_cancelled( $subscription ) {
    $user_id = $subscription->get_customer_id();

    // Revoke all premium access
    delete_user_meta( $user_id, '_has_premium_access' );
    delete_user_meta( $user_id, '_premium_access_suspended' );

    // Log cancellation reason if available
    $cancellation_reason = $subscription->get_meta( '_cancellation_reason' );
    if ( $cancellation_reason ) {
        error_log( sprintf(
            'Subscription #%d cancelled. Reason: %s',
            $subscription->get_id(),
            $cancellation_reason
        ) );
    }

    // Send cancellation survey email
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'We\'re sorry to see you go',
        'Please take a moment to tell us why you cancelled: ' . site_url( '/cancellation-survey' )
    );

    // Cancel pending related orders
    // Note: This happens automatically, but you can add custom logic here
}
```

#### Related Hooks
- `woocommerce_subscription_status_{from}_to_cancelled`
- `woocommerce_subscription_status_updated`

#### Notes
- This is a final status - subscriptions cannot be reactivated from cancelled
- All pending related orders are cancelled automatically
- Trial end and next payment dates are deleted
- End date is set to current time

---

### `woocommerce_subscription_status_pending-cancel`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:625

#### Description
Fires when a subscription status changes to 'pending-cancel' (pending cancellation). This status is used when a subscription is cancelled but the customer has prepaid time remaining.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_pending-cancel', 'my_subscription_pending_cancel', 10, 1 );
function my_subscription_pending_cancel( $subscription ) {
    // Get the end of prepaid term
    $end_date = $subscription->get_date( 'end' );

    // Keep access active until end date
    $user_id = $subscription->get_customer_id();
    update_user_meta( $user_id, '_access_expires', $end_date );
    update_user_meta( $user_id, '_pending_cancellation', 'yes' );

    // Send confirmation with access end date
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'Cancellation Confirmed - Access Until ' . date( 'F j, Y', strtotime( $end_date ) ),
        sprintf(
            'Your subscription will be cancelled, but you will retain access until %s. You can reactivate anytime before then.',
            date_i18n( wc_date_format(), strtotime( $end_date ) )
        )
    );

    // Add note about prepaid term
    $days_remaining = ( strtotime( $end_date ) - time() ) / DAY_IN_SECONDS;
    $subscription->add_order_note( sprintf(
        'Subscription set to pending cancellation. %d days of prepaid access remaining.',
        ceil( $days_remaining )
    ) );
}
```

#### Related Hooks
- `woocommerce_subscription_status_pending-cancel_to_active`
- `woocommerce_subscription_use_pending_cancel`

#### Notes
- Only used when `woocommerce_subscription_use_pending_cancel` filter returns true
- Allows customer to continue using service until prepaid term ends
- Customer can reactivate before the end date
- Automatically transitions to 'cancelled' at end date

---

### `woocommerce_subscription_status_pending-cancel_to_active`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Fires when a subscription transitions from 'pending-cancel' back to 'active' status. This occurs when a customer reactivates their subscription before the prepaid term expires.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_pending-cancel_to_active', 'my_subscription_uncancelled', 10, 1 );
function my_subscription_uncancelled( $subscription ) {
    $user_id = $subscription->get_customer_id();

    // Remove pending cancellation flags
    delete_user_meta( $user_id, '_pending_cancellation' );
    delete_user_meta( $user_id, '_access_expires' );

    // Restore full access
    update_user_meta( $user_id, '_has_premium_access', 'yes' );

    // Log the reactivation
    error_log( sprintf(
        'Customer #%d reactivated subscription #%d from pending cancellation',
        $user_id,
        $subscription->get_id()
    ) );

    // Send confirmation email
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'Welcome Back! Your Subscription Is Active',
        'Great news! Your subscription has been reactivated and will continue as normal.'
    );

    // Restore pre-cancellation dates (happens automatically)
    // End date and trial end date are restored from stored meta
}
```

#### Related Hooks
- `woocommerce_subscription_status_pending-cancel`
- `woocommerce_subscription_status_active`

#### Notes
- The end date and trial end date are automatically restored from pre-cancellation values
- Next payment date is automatically recalculated
- Indicates customer changed their mind about cancellation

---

### `woocommerce_subscription_use_pending_cancel`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1952

#### Description
Filters whether the 'pending-cancel' status should be used for subscriptions with prepaid time remaining.

#### Parameters
1. `$use_pending_cancel` (bool) - Whether to use pending cancellation (default: true)

#### Usage Example
```php
add_filter( 'woocommerce_subscription_use_pending_cancel', 'my_control_pending_cancel', 10, 1 );
function my_control_pending_cancel( $use_pending_cancel ) {
    // Disable pending cancellation for all subscriptions
    // Subscriptions will be cancelled immediately instead
    return false;

    // Or conditionally disable based on custom logic
    // For example, only use pending cancel for monthly subscriptions
    global $subscription; // Access current subscription in context
    if ( $subscription && 'month' === $subscription->get_billing_period() ) {
        return true;
    }
    return false;
}
```

#### Related Hooks
- `woocommerce_subscription_status_pending-cancel`

#### Notes
- Default is `true`
- When false, subscriptions cancel immediately instead of using pending-cancel status
- The prepaid term is calculated using `calculate_date( 'end_of_prepaid_term' )`

---

### `woocommerce_subscription_status_active_to_cancelled`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Fires specifically when a subscription transitions from 'active' directly to 'cancelled' status.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_active_to_cancelled', 'my_active_cancelled', 10, 1 );
function my_active_cancelled( $subscription ) {
    // This indicates immediate cancellation from active status
    // (not pending-cancel, which gives customer prepaid time)

    error_log( sprintf(
        'Active subscription #%d immediately cancelled (no pending-cancel)',
        $subscription->get_id()
    ) );

    // Check if cancelled due to max failed payments
    $failed_count = $subscription->get_failed_payment_count();
    if ( $failed_count >= 3 ) {
        $subscription->add_order_note( sprintf(
            'Subscription cancelled after %d failed payment attempts',
            $failed_count
        ) );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_status_cancelled`
- `woocommerce_subscription_max_failed_payments_exceeded`

#### Notes
- Direct cancellation without pending-cancel period
- May occur due to max failed payments exceeded
- Or when `woocommerce_subscription_use_pending_cancel` returns false

---

## 6. Expiration Hooks

### `woocommerce_subscription_status_expired`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:625

#### Description
Fires when a subscription status changes to 'expired'. This occurs when a subscription reaches its natural end date.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_expired', 'my_subscription_expired', 10, 1 );
function my_subscription_expired( $subscription ) {
    $user_id = $subscription->get_customer_id();

    // Revoke access
    delete_user_meta( $user_id, '_has_premium_access' );

    // Log expiration
    $end_date = $subscription->get_date( 'end' );
    error_log( sprintf(
        'Subscription #%d expired on %s',
        $subscription->get_id(),
        $end_date
    ) );

    // Check if subscription had a fixed term
    $billing_period = $subscription->get_billing_period();
    $billing_interval = $subscription->get_billing_interval();

    // Send renewal offer email
    $user = get_user_by( 'id', $user_id );
    wp_mail(
        $user->user_email,
        'Your Subscription Has Expired - Renew Now',
        'Your subscription has ended. Renew now to continue enjoying premium benefits.'
    );

    // Offer discount on renewal (custom logic)
    update_user_meta( $user_id, '_renewal_discount_offered', 'yes' );
}
```

#### Related Hooks
- `woocommerce_subscription_status_{from}_to_expired`
- `woocommerce_scheduled_subscription_expiration`

#### Notes
- Expired status is for natural end (not cancellation)
- Occurs when a fixed-length subscription reaches its end date
- Trial end and next payment dates are automatically deleted
- End date is set to current time if not already set

---

### `woocommerce_subscription_status_active_to_expired`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:635

#### Description
Fires specifically when a subscription transitions from 'active' to 'expired' status.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_status_active_to_expired', 'my_active_expired', 10, 1 );
function my_active_expired( $subscription ) {
    // Natural expiration of an active subscription

    // Calculate total subscription lifetime
    $start_date = $subscription->get_date( 'start' );
    $end_date = $subscription->get_date( 'end' );
    $lifetime_days = ( strtotime( $end_date ) - strtotime( $start_date ) ) / DAY_IN_SECONDS;

    // Calculate total revenue from this subscription
    $total_paid = 0;
    foreach ( $subscription->get_related_orders( 'all', 'renewal' ) as $order ) {
        if ( $order->is_paid() ) {
            $total_paid += $order->get_total();
        }
    }

    // Log subscription lifetime value
    error_log( sprintf(
        'Subscription #%d completed its term: %d days active, $%.2f total revenue',
        $subscription->get_id(),
        round( $lifetime_days ),
        $total_paid
    ) );

    // Send thank you email with resubscribe offer
    $user = get_user_by( 'id', $subscription->get_customer_id() );
    wp_mail(
        $user->user_email,
        'Thank You for Your Subscription',
        sprintf(
            'Thank you for being a subscriber for %d days! We hope you enjoyed our service. Resubscribe now for a special offer.',
            round( $lifetime_days )
        )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_status_expired`

#### Notes
- Natural expiration after active period
- Good place for lifetime value calculations
- Consider offering resubscription incentives

---

## 7. Deletion & Trash Hooks

### `woocommerce_subscription_trashed`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1019

#### Description
Fires when a subscription is moved to the trash. The subscription still exists in the database and can be restored.

#### Parameters
1. `$subscription_id` (int) - The ID of the trashed subscription

#### Usage Example
```php
add_action( 'woocommerce_subscription_trashed', 'my_subscription_trashed', 10, 1 );
function my_subscription_trashed( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return;
    }

    // Log trashing
    error_log( sprintf(
        'Subscription #%d trashed (status was: %s)',
        $subscription_id,
        $subscription->get_status()
    ) );

    // Store pre-trash data for potential restoration
    $subscription->update_meta_data( '_pre_trash_data', array(
        'trashed_at' => current_time( 'mysql' ),
        'trashed_by' => get_current_user_id(),
        'old_status' => $subscription->get_status(),
    ) );
    $subscription->save();

    // Notify admin
    wp_mail(
        get_option( 'admin_email' ),
        'Subscription Trashed',
        sprintf( 'Subscription #%d has been moved to trash.', $subscription_id )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_deleted`
- `trashed_post` (WordPress core)

#### Notes
- Subscription can be restored from trash
- Fires via WordPress `trashed_post` hook
- Subscription status is changed to 'trash'

---

### `woocommerce_subscription_deleted`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1104

#### Description
Fires when a subscription is permanently deleted from the database. This is irreversible.

#### Parameters
1. `$subscription_id` (int) - The ID of the deleted subscription

#### Usage Example
```php
add_action( 'woocommerce_subscription_deleted', 'my_subscription_deleted', 10, 1 );
function my_subscription_deleted( $subscription_id ) {
    // Log permanent deletion
    error_log( sprintf(
        'Subscription #%d permanently deleted from database',
        $subscription_id
    ) );

    // Clean up custom tables or external services
    global $wpdb;
    $wpdb->delete(
        $wpdb->prefix . 'custom_subscription_data',
        array( 'subscription_id' => $subscription_id ),
        array( '%d' )
    );

    // Cancel webhooks or API subscriptions
    if ( function_exists( 'my_external_api_cancel' ) ) {
        my_external_api_cancel( $subscription_id );
    }

    // Note: You cannot access the subscription object here as it's already deleted
    // Store important data before deletion if needed
}
```

#### Related Hooks
- `woocommerce_subscription_trashed`
- `deleted_post` (WordPress core)
- `woocommerce_delete_subscription`

#### Notes
- This is permanent deletion, not trash
- Subscription object cannot be retrieved at this point
- Use for cleanup of related data in custom tables
- Fires via WordPress `deleted_post` hook

---

### `woocommerce_delete_subscription`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wcs-download-handler.php:46

#### Description
Fires before a subscription is permanently deleted. This is triggered at the data store level during the deletion process.

#### Parameters
1. `$subscription_id` (int) - The ID of the subscription being deleted

#### Usage Example
```php
add_action( 'woocommerce_delete_subscription', 'my_before_subscription_deleted', 10, 1 );
function my_before_subscription_deleted( $subscription_id ) {
    // This fires before actual deletion, so we can still access the subscription
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return;
    }

    // Archive important data before deletion
    $archive_data = array(
        'subscription_id' => $subscription_id,
        'customer_id'     => $subscription->get_customer_id(),
        'start_date'      => $subscription->get_date( 'start' ),
        'end_date'        => $subscription->get_date( 'end' ),
        'total_paid'      => $subscription->get_total(),
        'deleted_at'      => current_time( 'mysql' ),
    );

    // Store in custom archive table
    global $wpdb;
    $wpdb->insert(
        $wpdb->prefix . 'deleted_subscriptions_archive',
        $archive_data,
        array( '%d', '%d', '%s', '%s', '%f', '%s' )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_deleted`

#### Notes
- Fires before deletion, so subscription object is still accessible
- Used internally to delete download permissions
- Good for archiving data before permanent deletion

---

## 8. Update Hooks

### `woocommerce_update_subscription`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/data-stores/class-wcs-subscription-data-store-cpt.php:235

#### Description
Fires when a subscription is updated in the database. This happens whenever changes to the subscription are saved.

#### Parameters
1. `$subscription_id` (int) - The ID of the updated subscription
2. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_update_subscription', 'my_subscription_updated', 10, 2 );
function my_subscription_updated( $subscription_id, $subscription ) {
    // Log all subscription updates for audit purposes
    error_log( sprintf(
        'Subscription #%d updated (status: %s)',
        $subscription_id,
        $subscription->get_status()
    ) );

    // Sync with external CRM
    if ( function_exists( 'my_crm_sync' ) ) {
        my_crm_sync( array(
            'subscription_id' => $subscription_id,
            'customer_email'  => $subscription->get_billing_email(),
            'status'          => $subscription->get_status(),
            'next_payment'    => $subscription->get_date( 'next_payment' ),
            'total'           => $subscription->get_total(),
        ) );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_object_updated_props`
- `woocommerce_before_subscription_object_save`

#### Notes
- Fires every time a subscription is saved
- Can fire frequently, so be mindful of performance
- Use for syncing data with external systems

---

### `woocommerce_subscription_object_updated_props`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/data-stores/class-wcs-subscription-data-store-cpt.php:264

#### Description
Fires after subscription properties have been updated in the database. Provides information about which properties were actually changed.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$updated_props` (array) - Array of property names that were updated

#### Usage Example
```php
add_action( 'woocommerce_subscription_object_updated_props', 'my_track_prop_changes', 10, 2 );
function my_track_prop_changes( $subscription, $updated_props ) {
    // Only run if specific properties changed
    if ( in_array( 'billing_period', $updated_props ) || in_array( 'billing_interval', $updated_props ) ) {
        error_log( sprintf(
            'Subscription #%d billing schedule changed: %d %s',
            $subscription->get_id(),
            $subscription->get_billing_interval(),
            $subscription->get_billing_period()
        ) );

        // Recalculate prices or notify customer
        do_action( 'my_subscription_schedule_changed', $subscription );
    }

    // Track payment method changes
    if ( in_array( 'payment_method', $updated_props ) ) {
        $subscription->add_order_note( sprintf(
            'Payment method updated to: %s',
            $subscription->get_payment_method_title()
        ) );
    }
}
```

#### Related Hooks
- `woocommerce_update_subscription`

#### Notes
- Provides granular tracking of what actually changed
- More efficient than checking all properties on every update
- `$updated_props` contains property names, not values

---

### `woocommerce_before_subscription_object_save`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler-customer-notifications.php:51

#### Description
Fires before a subscription object is saved to the database. Allows modification of the subscription or running validation before save.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object (passed by reference)
2. `$data_store` (WC_Data_Store) - The data store handling the save

#### Usage Example
```php
add_action( 'woocommerce_before_subscription_object_save', 'my_before_subscription_save', 10, 2 );
function my_before_subscription_save( $subscription, $data_store ) {
    // Validate custom requirements before save
    $billing_interval = $subscription->get_billing_interval();
    $billing_period = $subscription->get_billing_period();

    // Example: Enforce maximum billing interval
    if ( 'year' === $billing_period && $billing_interval > 1 ) {
        $subscription->set_billing_interval( 1 );
        $subscription->add_order_note(
            'Billing interval adjusted to 1 (maximum for yearly subscriptions)'
        );
    }

    // Add automatic tags based on subscription value
    $total = $subscription->get_total();
    if ( $total > 100 ) {
        $subscription->update_meta_data( '_high_value_subscription', 'yes' );
    } else {
        $subscription->delete_meta_data( '_high_value_subscription' );
    }
}
```

#### Related Hooks
- `woocommerce_update_subscription`
- `woocommerce_subscription_object_updated_props`

#### Notes
- Subscription is passed by reference, so changes affect the save
- Good for validation or automatic adjustments
- Use with caution to avoid unintended modifications

---

### `woocommerce_subscription_date_updated`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1537

#### Description
Fires when a subscription date is updated.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$date_type` (string) - The type of date updated (e.g., 'next_payment', 'trial_end', 'end')
3. `$datetime` (string) - The new datetime value in MySQL format

#### Usage Example
```php
add_action( 'woocommerce_subscription_date_updated', 'my_date_updated', 10, 3 );
function my_date_updated( $subscription, $date_type, $datetime ) {
    // Log important date changes
    if ( 'next_payment' === $date_type ) {
        error_log( sprintf(
            'Next payment date for subscription #%d changed to %s',
            $subscription->get_id(),
            $datetime
        ) );

        // Notify customer if next payment was moved significantly
        $user = get_user_by( 'id', $subscription->get_customer_id() );
        wp_mail(
            $user->user_email,
            'Your Next Payment Date Has Changed',
            sprintf(
                'Your next payment for subscription #%d is now scheduled for %s',
                $subscription->get_id(),
                date_i18n( wc_date_format(), strtotime( $datetime ) )
            )
        );
    }

    if ( 'end' === $date_type ) {
        $subscription->add_order_note( sprintf(
            'Subscription end date updated to %s',
            date_i18n( wc_date_format(), strtotime( $datetime ) )
        ) );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_date_deleted`
- `woocommerce_subscription_can_date_be_updated`

#### Notes
- Fires after the date is updated
- Date types: 'start', 'trial_end', 'next_payment', 'end', 'cancelled', 'last_order_date_created'
- The datetime is in MySQL format (Y-m-d H:i:s)

---

### `woocommerce_subscription_date_deleted`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1580

#### Description
Fires when a subscription date is deleted (set to 0).

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$date_type` (string) - The type of date deleted

#### Usage Example
```php
add_action( 'woocommerce_subscription_date_deleted', 'my_date_deleted', 10, 2 );
function my_date_deleted( $subscription, $date_type ) {
    // Log date deletions
    error_log( sprintf(
        'Date %s deleted from subscription #%d',
        $date_type,
        $subscription->get_id()
    ) );

    // Handle specific date deletions
    if ( 'next_payment' === $date_type ) {
        // Next payment date removed - subscription may be ending or cancelled
        $subscription->add_order_note( 'Next payment date removed - no further payments scheduled' );
    }

    if ( 'trial_end' === $date_type ) {
        // Trial end date removed
        $subscription->add_order_note( 'Trial end date removed' );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_date_updated`

#### Notes
- Only certain dates can be deleted (not 'date_created' or 'start')
- Typically happens during status changes
- Date is set to 0, not actually removed from database

---

### `woocommerce_subscription_can_date_be_updated`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1627

#### Description
Filters whether a specific date type can be updated for a subscription.

#### Parameters
1. `$can_date_be_updated` (bool) - Whether the date can be updated
2. `$date_type` (string) - The type of date being checked
3. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_filter( 'woocommerce_subscription_can_date_be_updated', 'my_control_date_updates', 10, 3 );
function my_control_date_updates( $can_date_be_updated, $date_type, $subscription ) {
    // Prevent next payment date changes for certain subscriptions
    if ( 'next_payment' === $date_type ) {
        // Don't allow date changes for locked subscriptions
        $is_locked = $subscription->get_meta( '_date_locked' );
        if ( 'yes' === $is_locked ) {
            return false;
        }
    }

    // Only allow trial_end changes within first 7 days
    if ( 'trial_end' === $date_type ) {
        $start_timestamp = $subscription->get_time( 'start' );
        $days_since_start = ( time() - $start_timestamp ) / DAY_IN_SECONDS;

        if ( $days_since_start > 7 ) {
            return false;
        }
    }

    return $can_date_be_updated;
}
```

#### Related Hooks
- `woocommerce_subscription_date_updated`

#### Notes
- Return `false` to prevent date updates
- Default logic checks subscription status and payment method capabilities
- Runs before attempting to update the date

---

### `woocommerce_subscription_payment_method_updated`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-change-payment-gateway.php:566

#### Description
Fires when a subscription's payment method is updated.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_payment_method` (string) - The new payment method ID
3. `$old_payment_method` (string) - The old payment method ID

#### Usage Example
```php
add_action( 'woocommerce_subscription_payment_method_updated', 'my_payment_method_updated', 10, 3 );
function my_payment_method_updated( $subscription, $new_payment_method, $old_payment_method ) {
    // Log payment method changes
    error_log( sprintf(
        'Subscription #%d payment method changed from %s to %s',
        $subscription->get_id(),
        $old_payment_method,
        $new_payment_method
    ) );

    // Add note to subscription
    $subscription->add_order_note( sprintf(
        'Payment method updated from %s to %s',
        $subscription->get_payment_method_title( $old_payment_method ),
        $subscription->get_payment_method_title( $new_payment_method )
    ) );

    // Send confirmation email
    $user = get_user_by( 'id', $subscription->get_customer_id() );
    wp_mail(
        $user->user_email,
        'Payment Method Updated',
        sprintf(
            'Your payment method for subscription #%d has been updated to %s',
            $subscription->get_id(),
            $subscription->get_payment_method_title()
        )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_payment_method_updated_to_{gateway}`
- `woocommerce_subscription_payment_method_updated_from_{gateway}`
- `woocommerce_subscriptions_pre_update_payment_method`

#### Notes
- Fires after payment method is successfully updated
- Both old and new payment method IDs are provided
- Use for logging, notifications, or integration with payment gateways

---

### `woocommerce_subscription_payment_method_updated_to_{gateway}`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-change-payment-gateway.php:567

#### Description
Dynamic action hook that fires when a subscription's payment method is updated to a specific gateway. The `{gateway}` is replaced with the payment method ID.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$old_payment_method` (string) - The old payment method ID

#### Usage Example
```php
// When payment method changes to Stripe
add_action( 'woocommerce_subscription_payment_method_updated_to_stripe', 'my_switched_to_stripe', 10, 2 );
function my_switched_to_stripe( $subscription, $old_payment_method ) {
    // Setup Stripe-specific subscription
    error_log( sprintf(
        'Subscription #%d switched to Stripe from %s',
        $subscription->get_id(),
        $old_payment_method
    ) );

    // Verify Stripe customer ID exists
    $stripe_customer_id = $subscription->get_meta( '_stripe_customer_id' );
    if ( empty( $stripe_customer_id ) ) {
        // Create Stripe customer if needed
        // This would integrate with Stripe's API
    }
}

// When payment method changes to PayPal
add_action( 'woocommerce_subscription_payment_method_updated_to_paypal', 'my_switched_to_paypal', 10, 2 );
function my_switched_to_paypal( $subscription, $old_payment_method ) {
    // PayPal-specific setup
    $subscription->add_order_note( 'Payment method changed to PayPal. Customer must approve billing agreement.' );
}
```

#### Related Hooks
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_from_{gateway}`

#### Notes
- Gateway ID is the payment method ID (e.g., 'stripe', 'paypal', 'bacs')
- Use for gateway-specific setup or configuration
- Fires after the general payment method updated hook

---

### `woocommerce_subscription_payment_method_updated_from_{gateway}`

**Type:** Action (Dynamic)
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-change-payment-gateway.php:570

#### Description
Dynamic action hook that fires when a subscription's payment method is updated from a specific gateway. The `{gateway}` is replaced with the old payment method ID.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_payment_method` (string) - The new payment method ID

#### Usage Example
```php
// When payment method changes from Stripe
add_action( 'woocommerce_subscription_payment_method_updated_from_stripe', 'my_switched_from_stripe', 10, 2 );
function my_switched_from_stripe( $subscription, $new_payment_method ) {
    // Cleanup Stripe-specific data
    error_log( sprintf(
        'Subscription #%d switched from Stripe to %s',
        $subscription->get_id(),
        $new_payment_method
    ) );

    // Cancel Stripe subscription if it exists
    $stripe_subscription_id = $subscription->get_meta( '_stripe_subscription_id' );
    if ( $stripe_subscription_id ) {
        // Cancel via Stripe API
        // This would integrate with Stripe's API
        $subscription->delete_meta_data( '_stripe_subscription_id' );
        $subscription->save();
    }
}

// When payment method changes from manual renewal
add_action( 'woocommerce_subscription_payment_method_updated_from_', 'my_switched_from_manual', 10, 2 );
function my_switched_from_manual( $subscription, $new_payment_method ) {
    // Switching from manual to automatic payment
    $subscription->set_requires_manual_renewal( false );
    $subscription->save();

    $subscription->add_order_note(
        'Switched from manual renewal to automatic payment with ' . $new_payment_method
    );
}
```

#### Related Hooks
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_method_updated_to_{gateway}`

#### Notes
- Gateway ID is the old payment method ID
- Use for cleanup of gateway-specific data
- Fires after the general payment method updated hook
- Empty gateway ID ('') indicates manual renewal/no payment method

---

### `woocommerce_subscriptions_pre_update_payment_method`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-change-payment-gateway.php:529

#### Description
Fires before a subscription's payment method is updated.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_payment_method` (string) - The new payment method ID
3. `$old_payment_method` (string) - The current payment method ID

#### Usage Example
```php
add_action( 'woocommerce_subscriptions_pre_update_payment_method', 'my_before_payment_update', 10, 3 );
function my_before_payment_update( $subscription, $new_payment_method, $old_payment_method ) {
    // Validate payment method change
    error_log( sprintf(
        'About to change payment method for subscription #%d from %s to %s',
        $subscription->get_id(),
        $old_payment_method,
        $new_payment_method
    ) );

    // Store pre-update state for potential rollback
    $subscription->update_meta_data( '_pre_payment_change_data', array(
        'old_method'  => $old_payment_method,
        'changed_at'  => current_time( 'mysql' ),
        'changed_by'  => get_current_user_id(),
    ) );
    $subscription->save();

    // Prepare gateway for update
    if ( 'stripe' === $new_payment_method ) {
        // Ensure Stripe is properly initialized
        do_action( 'my_prepare_stripe_for_subscription', $subscription );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_payment_method_updated`

#### Notes
- Fires before the payment method is actually changed
- Use for validation or preparation
- Payment method change can still fail after this hook

---

### `woocommerce_subscription_failing_payment_method_updated`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-change-payment-gateway.php:693

#### Description
Fires when a payment method is updated via the failed renewal order payment flow.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$renewal_order` (WC_Order) - The failed renewal order

#### Usage Example
```php
add_action( 'woocommerce_subscription_failing_payment_method_updated', 'my_failing_payment_updated', 10, 2 );
function my_failing_payment_updated( $subscription, $renewal_order ) {
    // Payment method was updated after a failed renewal
    error_log( sprintf(
        'Payment method updated for subscription #%d after renewal order #%d failed',
        $subscription->get_id(),
        $renewal_order->get_id()
    ) );

    // Add note explaining the recovery
    $subscription->add_order_note( sprintf(
        'Payment method updated to recover from failed renewal order #%d',
        $renewal_order->get_id()
    ) );

    // Attempt to reprocess the failed order with new payment method
    if ( $renewal_order->needs_payment() ) {
        do_action( 'my_retry_renewal_payment', $renewal_order, $subscription );
    }

    // Send notification to customer
    $user = get_user_by( 'id', $subscription->get_customer_id() );
    wp_mail(
        $user->user_email,
        'Payment Method Updated',
        sprintf(
            'Your payment method has been updated. We will retry processing your renewal payment for order #%d',
            $renewal_order->get_id()
        )
    );
}
```

#### Related Hooks
- `woocommerce_subscription_payment_method_updated`
- `woocommerce_subscription_payment_failed`

#### Notes
- Specific to payment recovery flow
- Indicates payment method was changed to fix a failed payment
- Good place to trigger payment retry logic

---

## Additional Payment-Related Lifecycle Hooks

### `woocommerce_subscription_payment_complete`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2049

#### Description
Fires when a payment is successfully completed for a subscription, typically after a renewal order is paid.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_action( 'woocommerce_subscription_payment_complete', 'my_payment_complete', 10, 1 );
function my_payment_complete( $subscription ) {
    // Payment successfully processed
    error_log( sprintf(
        'Payment completed for subscription #%d',
        $subscription->get_id()
    ) );

    // Grant or restore access
    $user_id = $subscription->get_customer_id();
    update_user_meta( $user_id, '_has_premium_access', 'yes' );
    delete_user_meta( $user_id, '_premium_access_suspended' );

    // Reset failed payment counter
    $subscription->update_meta_data( '_consecutive_failed_payments', 0 );
    $subscription->save();

    // If subscription was on-hold, it will be automatically activated
    // Add custom success tracking
    $total_payments = $subscription->get_payment_count();
    if ( $total_payments === 1 ) {
        // First payment
        do_action( 'my_first_subscription_payment', $subscription );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_renewal_payment_complete`
- `woocommerce_subscription_status_active`

#### Notes
- Subscription is typically set to 'active' status after this
- Use for granting/restoring access
- Fires for both initial and renewal payments

---

### `woocommerce_subscription_renewal_payment_complete`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2054

#### Description
Fires when a renewal payment is successfully completed for a subscription.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$last_order` (WC_Order) - The renewal order that was paid

#### Usage Example
```php
add_action( 'woocommerce_subscription_renewal_payment_complete', 'my_renewal_complete', 10, 2 );
function my_renewal_complete( $subscription, $last_order ) {
    // Renewal payment successful
    error_log( sprintf(
        'Renewal payment #%d completed for subscription #%d',
        $last_order->get_id(),
        $subscription->get_id()
    ) );

    // Calculate total revenue from this subscription
    $total_paid = 0;
    foreach ( $subscription->get_related_orders( 'all', array( 'parent', 'renewal' ) ) as $order ) {
        if ( $order->is_paid() ) {
            $total_paid += $order->get_total();
        }
    }

    // Track high-value customers
    if ( $total_paid > 500 ) {
        update_user_meta( $subscription->get_customer_id(), '_high_value_customer', 'yes' );
    }

    // Send thank you email for renewals
    if ( $subscription->get_payment_count() > 1 ) {
        $user = get_user_by( 'id', $subscription->get_customer_id() );
        wp_mail(
            $user->user_email,
            'Thank You for Renewing!',
            sprintf(
                'Thank you for your continued subscription! This is renewal #%d.',
                $subscription->get_payment_count() - 1
            )
        );
    }
}
```

#### Related Hooks
- `woocommerce_subscription_payment_complete`

#### Notes
- Only fires for renewal payments, not initial payments
- The renewal order is paid at this point
- Good for tracking customer lifetime value

---

### `woocommerce_subscription_payment_failed`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2116

#### Description
Fires when a payment fails for a subscription.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$new_status` (string) - The status the subscription will be changed to (typically 'on-hold')

#### Usage Example
```php
add_action( 'woocommerce_subscription_payment_failed', 'my_payment_failed', 10, 2 );
function my_payment_failed( $subscription, $new_status ) {
    // Payment failed
    $failed_count = $subscription->get_failed_payment_count();

    error_log( sprintf(
        'Payment failed for subscription #%d (failure #%d). New status: %s',
        $subscription->get_id(),
        $failed_count,
        $new_status
    ) );

    // Implement dunning management
    if ( $failed_count === 1 ) {
        // First failure - friendly reminder
        do_action( 'my_send_payment_retry_email', $subscription, 'first' );
    } elseif ( $failed_count === 2 ) {
        // Second failure - more urgent
        do_action( 'my_send_payment_retry_email', $subscription, 'second' );
    } elseif ( $failed_count >= 3 ) {
        // Third or more - final warning
        do_action( 'my_send_payment_retry_email', $subscription, 'final' );
    }

    // Track failed payment reasons
    $last_order = $subscription->get_last_order( 'all', 'renewal' );
    if ( $last_order ) {
        $failure_reason = $last_order->get_meta( '_payment_failure_reason' );
        if ( $failure_reason ) {
            $subscription->update_meta_data( '_last_payment_failure_reason', $failure_reason );
            $subscription->save();
        }
    }
}
```

#### Related Hooks
- `woocommerce_subscription_renewal_payment_failed`
- `woocommerce_subscription_max_failed_payments_exceeded`

#### Notes
- Subscription is typically set to 'on-hold' after payment failure
- Failed payment count is automatically tracked
- Use for dunning management and payment retry logic

---

### `woocommerce_subscription_renewal_payment_failed`

**Type:** Action
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2119

#### Description
Fires when a renewal payment fails for a subscription.

#### Parameters
1. `$subscription` (WC_Subscription) - The subscription object
2. `$related_order` (WC_Order) - The failed renewal order

#### Usage Example
```php
add_action( 'woocommerce_subscription_renewal_payment_failed', 'my_renewal_failed', 10, 2 );
function my_renewal_failed( $subscription, $related_order ) {
    // Renewal payment failed
    error_log( sprintf(
        'Renewal payment failed for subscription #%d (order #%d)',
        $subscription->get_id(),
        $related_order->get_id()
    ) );

    // Get failure details from order
    $failure_message = $related_order->get_status_message();
    $payment_method = $subscription->get_payment_method_title();

    // Send specific renewal failure email
    $user = get_user_by( 'id', $subscription->get_customer_id() );
    wp_mail(
        $user->user_email,
        'Renewal Payment Failed',
        sprintf(
            'Your renewal payment failed for subscription #%d. Payment method: %s. Error: %s. Please update your payment information.',
            $subscription->get_id(),
            $payment_method,
            $failure_message
        )
    );

    // Suggest payment method update
    $change_payment_url = $subscription->get_view_order_url() . '#change-payment-method';
    $subscription->add_order_note( sprintf(
        'Renewal payment failed. Customer should update payment method: %s',
        $change_payment_url
    ) );
}
```

#### Related Hooks
- `woocommerce_subscription_payment_failed`

#### Notes
- Specifically for renewal payment failures
- The renewal order is set to 'failed' status
- Good place for detailed renewal failure handling

---

### `woocommerce_subscription_max_failed_payments_exceeded`

**Type:** Filter
**File:** plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2105

#### Description
Filters whether the maximum number of failed payments has been exceeded. Return `true` to force cancellation.

#### Parameters
1. `$max_exceeded` (bool) - Whether max failed payments is exceeded (default: false)
2. `$subscription` (WC_Subscription) - The subscription object

#### Usage Example
```php
add_filter( 'woocommerce_subscription_max_failed_payments_exceeded', 'my_check_max_failures', 10, 2 );
function my_check_max_failures( $max_exceeded, $subscription ) {
    // Get failed payment count
    $failed_count = $subscription->get_failed_payment_count();

    // Custom logic based on subscription value
    $subscription_total = $subscription->get_total();

    if ( $subscription_total > 100 ) {
        // High-value subscriptions get more chances
        if ( $failed_count >= 5 ) {
            return true; // Cancel after 5 failures
        }
    } else {
        // Standard subscriptions
        if ( $failed_count >= 3 ) {
            return true; // Cancel after 3 failures
        }
    }

    // Or base on billing period
    $billing_period = $subscription->get_billing_period();
    if ( 'day' === $billing_period && $failed_count >= 2 ) {
        // Daily subscriptions - cancel quickly
        return true;
    }

    return $max_exceeded;
}
```

#### Related Hooks
- `woocommerce_subscription_payment_failed`

#### Notes
- Return `true` to cancel the subscription immediately
- Default behavior is to set subscription to on-hold, not cancel
- Use for custom dunning/cancellation policies

---

## Summary Table

| Category | Hook Name | Type | Fires When |
|----------|-----------|------|------------|
| **Creation** | `wcs_create_subscription` | Action | After subscription created and saved |
| | `wcs_created_subscription` | Filter | Before `wcs_create_subscription` action |
| | `woocommerce_new_subscription` | Action | Data store level subscription creation |
| | `woocommerce_new_subscription_data` | Filter | Before post data inserted |
| **Status Change** | `woocommerce_subscription_pre_update_status` | Action | Before status update attempt |
| | `woocommerce_subscription_status_{status}` | Action | When transitioning to specific status |
| | `woocommerce_subscription_status_{from}_to_{to}` | Action | Specific status transition |
| | `woocommerce_subscription_status_updated` | Action | After any status change |
| | `woocommerce_subscription_status_changed` | Action | After status change (WC format) |
| | `woocommerce_subscription_unable_to_update_status` | Action | When status update fails |
| | `woocommerce_can_subscription_be_updated_to` | Filter | Controls if status change allowed |
| **Activation** | `woocommerce_subscription_activation_next_payment_not_recalculated` | Action | Activation without date recalc |
| | `woocommerce_subscription_activation_next_payment_date_threshold` | Filter | Controls date recalc threshold |
| **Suspension** | `woocommerce_subscription_status_on-hold` | Action | When suspended |
| | `woocommerce_subscription_status_on-hold_to_active` | Action | Reactivation from suspension |
| **Cancellation** | `woocommerce_subscription_status_cancelled` | Action | When cancelled |
| | `woocommerce_subscription_status_pending-cancel` | Action | Pending cancellation |
| | `woocommerce_subscription_status_pending-cancel_to_active` | Action | Reactivation from pending cancel |
| | `woocommerce_subscription_use_pending_cancel` | Filter | Controls pending cancel usage |
| **Expiration** | `woocommerce_subscription_status_expired` | Action | When expired |
| **Deletion** | `woocommerce_subscription_trashed` | Action | Moved to trash |
| | `woocommerce_subscription_deleted` | Action | Permanently deleted |
| | `woocommerce_delete_subscription` | Action | Before permanent deletion |
| **Update** | `woocommerce_update_subscription` | Action | After subscription updated |
| | `woocommerce_subscription_object_updated_props` | Action | After props updated |
| | `woocommerce_before_subscription_object_save` | Action | Before save |
| | `woocommerce_subscription_date_updated` | Action | Date updated |
| | `woocommerce_subscription_date_deleted` | Action | Date deleted |
| | `woocommerce_subscription_can_date_be_updated` | Filter | Controls date updates |
| **Payment Method** | `woocommerce_subscriptions_pre_update_payment_method` | Action | Before payment method update |
| | `woocommerce_subscription_payment_method_updated` | Action | After payment method updated |
| | `woocommerce_subscription_payment_method_updated_to_{gateway}` | Action | To specific gateway |
| | `woocommerce_subscription_payment_method_updated_from_{gateway}` | Action | From specific gateway |
| | `woocommerce_subscription_failing_payment_method_updated` | Action | Updated via failed payment flow |
| **Payment** | `woocommerce_subscription_payment_complete` | Action | Payment successful |
| | `woocommerce_subscription_renewal_payment_complete` | Action | Renewal payment successful |
| | `woocommerce_subscription_payment_failed` | Action | Payment failed |
| | `woocommerce_subscription_renewal_payment_failed` | Action | Renewal payment failed |
| | `woocommerce_subscription_max_failed_payments_exceeded` | Filter | Controls cancellation on failures |

---

## Best Practices

### 1. Hook Priority
- Use priority 10 (default) for most hooks
- Use priority < 10 to run before internal processing
- Use priority > 10 to run after internal processing

### 2. Performance Considerations
- Avoid heavy operations in frequently-fired hooks like `woocommerce_update_subscription`
- Cache results when possible
- Use transients for expensive operations

### 3. Error Handling
```php
add_action( 'woocommerce_subscription_status_active', 'my_handler', 10, 1 );
function my_handler( $subscription ) {
    try {
        // Your code here
    } catch ( Exception $e ) {
        error_log( 'Error in subscription hook: ' . $e->getMessage() );
        // Don't let errors break subscription processing
    }
}
```

### 4. Check Subscription Validity
```php
add_action( 'some_subscription_hook', 'my_handler', 10, 1 );
function my_handler( $subscription_id_or_object ) {
    $subscription = wcs_get_subscription( $subscription_id_or_object );

    if ( ! $subscription ) {
        return; // Always validate
    }

    // Your code here
}
```

### 5. Use Specific Hooks When Possible
- Prefer `woocommerce_subscription_status_active` over checking status in `woocommerce_subscription_status_updated`
- Use dynamic hooks like `woocommerce_subscription_status_{from}_to_{to}` for specific transitions

### 6. Logging and Debugging
```php
// Enable debug logging
add_action( 'woocommerce_subscription_status_updated', 'my_debug_logger', 10, 3 );
function my_debug_logger( $subscription, $new_status, $old_status ) {
    if ( defined( 'WP_DEBUG' ) && WP_DEBUG ) {
        error_log( sprintf(
            'Subscription #%d: %s -> %s',
            $subscription->get_id(),
            $old_status,
            $new_status
        ) );
    }
}
```

---

## Version History

- **2025-11-21:** Initial comprehensive documentation
- Covers WooCommerce Subscriptions Core (plugin/woocommerce-subscriptions/)
- All hooks verified in source code

---

## Additional Resources

- [WooCommerce Subscriptions Documentation](https://woocommerce.com/document/subscriptions/)
- [WooCommerce Subscriptions Developer Documentation](https://github.com/woocommerce/woocommerce-subscriptions)
- Source Files:
  - `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php`
  - `plugin/woocommerce-subscriptions/includes/core/wcs-functions.php`
  - `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php`
  - `plugin/woocommerce-subscriptions/includes/core/data-stores/class-wcs-subscription-data-store-cpt.php`
