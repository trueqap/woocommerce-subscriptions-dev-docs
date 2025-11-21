# WooCommerce Subscriptions Display & Formatting Hooks

Comprehensive documentation for all display and formatting hooks in WooCommerce Subscriptions.

## Table of Contents

1. [Price Display Hooks](#price-display-hooks)
2. [Subscription Display Hooks](#subscription-display-hooks)
3. [Status Display Hooks](#status-display-hooks)
4. [Date Formatting Hooks](#date-formatting-hooks)
5. [Cart/Checkout Display Hooks](#cartcheckout-display-hooks)
6. [My Account Display Hooks](#my-account-display-hooks)
7. [Order Display Hooks](#order-display-hooks)

---

## Price Display Hooks

### woocommerce_subscription_price_string

**Type:** Filter
**Location:** `includes/core/wcs-formatting-functions.php:227`

**Description:**
Filters the formatted subscription price string after all price components (recurring amount, interval, period, length, trial, sign-up fee) have been assembled.

**Parameters:**
- `$subscription_string` (string) - The formatted price string (e.g., "$15 up front then $10 / month for 12 months")
- `$subscription_details` (array) - Array of subscription pricing details including:
  - `initial_amount` (string) - Initial payment amount
  - `initial_description` (string) - Description of initial payment (default: "up front")
  - `recurring_amount` (string) - Recurring payment amount
  - `subscription_interval` (int) - Billing interval (default: 1)
  - `subscription_period` (string) - Billing period (day/week/month/year)
  - `subscription_length` (int) - Total subscription length (0 for indefinite)
  - `trial_length` (int) - Trial period length
  - `trial_period` (string) - Trial period type
  - `is_synced` (bool) - Whether subscription is synchronized
  - `synchronised_payment_day` (int) - Day for synchronized payments

**Fires:**
When generating a price string for display in product pages, cart, checkout, and admin areas.

**Example:**
```php
/**
 * Customize subscription price display
 * Add custom messaging or modify the format
 */
add_filter( 'woocommerce_subscription_price_string', 'custom_subscription_price_format', 10, 2 );
function custom_subscription_price_format( $subscription_string, $subscription_details ) {
    // Add a "Save X%" badge for products with trials
    if ( $subscription_details['trial_length'] > 0 ) {
        $subscription_string .= ' <span class="trial-badge">FREE TRIAL!</span>';
    }

    // Emphasize recurring amount
    if ( ! empty( $subscription_details['recurring_amount'] ) ) {
        $subscription_string = str_replace(
            $subscription_details['recurring_amount'],
            '<strong class="recurring-price">' . $subscription_details['recurring_amount'] . '</strong>',
            $subscription_string
        );
    }

    return $subscription_string;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_price_string`
- `woocommerce_subscription_price_string_details`

**Usage Notes:**
- This hook fires for both product-level and subscription-level price strings
- The string includes HTML markup and should be properly escaped when displayed
- Use this for display-only changes; do not modify actual prices here

---

### woocommerce_subscriptions_product_price_string

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-product.php:425`

**Description:**
Filters the price string for a specific subscription product, allowing customization of how subscription pricing is displayed on product pages.

**Parameters:**
- `$subscription_string` (string) - The formatted price string with HTML span wrapper
- `$product` (WC_Product) - The subscription product object
- `$include` (array) - Array of flags indicating what to include:
  - `tax_calculation` (string) - Tax display mode ('incl'/'excl')
  - `subscription_price` (bool) - Include price
  - `subscription_period` (bool) - Include billing period
  - `subscription_length` (bool) - Include subscription length
  - `sign_up_fee` (bool) - Include sign-up fee
  - `trial_length` (bool) - Include trial period

**Fires:**
When displaying subscription product prices throughout the shop.

**Example:**
```php
/**
 * Modify product price string based on product type
 */
add_filter( 'woocommerce_subscriptions_product_price_string', 'modify_product_price_display', 10, 3 );
function modify_product_price_display( $subscription_string, $product, $include ) {
    // Add category-specific messaging
    if ( has_term( 'premium', 'product_cat', $product->get_id() ) ) {
        $subscription_string .= ' <span class="premium-badge">Premium</span>';
    }

    // Highlight annual subscriptions
    if ( WC_Subscriptions_Product::get_period( $product ) === 'year'
         && WC_Subscriptions_Product::get_interval( $product ) === 1 ) {
        $subscription_string = '<div class="annual-savings">' . $subscription_string . '</div>';
    }

    return $subscription_string;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_price_string_inclusions`
- `woocommerce_get_price_html`

**Usage Notes:**
- Called during product display only (not cart or checkout)
- Includes wrapper `<span class="subscription-details">` element
- Sign-up fees and trial periods are automatically formatted

---

### woocommerce_subscriptions_product_price_string_inclusions

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-product.php:256`

**Description:**
Controls which components are included in the product price string before it's formatted.

**Parameters:**
- `$include` (array) - Array of inclusion flags (see parameters above)
- `$product` (WC_Product) - The subscription product

**Fires:**
Before building the product price string, allowing control over what's displayed.

**Example:**
```php
/**
 * Hide subscription length for specific products
 */
add_filter( 'woocommerce_subscriptions_product_price_string_inclusions', 'hide_length_for_ongoing', 10, 2 );
function hide_length_for_ongoing( $include, $product ) {
    // Hide length for products in "ongoing" category
    if ( has_term( 'ongoing', 'product_cat', $product->get_id() ) ) {
        $include['subscription_length'] = false;
    }

    // Always hide sign-up fee in archives
    if ( is_archive() ) {
        $include['sign_up_fee'] = false;
    }

    return $include;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_price_string`

**Usage Notes:**
- Use this to simplify price displays in specific contexts
- Particularly useful for archive/loop displays

---

### woocommerce_subscriptions_product_price

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-product.php:452`

**Description:**
Filters the active subscription price (per billing period) for a product.

**Parameters:**
- `$active_price` (float) - The calculated price (sale price if on sale, otherwise regular price)
- `$product` (WC_Product) - The subscription product object

**Fires:**
When retrieving the price for calculation or display purposes.

**Example:**
```php
/**
 * Apply member discount to subscription prices
 */
add_filter( 'woocommerce_subscriptions_product_price', 'apply_member_discount', 10, 2 );
function apply_member_discount( $active_price, $product ) {
    // Check if user is a member
    if ( is_user_logged_in() && current_user_can( 'subscriber' ) ) {
        $member_meta = get_user_meta( get_current_user_id(), 'membership_level', true );

        if ( $member_meta === 'gold' ) {
            $active_price = $active_price * 0.85; // 15% discount
        } elseif ( $member_meta === 'silver' ) {
            $active_price = $active_price * 0.90; // 10% discount
        }
    }

    return $active_price;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_regular_price`
- `woocommerce_subscriptions_product_sale_price`
- `woocommerce_subscriptions_cart_get_price`

**Usage Notes:**
- This affects both display and calculations
- Be cautious with modifications as they impact cart totals
- Consider using product meta for permanent discounts

---

### woocommerce_subscriptions_product_sign_up_fee

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-product.php:554`

**Description:**
Filters the sign-up fee for a subscription product.

**Parameters:**
- `$sign_up_fee` (float) - The sign-up fee amount
- `$product` (WC_Product) - The subscription product

**Fires:**
When retrieving the sign-up fee for display or calculation.

**Example:**
```php
/**
 * Waive sign-up fee for returning customers
 */
add_filter( 'woocommerce_subscriptions_product_sign_up_fee', 'waive_signup_for_returning', 10, 2 );
function waive_signup_for_returning( $sign_up_fee, $product ) {
    if ( is_user_logged_in() ) {
        $customer = new WC_Customer( get_current_user_id() );

        // Waive fee if customer has previous orders
        if ( $customer->get_order_count() > 0 ) {
            $sign_up_fee = 0;
        }
    }

    return $sign_up_fee;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_price`

**Usage Notes:**
- Sign-up fees are one-time charges added to the initial payment
- Setting to 0 removes the fee from display and calculations

---

### woocommerce_variable_subscription_price_html

**Type:** Filter
**Location:** `includes/core/class-wc-product-variable-subscription.php:109`

**Description:**
Filters the price HTML for variable subscription products.

**Parameters:**
- `$price` (string) - The formatted price HTML
- `$product` (WC_Product_Variable_Subscription) - The variable subscription product

**Fires:**
When displaying prices for variable subscription products.

**Example:**
```php
/**
 * Add "From" prefix and variation count
 */
add_filter( 'woocommerce_variable_subscription_price_html', 'enhance_variable_price', 10, 2 );
function enhance_variable_price( $price, $product ) {
    $variations = $product->get_available_variations();
    $count = count( $variations );

    if ( $count > 1 ) {
        $price .= ' <span class="variation-count">(' . $count . ' options)</span>';
    }

    return $price;
}
```

**Related Hooks:**
- `woocommerce_variable_price_html`
- `woocommerce_get_price_html`

---

### woocommerce_numeral_suffix

**Type:** Filter
**Location:** `includes/core/wcs-formatting-functions.php:318`

**Description:**
Filters the formatted number with ordinal suffix (1st, 2nd, 3rd, etc.).

**Parameters:**
- `$number_string` (string) - The formatted number with suffix
- `$number` (int) - The original number

**Fires:**
When formatting day numbers in subscription schedules (e.g., "15th of each month").

**Example:**
```php
/**
 * Use superscript for ordinal suffixes
 */
add_filter( 'woocommerce_numeral_suffix', 'superscript_ordinals', 10, 2 );
function superscript_ordinals( $number_string, $number ) {
    // Extract suffix
    $suffix = substr( $number_string, strlen( $number ) );

    // Return with superscript suffix
    return $number . '<sup>' . $suffix . '</sup>';
}
```

**Related Hooks:**
- `woocommerce_subscription_price_string`

---

## Subscription Display Hooks

### woocommerce_subscription_date_to_display

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:1397`

**Description:**
Filters the formatted date display for subscription dates (human-readable format).

**Parameters:**
- `$date_to_display` (string) - The formatted date string (e.g., "In 3 days", "January 15, 2024")
- `$date_type` (string) - Type of date: 'start_date', 'trial_end', 'next_payment', 'end', 'cancelled'
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
When displaying subscription dates in My Account, admin, and emails.

**Example:**
```php
/**
 * Customize date display format
 */
add_filter( 'woocommerce_subscription_date_to_display', 'custom_date_format', 10, 3 );
function custom_date_format( $date_to_display, $date_type, $subscription ) {
    // Show urgency for upcoming payments
    if ( $date_type === 'next_payment' ) {
        $timestamp = $subscription->get_time( 'next_payment' );
        $days_until = floor( ( $timestamp - current_time( 'timestamp', true ) ) / DAY_IN_SECONDS );

        if ( $days_until <= 7 && $days_until > 0 ) {
            $date_to_display = '<strong class="payment-soon">' . $date_to_display . '</strong>';
        }
    }

    // Add expiration warning
    if ( $date_type === 'end' && $date_to_display !== 'Not yet ended' ) {
        $date_to_display .= ' <span class="expiration-note">(expires)</span>';
    }

    return $date_to_display;
}
```

**Related Hooks:**
- `wcs_subscription_details_table_dates_to_display`
- `wcs_display_date_type`

**Usage Notes:**
- Dates within 1 week show human time diff (e.g., "In 3 days")
- Dates further out show formatted date (e.g., "January 15, 2024")
- Return unchanged for dates showing default messages like "-" or "Not yet ended"

---

### wcs_subscription_details_table_dates_to_display

**Type:** Filter
**Location:** `templates/myaccount/subscription-details.php:23`

**Description:**
Controls which dates are displayed in the subscription details table on My Account page.

**Parameters:**
- `$dates_to_display` (array) - Associative array of date_type => date_title pairs
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
When rendering the subscription details table in My Account.

**Example:**
```php
/**
 * Customize dates shown in subscription details
 */
add_filter( 'wcs_subscription_details_table_dates_to_display', 'custom_subscription_dates', 10, 2 );
function custom_subscription_dates( $dates_to_display, $subscription ) {
    // Remove last order date for customers
    unset( $dates_to_display['last_order_date_created'] );

    // Add custom date if subscription has one
    if ( $subscription->get_meta( '_custom_review_date' ) ) {
        $dates_to_display['custom_review'] = __( 'Next Review', 'your-textdomain' );
    }

    // Reorder dates
    $ordered_dates = array(
        'start_date'    => $dates_to_display['start_date'],
        'next_payment'  => $dates_to_display['next_payment'],
        'trial_end'     => $dates_to_display['trial_end'],
        'end'           => $dates_to_display['end'],
    );

    return array_filter( $ordered_dates );
}
```

**Related Hooks:**
- `woocommerce_subscription_date_to_display`

**Usage Notes:**
- Only dates with non-empty values are displayed
- Date order in array determines display order
- Custom date types require additional handling

---

### woocommerce_subscription_price_string_details

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:1941`

**Description:**
Filters the subscription details array used for building price strings from subscription objects.

**Parameters:**
- `$subscription_details` (array) - Array containing:
  - `currency` (string) - Currency code
  - `recurring_amount` (float) - Recurring payment amount
  - `subscription_period` (string) - Billing period
  - `subscription_interval` (int) - Billing interval
  - `display_excluding_tax_label` (bool) - Show tax label
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
When generating price strings for subscriptions in totals display.

**Example:**
```php
/**
 * Modify subscription price display details
 */
add_filter( 'woocommerce_subscription_price_string_details', 'modify_subscription_price_details', 10, 2 );
function modify_subscription_price_details( $subscription_details, $subscription ) {
    // Override interval for display purposes only
    if ( $subscription->get_billing_period() === 'month' && $subscription->get_billing_interval() === 1 ) {
        // Show as weekly for monthly subscriptions billed on Mondays
        if ( $subscription->get_meta( '_weekly_display' ) === 'yes' ) {
            $subscription_details['subscription_period'] = 'week';
            $subscription_details['subscription_interval'] = 1;
            $subscription_details['recurring_amount'] = $subscription_details['recurring_amount'] / 4;
        }
    }

    return $subscription_details;
}
```

**Related Hooks:**
- `woocommerce_subscription_price_string`

---

### woocommerce_subscription_payment_method_to_display

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:2443`

**Description:**
Filters the payment method display string for a subscription.

**Parameters:**
- `$payment_method_to_display` (string) - The payment method title or "Manual Renewal"
- `$subscription` (WC_Subscription) - The subscription object
- `$context` (string) - Display context: 'admin' or 'customer'

**Fires:**
When displaying payment method in subscription details.

**Example:**
```php
/**
 * Customize payment method display
 */
add_filter( 'woocommerce_subscription_payment_method_to_display', 'custom_payment_display', 10, 3 );
function custom_payment_display( $payment_method_to_display, $subscription, $context ) {
    // Add card details for Stripe
    if ( $subscription->get_payment_method() === 'stripe' ) {
        $token_id = $subscription->get_meta( '_stripe_source_id' );

        if ( $token_id ) {
            $payment_method_to_display .= ' <span class="payment-token">(...' . substr( $token_id, -4 ) . ')</span>';
        }
    }

    // Different display for admin
    if ( $context === 'admin' ) {
        $payment_method_to_display = '<strong>' . $payment_method_to_display . '</strong>';
    }

    return $payment_method_to_display;
}
```

**Related Hooks:**
- `woocommerce_my_subscriptions_payment_method`

**Usage Notes:**
- Manual subscriptions show "Manual Renewal" by default
- Context 'customer' includes "Via" prefix automatically

---

### woocommerce_my_subscriptions_payment_method

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:2451`

**Description:**
Filters the payment method display specifically for customer-facing views (legacy hook).

**Parameters:**
- `$payment_method_to_display` (string) - The payment method string
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
When displaying payment method to customers (after the main filter).

**Example:**
```php
/**
 * Add payment update reminder
 */
add_filter( 'woocommerce_my_subscriptions_payment_method', 'add_payment_reminder', 10, 2 );
function add_payment_reminder( $payment_method_to_display, $subscription ) {
    // Check if payment method is expiring
    if ( $subscription->get_meta( '_payment_expiring_soon' ) === 'yes' ) {
        $payment_method_to_display .= ' <a href="' . esc_url( $subscription->get_change_payment_method_url() ) . '" class="update-payment">Update</a>';
    }

    return $payment_method_to_display;
}
```

**Related Hooks:**
- `woocommerce_subscription_payment_method_to_display`

---

## Status Display Hooks

### woocommerce_subscription_status_name

**Type:** Filter
**Location:** `includes/core/wcs-functions.php:306`

**Description:**
Filters the display name for a subscription status.

**Parameters:**
- `$status_name` (string) - The translated status name
- `$status` (string) - The status key (with or without 'wc-' prefix)

**Fires:**
When displaying subscription status throughout the plugin.

**Example:**
```php
/**
 * Customize status display names
 */
add_filter( 'woocommerce_subscription_status_name', 'custom_status_names', 10, 2 );
function custom_status_names( $status_name, $status ) {
    $custom_names = array(
        'active'         => __( '✓ Active', 'your-textdomain' ),
        'on-hold'        => __( '⏸ Paused', 'your-textdomain' ),
        'cancelled'      => __( '✗ Cancelled', 'your-textdomain' ),
        'pending-cancel' => __( '⚠ Ending Soon', 'your-textdomain' ),
        'expired'        => __( '⏰ Expired', 'your-textdomain' ),
    );

    $clean_status = str_replace( 'wc-', '', $status );

    return isset( $custom_names[ $clean_status ] ) ? $custom_names[ $clean_status ] : $status_name;
}
```

**Related Hooks:**
- `wcs_subscription_statuses`
- `woocommerce_subscription_list_table_column_status_content`

**Usage Notes:**
- Called for both admin and customer displays
- Status key may include 'wc-' prefix
- Changes affect all status displays globally

---

### wcs_subscription_statuses

**Type:** Filter
**Location:** `includes/core/wcs-functions.php:282`

**Description:**
Filters the complete array of subscription statuses and their labels.

**Parameters:**
- `$subscription_statuses` (array) - Associative array of status_key => status_label

**Fires:**
When building the list of available subscription statuses.

**Example:**
```php
/**
 * Add custom subscription status
 */
add_filter( 'wcs_subscription_statuses', 'add_custom_subscription_status', 10, 1 );
function add_custom_subscription_status( $subscription_statuses ) {
    // Add custom "Suspended" status
    $subscription_statuses['wc-suspended'] = _x( 'Suspended', 'Subscription status', 'your-textdomain' );

    // Reorder statuses
    $ordered = array(
        'wc-active'         => $subscription_statuses['wc-active'],
        'wc-suspended'      => $subscription_statuses['wc-suspended'],
        'wc-on-hold'        => $subscription_statuses['wc-on-hold'],
        'wc-pending-cancel' => $subscription_statuses['wc-pending-cancel'],
        'wc-cancelled'      => $subscription_statuses['wc-cancelled'],
        'wc-expired'        => $subscription_statuses['wc-expired'],
    );

    return $ordered;
}
```

**Related Hooks:**
- `woocommerce_subscription_status_name`

**Usage Notes:**
- Custom statuses need additional handling for transitions
- Status keys should start with 'wc-'
- Consider admin UI implications

---

### woocommerce_subscription_list_table_column_status_content

**Type:** Filter
**Location:** `includes/core/admin/class-wcs-admin-post-types.php:552`

**Description:**
Filters the status column content in the admin subscriptions list table.

**Parameters:**
- `$column_content` (string) - The HTML content for the status column
- `$subscription` (WC_Subscription) - The subscription object
- `$actions` (array) - Array of available actions

**Fires:**
When rendering the status column in admin subscriptions list.

**Example:**
```php
/**
 * Enhance status column display
 */
add_filter( 'woocommerce_subscription_list_table_column_status_content', 'enhance_status_column', 10, 3 );
function enhance_status_column( $column_content, $subscription, $actions ) {
    $status = $subscription->get_status();

    // Add icon based on status
    $icons = array(
        'active'    => '✓',
        'on-hold'   => '⏸',
        'cancelled' => '✗',
        'expired'   => '⏰',
    );

    if ( isset( $icons[ $status ] ) ) {
        $column_content = '<span class="status-icon">' . $icons[ $status ] . '</span> ' . $column_content;
    }

    // Add payment reminder
    if ( $status === 'active' && $subscription->get_time( 'next_payment' ) ) {
        $days_until = floor( ( $subscription->get_time( 'next_payment' ) - time() ) / DAY_IN_SECONDS );

        if ( $days_until <= 3 ) {
            $column_content .= '<br><small class="next-payment-soon">Payment in ' . $days_until . ' days</small>';
        }
    }

    return $column_content;
}
```

**Related Hooks:**
- `woocommerce_subscription_status_name`

---

## Date Formatting Hooks

### wcs_display_date_type

**Type:** Filter
**Location:** `includes/core/wcs-functions.php:373`

**Description:**
Determines whether a specific date type should be displayed in the admin edit screen.

**Parameters:**
- `$display_date_type` (bool) - Whether to display the date
- `$date_type` (string) - The date type key
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
When building the dates display in admin edit subscription screen.

**Example:**
```php
/**
 * Control date visibility in admin
 */
add_filter( 'wcs_display_date_type', 'control_admin_date_display', 10, 3 );
function control_admin_date_display( $display_date_type, $date_type, $subscription ) {
    // Hide trial end for non-trial subscriptions
    if ( $date_type === 'trial_end' && ! $subscription->get_date( 'trial_end' ) ) {
        return false;
    }

    // Always show end date for limited subscriptions
    if ( $date_type === 'end' && $subscription->get_billing_period() ) {
        $length = $subscription->get_billing_interval() * $subscription->get_meta( '_billing_length' );
        if ( $length > 0 ) {
            return true;
        }
    }

    return $display_date_type;
}
```

**Related Hooks:**
- `woocommerce_subscription_dates`
- `wcs_subscription_details_table_dates_to_display`

---

### woocommerce_subscription_dates

**Type:** Filter
**Location:** `includes/core/wcs-functions.php:352`

**Description:**
Filters the array of available subscription date types and their labels.

**Parameters:**
- `$dates` (array) - Associative array of date_type => date_label

**Fires:**
When building lists of available date types.

**Example:**
```php
/**
 * Add custom date type
 */
add_filter( 'woocommerce_subscription_dates', 'add_custom_date_type', 10, 1 );
function add_custom_date_type( $dates ) {
    // Add custom milestone date
    $dates['milestone_reached'] = _x( 'Milestone Date', 'table heading', 'your-textdomain' );

    return $dates;
}
```

**Related Hooks:**
- `wcs_display_date_type`

**Usage Notes:**
- Custom date types need meta storage and retrieval handling
- Used in admin date selectors

---

### woocommerce_subscription_address_type_display

**Type:** Filter
**Location:** `includes/core/wcs-functions.php:332`

**Description:**
Filters the display name for an address type.

**Parameters:**
- `$address_type_display` (string) - The display name for the address type
- `$address_type` (string) - The address type key ('shipping' or 'billing')

**Fires:**
When displaying address section headings.

**Example:**
```php
/**
 * Customize address type labels
 */
add_filter( 'woocommerce_subscription_address_type_display', 'custom_address_labels', 10, 2 );
function custom_address_labels( $address_type_display, $address_type ) {
    if ( $address_type === 'shipping' ) {
        return __( 'Delivery Address', 'your-textdomain' );
    }

    if ( $address_type === 'billing' ) {
        return __( 'Payment Address', 'your-textdomain' );
    }

    return $address_type_display;
}
```

**Related Hooks:**
- `woocommerce_subscription_address_types`

---

## Cart/Checkout Display Hooks

### woocommerce_subscriptions_display_recurring_totals

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-cart.php:992`

**Description:**
Controls whether recurring totals section is displayed in cart/checkout.

**Parameters:**
- `$display_recurring_totals` (bool) - Whether to display (default true if multiple payment schedules)

**Fires:**
Before rendering recurring totals in cart and checkout.

**Example:**
```php
/**
 * Conditionally show/hide recurring totals
 */
add_filter( 'woocommerce_subscriptions_display_recurring_totals', 'control_recurring_display', 10, 1 );
function control_recurring_display( $display_recurring_totals ) {
    // Hide on mobile devices
    if ( wp_is_mobile() ) {
        return false;
    }

    // Always show if user is on checkout page
    if ( is_checkout() && ! is_wc_endpoint_url( 'order-received' ) ) {
        return true;
    }

    return $display_recurring_totals;
}
```

**Related Hooks:**
- `woocommerce_cart_subscription_string_details`

**Usage Notes:**
- Default shows when cart has subscriptions with multiple billing schedules
- Affects both cart and checkout pages

---

### woocommerce_cart_subscription_string_details

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:372`

**Description:**
Filters the subscription details used to build cart recurring total price strings.

**Parameters:**
- `$subscription_details` (array) - Array containing:
  - `recurring_amount` (string) - HTML formatted price
  - `subscription_interval` (int) - Billing interval
  - `subscription_period` (string) - Billing period
  - `subscription_length` (int) - Subscription length
- `$cart` (WC_Cart|object) - The cart or recurring cart object

**Fires:**
When generating price strings for cart recurring totals.

**Example:**
```php
/**
 * Customize cart recurring price display
 */
add_filter( 'woocommerce_cart_subscription_string_details', 'customize_cart_price_string', 10, 2 );
function customize_cart_price_string( $subscription_details, $cart ) {
    // Emphasize savings for annual billing
    if ( isset( $cart->subscription_period ) && $cart->subscription_period === 'year' ) {
        $monthly_equivalent = $subscription_details['recurring_amount'] / 12;
        $subscription_details['recurring_amount'] .= ' <small>(saves ' . wc_price( $monthly_equivalent ) . '/mo)</small>';
    }

    return $subscription_details;
}
```

**Related Hooks:**
- `woocommerce_subscription_price_string`

---

### wcs_cart_totals_shipping_method_price_label

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:263`

**Description:**
Filters the shipping method price label for recurring carts.

**Parameters:**
- `$price_label` (string) - The formatted price label
- `$method` (WC_Shipping_Rate) - The shipping method object
- `$cart` (object) - The recurring cart object

**Fires:**
When displaying shipping prices in recurring cart totals.

**Example:**
```php
/**
 * Customize recurring shipping price display
 */
add_filter( 'wcs_cart_totals_shipping_method_price_label', 'custom_recurring_shipping', 10, 3 );
function custom_recurring_shipping( $price_label, $method, $cart ) {
    // Add "per shipment" clarification
    if ( ! empty( $price_label ) && $price_label !== 'Free' ) {
        $price_label .= ' <small>per shipment</small>';
    }

    // Highlight free shipping
    if ( $price_label === 'Free' ) {
        $price_label = '<strong class="free-shipping">Free Shipping!</strong>';
    }

    return $price_label;
}
```

**Related Hooks:**
- `wcs_cart_totals_shipping_method`

---

### wcs_cart_totals_shipping_method

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:232`

**Description:**
Filters the complete shipping method label (name + price) for recurring carts.

**Parameters:**
- `$label` (string) - The complete label with name and price
- `$method` (WC_Shipping_Rate) - The shipping method object
- `$cart` (object) - The recurring cart object

**Fires:**
When displaying shipping methods in recurring totals.

**Example:**
```php
/**
 * Enhance shipping method labels
 */
add_filter( 'wcs_cart_totals_shipping_method', 'enhance_shipping_label', 10, 3 );
function enhance_shipping_label( $label, $method, $cart ) {
    // Add delivery estimate for specific methods
    if ( $method->get_method_id() === 'flat_rate' ) {
        $label .= ' <small>(3-5 business days)</small>';
    }

    if ( $method->get_method_id() === 'local_pickup' ) {
        $label .= ' <small>(ready in 24hrs)</small>';
    }

    return $label;
}
```

**Related Hooks:**
- `wcs_cart_totals_shipping_method_price_label`

---

### wcs_cart_totals_coupon_html

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:322`

**Description:**
Filters the coupon discount display in recurring cart totals.

**Parameters:**
- `$html` (string) - The coupon discount HTML
- `$coupon` (WC_Coupon) - The coupon object
- `$cart` (object) - The recurring cart object

**Fires:**
When displaying coupons in recurring totals.

**Example:**
```php
/**
 * Customize coupon display in recurring totals
 */
add_filter( 'wcs_cart_totals_coupon_html', 'custom_recurring_coupon_display', 10, 3 );
function custom_recurring_coupon_display( $html, $coupon, $cart ) {
    // Add expiration notice for limited-time coupons
    $expiry_date = $coupon->get_date_expires();

    if ( $expiry_date ) {
        $days_left = floor( ( $expiry_date->getTimestamp() - time() ) / DAY_IN_SECONDS );

        if ( $days_left <= 7 ) {
            $html .= ' <small class="coupon-expiry">(expires in ' . $days_left . ' days)</small>';
        }
    }

    // Clarify recurring vs one-time discount
    if ( $coupon->get_meta( 'recurring_discount' ) === 'yes' ) {
        $html .= ' <span class="recurring-badge">Recurring</span>';
    }

    return $html;
}
```

**Related Hooks:**
- `woocommerce_cart_totals_coupon_html`

---

### wcs_cart_totals_taxes_total_html

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:274`

**Description:**
Filters the tax total display for recurring carts.

**Parameters:**
- `$tax_total_html` (string) - The formatted tax total HTML
- `$cart` (object) - The recurring cart object

**Fires:**
When displaying tax totals in recurring cart.

**Example:**
```php
/**
 * Customize tax display in recurring totals
 */
add_filter( 'wcs_cart_totals_taxes_total_html', 'custom_recurring_tax_display', 10, 2 );
function custom_recurring_tax_display( $tax_total_html, $cart ) {
    // Add tax breakdown link
    if ( WC()->cart->get_cart_contents_taxes() ) {
        $tax_total_html .= ' <a href="#" class="view-tax-breakdown">View breakdown</a>';
    }

    return $tax_total_html;
}
```

**Related Hooks:**
- `woocommerce_cart_totals_taxes_total_html`

---

### wcs_cart_totals_order_total_html

**Type:** Filter
**Location:** `includes/core/wcs-cart-functions.php:360`

**Description:**
Filters the order total display for recurring carts (includes tax info if applicable).

**Parameters:**
- `$order_total_html` (string) - The complete order total HTML with tax info
- `$cart` (object) - The recurring cart object

**Fires:**
When displaying the final total in recurring cart totals.

**Example:**
```php
/**
 * Enhance recurring total display
 */
add_filter( 'wcs_cart_totals_order_total_html', 'enhance_recurring_total', 10, 2 );
function enhance_recurring_total( $order_total_html, $cart ) {
    // Add billing frequency reminder
    if ( isset( $cart->subscription_period ) ) {
        $period_string = wcs_get_subscription_period_strings(
            $cart->subscription_period_interval,
            $cart->subscription_period
        );
        $order_total_html .= '<div class="billing-frequency"><small>Billed ' . $period_string . '</small></div>';
    }

    return $order_total_html;
}
```

**Related Hooks:**
- `woocommerce_cart_totals_order_total_html`

---

### woocommerce_subscriptions_cart_get_price

**Type:** Filter
**Location:** `includes/core/class-wc-subscriptions-cart.php:231`

**Description:**
Filters subscription product prices during cart calculations.

**Parameters:**
- `$price` (float) - The calculated price (including sign-up fee for initial, or recurring amount)
- `$product` (WC_Product) - The product object

**Fires:**
During cart total calculations for subscription products.

**Example:**
```php
/**
 * Apply volume discount in cart
 */
add_filter( 'woocommerce_subscriptions_cart_get_price', 'apply_volume_discount', 10, 2 );
function apply_volume_discount( $price, $product ) {
    // Get quantity from cart
    foreach ( WC()->cart->get_cart() as $cart_item ) {
        if ( $cart_item['product_id'] === $product->get_id() ) {
            $quantity = $cart_item['quantity'];

            // Apply tiered discounts
            if ( $quantity >= 5 ) {
                $price = $price * 0.85; // 15% off
            } elseif ( $quantity >= 3 ) {
                $price = $price * 0.90; // 10% off
            }

            break;
        }
    }

    return $price;
}
```

**Related Hooks:**
- `woocommerce_subscriptions_product_price`

**Usage Notes:**
- Affects actual cart calculations, not just display
- Consider both initial and recurring calculations

---

## My Account Display Hooks

### woocommerce_subscription_details_table

**Type:** Action
**Location:** `templates/myaccount/view-subscription.php:23`

**Description:**
Fires when rendering the subscription details table on the view subscription page.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
In the My Account view subscription page, before the subscription totals table.

**Example:**
```php
/**
 * Add custom information to subscription details
 */
add_action( 'woocommerce_subscription_details_table', 'add_custom_subscription_info', 10, 1 );
function add_custom_subscription_info( $subscription ) {
    // Display subscription tier
    $tier = $subscription->get_meta( '_subscription_tier' );

    if ( $tier ) {
        echo '<div class="subscription-tier">';
        echo '<h3>' . esc_html__( 'Subscription Tier', 'your-textdomain' ) . '</h3>';
        echo '<p>' . esc_html( ucfirst( $tier ) ) . '</p>';
        echo '</div>';
    }

    // Show loyalty points earned
    $points = $subscription->get_meta( '_loyalty_points' );

    if ( $points ) {
        echo '<div class="loyalty-points">';
        echo '<p>' . sprintf(
            esc_html__( 'You have earned %d loyalty points with this subscription', 'your-textdomain' ),
            intval( $points )
        ) . '</p>';
        echo '</div>';
    }
}
```

**Related Hooks:**
- `woocommerce_subscription_totals_table`
- `woocommerce_subscription_details_after_subscription_table`

**Usage Notes:**
- Rendered via wc_get_template() so can be overridden in theme
- This action fires instead of directly including subscription-details.php template

---

### wcs_subscription_details_table_before_dates

**Type:** Action
**Location:** `templates/myaccount/subscription-details.php:21`

**Description:**
Fires before the subscription dates section in the details table.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
In the subscription details table, after status row but before dates.

**Example:**
```php
/**
 * Add custom rows before dates section
 */
add_action( 'wcs_subscription_details_table_before_dates', 'add_rows_before_dates', 10, 1 );
function add_rows_before_dates( $subscription ) {
    // Display subscription nickname
    $nickname = $subscription->get_meta( '_subscription_nickname' );

    if ( $nickname ) {
        ?>
        <tr>
            <td><?php esc_html_e( 'Nickname', 'your-textdomain' ); ?></td>
            <td><?php echo esc_html( $nickname ); ?></td>
        </tr>
        <?php
    }

    // Show billing cycle count
    $cycle_count = $subscription->get_payment_count();
    ?>
    <tr>
        <td><?php esc_html_e( 'Billing Cycles Completed', 'your-textdomain' ); ?></td>
        <td><?php echo esc_html( $cycle_count ); ?></td>
    </tr>
    <?php
}
```

**Related Hooks:**
- `wcs_subscription_details_table_after_dates`

---

### wcs_subscription_details_table_after_dates

**Type:** Action
**Location:** `templates/myaccount/subscription-details.php:39`

**Description:**
Fires after the subscription dates section in the details table.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
In the subscription details table, after all dates but before payment method.

**Example:**
```php
/**
 * Add custom information after dates
 */
add_action( 'wcs_subscription_details_table_after_dates', 'add_info_after_dates', 10, 1 );
function add_info_after_dates( $subscription ) {
    // Show pause/resume history
    $pause_history = $subscription->get_meta( '_pause_history' );

    if ( is_array( $pause_history ) && count( $pause_history ) > 0 ) {
        ?>
        <tr>
            <td><?php esc_html_e( 'Times Paused', 'your-textdomain' ); ?></td>
            <td><?php echo esc_html( count( $pause_history ) ); ?></td>
        </tr>
        <?php
    }
}
```

**Related Hooks:**
- `wcs_subscription_details_table_before_dates`
- `wcs_subscription_details_table_before_payment_method`

---

### wcs_subscription_details_table_before_payment_method

**Type:** Action
**Location:** `templates/myaccount/subscription-details.php:68`

**Description:**
Fires before the payment method row in the subscription details table.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
Just before displaying payment method information.

**Example:**
```php
/**
 * Add billing information before payment method
 */
add_action( 'wcs_subscription_details_table_before_payment_method', 'add_billing_info', 10, 1 );
function add_billing_info( $subscription ) {
    // Show next billing amount
    if ( $subscription->get_time( 'next_payment' ) > 0 ) {
        ?>
        <tr>
            <td><?php esc_html_e( 'Next Billing Amount', 'your-textdomain' ); ?></td>
            <td><?php echo wp_kses_post( $subscription->get_formatted_order_total() ); ?></td>
        </tr>
        <?php
    }
}
```

**Related Hooks:**
- `wcs_subscription_details_table_after_dates`

---

### woocommerce_subscription_before_actions

**Type:** Action
**Location:** `templates/myaccount/subscription-details.php:77`

**Description:**
Fires before the subscription actions row.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
Before displaying subscription action buttons (like suspend, cancel, etc.).

**Example:**
```php
/**
 * Add content before action buttons
 */
add_action( 'woocommerce_subscription_before_actions', 'before_subscription_actions', 10, 1 );
function before_subscription_actions( $subscription ) {
    // Show upgrade prompt
    if ( $subscription->has_status( 'active' ) ) {
        $current_tier = $subscription->get_meta( '_subscription_tier' );

        if ( $current_tier === 'basic' ) {
            ?>
            <tr>
                <td colspan="2">
                    <div class="upgrade-prompt">
                        <p><?php esc_html_e( 'Upgrade to Premium for exclusive benefits!', 'your-textdomain' ); ?></p>
                        <a href="<?php echo esc_url( '/upgrade/' . $subscription->get_id() ); ?>" class="button">
                            <?php esc_html_e( 'Upgrade Now', 'your-textdomain' ); ?>
                        </a>
                    </div>
                </td>
            </tr>
            <?php
        }
    }
}
```

**Related Hooks:**
- `woocommerce_subscription_after_actions`

---

### woocommerce_subscription_after_actions

**Type:** Action
**Location:** `templates/myaccount/subscription-details.php:102`

**Description:**
Fires after the subscription actions row.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
After displaying subscription action buttons.

**Example:**
```php
/**
 * Add help information after actions
 */
add_action( 'woocommerce_subscription_after_actions', 'add_help_after_actions', 10, 1 );
function add_help_after_actions( $subscription ) {
    ?>
    <tr>
        <td colspan="2">
            <div class="subscription-help">
                <p>
                    <?php esc_html_e( 'Need help with your subscription?', 'your-textdomain' ); ?>
                    <a href="<?php echo esc_url( get_permalink( get_option( 'woocommerce_subscriptions_faq_page_id' ) ) ); ?>">
                        <?php esc_html_e( 'View FAQ', 'your-textdomain' ); ?>
                    </a>
                </p>
            </div>
        </td>
    </tr>
    <?php
}
```

**Related Hooks:**
- `woocommerce_subscription_before_actions`

---

### woocommerce_my_subscriptions_actions

**Type:** Action
**Location:** `templates/myaccount/my-subscriptions.php:54`

**Description:**
Fires in the actions column of the My Subscriptions table for each subscription.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
For each subscription row in the My Subscriptions table.

**Example:**
```php
/**
 * Add custom action button to subscriptions list
 */
add_action( 'woocommerce_my_subscriptions_actions', 'add_custom_subscription_action', 10, 1 );
function add_custom_subscription_action( $subscription ) {
    // Add "Download Invoice" action
    if ( $subscription->has_status( 'active' ) ) {
        $invoice_url = add_query_arg( array(
            'action'          => 'download_invoice',
            'subscription_id' => $subscription->get_id(),
        ), home_url() );

        ?>
        <a href="<?php echo esc_url( wp_nonce_url( $invoice_url, 'download_invoice' ) ); ?>"
           class="button download-invoice">
            <?php esc_html_e( 'Download Invoice', 'your-textdomain' ); ?>
        </a>
        <?php
    }
}
```

**Related Hooks:**
- `woocommerce_my_subscriptions_after_subscription_id`

---

### woocommerce_my_subscriptions_after_subscription_id

**Type:** Action
**Location:** `templates/myaccount/my-subscriptions.php:38`

**Description:**
Fires after the subscription ID in the My Subscriptions table row.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
After displaying the subscription ID/link in each subscription row.

**Example:**
```php
/**
 * Add badge after subscription ID
 */
add_action( 'woocommerce_my_subscriptions_after_subscription_id', 'add_subscription_badge', 10, 1 );
function add_subscription_badge( $subscription ) {
    // Add "Premium" badge
    $tier = $subscription->get_meta( '_subscription_tier' );

    if ( $tier === 'premium' ) {
        echo ' <span class="subscription-badge premium-badge">' . esc_html__( 'Premium', 'your-textdomain' ) . '</span>';
    }

    // Add "Auto-renew off" warning
    if ( $subscription->is_manual() ) {
        echo ' <span class="subscription-badge manual-badge">' . esc_html__( 'Manual', 'your-textdomain' ) . '</span>';
    }
}
```

**Related Hooks:**
- `woocommerce_my_subscriptions_actions`

---

### woocommerce_subscription_totals_table

**Type:** Action
**Location:** `templates/myaccount/view-subscription.php:30`

**Description:**
Fires when rendering the subscription totals/items table.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
On the view subscription page, for displaying subscription items and totals.

**Example:**
```php
/**
 * Add custom section after subscription totals
 */
add_action( 'woocommerce_subscription_totals_table', 'add_custom_totals_section', 20, 1 );
function add_custom_totals_section( $subscription ) {
    // This actually runs the default template
    // To add content after, use priority > 10

    echo '<div class="subscription-savings">';
    echo '<h3>' . esc_html__( 'Your Savings', 'your-textdomain' ) . '</h3>';

    // Calculate savings
    $total_paid = $subscription->get_total_paid();
    $months_active = floor( ( time() - $subscription->get_time( 'start' ) ) / ( 30 * DAY_IN_SECONDS ) );
    $monthly_price = $subscription->get_total();

    if ( $subscription->get_billing_period() === 'year' && $months_active >= 12 ) {
        $monthly_equivalent = $monthly_price / 12;
        $potential_monthly_cost = $monthly_equivalent * 1.2; // Assume 20% more for monthly
        $savings = ( $potential_monthly_cost * $months_active ) - $total_paid;

        if ( $savings > 0 ) {
            echo '<p>' . sprintf(
                esc_html__( 'You have saved %s by choosing annual billing!', 'your-textdomain' ),
                wc_price( $savings )
            ) . '</p>';
        }
    }

    echo '</div>';
}
```

**Related Hooks:**
- `woocommerce_subscription_totals`

---

### woocommerce_subscription_details_after_subscription_table

**Type:** Action
**Location:** `templates/myaccount/view-subscription.php:32`

**Description:**
Fires after all subscription tables on the view subscription page.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Fires:**
After subscription details, totals, and related orders tables.

**Example:**
```php
/**
 * Add additional content after subscription tables
 */
add_action( 'woocommerce_subscription_details_after_subscription_table', 'add_subscription_footer', 10, 1 );
function add_subscription_footer( $subscription ) {
    ?>
    <div class="subscription-footer">
        <h3><?php esc_html_e( 'Subscription Benefits', 'your-textdomain' ); ?></h3>
        <ul>
            <li><?php esc_html_e( 'Free shipping on all renewal orders', 'your-textdomain' ); ?></li>
            <li><?php esc_html_e( '10% discount on additional purchases', 'your-textdomain' ); ?></li>
            <li><?php esc_html_e( 'Early access to new products', 'your-textdomain' ); ?></li>
        </ul>

        <?php if ( $subscription->has_status( 'active' ) ) : ?>
            <div class="refer-friend">
                <p><?php esc_html_e( 'Love your subscription? Refer a friend and get $10 credit!', 'your-textdomain' ); ?></p>
                <a href="<?php echo esc_url( '/refer-a-friend/' ); ?>" class="button">
                    <?php esc_html_e( 'Refer Now', 'your-textdomain' ); ?>
                </a>
            </div>
        <?php endif; ?>
    </div>
    <?php
}
```

**Related Hooks:**
- `woocommerce_subscription_details_table`

---

### woocommerce_subscription_details_after_subscription_related_orders_table

**Type:** Action
**Location:** `templates/myaccount/related-orders.php:118`

**Description:**
Fires after the related orders table on the view subscription page.

**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object
- `$subscription_orders` (array) - Array of order IDs (since 7.5.0)
- `$page` (int) - Current page number (since 7.5.0)
- `$max_num_pages` (int) - Total number of pages (since 7.5.0)

**Fires:**
After displaying the list of orders related to the subscription.

**Example:**
```php
/**
 * Add pagination or summary after related orders
 */
add_action( 'woocommerce_subscription_details_after_subscription_related_orders_table', 'add_orders_summary', 10, 4 );
function add_orders_summary( $subscription, $subscription_orders, $page, $max_num_pages ) {
    // Add custom pagination
    if ( $max_num_pages > 1 ) {
        echo '<div class="orders-pagination">';
        echo '<p>' . sprintf(
            esc_html__( 'Page %1$d of %2$d', 'your-textdomain' ),
            $page,
            $max_num_pages
        ) . '</p>';

        // Add prev/next links
        if ( $page > 1 ) {
            $prev_url = add_query_arg( 'orders_page', $page - 1 );
            echo '<a href="' . esc_url( $prev_url ) . '" class="button">&laquo; ' . esc_html__( 'Previous', 'your-textdomain' ) . '</a> ';
        }

        if ( $page < $max_num_pages ) {
            $next_url = add_query_arg( 'orders_page', $page + 1 );
            echo '<a href="' . esc_url( $next_url ) . '" class="button">' . esc_html__( 'Next', 'your-textdomain' ) . ' &raquo;</a>';
        }

        echo '</div>';
    }

    // Show order statistics
    $total_orders = count( $subscription_orders );
    $total_spent = 0;

    foreach ( $subscription_orders as $order_id ) {
        $order = wc_get_order( $order_id );
        if ( $order ) {
            $total_spent += $order->get_total();
        }
    }

    ?>
    <div class="orders-summary">
        <p>
            <?php echo sprintf(
                esc_html__( 'Total Orders: %d | Total Spent: %s', 'your-textdomain' ),
                $total_orders,
                wc_price( $total_spent )
            ); ?>
        </p>
    </div>
    <?php
}
```

**Related Hooks:**
- `woocommerce_subscription_details_table`

---

## Order Display Hooks

### woocommerce_order_item_quantity_html

**Type:** Filter
**Location:** `templates/myaccount/subscription-totals-table.php:59`

**Description:**
Filters the quantity HTML displayed for order/subscription line items.

**Parameters:**
- `$quantity_html` (string) - The formatted quantity HTML (e.g., "&times; 2")
- `$item` (array) - The line item data

**Fires:**
When displaying item quantities in subscription and order totals.

**Example:**
```php
/**
 * Customize quantity display
 */
add_filter( 'woocommerce_order_item_quantity_html', 'custom_quantity_display', 10, 2 );
function custom_quantity_display( $quantity_html, $item ) {
    // Add unit of measure for specific products
    $product = $item->get_product();

    if ( $product && $product->get_meta( '_unit_of_measure' ) ) {
        $unit = $product->get_meta( '_unit_of_measure' );
        $quantity_html = str_replace(
            '</strong>',
            ' ' . esc_html( $unit ) . '</strong>',
            $quantity_html
        );
    }

    // Highlight bulk quantities
    if ( isset( $item['qty'] ) && $item['qty'] >= 10 ) {
        $quantity_html = '<span class="bulk-quantity">' . $quantity_html . '</span>';
    }

    return $quantity_html;
}
```

**Related Hooks:**
- `woocommerce_order_item_meta_start`
- `woocommerce_order_item_meta_end`

---

### woocommerce_order_item_meta_start

**Type:** Action
**Location:** `templates/myaccount/subscription-totals-table.php:69`

**Description:**
Fires at the start of order item meta display.

**Parameters:**
- `$item_id` (int) - The item ID
- `$item` (WC_Order_Item) - The item object
- `$order` (WC_Order|WC_Subscription) - The order or subscription object
- `$plain_text` (bool) - Whether this is plain text display (default false)

**Fires:**
Before displaying item meta data in subscription/order totals.

**Example:**
```php
/**
 * Add custom item information at the start
 */
add_action( 'woocommerce_order_item_meta_start', 'add_item_meta_start', 10, 4 );
function add_item_meta_start( $item_id, $item, $order, $plain_text ) {
    $product = $item->get_product();

    if ( ! $product ) {
        return;
    }

    // Display product SKU
    if ( $product->get_sku() ) {
        echo '<small class="item-sku">SKU: ' . esc_html( $product->get_sku() ) . '</small><br>';
    }

    // Show subscription frequency for subscription items
    if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
        $period = WC_Subscriptions_Product::get_period( $product );
        $interval = WC_Subscriptions_Product::get_interval( $product );

        echo '<small class="subscription-frequency">';
        echo esc_html( sprintf(
            __( 'Delivered every %d %s', 'your-textdomain' ),
            $interval,
            $period
        ) );
        echo '</small><br>';
    }
}
```

**Related Hooks:**
- `woocommerce_order_item_meta_end`

---

### woocommerce_order_item_meta_end

**Type:** Action
**Location:** `templates/myaccount/subscription-totals-table.php:81`

**Description:**
Fires at the end of order item meta display.

**Parameters:**
- `$item_id` (int) - The item ID
- `$item` (WC_Order_Item) - The item object
- `$order` (WC_Order|WC_Subscription) - The order or subscription object
- `$plain_text` (bool) - Whether this is plain text display (default false)

**Fires:**
After displaying item meta data in subscription/order totals.

**Example:**
```php
/**
 * Add review prompt after item meta
 */
add_action( 'woocommerce_order_item_meta_end', 'add_review_prompt', 10, 4 );
function add_review_prompt( $item_id, $item, $order, $plain_text ) {
    // Only for completed subscriptions with payments
    if ( ! is_a( $order, 'WC_Subscription' ) || ! $order->has_status( 'active' ) ) {
        return;
    }

    $product = $item->get_product();

    if ( ! $product || $plain_text ) {
        return;
    }

    // Check if customer has reviewed this product
    $customer_id = $order->get_customer_id();
    $has_reviewed = get_comments( array(
        'user_id'      => $customer_id,
        'post_id'      => $product->get_id(),
        'type'         => 'review',
        'count'        => true,
    ) );

    if ( ! $has_reviewed && $order->get_payment_count() >= 2 ) {
        echo '<div class="review-prompt">';
        echo '<a href="' . esc_url( get_permalink( $product->get_id() ) . '#reviews' ) . '" class="review-link">';
        echo esc_html__( 'Leave a review', 'your-textdomain' );
        echo '</a>';
        echo '</div>';
    }
}
```

**Related Hooks:**
- `woocommerce_order_item_meta_start`

---

### woocommerce_order_subtotal_to_display

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:1917`

**Description:**
Filters the subtotal display HTML for subscriptions and orders.

**Parameters:**
- `$subtotal` (string) - The formatted subtotal HTML
- `$compound` (bool) - Whether to include compound taxes
- `$order` (WC_Order|WC_Subscription) - The order or subscription object

**Fires:**
When displaying subtotals in subscription/order totals.

**Example:**
```php
/**
 * Customize subtotal display
 */
add_filter( 'woocommerce_order_subtotal_to_display', 'custom_subtotal_display', 10, 3 );
function custom_subtotal_display( $subtotal, $compound, $order ) {
    // Add savings notice for subscriptions
    if ( is_a( $order, 'WC_Subscription' ) && $order->has_status( 'active' ) ) {
        // Calculate potential one-time purchase price
        $subscription_total = $order->get_subtotal();
        $one_time_equivalent = $subscription_total * 1.15; // Assume 15% subscription discount

        $savings = $one_time_equivalent - $subscription_total;

        if ( $savings > 0 ) {
            $subtotal .= '<br><small class="subscription-savings">' .
                sprintf(
                    esc_html__( 'You save %s with subscription', 'your-textdomain' ),
                    wc_price( $savings )
                ) .
            '</small>';
        }
    }

    return $subtotal;
}
```

**Related Hooks:**
- `woocommerce_subscription_price_string_details`

---

### woocommerce_get_subscription_item_totals

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:3046`

**Description:**
Filters the complete array of item total rows for subscription display.

**Parameters:**
- `$total_rows` (array) - Associative array of row_key => row_data
- `$subscription` (WC_Subscription) - The subscription object
- `$tax_display` (string) - Tax display mode

**Fires:**
When building the subscription totals table data.

**Example:**
```php
/**
 * Customize subscription totals rows
 */
add_filter( 'woocommerce_get_subscription_item_totals', 'customize_subscription_totals', 10, 3 );
function customize_subscription_totals( $total_rows, $subscription, $tax_display ) {
    // Remove shipping row for free shipping
    if ( isset( $total_rows['recurring_shipping'] ) && $subscription->get_shipping_total() == 0 ) {
        unset( $total_rows['recurring_shipping'] );
    }

    // Add loyalty points row
    $points_per_order = $subscription->get_meta( '_loyalty_points_per_order' );

    if ( $points_per_order ) {
        $new_row = array(
            'loyalty_points' => array(
                'label' => __( 'Loyalty Points', 'your-textdomain' ) . ':',
                'value' => sprintf( __( '%d points per order', 'your-textdomain' ), $points_per_order ),
            ),
        );

        // Insert before recurring total
        $position = array_search( 'recurring_total', array_keys( $total_rows ) );
        $total_rows = array_slice( $total_rows, 0, $position, true ) + $new_row + array_slice( $total_rows, $position, null, true );
    }

    // Customize recurring total label
    if ( isset( $total_rows['recurring_total'] ) ) {
        $billing_period = $subscription->get_billing_period();
        $billing_interval = $subscription->get_billing_interval();

        $total_rows['recurring_total']['label'] = sprintf(
            __( 'Recurring Total (%s)', 'your-textdomain' ),
            wcs_get_subscription_period_strings( $billing_interval, $billing_period )
        ) . ':';
    }

    return $total_rows;
}
```

**Related Hooks:**
- `woocommerce_subscription_price_string_details`

**Usage Notes:**
- Each row is an array with 'label' and 'value' keys
- Row keys determine their ID in the output
- Order of array determines display order

---

### wcs_get_view_subscription_url

**Type:** Filter
**Location:** `includes/core/class-wc-subscription.php:2545`

**Description:**
Filters the URL for viewing a subscription in My Account.

**Parameters:**
- `$view_subscription_url` (string) - The URL to view the subscription
- `$subscription_id` (int) - The subscription ID

**Fires:**
When generating the subscription view URL.

**Example:**
```php
/**
 * Customize view subscription URL
 */
add_filter( 'wcs_get_view_subscription_url', 'custom_view_subscription_url', 10, 2 );
function custom_view_subscription_url( $view_subscription_url, $subscription_id ) {
    // Use custom endpoint if available
    if ( get_option( 'custom_subscription_endpoint' ) ) {
        $view_subscription_url = wc_get_endpoint_url(
            'my-subscription',
            $subscription_id,
            wc_get_page_permalink( 'myaccount' )
        );
    }

    // Add tracking parameter
    $view_subscription_url = add_query_arg( 'source', 'my-account', $view_subscription_url );

    return $view_subscription_url;
}
```

**Related Hooks:**
- None specific

---

## Additional Action Hooks for Emails and Templates

### woocommerce_subscriptions_email_order_details

**Type:** Action
**Location:** Various email templates

**Description:**
Fires to display order/subscription details in emails.

**Parameters:**
- `$order` (WC_Order|WC_Subscription) - The order or subscription object
- `$sent_to_admin` (bool) - Whether email is sent to admin
- `$plain_text` (bool) - Whether this is plain text email
- `$email` (WC_Email) - The email object

**Fires:**
In subscription-related email templates.

**Example:**
```php
/**
 * Add custom content to subscription emails
 */
add_action( 'woocommerce_subscriptions_email_order_details', 'add_subscription_email_content', 10, 4 );
function add_subscription_email_content( $order, $sent_to_admin, $plain_text, $email ) {
    // Only for customer emails
    if ( $sent_to_admin ) {
        return;
    }

    // Only for subscriptions
    if ( ! is_a( $order, 'WC_Subscription' ) ) {
        return;
    }

    if ( $plain_text ) {
        echo "\n\n" . __( 'SUBSCRIPTION BENEFITS', 'your-textdomain' ) . "\n";
        echo __( '- Free shipping on all orders', 'your-textdomain' ) . "\n";
        echo __( '- Priority customer support', 'your-textdomain' ) . "\n";
        echo __( '- Exclusive member discounts', 'your-textdomain' ) . "\n";
    } else {
        ?>
        <div style="margin: 20px 0; padding: 15px; background: #f5f5f5; border-left: 3px solid #0073aa;">
            <h3 style="margin-top: 0;"><?php esc_html_e( 'Your Subscription Benefits', 'your-textdomain' ); ?></h3>
            <ul style="margin: 0; padding-left: 20px;">
                <li><?php esc_html_e( 'Free shipping on all orders', 'your-textdomain' ); ?></li>
                <li><?php esc_html_e( 'Priority customer support', 'your-textdomain' ); ?></li>
                <li><?php esc_html_e( 'Exclusive member discounts', 'your-textdomain' ); ?></li>
            </ul>
        </div>
        <?php
    }
}
```

**Related Hooks:**
- `woocommerce_email_customer_details`
- `woocommerce_email_order_meta`

---

## Summary

This documentation covers the major display and formatting hooks in WooCommerce Subscriptions. These hooks allow you to:

1. **Customize Price Display** - Modify how subscription prices appear throughout the shop
2. **Format Dates** - Control date formatting and which dates are shown
3. **Customize Status Display** - Change how subscription statuses appear
4. **Enhance Cart/Checkout** - Modify recurring totals and cart display
5. **Customize My Account** - Add content and modify the subscription management interface
6. **Modify Order Display** - Customize how subscription items and totals appear

### Best Practices

1. **Always escape output** - Use `esc_html()`, `esc_attr()`, `esc_url()`, and `wp_kses_post()` appropriately
2. **Check object types** - Verify you're working with the expected object type before accessing methods
3. **Consider context** - Many hooks provide context parameters (admin vs customer) - use them
4. **Test thoroughly** - Display hooks affect customer-facing interfaces, so test all scenarios
5. **Maintain compatibility** - Check for existence of methods and properties before using them
6. **Document your changes** - Comment your filter/action callbacks explaining the purpose
7. **Use appropriate priority** - Default priority is 10; use higher numbers to run later
8. **Return values properly** - Filters must return a value; actions should not

### Additional Resources

- [WooCommerce Subscriptions Documentation](https://woocommerce.com/document/subscriptions/)
- [WooCommerce Subscriptions Developer Documentation](https://github.com/Prospress/woocommerce-subscriptions)
- [WooCommerce Action and Filter Hook Reference](https://woocommerce.github.io/code-reference/hooks/hooks.html)

---

**Last Updated:** 2024
**Plugin Version Covered:** WooCommerce Subscriptions 7.8.0+
