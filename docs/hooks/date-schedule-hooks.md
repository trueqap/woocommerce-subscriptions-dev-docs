# Date and Schedule Hooks Reference

Complete guide to all date and schedule-related hooks in WooCommerce Subscriptions. These hooks are critical for managing subscription lifecycles, payment scheduling, trials, and expirations.

## Table of Contents

1. [Date Type Hooks](#date-type-hooks)
2. [Date Getting Hooks](#date-getting-hooks)
3. [Date Updating Hooks](#date-updating-hooks)
4. [Date Calculation Hooks](#date-calculation-hooks)
5. [Schedule Hooks (WP-Cron)](#schedule-hooks)
6. [Next Payment Date Hooks](#next-payment-date-hooks)
7. [Trial Date Hooks](#trial-date-hooks)
8. [Expiration Date Hooks](#expiration-date-hooks)
9. [Notification Hooks](#notification-hooks)

---

## Date Type Hooks

### woocommerce_subscription_dates

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:352`

Filters the array of subscription date types displayed in the admin area.

**Parameters:**
- `array $dates` - Array of date types with labels

**Returns:** `array`

**When It Fires:**
Called when retrieving the list of valid subscription date types for display and validation.

**Default Date Types:**
- `start` - Start Date
- `trial_end` - Trial End
- `next_payment` - Next Payment
- `last_payment` - Last Order Date
- `cancelled` - Cancelled Date
- `end` - End Date

**Example:**

```php
/**
 * Add custom date types to subscriptions
 */
add_filter( 'woocommerce_subscription_dates', 'add_custom_subscription_dates' );
function add_custom_subscription_dates( $dates ) {
    // Add a custom date type
    $dates['custom_review_date'] = __( 'Review Date', 'my-plugin' );

    return $dates;
}
```

**Related Hooks:**
- `woocommerce_subscription_valid_date_types`
- `wcs_display_date_type`

**Usage Notes:**
- Use this to add custom date tracking to subscriptions
- Custom dates require additional storage via meta data
- Don't remove core date types as it may break functionality

---

### woocommerce_subscription_valid_date_types

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:2962`

Filters valid date types for a subscription object. Used for validation and internal operations.

**Parameters:**
- `array $date_types` - Array of valid date type keys

**Returns:** `array`

**When It Fires:**
Called when a subscription object initializes its valid date types.

**Example:**

```php
/**
 * Add custom date type for validation
 */
add_filter( 'woocommerce_subscription_valid_date_types', 'add_custom_valid_date_types' );
function add_custom_valid_date_types( $date_types ) {
    // Add custom date type to validation
    $date_types[] = 'custom_milestone';

    return $date_types;
}
```

**Related Hooks:**
- `woocommerce_subscription_dates`
- `woocommerce_subscription_can_date_be_updated`

---

### wcs_display_date_type

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:373`

Controls whether a specific date type should be displayed in the admin area.

**Parameters:**
- `bool $display_date_type` - Whether to display the date type
- `string $date_type` - The date type key
- `WC_Subscription $subscription` - The subscription object

**Returns:** `bool`

**When It Fires:**
Called when rendering subscription dates in the admin area.

**Example:**

```php
/**
 * Hide next payment date for manually renewed subscriptions
 */
add_filter( 'wcs_display_date_type', 'hide_manual_next_payment', 10, 3 );
function hide_manual_next_payment( $display, $date_type, $subscription ) {
    if ( 'next_payment' === $date_type && $subscription->is_manual() ) {
        return false;
    }

    return $display;
}
```

**Related Hooks:**
- `woocommerce_subscription_dates`

---

### woocommerce_subscription_date_meta_key_prefix

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:388`

Filters the meta key prefix used for storing subscription dates.

**Parameters:**
- `string $meta_key` - The meta key (default: `_schedule_{date_type}`)
- `string $date_type` - The date type

**Returns:** `string`

**When It Fires:**
Called when constructing the meta key for storing or retrieving a subscription date.

**Example:**

```php
/**
 * Customize meta key storage for custom date types
 */
add_filter( 'woocommerce_subscription_date_meta_key_prefix', 'custom_date_meta_key', 10, 2 );
function custom_date_meta_key( $meta_key, $date_type ) {
    if ( 'custom_milestone' === $date_type ) {
        return '_custom_milestone_date';
    }

    return $meta_key;
}
```

---

### woocommerce_subscriptions_date_types_to_schedule

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/abstracts/abstract-wcs-scheduler.php:33`

Filters which date types should have scheduled actions in the Action Scheduler.

**Parameters:**
- `array $date_types` - Array of date type keys to schedule

**Returns:** `array`

**When It Fires:**
Called during scheduler initialization to determine which dates trigger cron events.

**Default Scheduled Types:**
- `trial_end`
- `next_payment`
- `end`
- `payment_retry`

**Example:**

```php
/**
 * Add custom date type to scheduling system
 */
add_filter( 'woocommerce_subscriptions_date_types_to_schedule', 'schedule_custom_dates' );
function schedule_custom_dates( $date_types ) {
    // Add custom date to action scheduler
    $date_types[] = 'custom_review_date';

    return $date_types;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_scheduled_action_hook`
- `woocommerce_subscription_date_updated`

**Usage Notes:**
- Only add dates that need automated actions
- Ensure corresponding action hooks exist
- Consider performance impact of additional scheduled actions

---

## Date Getting Hooks

### woocommerce_subscription_get_{date_type}_date

**Type:** Filter (Dynamic)
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1203`

Filters a specific subscription date when retrieved. The hook name is dynamic based on the date type.

**Dynamic Hook Names:**
- `woocommerce_subscription_get_start_date`
- `woocommerce_subscription_get_trial_end_date`
- `woocommerce_subscription_get_next_payment_date`
- `woocommerce_subscription_get_end_date`
- `woocommerce_subscription_get_cancelled_date`
- `woocommerce_subscription_get_date_created_date`
- `woocommerce_subscription_get_last_order_date_created_date`
- `woocommerce_subscription_get_date_paid_date`
- `woocommerce_subscription_get_date_completed_date`

**Parameters:**
- `string|int $date` - The date in MySQL format or 0 if not set
- `WC_Subscription $subscription` - The subscription object
- `string $timezone` - The timezone ('gmt' or 'site')

**Returns:** `string|int`

**When It Fires:**
Called every time a subscription date is retrieved via `$subscription->get_date()`.

**Example:**

```php
/**
 * Modify next payment date display for specific subscriptions
 */
add_filter( 'woocommerce_subscription_get_next_payment_date', 'modify_next_payment_display', 10, 3 );
function modify_next_payment_display( $date, $subscription, $timezone ) {
    // Adjust date for specific product categories
    if ( $subscription->has_product_from_category( 'monthly-box' ) ) {
        // Force next payment to first of month
        if ( $date > 0 ) {
            $timestamp = wcs_date_to_time( $date );
            $adjusted = strtotime( 'first day of next month 00:00:00', $timestamp );
            $date = gmdate( 'Y-m-d H:i:s', $adjusted );
        }
    }

    return $date;
}
```

**Related Hooks:**
- `woocommerce_subscription_date_to_display`
- `woocommerce_subscription_calculated_{date_type}_date`

**Usage Notes:**
- Return MySQL format: 'YYYY-MM-DD HH:MM:SS'
- Return 0 or empty string if date not set
- Changes here affect all date retrieval throughout the system
- Be cautious as this affects scheduling and billing

---

### woocommerce_subscription_date_to_display

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1397`

Filters the formatted date string displayed to users in the admin and frontend.

**Parameters:**
- `string $date_to_display` - The formatted date string
- `string $date_type` - The type of date being displayed
- `WC_Subscription $subscription` - The subscription object

**Returns:** `string`

**When It Fires:**
Called when formatting a date for display via `$subscription->get_date_to_display()`.

**Default Formats:**
- Dates within 1 week: "In X days" or "X days ago"
- Other dates: Site's date format
- Unset dates: "-" or specific messages like "Not yet ended"

**Example:**

```php
/**
 * Customize date display format
 */
add_filter( 'woocommerce_subscription_date_to_display', 'custom_date_display', 10, 3 );
function custom_date_display( $date_to_display, $date_type, $subscription ) {
    // Add visual indicators for urgent renewals
    if ( 'next_payment' === $date_type ) {
        $timestamp = $subscription->get_time( 'next_payment' );
        $days_until = floor( ( $timestamp - time() ) / DAY_IN_SECONDS );

        if ( $days_until <= 3 && $days_until > 0 ) {
            $date_to_display = '⚠️ ' . $date_to_display . ' (Urgent)';
        }
    }

    return $date_to_display;
}
```

**Related Hooks:**
- `woocommerce_subscription_get_{date_type}_date`

**Usage Notes:**
- This only affects display, not actual date values
- Safe to add HTML/formatting for admin display
- Used in My Account, emails, and admin screens

---

## Date Updating Hooks

### woocommerce_subscription_date_updated

**Type:** Action
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1537`

Fires after a subscription date has been successfully updated.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `string $date_type` - The type of date that was updated
- `string $datetime` - The new date value in MySQL format (UTC)

**When It Fires:**
Called immediately after a date is saved to the database via `$subscription->update_dates()` or `$subscription->flexible_update_dates()`.

**Example:**

```php
/**
 * Log date changes and notify customer of next payment updates
 */
add_action( 'woocommerce_subscription_date_updated', 'log_subscription_date_changes', 10, 3 );
function log_subscription_date_changes( $subscription, $date_type, $datetime ) {
    // Log the date change
    $subscription->add_order_note( sprintf(
        'Date updated: %s changed to %s',
        $date_type,
        $datetime
    ) );

    // Send email notification for next payment changes
    if ( 'next_payment' === $date_type ) {
        $customer_email = $subscription->get_billing_email();
        $formatted_date = $subscription->get_date_to_display( 'next_payment' );

        wp_mail(
            $customer_email,
            'Your Next Payment Date Has Changed',
            sprintf( 'Your next payment is now scheduled for: %s', $formatted_date )
        );
    }
}
```

**Related Hooks:**
- `woocommerce_subscription_date_deleted`
- `woocommerce_subscription_can_date_be_updated`

**Usage Notes:**
- Hook into Action Scheduler updates occur via abstract scheduler class
- Date is already saved when this fires
- Use this for logging, notifications, or cascading updates
- The `$datetime` parameter is in MySQL format (UTC timezone)

---

### woocommerce_subscription_date_deleted

**Type:** Action
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1580`

Fires after a subscription date has been deleted.

**Parameters:**
- `WC_Subscription $subscription` - The subscription object
- `string $date_type` - The type of date that was deleted

**When It Fires:**
Called after a date is removed via `$subscription->delete_date()`.

**Example:**

```php
/**
 * Clean up custom data when dates are deleted
 */
add_action( 'woocommerce_subscription_date_deleted', 'cleanup_on_date_deletion', 10, 2 );
function cleanup_on_date_deletion( $subscription, $date_type ) {
    // Clear related custom meta when next payment is removed
    if ( 'next_payment' === $date_type ) {
        $subscription->delete_meta_data( '_custom_payment_reminder_sent' );
        $subscription->delete_meta_data( '_custom_pre_payment_preparation' );
        $subscription->save();

        // Log the removal
        $subscription->add_order_note( 'Next payment date removed - custom data cleared.' );
    }
}
```

**Related Hooks:**
- `woocommerce_subscription_date_updated`
- `woocommerce_subscription_status_updated`

**Usage Notes:**
- Date is already deleted from database when this fires
- Cannot delete `start` or `date_created` dates
- Triggers scheduler updates automatically

---

### woocommerce_subscription_can_date_be_updated

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1627`

Determines if a specific date type can be updated for a subscription.

**Parameters:**
- `bool $can_date_be_updated` - Whether the date can be updated
- `string $date_type` - The type of date
- `WC_Subscription $subscription` - The subscription object

**Returns:** `bool`

**When It Fires:**
Called before attempting to update a date to validate if the operation is allowed.

**Default Rules:**
- `start`/`date_created`: Only if subscription is auto-draft or pending
- `trial_end`: Only if less than 2 payments made, not ended, and payment method supports changes
- `next_payment`/`end`: Only if not ended and payment method supports changes
- `last_order_date_created`: Always allowed

**Example:**

```php
/**
 * Allow administrators to update any date regardless of status
 */
add_filter( 'woocommerce_subscription_can_date_be_updated', 'allow_admin_date_updates', 10, 3 );
function allow_admin_date_updates( $can_update, $date_type, $subscription ) {
    // Allow admins to override date restrictions
    if ( current_user_can( 'manage_woocommerce' ) ) {
        // Still prevent start date changes for active subscriptions
        if ( in_array( $date_type, array( 'start', 'date_created' ) ) ) {
            return $subscription->has_status( array( 'auto-draft', 'pending' ) );
        }

        return true;
    }

    return $can_update;
}
```

**Related Hooks:**
- `woocommerce_subscription_date_updated`

**Usage Notes:**
- Return `false` to prevent date changes
- Use with caution as it can break billing logic
- Check subscription status and payment gateway capabilities

---

## Date Calculation Hooks

### woocommerce_subscription_calculated_{date_type}_date

**Type:** Filter (Dynamic)
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1688`

Filters a calculated subscription date. Used when dates need to be recalculated (e.g., after renewal or reactivation).

**Dynamic Hook Names:**
- `woocommerce_subscription_calculated_next_payment_date`
- `woocommerce_subscription_calculated_trial_end_date`
- `woocommerce_subscription_calculated_end_of_prepaid_term_date`

**Parameters:**
- `string|int $date` - The calculated date in MySQL format or 0
- `WC_Subscription $subscription` - The subscription object

**Returns:** `string|int`

**When It Fires:**
Called by `$subscription->calculate_date()` when a new date needs to be computed based on subscription schedule.

**Example:**

```php
/**
 * Adjust calculated next payment date for business days only
 */
add_filter( 'woocommerce_subscription_calculated_next_payment_date', 'business_days_only_payment', 10, 2 );
function business_days_only_payment( $date, $subscription ) {
    if ( empty( $date ) || 0 === $date ) {
        return $date;
    }

    // Convert to timestamp
    $timestamp = wcs_date_to_time( $date );

    // If it falls on weekend, move to next Monday
    $day_of_week = date( 'w', $timestamp );
    if ( 0 === $day_of_week ) { // Sunday
        $timestamp = strtotime( '+1 day', $timestamp );
    } elseif ( 6 === $day_of_week ) { // Saturday
        $timestamp = strtotime( '+2 days', $timestamp );
    }

    // Convert back to MySQL format
    return gmdate( 'Y-m-d H:i:s', $timestamp );
}
```

**Related Hooks:**
- `wcs_calculate_next_payment_from_last_payment`
- `woocommerce_subscription_activation_next_payment_date_threshold`

**Usage Notes:**
- Called during subscription reactivation, renewals, and status changes
- Return MySQL format: 'YYYY-MM-DD HH:MM:SS'
- Return 0 to indicate no date should be set
- Critical for maintaining correct billing schedules

---

### wcs_calculate_next_payment_from_last_payment

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1750`

Controls whether next payment calculation should use the last payment date or preserve the current billing schedule.

**Parameters:**
- `bool $calculate_from_last_payment` - Whether to calculate from last payment (default: true)
- `WC_Subscription $subscription` - The subscription object

**Returns:** `bool`

**When It Fires:**
Called during `calculate_next_payment_date()` to determine the base date for calculation.

**Calculation Logic:**
- `true`: Uses last payment date (ensures full billing period after late payments)
- `false`: Uses current next payment date (preserves specific billing day)

**Example:**

```php
/**
 * Preserve billing day regardless of when payment was received
 * Useful for subscriptions that must bill on specific days (e.g., 1st of month)
 */
add_filter( 'wcs_calculate_next_payment_from_last_payment', 'preserve_billing_schedule', 10, 2 );
function preserve_billing_schedule( $calculate_from_last, $subscription ) {
    // Check if subscription has specific billing day requirement
    $preserve_schedule = $subscription->get_meta( '_preserve_billing_day', true );

    if ( 'yes' === $preserve_schedule ) {
        // Don't calculate from last payment - preserve the schedule
        return false;
    }

    return $calculate_from_last;
}
```

**Related Hooks:**
- `woocommerce_subscription_calculated_next_payment_date`

**Usage Notes:**
- Related to [woocommerce-subscriptions-preserve-billing-schedule](https://github.com/woocommerce/woocommerce-subscriptions-preserve-billing-schedule)
- `false` = preserves billing day but customer may get less than full billing period if they paid late
- `true` = gives customer full billing period but may shift billing day
- Carefully consider business requirements before changing

---

### woocommerce_subscription_activation_next_payment_date_threshold

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:534`

Controls the minimum time threshold before a subscription's next payment date is recalculated upon activation.

**Parameters:**
- `int $threshold` - Time threshold in seconds (default: 2 hours)
- `int $stored_next_payment` - Current next payment timestamp
- `string $old_status` - The previous subscription status
- `WC_Subscription $subscription` - The subscription object

**Returns:** `int`

**When It Fires:**
Called when activating a subscription to determine if the next payment date needs recalculation.

**Example:**

```php
/**
 * Increase threshold to 24 hours for annual subscriptions
 */
add_filter( 'woocommerce_subscription_activation_next_payment_date_threshold', 'custom_activation_threshold', 10, 4 );
function custom_activation_threshold( $threshold, $stored_next_payment, $old_status, $subscription ) {
    // Use longer threshold for annual subscriptions
    if ( 'year' === $subscription->get_billing_period() ) {
        return DAY_IN_SECONDS; // 24 hours
    }

    return $threshold;
}
```

**Related Hooks:**
- `woocommerce_subscription_activation_next_payment_not_recalculated`

**Usage Notes:**
- Prevents recalculation if next payment is more than threshold in future
- Helps avoid issues with daylight savings time
- Lower values = more aggressive recalculation
- Higher values = more preservation of scheduled dates

---

### woocommerce_subscription_activation_next_payment_not_recalculated

**Type:** Action
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:545`

Fires when a subscription is activated but the next payment date was NOT recalculated.

**Parameters:**
- `int $stored_next_payment` - The existing next payment timestamp
- `string $old_status` - The previous subscription status
- `WC_Subscription $subscription` - The subscription object

**When It Fires:**
Called when activating a subscription if the next payment date is sufficiently in the future and doesn't require recalculation.

**Example:**

```php
/**
 * Log when next payment dates are preserved
 */
add_action( 'woocommerce_subscription_activation_next_payment_not_recalculated', 'log_preserved_date', 10, 3 );
function log_preserved_date( $stored_next_payment, $old_status, $subscription ) {
    $subscription->add_order_note( sprintf(
        'Subscription activated from %s status. Next payment date preserved: %s',
        $old_status,
        date( 'Y-m-d H:i:s', $stored_next_payment )
    ) );
}
```

**Related Hooks:**
- `woocommerce_subscription_activation_next_payment_date_threshold`

---

## Schedule Hooks

### woocommerce_subscriptions_scheduled_action_hook

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler.php:206`

Filters the Action Scheduler hook name for a specific date type.

**Parameters:**
- `string $hook` - The action hook name
- `string $date_type` - The date type ('next_payment', 'trial_end', 'end', 'payment_retry')

**Returns:** `string`

**When It Fires:**
Called when scheduling or unscheduling subscription events in Action Scheduler.

**Default Hook Mappings:**
- `next_payment` → `woocommerce_scheduled_subscription_payment`
- `trial_end` → `woocommerce_scheduled_subscription_trial_end`
- `end` (active) → `woocommerce_scheduled_subscription_expiration`
- `end` (pending-cancel) → `woocommerce_scheduled_subscription_end_of_prepaid_term`
- `payment_retry` → `woocommerce_scheduled_subscription_payment_retry`

**Example:**

```php
/**
 * Use custom action hook for specific subscription types
 */
add_filter( 'woocommerce_subscriptions_scheduled_action_hook', 'custom_scheduled_hooks', 10, 2 );
function custom_scheduled_hooks( $hook, $date_type ) {
    // Use different hook for premium subscriptions
    if ( 'next_payment' === $date_type ) {
        // Check if we're dealing with a premium subscription
        // Note: subscription object not available in filter, need to check elsewhere
        $hook = 'my_plugin_custom_payment_hook';
    }

    return $hook;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_scheduled_action_args`
- `woocommerce_subscriptions_scheduled_action_priority`

**Usage Notes:**
- Changing these affects when events fire
- Ensure you hook into the custom action name
- Used for advanced integrations only

---

### woocommerce_subscriptions_scheduled_action_args

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler.php:227`

Filters the arguments passed to scheduled actions.

**Parameters:**
- `array $action_args` - The action arguments
- `string $date_type` - The date type
- `WC_Subscription $subscription` - The subscription object

**Returns:** `array`

**When It Fires:**
Called when scheduling actions to determine what arguments to pass to the action hook.

**Default Arguments:**
- For most dates: `array( 'subscription_id' => $id )`
- For `payment_retry`: `array( 'order_id' => $last_renewal_order_id )`

**Example:**

```php
/**
 * Add custom data to scheduled action arguments
 */
add_filter( 'woocommerce_subscriptions_scheduled_action_args', 'add_custom_action_args', 10, 3 );
function add_custom_action_args( $action_args, $date_type, $subscription ) {
    // Add customer ID for easier processing
    if ( in_array( $date_type, array( 'next_payment', 'trial_end' ) ) ) {
        $action_args['customer_id'] = $subscription->get_customer_id();
        $action_args['billing_period'] = $subscription->get_billing_period();
    }

    return $action_args;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_scheduled_action_hook`

**Usage Notes:**
- Keep arguments minimal for performance
- Arguments are serialized in database
- Must accept these arguments in action callbacks

---

### woocommerce_subscriptions_scheduled_action_priority

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler.php:246`

Filters the priority of subscription-related scheduled actions.

**Parameters:**
- `int $priority` - The action priority (default: 1)
- `string $action_hook` - The action hook name

**Returns:** `int`

**When It Fires:**
Called when scheduling actions (requires Action Scheduler 3.6.0+).

**Example:**

```php
/**
 * Increase priority for payment actions
 */
add_filter( 'woocommerce_subscriptions_scheduled_action_priority', 'prioritize_payments', 10, 2 );
function prioritize_payments( $priority, $action_hook ) {
    // Give payment events highest priority
    if ( 'woocommerce_scheduled_subscription_payment' === $action_hook ) {
        return 1; // Higher priority (lower number)
    }

    // Lower priority for expiration events
    if ( 'woocommerce_scheduled_subscription_expiration' === $action_hook ) {
        return 10;
    }

    return $priority;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_scheduled_action_hook`

**Usage Notes:**
- Lower numbers = higher priority
- Default is 1 (highest priority)
- Only works with Action Scheduler 3.6.0+
- Use to control execution order of concurrent events

---

## Next Payment Date Hooks

### woocommerce_subscription_next_payment_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1450`
**Status:** Deprecated in 2.0 - Use `woocommerce_subscription_get_next_payment_date` instead

Filters the next payment date retrieved via deprecated function.

**Parameters:**
- `string|int $next_payment` - The next payment date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID
- `string $type` - Format type ('mysql' or 'timestamp')

**Returns:** `string|int`

**Example:**

```php
// DO NOT USE - Deprecated hook shown for reference only
add_filter( 'woocommerce_subscription_next_payment_date', 'modify_legacy_next_payment', 10, 4 );
function modify_legacy_next_payment( $next_payment, $subscription_key, $user_id, $type ) {
    // Deprecated - use woocommerce_subscription_get_next_payment_date instead
    return $next_payment;
}
```

**Migration Path:**

```php
// Old way (deprecated)
$next_payment = WC_Subscriptions_Manager::get_next_payment_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$next_payment = $subscription->get_date( 'next_payment' );
```

---

### woocommerce_subscription_set_next_payment_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1475`
**Status:** Deprecated in 2.0

Filters the result of setting next payment date via deprecated function.

**Parameters:**
- `bool $result` - Whether the date was updated
- `string $new_date` - The new date value
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `bool`

**Migration Path:**

```php
// Old way (deprecated)
WC_Subscriptions_Manager::set_next_payment_date( $subscription_key, $user_id, $next_payment );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$subscription->update_dates( array( 'next_payment' => $next_payment ) );
$subscription->save();
```

---

### woocommerce_subscription_last_payment_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1492`
**Status:** Deprecated in 2.0

Filters the last payment date retrieved via deprecated function.

**Parameters:**
- `string|int $last_payment_date` - The last payment date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID
- `string $type` - Format type ('mysql' or 'timestamp')

**Returns:** `string|int`

**Migration Path:**

```php
// Old way (deprecated)
$last_payment = WC_Subscriptions_Manager::get_last_payment_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$last_payment = $subscription->get_date( 'last_order_date_paid' );
// or
$last_payment = $subscription->get_date( 'last_order_date_created' );
```

---

### woocommerce_subscriptions_calculated_next_payment_date

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-order.php:2253`

Filters the calculated next payment date for a subscription product in an order.

**Parameters:**
- `string $next_payment` - The calculated next payment date
- `WC_Order $order` - The order object
- `int $product_id` - The product ID
- `string $type` - Return type ('mysql' or 'timestamp')
- `string $from_date` - The date to calculate from
- `string $from_date_param` - Original from_date parameter

**Returns:** `string`

**When It Fires:**
Called when calculating the next payment date for a subscription product at checkout.

**Example:**

```php
/**
 * Delay first payment for new subscriptions
 */
add_filter( 'woocommerce_subscriptions_calculated_next_payment_date', 'delay_first_payment', 10, 6 );
function delay_first_payment( $next_payment, $order, $product_id, $type, $from_date, $from_date_param ) {
    // Add 7 days grace period for first payment of new subscriptions
    if ( wcs_order_contains_subscription( $order, 'parent' ) ) {
        $timestamp = wcs_date_to_time( $next_payment );
        $timestamp += ( 7 * DAY_IN_SECONDS );
        $next_payment = gmdate( 'Y-m-d H:i:s', $timestamp );
    }

    return $next_payment;
}
```

**Related Hooks:**
- `woocommerce_subscription_calculated_next_payment_date`

---

## Trial Date Hooks

### woocommerce_subscription_trial_ended

**Type:** Action
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:227`

Fires when a subscription's trial period ends.

**Parameters:**
- `int $subscription_id` - The subscription ID

**When It Fires:**
Called by the Action Scheduler when the trial end date is reached via the `woocommerce_scheduled_subscription_trial_end` scheduled action.

**Example:**

```php
/**
 * Send trial end notification and offer discount
 */
add_action( 'woocommerce_subscription_trial_ended', 'handle_trial_end' );
function handle_trial_end( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    if ( ! $subscription ) {
        return;
    }

    // Add note to subscription
    $subscription->add_order_note( 'Trial period ended. First payment due soon.' );

    // Send custom email to customer
    $customer_email = $subscription->get_billing_email();
    $next_payment_date = $subscription->get_date_to_display( 'next_payment' );

    wp_mail(
        $customer_email,
        'Your Trial Period Has Ended',
        sprintf(
            'Your trial period has ended. Your first payment of %s will be charged on %s.',
            $subscription->get_total(),
            $next_payment_date
        )
    );

    // Optional: Apply discount to first payment
    $subscription->set_meta_data( '_first_payment_discount', '10' );
    $subscription->save();
}
```

**Related Hooks:**
- `woocommerce_subscription_get_trial_end_date`
- `woocommerce_subscription_trial_expiration_date`

**Usage Notes:**
- Subscription is still active at this point
- Next payment will be charged according to schedule
- Use for conversion optimization activities
- Can modify subscription before first payment

---

### woocommerce_subscription_trial_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1537`
**Status:** Deprecated in 2.0

Filters the trial expiration date retrieved via deprecated function.

**Parameters:**
- `string|int $trial_end_date` - The trial end date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID
- `string $type` - Format type ('mysql' or 'timestamp')

**Returns:** `string|int`

**Migration Path:**

```php
// Old way (deprecated)
$trial_end = WC_Subscriptions_Manager::get_trial_expiration_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$trial_end = $subscription->get_date( 'trial_end' );
```

---

### woocommerce_subscriptions_set_trial_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1555`
**Status:** Deprecated in 2.0

Filters the result of setting trial expiration date via deprecated function.

**Parameters:**
- `bool $result` - Whether the date was updated
- `string $new_date` - The new date value
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `bool`

**Migration Path:**

```php
// Old way (deprecated)
WC_Subscriptions_Manager::set_trial_expiration_date( $subscription_key, $user_id, $trial_end );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$subscription->update_dates( array( 'trial_end' => $trial_end ) );
$subscription->save();
```

---

### woocommerce_subscription_calculated_trial_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1572`
**Status:** Deprecated in 2.0

Filters the calculated trial expiration date via deprecated function.

**Parameters:**
- `string|int $trial_end` - The calculated trial end date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `string|int`

**Migration Path:**

```php
// Old way (deprecated)
$trial_end = WC_Subscriptions_Manager::calculate_trial_expiration_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$trial_end = $subscription->calculate_date( 'trial_end' );
```

---

### woocommerce_subscriptions_product_trial_length

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-product.php:532`

Filters the trial length for a subscription product.

**Parameters:**
- `int $trial_length` - The trial length (number of periods)
- `WC_Product $product` - The product object

**Returns:** `int`

**When It Fires:**
Called when retrieving trial length via `WC_Subscriptions_Product::get_trial_length()`.

**Example:**

```php
/**
 * Offer extended trial for specific user roles
 */
add_filter( 'woocommerce_subscriptions_product_trial_length', 'extend_trial_for_vips', 10, 2 );
function extend_trial_for_vips( $trial_length, $product ) {
    // Double trial period for VIP customers
    if ( is_user_logged_in() && current_user_can( 'vip_customer' ) ) {
        $trial_length = $trial_length * 2;
    }

    return $trial_length;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_trial_period`
- `woocommerce_subscriptions_product_trial_expiration_date`

---

### woocommerce_subscriptions_product_trial_period

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-product.php:543`

Filters the trial period for a subscription product.

**Parameters:**
- `string $trial_period` - The trial period ('day', 'week', 'month', 'year')
- `WC_Product $product` - The product object

**Returns:** `string`

**When It Fires:**
Called when retrieving trial period via `WC_Subscriptions_Product::get_trial_period()`.

**Example:**

```php
/**
 * Convert all week-based trials to day-based
 */
add_filter( 'woocommerce_subscriptions_product_trial_period', 'normalize_trial_periods', 10, 2 );
function normalize_trial_periods( $trial_period, $product ) {
    // Standardize on days for easier calculation
    if ( 'week' === $trial_period ) {
        // Note: You'd also need to adjust the length via the trial_length filter
        return 'day';
    }

    return $trial_period;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_trial_length`

---

### woocommerce_subscriptions_product_trial_expiration_date

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-product.php:700`

Filters the calculated trial expiration date for a subscription product.

**Parameters:**
- `string $trial_expiration_date` - The trial end date in MySQL format
- `WC_Product $product` - The product object
- `string $from_date` - The date to calculate from

**Returns:** `string`

**When It Fires:**
Called when calculating trial expiration via `WC_Subscriptions_Product::get_trial_expiration_date()`.

**Example:**

```php
/**
 * Ensure trial ends on a specific day of week
 */
add_filter( 'woocommerce_subscriptions_product_trial_expiration_date', 'trial_ends_on_monday', 10, 3 );
function trial_ends_on_monday( $trial_expiration_date, $product, $from_date ) {
    if ( empty( $trial_expiration_date ) ) {
        return $trial_expiration_date;
    }

    $timestamp = wcs_date_to_time( $trial_expiration_date );
    $day_of_week = date( 'w', $timestamp );

    // If not Monday (1), move to next Monday
    if ( 1 !== $day_of_week ) {
        $days_until_monday = ( 1 - $day_of_week + 7 ) % 7;
        $timestamp = strtotime( "+{$days_until_monday} days", $timestamp );
    }

    return gmdate( 'Y-m-d H:i:s', $timestamp );
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_trial_length`
- `woocommerce_subscriptions_product_trial_period`

---

### woocommerce_subscriptions_cart_trial_length

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-cart.php:1816`

Filters the trial length for subscription items in the cart.

**Parameters:**
- `int $trial_length` - The trial length

**Returns:** `int`

**When It Fires:**
Called when calculating cart trial length.

**Example:**

```php
/**
 * Add bonus trial days during promotion
 */
add_filter( 'woocommerce_subscriptions_cart_trial_length', 'add_bonus_trial_days' );
function add_bonus_trial_days( $trial_length ) {
    // Add 7 bonus days during promotional period
    $promotion_active = get_option( 'extended_trial_promotion', false );

    if ( $promotion_active && $trial_length > 0 ) {
        // Only add if there's already a trial
        return $trial_length + 7;
    }

    return $trial_length;
}
```

---

### woocommerce_subscriptions_cart_trial_period

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-cart.php:1842`

Filters the trial period for subscription items in the cart.

**Parameters:**
- `string $trial_period` - The trial period ('day', 'week', 'month', 'year')

**Returns:** `string`

**When It Fires:**
Called when calculating cart trial period.

**Example:**

```php
/**
 * Override trial period display
 */
add_filter( 'woocommerce_subscriptions_cart_trial_period', 'custom_cart_trial_period' );
function custom_cart_trial_period( $trial_period ) {
    // You can modify or validate the trial period here
    return $trial_period;
}
```

---

### woocommerce_subscription_trial_line_items

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/wcs-functions.php:742`

Filters line items that have a trial period.

**Parameters:**
- `array $trial_items` - Array of line items with trials
- `int $subscription_id` - The subscription ID

**Returns:** `array`

**When It Fires:**
Called when retrieving trial line items from a subscription.

**Example:**

```php
/**
 * Exclude certain products from trial calculation
 */
add_filter( 'woocommerce_subscription_trial_line_items', 'filter_trial_items', 10, 2 );
function filter_trial_items( $trial_items, $subscription_id ) {
    foreach ( $trial_items as $item_id => $item ) {
        $product_id = $item->get_product_id();

        // Remove non-eligible products from trial items
        if ( get_post_meta( $product_id, '_no_trial_allowed', true ) === 'yes' ) {
            unset( $trial_items[ $item_id ] );
        }
    }

    return $trial_items;
}
```

---

### woocommerce_subscriptions_all_cart_items_have_free_trial

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-cart.php:596`

Filters whether all items in the cart have a free trial.

**Parameters:**
- `bool $all_items_have_free_trial` - Whether all items have free trial

**Returns:** `bool`

**When It Fires:**
Called when checking if cart items have trials, affects initial payment calculation.

**Example:**

```php
/**
 * Override trial detection for specific scenarios
 */
add_filter( 'woocommerce_subscriptions_all_cart_items_have_free_trial', 'override_trial_check' );
function override_trial_check( $all_have_trial ) {
    // Force no trial for guest checkouts
    if ( ! is_user_logged_in() ) {
        return false;
    }

    return $all_have_trial;
}
```

---

## Expiration Date Hooks

### woocommerce_subscription_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1393`
**Status:** Deprecated in 2.0

Filters the expiration date retrieved via deprecated function.

**Parameters:**
- `string|int $expiration_date` - The expiration date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `string|int`

**Migration Path:**

```php
// Old way (deprecated)
$expiration = WC_Subscriptions_Manager::get_subscription_expiration_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$expiration = $subscription->get_date( 'end' );
```

---

### woocommerce_subscriptions_set_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1412`
**Status:** Deprecated in 2.0

Filters the result of setting expiration date via deprecated function.

**Parameters:**
- `bool $result` - Whether the date was updated
- `string $new_date` - The new date value
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `bool`

**Migration Path:**

```php
// Old way (deprecated)
WC_Subscriptions_Manager::set_expiration_date( $subscription_key, $user_id, $expiration_date );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$subscription->update_dates( array( 'end' => $expiration_date ) );
$subscription->save();
```

---

### woocommerce_subscription_calculated_expiration_date (Deprecated)

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-manager.php:1433`
**Status:** Deprecated in 2.0

Filters the calculated expiration date via deprecated function.

**Parameters:**
- `string|int $expiration_date` - The calculated expiration date
- `string $subscription_key` - The subscription key
- `int $user_id` - The user ID

**Returns:** `string|int`

**Migration Path:**

```php
// Old way (deprecated)
$expiration = WC_Subscriptions_Manager::calculate_subscription_expiration_date( $subscription_key );

// New way
$subscription = wcs_get_subscription( $subscription_id );
$expiration = $subscription->get_date( 'end' );
// Note: End date is set at subscription creation, not calculated
```

---

### woocommerce_subscriptions_product_expiration_date

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscriptions-product.php:670`

Filters the calculated expiration date for a subscription product.

**Parameters:**
- `string $expiration_date` - The expiration date in MySQL format
- `WC_Product $product` - The product object
- `string $from_date` - The date to calculate from

**Returns:** `string`

**When It Fires:**
Called when calculating product expiration via `WC_Subscriptions_Product::get_expiration_date()`.

**Example:**

```php
/**
 * Add grace period to expiration dates
 */
add_filter( 'woocommerce_subscriptions_product_expiration_date', 'add_expiration_grace_period', 10, 3 );
function add_expiration_grace_period( $expiration_date, $product, $from_date ) {
    if ( empty( $expiration_date ) || 0 === $expiration_date ) {
        return $expiration_date;
    }

    // Add 7 day grace period before expiration
    $timestamp = wcs_date_to_time( $expiration_date );
    $timestamp += ( 7 * DAY_IN_SECONDS );

    return gmdate( 'Y-m-d H:i:s', $timestamp );
}
```

**Related Hooks:**
- `woocommerce_subscription_get_end_date`

---

### woocommerce_subscription_use_pending_cancel

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wc-subscription.php:1952`

Controls whether subscriptions should use the pending-cancel status.

**Parameters:**
- `bool $use_pending_cancel` - Whether to use pending-cancel (default: true)

**Returns:** `bool`

**When It Fires:**
Called when canceling a subscription to determine if it should go to pending-cancel or be canceled immediately.

**Example:**

```php
/**
 * Disable pending cancellation for specific subscriptions
 */
add_filter( 'woocommerce_subscription_use_pending_cancel', 'disable_pending_cancel_for_monthly' );
function disable_pending_cancel_for_monthly( $use_pending_cancel ) {
    // Get current subscription from context
    $subscription = wcs_get_subscription( get_query_var( 'subscription', 0 ) );

    if ( $subscription && 'month' === $subscription->get_billing_period() ) {
        // Cancel monthly subscriptions immediately
        return false;
    }

    return $use_pending_cancel;
}
```

**Related Hooks:**
- `woocommerce_subscription_calculated_end_of_prepaid_term_date`
- `woocommerce_subscription_status_updated`

**Usage Notes:**
- Pending-cancel allows customers to use paid time
- `false` = immediate cancellation
- `true` = cancel at end of prepaid term
- Affects refund policies and customer experience

---

## Notification Hooks

### woocommerce_subscription_customer_notification_time_offset

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler-customer-notifications.php:98`

Filters the time offset between a subscription event and its related customer notification.

**Parameters:**
- `int $time_offset` - Time offset in seconds (default: 3 days)
- `WC_Subscription $subscription` - The subscription object
- `string $notification_type` - Type: 'trial_end', 'next_payment', or 'end'

**Returns:** `int`

**When It Fires:**
Called when scheduling customer notification emails for subscription events.

**Example:**

```php
/**
 * Customize notification timing based on subscription value
 */
add_filter( 'woocommerce_subscription_customer_notification_time_offset', 'custom_notification_timing', 10, 3 );
function custom_notification_timing( $time_offset, $subscription, $notification_type ) {
    // Send earlier notifications for high-value subscriptions
    if ( $subscription->get_total() >= 100 ) {
        // 7 days notice for premium subscriptions
        return 7 * DAY_IN_SECONDS;
    }

    // 1 day notice for low-value subscriptions
    if ( $subscription->get_total() < 20 ) {
        return DAY_IN_SECONDS;
    }

    // Default 3 days
    return $time_offset;
}
```

**Related Hooks:**
- `woocommerce_subscription_valid_customer_notification_types`

**Usage Notes:**
- Value in seconds (e.g., `3 * DAY_IN_SECONDS` = 3 days)
- Notifications sent before the actual event
- Site-wide setting can be overridden per subscription
- Used for renewal reminders, trial ending, and expiration notices

---

### woocommerce_subscription_valid_customer_notification_types

**Type:** Filter
**Location:** `plugin/woocommerce-subscriptions/includes/core/class-wcs-action-scheduler-customer-notifications.php:518`

Filters which notification types should be scheduled for a subscription.

**Parameters:**
- `array $notifications` - Array of notification types
- `WC_Subscription $subscription` - The subscription object

**Returns:** `array`

**When It Fires:**
Called when determining which notification emails to schedule for a subscription.

**Possible Notification Types:**
- `next_payment` - Renewal reminder (if next payment date set and in future, after trial)
- `trial_end` - Trial ending notification (if trial date set and in future)
- `end` - Expiration notification (if end date set and in future)

**Example:**

```php
/**
 * Disable specific notifications for subscription types
 */
add_filter( 'woocommerce_subscription_valid_customer_notification_types', 'customize_notifications', 10, 2 );
function customize_notifications( $notifications, $subscription ) {
    // Disable renewal reminders for annual subscriptions
    if ( 'year' === $subscription->get_billing_period() ) {
        $notifications = array_diff( $notifications, array( 'next_payment' ) );
    }

    // Only send expiration notices for expiring subscriptions
    if ( ! $subscription->get_date( 'end' ) ) {
        $notifications = array_diff( $notifications, array( 'end' ) );
    }

    // Add custom notification type
    if ( $subscription->has_status( 'pending-cancel' ) ) {
        $notifications[] = 'pending_cancellation';
    }

    return $notifications;
}
```

**Related Hooks:**
- `woocommerce_subscription_customer_notification_time_offset`

**Usage Notes:**
- Empty array = no notifications
- Custom types require custom email templates
- Notifications auto-scheduled when subscription dates updated
- Respects notification settings in admin

---

## Common Patterns and Best Practices

### Date Format Standards

All subscription dates use MySQL datetime format in UTC timezone:

```php
// Correct format
$date = '2025-01-15 14:30:00';

// Convert timestamp to date
$timestamp = time();
$date = gmdate( 'Y-m-d H:i:s', $timestamp );

// Convert date to timestamp
$date = '2025-01-15 14:30:00';
$timestamp = wcs_date_to_time( $date );
```

### Safe Date Updates

Always update dates using the subscription object methods:

```php
// Correct way
$subscription = wcs_get_subscription( $subscription_id );
$subscription->update_dates( array(
    'next_payment' => '2025-02-01 00:00:00',
    'end' => '2026-01-01 00:00:00'
) );
$subscription->save();

// Wrong way - don't update meta directly
update_post_meta( $subscription_id, '_schedule_next_payment', $date );
```

### Timezone Handling

Dates are stored in UTC but can be retrieved in site timezone:

```php
// Get date in UTC (for calculations)
$date_utc = $subscription->get_date( 'next_payment', 'gmt' );

// Get date in site timezone (for display)
$date_site = $subscription->get_date( 'next_payment', 'site' );

// Get formatted display string
$date_display = $subscription->get_date_to_display( 'next_payment' );
```

### Checking Date Values

Always check if dates are set before using:

```php
// Check if date exists
$next_payment = $subscription->get_date( 'next_payment' );
if ( 0 !== $next_payment && ! empty( $next_payment ) ) {
    // Date is set, safe to use
    $timestamp = wcs_date_to_time( $next_payment );
}

// Check if date is in the future
$next_payment_time = $subscription->get_time( 'next_payment' );
if ( $next_payment_time > current_time( 'timestamp', true ) ) {
    // Date is in the future
}
```

### Modifying Scheduled Actions

When changing dates, Action Scheduler automatically updates:

```php
// This automatically reschedules the payment action
$subscription->update_dates( array(
    'next_payment' => '2025-03-01 00:00:00'
) );
$subscription->save();

// To manually check scheduled actions
$next_scheduled = as_next_scheduled_action(
    'woocommerce_scheduled_subscription_payment',
    array( 'subscription_id' => $subscription->get_id() )
);
```

### Date Calculation Helpers

Use built-in functions for date math:

```php
// Add time to a date
$next_month = wcs_add_time( 1, 'month', $from_timestamp );

// Add months (handles end-of-month correctly)
$next_month = wcs_add_months( $from_timestamp, 1 );

// Estimate periods between dates
$periods = wcs_estimate_periods_between( $start, $end, 'month' );

// Get days in billing cycle
$days = wcs_get_days_in_cycle( 'month', 2 ); // 2 months
```

### Performance Considerations

```php
// Good - single date retrieval
$next_payment = $subscription->get_date( 'next_payment' );

// Better - batch date retrieval when needed multiple times
$dates = array(
    'start' => $subscription->get_date( 'start' ),
    'trial_end' => $subscription->get_date( 'trial_end' ),
    'next_payment' => $subscription->get_date( 'next_payment' ),
    'end' => $subscription->get_date( 'end' )
);

// Best - use timestamps for comparisons
$next_payment_time = $subscription->get_time( 'next_payment' );
$current_time = current_time( 'timestamp', true );
if ( $next_payment_time < $current_time ) {
    // Date has passed
}
```

### Error Handling

Always validate dates before updating:

```php
// Check if date can be updated
if ( ! $subscription->can_date_be_updated( 'next_payment' ) ) {
    throw new Exception( 'Cannot update next payment date for this subscription' );
}

// Validate date format
if ( ! wcs_is_datetime_mysql_format( $date_string ) ) {
    throw new Exception( 'Invalid date format' );
}

// Update with error handling
try {
    $subscription->update_dates( array(
        'next_payment' => $date_string
    ) );
    $subscription->save();
} catch ( Exception $e ) {
    // Handle error
    error_log( 'Failed to update subscription date: ' . $e->getMessage() );
}
```

---

## Migration Guide

### From Subscription Key to Subscription Object

Old code using subscription keys:

```php
// OLD WAY (Deprecated)
$subscription_key = 'order_123_product_456';
$next_payment = WC_Subscriptions_Manager::get_next_payment_date( $subscription_key );
WC_Subscriptions_Manager::set_next_payment_date( $subscription_key, 0, $new_date );
```

New code using subscription objects:

```php
// NEW WAY
$subscription = wcs_get_subscription( $subscription_id );
$next_payment = $subscription->get_date( 'next_payment' );
$subscription->update_dates( array( 'next_payment' => $new_date ) );
$subscription->save();
```

### Date Type Name Changes

Some date types have been renamed or clarified:

- `last_payment` → `last_order_date_created` or `last_order_date_paid`
- `expiration` → `end`
- `trial_expiration` → `trial_end`
- `start_date` → `start` or `date_created`

### Hook Updates

Many hooks have been updated or renamed:

```php
// Old hook (deprecated)
add_filter( 'woocommerce_subscription_next_payment_date', 'my_function', 10, 4 );

// New hook (current)
add_filter( 'woocommerce_subscription_get_next_payment_date', 'my_function', 10, 3 );
```

---

## Complete Working Examples

### Example 1: Custom Billing Day for All Subscriptions

Force all subscriptions to bill on the 1st of the month:

```php
/**
 * Force next payment to first of month
 */
add_filter( 'woocommerce_subscription_calculated_next_payment_date', 'force_first_of_month_billing', 10, 2 );
function force_first_of_month_billing( $date, $subscription ) {
    if ( empty( $date ) || 0 === $date ) {
        return $date;
    }

    // Only for monthly and multi-month subscriptions
    $period = $subscription->get_billing_period();
    if ( 'month' !== $period ) {
        return $date;
    }

    // Get timestamp and adjust to first of next month
    $timestamp = wcs_date_to_time( $date );
    $adjusted = strtotime( 'first day of next month 00:00:00', $timestamp );

    // Return in MySQL format
    return gmdate( 'Y-m-d H:i:s', $adjusted );
}
```

### Example 2: Send Custom Notification Before Trial Ends

```php
/**
 * Send email 2 days before trial ends
 */
add_action( 'init', 'schedule_custom_trial_reminders' );
function schedule_custom_trial_reminders() {
    add_action( 'woocommerce_subscription_date_updated', 'schedule_trial_reminder', 10, 3 );
}

function schedule_trial_reminder( $subscription, $date_type, $datetime ) {
    if ( 'trial_end' !== $date_type ) {
        return;
    }

    $trial_end_time = wcs_date_to_time( $datetime );
    $reminder_time = $trial_end_time - ( 2 * DAY_IN_SECONDS );

    // Only schedule if in future
    if ( $reminder_time > time() ) {
        as_schedule_single_action(
            $reminder_time,
            'custom_trial_ending_reminder',
            array( 'subscription_id' => $subscription->get_id() ),
            'custom_reminders'
        );
    }
}

add_action( 'custom_trial_ending_reminder', 'send_trial_ending_email' );
function send_trial_ending_email( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );
    if ( ! $subscription ) {
        return;
    }

    $email = $subscription->get_billing_email();
    $first_payment_date = $subscription->get_date_to_display( 'next_payment' );
    $amount = $subscription->get_total();

    wp_mail(
        $email,
        'Your Free Trial Ends Soon',
        sprintf(
            'Your trial ends in 2 days. Your first payment of %s will be charged on %s.',
            wc_price( $amount ),
            $first_payment_date
        )
    );
}
```

### Example 3: Prevent Weekend Payments

```php
/**
 * Move weekend payments to Monday
 */
add_filter( 'woocommerce_subscription_calculated_next_payment_date', 'no_weekend_payments', 10, 2 );
function no_weekend_payments( $date, $subscription ) {
    if ( empty( $date ) || 0 === $date ) {
        return $date;
    }

    $timestamp = wcs_date_to_time( $date );
    $day_of_week = date( 'N', $timestamp ); // 1=Monday, 7=Sunday

    // Move Saturday to Monday
    if ( 6 === $day_of_week ) {
        $timestamp = strtotime( '+2 days', $timestamp );
    }
    // Move Sunday to Monday
    elseif ( 7 === $day_of_week ) {
        $timestamp = strtotime( '+1 day', $timestamp );
    }

    return gmdate( 'Y-m-d H:i:s', $timestamp );
}
```

### Example 4: Log All Date Changes

```php
/**
 * Comprehensive date change logging
 */
add_action( 'woocommerce_subscription_date_updated', 'log_all_date_changes', 10, 3 );
function log_all_date_changes( $subscription, $date_type, $datetime ) {
    $old_date = $subscription->get_meta( "_old_{$date_type}", true );

    // Store log entry
    $log_entry = array(
        'date_type' => $date_type,
        'old_value' => $old_date,
        'new_value' => $datetime,
        'changed_at' => current_time( 'mysql', true ),
        'changed_by' => get_current_user_id(),
    );

    // Add to subscription meta
    $logs = $subscription->get_meta( '_date_change_log', true );
    if ( ! is_array( $logs ) ) {
        $logs = array();
    }
    $logs[] = $log_entry;
    $subscription->update_meta_data( '_date_change_log', $logs );
    $subscription->save();

    // Add order note
    $subscription->add_order_note(
        sprintf(
            'Date changed: %s from %s to %s',
            $date_type,
            $old_date ? $old_date : 'not set',
            $datetime
        )
    );
}
```

### Example 5: Grace Period Before Expiration

```php
/**
 * Add grace period when subscription would expire
 */
add_filter( 'woocommerce_subscription_get_end_date', 'add_grace_period_to_expiration', 10, 3 );
function add_grace_period_to_expiration( $date, $subscription, $timezone ) {
    // Only add grace period if subscription is active
    if ( ! $subscription->has_status( 'active' ) ) {
        return $date;
    }

    // Only if expiration is set
    if ( empty( $date ) || 0 === $date ) {
        return $date;
    }

    // Check if grace period already applied
    if ( $subscription->get_meta( '_grace_period_applied', true ) === 'yes' ) {
        return $date;
    }

    // Add 7 day grace period
    $timestamp = wcs_date_to_time( $date );
    $grace_timestamp = $timestamp + ( 7 * DAY_IN_SECONDS );

    // Mark as applied
    $subscription->update_meta_data( '_grace_period_applied', 'yes' );
    $subscription->save();

    return gmdate( 'Y-m-d H:i:s', $grace_timestamp );
}
```

---

## Debugging Tips

### View Scheduled Actions

Check what's scheduled for a subscription:

```php
function debug_subscription_schedule( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    echo '<h3>Subscription Dates:</h3>';
    echo 'Next Payment: ' . $subscription->get_date( 'next_payment' ) . '<br>';
    echo 'Trial End: ' . $subscription->get_date( 'trial_end' ) . '<br>';
    echo 'End: ' . $subscription->get_date( 'end' ) . '<br>';

    echo '<h3>Scheduled Actions:</h3>';
    $actions = array(
        'payment' => 'woocommerce_scheduled_subscription_payment',
        'trial_end' => 'woocommerce_scheduled_subscription_trial_end',
        'expiration' => 'woocommerce_scheduled_subscription_expiration',
    );

    foreach ( $actions as $label => $hook ) {
        $next_run = as_next_scheduled_action(
            $hook,
            array( 'subscription_id' => $subscription_id )
        );

        if ( $next_run ) {
            echo $label . ': ' . date( 'Y-m-d H:i:s', $next_run ) . '<br>';
        } else {
            echo $label . ': Not scheduled<br>';
        }
    }
}
```

### Log Date Calculations

Add debugging to date calculations:

```php
add_filter( 'woocommerce_subscription_calculated_next_payment_date', 'debug_date_calculation', 999, 2 );
function debug_date_calculation( $date, $subscription ) {
    error_log( sprintf(
        'Subscription #%d: Calculated next payment = %s (Period: %s, Interval: %d)',
        $subscription->get_id(),
        $date,
        $subscription->get_billing_period(),
        $subscription->get_billing_interval()
    ) );

    return $date;
}
```

---

## Performance Optimization

### Batch Date Updates

When updating multiple dates, use single save:

```php
// Good - single save
$subscription->update_dates( array(
    'next_payment' => $next_payment,
    'end' => $end_date,
    'trial_end' => $trial_end
) );
$subscription->save();

// Bad - multiple saves
$subscription->update_dates( array( 'next_payment' => $next_payment ) );
$subscription->save();
$subscription->update_dates( array( 'end' => $end_date ) );
$subscription->save();
```

### Cache Date Values

If using dates multiple times:

```php
// Cache dates for reuse
$dates = array(
    'start' => $subscription->get_time( 'start' ),
    'next_payment' => $subscription->get_time( 'next_payment' ),
    'end' => $subscription->get_time( 'end' )
);

// Use cached values
if ( $dates['next_payment'] > $dates['end'] ) {
    // Logic here
}
```

---

## Related Documentation

- [Subscription Lifecycle Hooks](./subscription-lifecycle-hooks.md)
- [Renewal Hooks](./renewal-hooks.md)
- [Payment Transaction Hooks](./payment-transaction-hooks.md)
- [Action Scheduler Documentation](https://actionscheduler.org/)

---

**Last Updated:** 2025-01-21
**Document Version:** 1.0.0
**WooCommerce Subscriptions Version:** 7.7.0+
