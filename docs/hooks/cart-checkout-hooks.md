# WooCommerce Subscriptions Cart & Checkout Hooks

This document provides comprehensive documentation for all cart and checkout hooks in the WooCommerce Subscriptions plugin.

## Table of Contents

1. [Cart Management Hooks](#cart-management-hooks)
2. [Cart Validation Hooks](#cart-validation-hooks)
3. [Recurring Carts Hooks](#recurring-carts-hooks)
4. [Checkout Hooks](#checkout-hooks)
5. [Cart Item Hooks](#cart-item-hooks)
6. [Cart Totals Hooks](#cart-totals-hooks)
7. [Cart Shipping Hooks](#cart-shipping-hooks)
8. [Cart Fee Hooks](#cart-fee-hooks)

---

## Cart Management Hooks

### woocommerce_subscription_cart_before_grouping

**Type**: Action

**Description**: Fires before subscription products in the cart are grouped by their billing schedule. This happens during the calculation of subscription totals.

**Parameters**: None

**Source**: `class-wc-subscriptions-cart.php:312`

**When it fires**: During `calculate_subscription_totals()` before subscription products are organized into groups based on their recurring billing schedules.

**Example**:
```php
add_action( 'woocommerce_subscription_cart_before_grouping', 'custom_before_cart_grouping' );

function custom_before_cart_grouping() {
    // Log or modify cart contents before subscriptions are grouped
    error_log( 'Subscriptions about to be grouped by billing schedule' );

    // You could clear custom session data here
    WC()->session->set( 'custom_subscription_data', array() );
}
```

**Usage Notes**:
- This hook fires only when the cart contains subscription products
- Useful for clearing temporary data or logging before grouping operations
- Subscriptions are grouped by interval, period, trial period, and length

**Related Hooks**:
- `woocommerce_subscription_cart_after_grouping`

---

### woocommerce_subscription_cart_after_grouping

**Type**: Action

**Description**: Fires after subscription products in the cart have been grouped by their billing schedule. Each group will have its own recurring cart created.

**Parameters**: None

**Source**: `class-wc-subscriptions-cart.php:323`

**When it fires**: During `calculate_subscription_totals()` after subscription products have been organized into groups but before recurring cart calculations.

**Example**:
```php
add_action( 'woocommerce_subscription_cart_after_grouping', 'custom_after_cart_grouping' );

function custom_after_cart_grouping() {
    // Access the grouped subscription products
    foreach ( WC()->cart->get_cart() as $cart_item_key => $cart_item ) {
        if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
            $recurring_key = WC_Subscriptions_Cart::get_recurring_cart_key( $cart_item );
            error_log( "Cart item {$cart_item_key} belongs to group: {$recurring_key}" );
        }
    }
}
```

**Usage Notes**:
- At this point, subscription groups have been determined but recurring carts haven't been calculated yet
- Use this to add custom metadata to subscription groups
- The grouping is based on matching billing schedules (interval + period + trial + length)

**Related Hooks**:
- `woocommerce_subscription_cart_before_grouping`

---

### woocommerce_add_to_cart_validation

**Type**: Filter

**Description**: Filters whether a product can be added to the cart. Subscriptions uses this to enforce cart limitations based on gateway support and store settings.

**Parameters**:
- `$valid` (bool) - Whether the product can be added to the cart
- `$product_id` (int) - The product ID being added
- `$quantity` (int) - The quantity being added
- `$variation_id` (int) - The variation ID (if applicable)
- `$variations` (array) - The variation attributes
- `$item_data` (array) - Additional item data

**Source**:
- `class-wc-subscriptions-cart-validator.php:19`
- `class-wc-subscriptions-cart-validator.php:21`

**When it fires**: When a product is being added to the cart, before it's actually added.

**Example**:
```php
add_filter( 'woocommerce_add_to_cart_validation', 'custom_subscription_cart_validation', 10, 6 );

function custom_subscription_cart_validation( $valid, $product_id, $quantity, $variation_id, $variations, $item_data ) {
    // Don't allow subscriptions to be added during certain hours
    $current_hour = (int) current_time( 'H' );

    if ( WC_Subscriptions_Product::is_subscription( $product_id ) && $current_hour < 9 ) {
        wc_add_notice(
            __( 'Subscriptions can only be purchased between 9 AM and 11 PM.', 'text-domain' ),
            'error'
        );
        return false;
    }

    return $valid;
}
```

**Usage Notes**:
- Subscriptions uses this hook internally to:
  - Empty cart when subscription restrictions apply
  - Prevent adding products to cart with renewals
  - Enforce single subscription purchases when multiple purchases are disabled
- Always check if the product is a subscription before applying custom logic
- Display clear error messages using `wc_add_notice()` when returning false

**Related Hooks**:
- `woocommerce_add_cart_item_data`

---

### woocommerce_add_cart_item_data

**Type**: Filter

**Description**: Filters the cart item data before a product is added to the cart. Used internally to add subscription-specific cart item data.

**Parameters**:
- `$cart_item_data` (array) - The cart item data
- `$product_id` (int) - The product ID
- `$variation_id` (int) - The variation ID
- `$quantity` (int) - The quantity being added

**Source**: `class-wc-subscriptions-cart-validator.php:60`

**When it fires**: During cart validation when checking if cart should be emptied for subscriptions.

**Example**:
```php
add_filter( 'woocommerce_add_cart_item_data', 'add_custom_subscription_cart_data', 10, 4 );

function add_custom_subscription_cart_data( $cart_item_data, $product_id, $variation_id, $quantity ) {
    if ( WC_Subscriptions_Product::is_subscription( $product_id ) ) {
        // Add custom subscription metadata
        $cart_item_data['subscription_signup_date'] = current_time( 'mysql' );
        $cart_item_data['subscription_source'] = isset( $_GET['utm_source'] )
            ? sanitize_text_field( $_GET['utm_source'] )
            : 'direct';
    }

    return $cart_item_data;
}
```

**Usage Notes**:
- This data persists in the cart session and is included in order meta
- Use this to track subscription-specific information from the signup process
- Data added here can be accessed via `$cart_item` array throughout cart/checkout
- Be careful about adding large amounts of data as it's stored in the session

**Related Hooks**:
- `woocommerce_add_to_cart_validation`
- `woocommerce_get_item_data`

---

### woocommerce_add_to_cart_redirect

**Type**: Filter

**Description**: Filters the redirect URL after a product is added to the cart. Subscriptions redirects to checkout when single subscription mode is active.

**Parameters**:
- `$url` (string) - The redirect URL

**Source**: `class-wc-subscriptions-cart.php:125` (hooked), implemented at line `1428`

**When it fires**: After a product has been successfully added to the cart.

**Example**:
```php
add_filter( 'woocommerce_add_to_cart_redirect', 'custom_subscription_redirect', 20 );

function custom_subscription_redirect( $url ) {
    // Check if a subscription was just added
    if ( ! isset( $_REQUEST['add-to-cart'] ) || ! is_numeric( $_REQUEST['add-to-cart'] ) ) {
        return $url;
    }

    $product_id = absint( $_REQUEST['add-to-cart'] );

    if ( WC_Subscriptions_Product::is_subscription( $product_id ) ) {
        // Redirect to a custom subscription confirmation page
        $url = home_url( '/subscription-added/' );
    }

    return $url;
}
```

**Usage Notes**:
- Default Subscriptions behavior redirects to checkout when multiple purchases are disabled
- The notice about item added to cart is removed by Subscriptions before redirect
- Use priority > 10 to override Subscriptions' default redirect behavior
- Always validate `$_REQUEST` data before using it

**Related Hooks**:
- None directly related

---

## Cart Validation Hooks

### woocommerce_cart_loaded_from_session

**Type**: Filter

**Description**: Validates cart contents loaded from the session to ensure subscription products meet cart requirements.

**Parameters**:
- `$cart` (WC_Cart) - The cart object loaded from session

**Source**: `class-wc-subscriptions-cart-validator.php:20`

**When it fires**: When the cart is loaded from the session at the start of each request.

**Example**:
```php
add_filter( 'woocommerce_cart_loaded_from_session', 'validate_subscription_cart_contents', 20 );

function validate_subscription_cart_contents( $cart ) {
    if ( ! WC_Subscriptions_Cart::cart_contains_subscription() ) {
        return $cart;
    }

    // Validate subscription quantities haven't exceeded limits
    foreach ( $cart->get_cart() as $cart_item_key => $cart_item ) {
        if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
            $max_quantity = get_post_meta( $cart_item['product_id'], '_max_subscription_quantity', true );

            if ( $max_quantity && $cart_item['quantity'] > $max_quantity ) {
                $cart->set_quantity( $cart_item_key, $max_quantity );
                wc_add_notice(
                    sprintf(
                        __( 'Subscription quantity reduced to maximum allowed: %d', 'text-domain' ),
                        $max_quantity
                    ),
                    'notice'
                );
            }
        }
    }

    return $cart;
}
```

**Usage Notes**:
- This is called on every page load when cart session exists
- Subscriptions uses this to validate mixed checkout settings
- Can remove items from cart that violate subscription rules
- Always return the `$cart` object

**Related Hooks**:
- `woocommerce_add_to_cart_validation`

---

## Recurring Carts Hooks

### wcs_recurring_cart_start_date

**Type**: Filter

**Description**: Filters the start date for a recurring cart. This determines when the subscription will begin.

**Parameters**:
- `$start_date` (string) - The start date in MySQL format (Y-m-d H:i:s)
- `$recurring_cart` (WC_Cart) - The recurring cart object

**Source**: `class-wc-subscriptions-cart.php:355`

**When it fires**: During `calculate_subscription_totals()` when setting up each recurring cart group.

**Example**:
```php
add_filter( 'wcs_recurring_cart_start_date', 'custom_subscription_start_date', 10, 2 );

function custom_subscription_start_date( $start_date, $recurring_cart ) {
    // Start subscription at midnight tomorrow instead of now
    $tomorrow = strtotime( 'tomorrow midnight' );
    $start_date = gmdate( 'Y-m-d H:i:s', $tomorrow );

    return $start_date;
}
```

**Usage Notes**:
- Default is the current GMT date/time
- Must return a valid MySQL datetime format
- Affects trial end date, next payment date, and end date calculations
- Be careful not to set a date in the past

**Related Hooks**:
- `wcs_recurring_cart_trial_end_date`
- `wcs_recurring_cart_next_payment_date`
- `wcs_recurring_cart_end_date`

---

### wcs_recurring_cart_trial_end_date

**Type**: Filter

**Description**: Filters the trial end date for a recurring cart, determining when the free trial period ends (if applicable).

**Parameters**:
- `$trial_end_date` (string|int) - The trial end date (timestamp or MySQL format) or 0 if no trial
- `$recurring_cart` (WC_Cart) - The recurring cart object
- `$product` (WC_Product) - The subscription product

**Source**: `class-wc-subscriptions-cart.php:356`

**When it fires**: During `calculate_subscription_totals()` when calculating dates for each recurring cart.

**Example**:
```php
add_filter( 'wcs_recurring_cart_trial_end_date', 'extend_trial_for_existing_customers', 10, 3 );

function extend_trial_for_existing_customers( $trial_end_date, $recurring_cart, $product ) {
    // If customer has previous orders, extend trial by 7 days
    if ( $trial_end_date && is_user_logged_in() ) {
        $customer = new WC_Customer( get_current_user_id() );

        if ( $customer->get_order_count() > 0 ) {
            // Add 7 days to trial
            $trial_timestamp = is_numeric( $trial_end_date )
                ? $trial_end_date
                : strtotime( $trial_end_date );

            $trial_end_date = gmdate( 'Y-m-d H:i:s', $trial_timestamp + ( 7 * DAY_IN_SECONDS ) );
        }
    }

    return $trial_end_date;
}
```

**Usage Notes**:
- Returns 0 if product has no trial period
- Affects when the first payment will be charged
- Trial end date is stored in subscription meta
- Must return MySQL datetime format or 0

**Related Hooks**:
- `wcs_recurring_cart_start_date`
- `wcs_recurring_cart_next_payment_date`

---

### wcs_recurring_cart_next_payment_date

**Type**: Filter

**Description**: Filters the date of the first renewal payment for a recurring cart.

**Parameters**:
- `$next_payment_date` (string|int) - The next payment date or 0 if no future payments
- `$recurring_cart` (WC_Cart) - The recurring cart object
- `$product` (WC_Product) - The subscription product

**Source**: `class-wc-subscriptions-cart.php:357`

**When it fires**: During `calculate_subscription_totals()` for each recurring cart.

**Example**:
```php
add_filter( 'wcs_recurring_cart_next_payment_date', 'align_payment_to_billing_cycle', 10, 3 );

function align_payment_to_billing_cycle( $next_payment_date, $recurring_cart, $product ) {
    // Align all subscriptions to be billed on the 1st of the month
    if ( $next_payment_date ) {
        $timestamp = is_numeric( $next_payment_date )
            ? $next_payment_date
            : strtotime( $next_payment_date );

        // Get the first day of next month
        $aligned_date = strtotime( 'first day of next month', $timestamp );
        $next_payment_date = gmdate( 'Y-m-d H:i:s', $aligned_date );
    }

    return $next_payment_date;
}
```

**Usage Notes**:
- Accounts for free trials and synchronization
- Returns 0 for subscriptions with length = 1 (no renewals)
- This date is when the recurring amount will first be charged
- Can return timestamp or MySQL datetime string

**Related Hooks**:
- `wcs_recurring_cart_trial_end_date`
- `wcs_recurring_cart_end_date`

---

### wcs_recurring_cart_end_date

**Type**: Filter

**Description**: Filters the end date for a recurring cart, determining when the subscription will expire.

**Parameters**:
- `$end_date` (string|int) - The end date or 0 for subscriptions that never expire
- `$recurring_cart` (WC_Cart) - The recurring cart object
- `$product` (WC_Product) - The subscription product

**Source**: `class-wc-subscriptions-cart.php:358`

**When it fires**: During `calculate_subscription_totals()` for each recurring cart.

**Example**:
```php
add_filter( 'wcs_recurring_cart_end_date', 'custom_subscription_end_date', 10, 3 );

function custom_subscription_end_date( $end_date, $recurring_cart, $product ) {
    // Cap all subscriptions to max 2 years
    if ( $end_date ) {
        $start_date = isset( $recurring_cart->start_date )
            ? strtotime( $recurring_cart->start_date )
            : current_time( 'timestamp' );

        $max_end_date = strtotime( '+2 years', $start_date );
        $current_end = is_numeric( $end_date ) ? $end_date : strtotime( $end_date );

        if ( $current_end > $max_end_date ) {
            $end_date = gmdate( 'Y-m-d H:i:s', $max_end_date );
        }
    }

    return $end_date;
}
```

**Usage Notes**:
- Returns 0 for subscriptions with no length limit
- Calculated based on subscription length setting
- End date determines when subscription auto-expires
- Must return MySQL datetime format or 0

**Related Hooks**:
- `wcs_recurring_cart_start_date`
- `wcs_recurring_cart_next_payment_date`

---

### woocommerce_subscriptions_recurring_cart_key

**Type**: Filter

**Description**: Filters the recurring cart key used to group subscription products with the same billing schedule.

**Parameters**:
- `$recurring_cart_key` (string) - The generated cart key (format: interval_period_trial_length)
- `$cart_item` (array) - The cart item data

**Source**: `class-wc-subscriptions-cart.php:1020`

**When it fires**: When determining which recurring cart group a subscription product belongs to.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_recurring_cart_key', 'custom_recurring_cart_grouping', 10, 2 );

function custom_recurring_cart_grouping( $recurring_cart_key, $cart_item ) {
    // Group subscriptions by product category instead of billing schedule
    if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
        $product_id = $cart_item['product_id'];
        $terms = get_the_terms( $product_id, 'product_cat' );

        if ( $terms && ! is_wp_error( $terms ) ) {
            $category_slug = $terms[0]->slug;
            // Prepend category to ensure unique grouping
            $recurring_cart_key = $category_slug . '_' . $recurring_cart_key;
        }
    }

    return $recurring_cart_key;
}
```

**Usage Notes**:
- Products with same key are grouped into one recurring cart
- Default grouping is by billing schedule (interval, period, trial, length)
- Changing this affects how subscriptions are created at checkout
- Be very careful modifying this as it affects subscription creation

**Related Hooks**:
- `woocommerce_subscription_cart_before_grouping`
- `woocommerce_subscription_cart_after_grouping`

---

### woocommerce_subscriptions_cart_get_price

**Type**: Filter

**Description**: Filters the price used for calculating subscription totals in the cart, accounting for sign-up fees and trials.

**Parameters**:
- `$price` (float) - The calculated price for cart calculations
- `$product` (WC_Product) - The subscription product

**Source**: `class-wc-subscriptions-cart.php:231`

**When it fires**: During cart total calculations when determining what price to use for each subscription product.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_get_price', 'apply_first_time_customer_discount', 10, 2 );

function apply_first_time_customer_discount( $price, $product ) {
    // Apply 20% discount to first-time customers
    if ( ! is_user_logged_in() || wcs_user_has_subscription( get_current_user_id() ) === false ) {
        $price = $price * 0.8; // 20% discount
    }

    return $price;
}
```

**Usage Notes**:
- Price varies based on calculation type (sign-up fee only, recurring only, or combined)
- Called multiple times per request with different calculation contexts
- Already accounts for sign-up fees and trials based on calculation type
- Must return a numeric value

**Related Hooks**:
- `woocommerce_product_get_price`
- `woocommerce_product_variation_get_price`

---

## Checkout Hooks

### woocommerce_checkout_subscription_created

**Type**: Action

**Description**: Fires after a subscription has been created during the checkout process but before the transaction is committed.

**Parameters**:
- `$subscription` (WC_Subscription) - The subscription object that was created
- `$order` (WC_Order) - The parent order
- `$recurring_cart` (WC_Cart) - The recurring cart used to create the subscription

**Source**: `class-wc-subscriptions-checkout.php:107`

**When it fires**: During `process_checkout()` after each subscription is created from the recurring carts.

**Example**:
```php
add_action( 'woocommerce_checkout_subscription_created', 'add_custom_subscription_meta', 10, 3 );

function add_custom_subscription_meta( $subscription, $order, $recurring_cart ) {
    // Add custom meta from cart to subscription
    foreach ( $recurring_cart->get_cart() as $cart_item ) {
        if ( isset( $cart_item['subscription_source'] ) ) {
            $subscription->update_meta_data( '_subscription_source', $cart_item['subscription_source'] );
        }
    }

    // Add subscription to a custom CRM
    if ( function_exists( 'my_crm_add_subscription' ) ) {
        my_crm_add_subscription( array(
            'subscription_id' => $subscription->get_id(),
            'customer_id'     => $subscription->get_user_id(),
            'order_id'        => $order->get_id(),
            'start_date'      => $subscription->get_date( 'start' ),
        ) );
    }

    $subscription->save();
}
```

**Usage Notes**:
- Called within a database transaction, exceptions will rollback subscription creation
- Subscription has been saved once but will be saved again after this hook
- Good place to add subscription metadata or integrate with external systems
- Avoid heavy processing as it blocks checkout completion

**Related Hooks**:
- `woocommerce_checkout_create_subscription`
- `subscriptions_created_for_order`

---

### subscriptions_created_for_order

**Type**: Action

**Description**: Fires after all subscriptions have been created for an order during checkout.

**Parameters**:
- `$order` (WC_Order) - The parent order that contains subscriptions

**Source**: `class-wc-subscriptions-checkout.php:110`

**When it fires**: After `process_checkout()` completes creating all subscriptions from the cart.

**Example**:
```php
add_action( 'subscriptions_created_for_order', 'handle_new_subscriptions_created' );

function handle_new_subscriptions_created( $order ) {
    $subscriptions = wcs_get_subscriptions_for_order( $order, array( 'order_type' => 'parent' ) );

    // Send custom welcome email with all subscription details
    if ( ! empty( $subscriptions ) ) {
        $customer_email = $order->get_billing_email();
        $subscription_details = array();

        foreach ( $subscriptions as $subscription ) {
            $subscription_details[] = array(
                'id'            => $subscription->get_id(),
                'total'         => $subscription->get_total(),
                'next_payment'  => $subscription->get_date( 'next_payment' ),
                'billing_cycle' => wcs_get_subscription_period_strings(
                    $subscription->get_billing_interval(),
                    $subscription->get_billing_period()
                ),
            );
        }

        // Send custom email
        do_action( 'send_custom_subscription_welcome_email', $customer_email, $subscription_details, $order );
    }
}
```

**Usage Notes**:
- This is a legacy hook maintained for backward compatibility
- All subscriptions for the order have been created and saved
- Good place for post-processing after all subscription creation is complete
- Consider using `woocommerce_checkout_subscription_created` for per-subscription logic

**Related Hooks**:
- `woocommerce_checkout_subscription_created`
- `woocommerce_checkout_order_processed`

---

### woocommerce_checkout_create_subscription

**Type**: Action

**Description**: Fires after a subscription has been created and all its properties set, right before it's saved to the database (WC 3.0+ CRUD).

**Parameters**:
- `$subscription` (WC_Subscription) - The subscription object
- `$posted_data` (array) - The posted checkout data
- `$order` (WC_Order) - The parent order
- `$cart` (WC_Cart) - The recurring cart

**Source**: `class-wc-subscriptions-checkout.php:248`

**When it fires**: During `create_subscription()` after all subscription properties are set but before final save.

**Example**:
```php
add_action( 'woocommerce_checkout_create_subscription', 'customize_subscription_before_save', 10, 4 );

function customize_subscription_before_save( $subscription, $posted_data, $order, $cart ) {
    // Add custom notes based on checkout form data
    if ( ! empty( $posted_data['subscription_notes'] ) ) {
        $subscription->set_customer_note( sanitize_textarea_field( $posted_data['subscription_notes'] ) );
    }

    // Set custom subscription dates based on checkout data
    if ( ! empty( $posted_data['preferred_start_date'] ) ) {
        $start_date = sanitize_text_field( $posted_data['preferred_start_date'] );
        if ( strtotime( $start_date ) > current_time( 'timestamp' ) ) {
            $subscription->update_dates( array(
                'start' => gmdate( 'Y-m-d H:i:s', strtotime( $start_date ) ),
            ) );
        }
    }

    // Add custom meta
    $subscription->update_meta_data( '_created_from_ip', WC_Geolocation::get_ip_address() );
    $subscription->update_meta_data( '_checkout_notes', $posted_data['order_comments'] ?? '' );
}
```

**Usage Notes**:
- Subscription is not saved yet, so you can modify it without additional save calls
- This is the WC 3.0+ CRUD equivalent of older hooks
- Don't call `$subscription->save()` as it will be saved automatically after this hook
- Good place to modify subscription data based on checkout form fields

**Related Hooks**:
- `woocommerce_checkout_subscription_created`
- `woocommerce_checkout_create_order` (WooCommerce core)

---

### woocommerce_checkout_create_subscription_shipping_item

**Type**: Action

**Description**: Fires after a shipping line item is added to a subscription during checkout.

**Parameters**:
- `$item` (WC_Order_Item_Shipping) - The shipping item
- `$package_key` (string|int) - The package key
- `$package` (array) - The shipping package data
- `$subscription` (WC_Subscription) - The subscription object

**Source**: `class-wc-subscriptions-checkout.php:328`

**When it fires**: During `add_shipping()` after each shipping item is added to the subscription.

**Example**:
```php
add_action( 'woocommerce_checkout_create_subscription_shipping_item', 'add_custom_shipping_meta', 10, 4 );

function add_custom_shipping_meta( $item, $package_key, $package, $subscription ) {
    // Add estimated delivery date to shipping item
    $shipping_method_id = $item->get_method_id();

    $delivery_days = array(
        'flat_rate'    => 5,
        'free_shipping' => 7,
        'local_pickup' => 1,
    );

    $days = isset( $delivery_days[ $shipping_method_id ] ) ? $delivery_days[ $shipping_method_id ] : 5;
    $estimated_delivery = gmdate( 'Y-m-d', strtotime( "+{$days} days" ) );

    $item->add_meta_data( '_estimated_delivery', $estimated_delivery, true );
    $item->save();

    // Log shipping selection
    $subscription->add_order_note(
        sprintf(
            __( 'Recurring shipping: %s (Estimated delivery: %s)', 'text-domain' ),
            $item->get_method_title(),
            date_i18n( wc_date_format(), strtotime( $estimated_delivery ) )
        )
    );
}
```

**Usage Notes**:
- Item has already been added to subscription but can still be modified
- Call `$item->save()` if you modify the item
- Package contains details about what's being shipped
- This is subscription-specific, different from initial order shipping

**Related Hooks**:
- `woocommerce_checkout_create_order_shipping_item` (for initial order)
- `woocommerce_subscriptions_after_recurring_shipping_rates`

---

### woocommerce_checkout_registration_required

**Type**: Filter

**Description**: Filters whether registration is required during checkout. Subscriptions forces registration when cart contains subscriptions.

**Parameters**:
- `$account_required` (bool) - Whether account registration is required

**Source**: `class-wc-subscriptions-checkout.php:42`

**When it fires**: During checkout to determine if customer account creation is mandatory.

**Example**:
```php
add_filter( 'woocommerce_checkout_registration_required', 'require_registration_for_expensive_subscriptions', 10 );

function require_registration_for_expensive_subscriptions( $account_required ) {
    // Already required, don't change
    if ( $account_required ) {
        return $account_required;
    }

    // Require registration for subscriptions over $100/month
    if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
        foreach ( WC()->cart->get_cart() as $cart_item ) {
            if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
                $price = $cart_item['data']->get_price();

                if ( $price > 100 ) {
                    return true;
                }
            }
        }
    }

    return $account_required;
}
```

**Usage Notes**:
- Subscriptions sets this to true by default when cart contains subscriptions
- Only applies to non-logged-in users
- Account is required because subscriptions need a user account for renewals
- JavaScript on checkout is also updated to reflect this requirement

**Related Hooks**:
- `woocommerce_checkout_registration_enabled`
- `wc_is_registration_enabled_for_subscription_purchases`

---

### woocommerce_checkout_registration_enabled

**Type**: Filter

**Description**: Filters whether the registration form is displayed at checkout. Subscriptions enables it when needed.

**Parameters**:
- `$registration_enabled` (bool) - Whether registration form should be shown

**Source**: `class-wc-subscriptions-checkout.php:44`

**When it fires**: When determining if the registration form should be displayed on checkout.

**Example**:
```php
add_filter( 'woocommerce_checkout_registration_enabled', 'show_registration_for_subscriptions', 10 );

function show_registration_for_subscriptions( $registration_enabled ) {
    // Always show registration form for subscription purchases
    if ( ! $registration_enabled && WC_Subscriptions_Cart::cart_contains_subscription() ) {
        $registration_enabled = true;
    }

    return $registration_enabled;
}
```

**Usage Notes**:
- This controls form display, not whether registration is required
- Subscriptions enables this even if guest checkout is normally enabled
- Respects the admin setting for subscription checkout registration
- Filter runs after Subscriptions' own logic

**Related Hooks**:
- `woocommerce_checkout_registration_required`
- `wc_is_registration_enabled_for_subscription_purchases`

---

### wc_is_registration_enabled_for_subscription_purchases

**Type**: Filter

**Description**: Filters whether registration is enabled specifically for subscription purchases at checkout.

**Parameters**:
- `$registration_enabled` (bool) - Whether registration is enabled for subscriptions

**Source**: `class-wc-subscriptions-checkout.php:549`

**When it fires**: When checking if registration should be enabled for subscription purchases.

**Example**:
```php
add_filter( 'wc_is_registration_enabled_for_subscription_purchases', 'disable_subscription_registration', 10 );

function disable_subscription_registration( $registration_enabled ) {
    // Disable registration if using SSO
    if ( function_exists( 'is_sso_enabled' ) && is_sso_enabled() ) {
        return false;
    }

    return $registration_enabled;
}
```

**Usage Notes**:
- Defaults to admin setting: `woocommerce_enable_signup_from_checkout_for_subscriptions`
- Only used when guest checkout would normally be enabled
- Return false to prevent registration form from showing (not recommended)
- This is subscription-specific, unlike the general WooCommerce setting

**Related Hooks**:
- `woocommerce_checkout_registration_enabled`

---

### wcs_place_subscription_order_text

**Type**: Filter

**Description**: Filters the text displayed on the place order button when cart contains a subscription.

**Parameters**:
- `$button_text` (string) - The button text

**Source**: `class-wc-subscriptions-checkout.php:665`

**When it fires**: When displaying the checkout button for subscription purchases.

**Example**:
```php
add_filter( 'wcs_place_subscription_order_text', 'custom_subscription_button_text' );

function custom_subscription_button_text( $button_text ) {
    if ( WC_Subscriptions_Cart::cart_contains_free_trial() ) {
        return __( 'Start My Free Trial', 'text-domain' );
    }

    // Check if subscription has setup fee
    $signup_fee = WC_Subscriptions_Cart::get_cart_subscription_sign_up_fee();

    if ( $signup_fee > 0 ) {
        return __( 'Subscribe and Pay Setup Fee', 'text-domain' );
    }

    return __( 'Subscribe Now', 'text-domain' );
}
```

**Usage Notes**:
- Default is "Place order"
- Only applies to new subscription purchases, not renewals/resubscribes/switches
- Make button text clear about what customer is committing to
- Consider mentioning trials or setup fees in button text

**Related Hooks**:
- `woocommerce_order_button_text` (WooCommerce core)

---

## Cart Item Hooks

### woocommerce_get_item_data

**Type**: Filter

**Description**: Filters the item data displayed for cart items, allowing subscription information to be shown.

**Parameters**:
- `$item_data` (array) - Array of item data to display
- `$cart_item` (array) - The cart item

**Source**: `class-wc-subscriptions-cart.php:122`

**When it fires**: When displaying cart item information on cart and checkout pages.

**Example**:
```php
add_filter( 'woocommerce_get_item_data', 'add_subscription_item_data', 10, 2 );

function add_subscription_item_data( $item_data, $cart_item ) {
    if ( ! WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
        return $item_data;
    }

    // Add renewal information
    if ( isset( $cart_item['subscription_renewal'] ) ) {
        $subscription = wcs_get_subscription( $cart_item['subscription_renewal']['subscription_id'] );

        $item_data[] = array(
            'key'   => __( 'Renewal For', 'text-domain' ),
            'value' => sprintf(
                '<a href="%s">#%s</a>',
                esc_url( $subscription->get_view_order_url() ),
                $subscription->get_order_number()
            ),
        );
    }

    // Add subscription dates
    $next_payment = WC_Subscriptions_Product::get_first_renewal_payment_date( $cart_item['data'] );
    if ( $next_payment ) {
        $item_data[] = array(
            'key'   => __( 'First Payment', 'text-domain' ),
            'value' => date_i18n( wc_date_format(), wcs_date_to_time( $next_payment ) ),
        );
    }

    return $item_data;
}
```

**Usage Notes**:
- Item data is displayed as key/value pairs below cart item title
- Subscriptions uses this to display subscription schedule information
- Value can contain HTML
- Keep item data concise for better UX

**Related Hooks**:
- `woocommerce_cart_item_name`
- `woocommerce_order_item_name`

---

### woocommerce_checkout_create_order_line_item

**Type**: Action

**Description**: Fires when a line item is being added to an order or subscription during checkout.

**Parameters**:
- `$item` (WC_Order_Item_Product) - The order item being created
- `$cart_item_key` (string) - The cart item key
- `$cart_item` (array) - The cart item data
- `$order` (WC_Order|WC_Subscription) - The order or subscription

**Source**: `class-wc-subscriptions-checkout.php:33,36,39`

**When it fires**: When creating order/subscription line items during checkout.

**Example**:
```php
add_action( 'woocommerce_checkout_create_order_line_item', 'add_subscription_item_meta', 10, 4 );

function add_subscription_item_meta( $item, $cart_item_key, $cart_item, $order ) {
    // Only for subscription objects
    if ( ! wcs_is_subscription( $order ) ) {
        return;
    }

    // Add custom metadata from cart item
    if ( isset( $cart_item['subscription_source'] ) ) {
        $item->add_meta_data( 'Subscription Source', $cart_item['subscription_source'], true );
    }

    // Store original pricing for price lock guarantee
    if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
        $item->add_meta_data( '_original_subscription_price', $cart_item['data']->get_price(), false );
        $item->add_meta_data( '_price_locked_until', gmdate( 'Y-m-d', strtotime( '+2 years' ) ), false );
    }

    // Add trial flag if applicable
    if ( isset( $cart_item['has_trial'] ) && $cart_item['has_trial'] ) {
        $item->add_meta_data( '_has_trial', 'true', false );
    }
}
```

**Usage Notes**:
- Called for both initial orders and subscription objects
- Use `wcs_is_subscription()` to differentiate between order and subscription
- Third parameter `true` makes meta visible to customer, `false` hides it
- Don't need to save item, it's saved automatically after hook

**Related Hooks**:
- `woocommerce_add_order_item_meta` (deprecated)
- `woocommerce_new_order_item`

---

## Cart Totals Hooks

### woocommerce_subscriptions_calculated_total

**Type**: Filter

**Description**: Filters the final calculated total for the cart when it contains subscriptions.

**Parameters**:
- `$total` (float) - The calculated cart total

**Source**: `class-wc-subscriptions-cart.php:437`

**When it fires**: After all subscription cart calculations are complete.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_calculated_total', 'apply_subscription_discount_to_total' );

function apply_subscription_discount_to_total( $total ) {
    // Apply flat $10 discount to cart total for new customers
    if ( ! is_user_logged_in() && WC_Subscriptions_Cart::cart_contains_subscription() ) {
        $total = max( 0, $total - 10 );

        // Store discount in session to display on cart
        WC()->session->set( 'new_customer_subscription_discount', 10 );
    }

    return $total;
}
```

**Usage Notes**:
- Final opportunity to modify subscription cart total
- Already includes sign-up fees, trials, shipping, taxes, etc.
- Must return a numeric value >= 0
- This is the amount customer pays today (initial amount)

**Related Hooks**:
- `woocommerce_calculated_total` (WooCommerce core)

---

### woocommerce_subscriptions_display_recurring_totals

**Type**: Filter

**Description**: Filters whether the recurring totals section should be displayed on cart/checkout.

**Parameters**:
- `$display` (bool) - Whether to display recurring totals

**Source**: `class-wc-subscriptions-cart.php:992`

**When it fires**: When determining if recurring totals should be shown to customer.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_display_recurring_totals', 'hide_recurring_totals_for_trials' );

function hide_recurring_totals_for_trials( $display ) {
    // Hide recurring totals if all items have free trials
    if ( WC_Subscriptions_Cart::all_cart_items_have_free_trial() ) {
        return false;
    }

    // Hide on mobile devices
    if ( wp_is_mobile() ) {
        return false;
    }

    return $display;
}
```

**Usage Notes**:
- Default shows recurring totals if there will be future payments
- Recurring totals show breakdown of subscription renewal costs
- Consider hiding for one-time subscriptions
- Template: `templates/checkout/recurring-totals.php`

**Related Hooks**:
- None directly related

---

### wcs_cart_totals_order_total_html

**Type**: Filter

**Description**: Filters the HTML for the order total on cart/checkout for recurring carts.

**Parameters**:
- `$total_html` (string) - The total HTML with subscription string
- `$cart` (WC_Cart) - The recurring cart object

**Source**: `wcs-cart-functions.php:360`

**When it fires**: When displaying order total for recurring carts.

**Example**:
```php
add_filter( 'wcs_cart_totals_order_total_html', 'customize_recurring_total_display', 10, 2 );

function customize_recurring_total_display( $total_html, $cart ) {
    // Add savings message for recurring orders
    $original_total = $cart->get_subtotal();
    $discount_total = $cart->get_discount_total();

    if ( $discount_total > 0 ) {
        $savings = wc_price( $discount_total );
        $total_html .= sprintf(
            '<div class="recurring-savings"><small>%s</small></div>',
            sprintf( __( 'You save %s on each renewal!', 'text-domain' ), $savings )
        );
    }

    // Add renewal date
    if ( ! empty( $cart->next_payment_date ) ) {
        $next_payment = date_i18n( wc_date_format(), wcs_date_to_time( $cart->next_payment_date ) );
        $total_html .= sprintf(
            '<div class="next-payment-date"><small>%s</small></div>',
            sprintf( __( 'Next payment: %s', 'text-domain' ), $next_payment )
        );
    }

    return $total_html;
}
```

**Usage Notes**:
- This is for recurring cart totals, not the initial order total
- Already formatted with subscription interval/period
- Can include additional HTML elements
- Displayed in recurring totals section on cart/checkout

**Related Hooks**:
- `woocommerce_cart_totals_order_total_html` (for initial total)
- `wcs_add_cart_first_renewal_payment_date`

---

### woocommerce_subscriptions_cart_sign_up_fee

**Type**: Filter

**Description**: Filters the total sign-up fee for all subscription products in the cart.

**Parameters**:
- `$sign_up_fee` (float) - The total sign-up fee amount

**Source**: `class-wc-subscriptions-cart.php:898`

**When it fires**: When calculating the total sign-up fee for cart subscriptions.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_sign_up_fee', 'waive_signup_fee_for_existing_customers' );

function waive_signup_fee_for_existing_customers( $sign_up_fee ) {
    // Waive sign-up fee if customer has previous orders
    if ( is_user_logged_in() ) {
        $customer = new WC_Customer( get_current_user_id() );

        if ( $customer->get_order_count() > 0 ) {
            return 0;
        }
    }

    // Waive signup fee if cart total exceeds $100
    $cart_subtotal = WC()->cart->get_subtotal();
    if ( $cart_subtotal > 100 ) {
        return 0;
    }

    return $sign_up_fee;
}
```

**Usage Notes**:
- Sum of all subscription product sign-up fees in cart
- Doesn't include renewal order sign-up fees (renewals don't have them)
- Affects initial payment amount only
- Returns 0 if no sign-up fees in cart

**Related Hooks**:
- `woocommerce_subscriptions_product_sign_up_fee` (per-product)

---

### wcs_cart_totals_subtotal_html

**Type**: Function (displays filtered output)

**Description**: Displays the subtotal for a recurring cart with subscription period string.

**Parameters**: None (uses `wc_price()` and filters)

**Source**: `wcs-cart-functions.php:23-35`

**When it fires**: When displaying recurring cart subtotals on cart/checkout pages.

**Example**:
```php
// This is a display function, not a filter. To customize its output, use the filter it applies:
add_filter( 'woocommerce_cart_subscription_string_details', 'customize_cart_subtotal_string', 10, 2 );

function customize_cart_subtotal_string( $details, $cart ) {
    // Add emphasis to long-term subscriptions
    if ( isset( $details['subscription_length'] ) && $details['subscription_length'] >= 12 ) {
        $details['recurring_amount'] = '<strong>' . $details['recurring_amount'] . '</strong>';
    }

    return $details;
}
```

**Usage Notes**:
- Used in cart/checkout templates for recurring totals display
- Automatically includes tax labels when applicable
- Part of recurring totals section
- Call with: `wcs_cart_totals_subtotal_html( $cart )`

**Related Hooks**:
- `woocommerce_cart_subscription_string_details`

---

### wcs_cart_totals_taxes_total_html

**Type**: Filter

**Description**: Filters the recurring cart tax total display HTML.

**Parameters**:
- `$tax_total_html` (string) - The formatted tax total with subscription period
- `$cart` (WC_Cart) - The recurring cart

**Source**: `wcs-cart-functions.php:274`

**When it fires**: When displaying tax totals for recurring carts.

**Example**:
```php
add_filter( 'wcs_cart_totals_taxes_total_html', 'show_tax_breakdown', 10, 2 );

function show_tax_breakdown( $tax_total_html, $cart ) {
    // Add breakdown of tax components
    $tax_totals = $cart->get_tax_totals();

    if ( count( $tax_totals ) > 1 ) {
        $breakdown = '<div class="tax-breakdown"><small>';

        foreach ( $tax_totals as $code => $tax ) {
            $breakdown .= sprintf( '%s: %s<br>', $tax->label, $tax->formatted_amount );
        }

        $breakdown .= '</small></div>';
        $tax_total_html .= $breakdown;
    }

    return $tax_total_html;
}
```

**Usage Notes**:
- Displayed in recurring totals section
- Already includes subscription period string
- Empty if taxes are included in prices
- Format with `wcs_cart_price_string()`

**Related Hooks**:
- `woocommerce_cart_totals_taxes_total_html`

---

### wcs_cart_totals_coupon_html

**Type**: Filter

**Description**: Filters the display HTML for coupons applied to recurring carts.

**Parameters**:
- `$coupon_html` (string) - The coupon discount HTML
- `$coupon` (WC_Coupon) - The coupon object
- `$cart` (WC_Cart) - The recurring cart

**Source**: `wcs-cart-functions.php:322`

**When it fires**: When displaying coupon information on recurring cart totals.

**Example**:
```php
add_filter( 'wcs_cart_totals_coupon_html', 'show_coupon_validity', 10, 3 );

function show_coupon_validity( $coupon_html, $coupon, $cart ) {
    // Show how many renewals the coupon applies to
    if ( class_exists( 'WCS_Limited_Recurring_Coupon_Manager' ) ) {
        $limit = get_post_meta( $coupon->get_id(), 'usage_limit_per_subscription', true );

        if ( $limit ) {
            $coupon_html .= sprintf(
                ' <small class="coupon-validity">(%s)</small>',
                sprintf(
                    _n(
                        'Valid for %d payment',
                        'Valid for %d payments',
                        $limit,
                        'text-domain'
                    ),
                    $limit
                )
            );
        }
    }

    return $coupon_html;
}
```

**Usage Notes**:
- Shows coupon discount and free shipping status
- Only displays for coupons that apply to recurring amounts
- Includes removal link by default
- Can contain HTML

**Related Hooks**:
- `woocommerce_cart_totals_coupon_html`

---

### woocommerce_cart_subscription_string_details

**Type**: Filter

**Description**: Filters the subscription string details used throughout cart total displays.

**Parameters**:
- `$subscription_details` (array) - Array containing:
  - `recurring_amount` (string) - Formatted price
  - `subscription_interval` (int) - Billing interval
  - `subscription_period` (string) - Billing period
  - `subscription_length` (int) - Subscription length
- `$cart` (WC_Cart) - The cart or recurring cart object

**Source**:
- `wcs-cart-functions.php:372-383`
- `class-wc-subscriptions-cart.php:2233`

**When it fires**: When building subscription price strings for cart display.

**Example**:
```php
add_filter( 'woocommerce_cart_subscription_string_details', 'customize_subscription_string', 10, 2 );

function customize_subscription_string( $subscription_details, $cart ) {
    // Simplify display for monthly subscriptions
    if ( $subscription_details['subscription_period'] === 'month'
         && $subscription_details['subscription_interval'] == 1 ) {
        $subscription_details['subscription_period'] = 'mo';
    }

    // Add emphasis to limited subscriptions
    if ( $subscription_details['subscription_length'] > 0 ) {
        $subscription_details['subscription_length'] = sprintf(
            '<strong>%d</strong>',
            $subscription_details['subscription_length']
        );
    }

    // Add trial period info to string if applicable
    if ( WC_Subscriptions_Cart::cart_contains_free_trial() ) {
        $trial_length = WC_Subscriptions_Cart::get_cart_subscription_trial_length();
        $trial_period = WC_Subscriptions_Cart::get_cart_subscription_trial_period();

        $subscription_details['trial_length'] = $trial_length;
        $subscription_details['trial_period'] = $trial_period;
    }

    return $subscription_details;
}
```

**Usage Notes**:
- Used by `wcs_price_string()` to build human-readable subscription strings
- Powers all subscription period displays in cart/checkout
- Consistent format across cart, checkout, and order views
- Don't modify array keys, only values

**Related Hooks**:
- `woocommerce_subscriptions_product_price_string`

---

## Cart Shipping Hooks

### woocommerce_subscriptions_cart_shipping_up_front

**Type**: Filter

**Description**: Filters whether shipping should be charged up-front for subscriptions in the cart.

**Parameters**:
- `$charge_shipping` (bool) - Whether to charge shipping on initial order

**Source**: `class-wc-subscriptions-cart.php:451`

**When it fires**: When determining if initial order should include shipping charges.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_shipping_up_front', 'waive_initial_shipping_with_trial' );

function waive_initial_shipping_with_trial( $charge_shipping ) {
    // Don't charge initial shipping if all items have trials > 30 days
    if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
        $charge_initial = false;

        foreach ( WC()->cart->get_cart() as $cart_item ) {
            if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
                $trial_length = WC_Subscriptions_Product::get_trial_length( $cart_item['data'] );
                $trial_period = WC_Subscriptions_Product::get_trial_period( $cart_item['data'] );

                // If trial is less than 30 days (or no trial), charge shipping
                if ( $trial_length < 30 || $trial_period !== 'day' ) {
                    $charge_initial = true;
                    break;
                }
            }
        }

        $charge_shipping = $charge_initial;
    }

    return $charge_shipping;
}
```

**Usage Notes**:
- Default: don't charge shipping if all items have free trials
- Affects initial order only, recurring shipping is separate
- If false, shipping total is removed from initial payment
- Physical products with trials typically don't ship initially

**Related Hooks**:
- `woocommerce_cart_needs_shipping`

---

### woocommerce_subscriptions_cart_has_next_shipment

**Type**: Filter

**Description**: Filters whether a recurring cart has a next shipment scheduled.

**Parameters**:
- `$has_next_shipment` (bool) - Whether the cart has a next shipment
- `$recurring_cart` (WC_Cart) - The recurring cart object

**Source**: `wcs-cart-functions.php:54`

**When it fires**: When determining if shipping methods should be displayed for a recurring cart.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_has_next_shipment', 'handle_one_time_shipping', 10, 2 );

function handle_one_time_shipping( $has_next_shipment, $recurring_cart ) {
    // Check if all products have one-time shipping
    $one_time_shipping = true;

    foreach ( $recurring_cart->get_cart() as $cart_item ) {
        if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
            $needs_one_time = get_post_meta( $cart_item['product_id'], '_subscription_one_time_shipping', true );

            if ( $needs_one_time !== 'yes' ) {
                $one_time_shipping = false;
                break;
            }
        }
    }

    // Don't show recurring shipping if all products ship once
    if ( $one_time_shipping ) {
        return false;
    }

    return $has_next_shipment;
}
```

**Usage Notes**:
- Default checks if `next_payment_date` is set
- Controls whether recurring shipping options are displayed
- False means no recurring shipments will occur
- Used for digital or one-time shipping subscriptions

**Related Hooks**:
- `woocommerce_cart_needs_shipping`
- `woocommerce_cart_contains_subscriptions_needing_shipping`

---

### woocommerce_subscriptions_after_recurring_shipping_rates

**Type**: Action

**Description**: Fires after recurring shipping rates are displayed for each recurring cart package.

**Parameters**:
- `$recurring_cart_package_key` (string) - The recurring cart package key
- `$recurring_cart_package` (array) - The shipping package data
- `$recurring_cart` (WC_Cart) - The recurring cart object
- `$chosen_recurring_method` (string) - The chosen shipping method ID
- `$shipping_selection_displayed` (bool) - Whether shipping selection was shown

**Source**: `wcs-cart-functions.php:147`

**When it fires**: After displaying shipping rates for each recurring cart shipping package.

**Example**:
```php
add_action( 'woocommerce_subscriptions_after_recurring_shipping_rates', 'add_shipping_notes', 10, 5 );

function add_shipping_notes( $package_key, $package, $recurring_cart, $chosen_method, $selection_displayed ) {
    // Add information about recurring shipping
    if ( $selection_displayed ) {
        echo '<tr class="shipping-info recurring-total ' . esc_attr( $recurring_cart->recurring_cart_key ) . '">';
        echo '<td colspan="2">';
        echo '<small class="shipping-note">';

        // Custom note based on chosen method
        if ( strpos( $chosen_method, 'free_shipping' ) !== false ) {
            echo __( 'Free shipping on all future renewals!', 'text-domain' );
        } else {
            echo __( 'This shipping method will be used for all future renewals.', 'text-domain' );
        }

        echo '</small></td></tr>';
    }

    // Log shipping method selection
    error_log( sprintf(
        'Recurring cart %s selected shipping: %s',
        $recurring_cart->recurring_cart_key,
        $chosen_method
    ) );
}
```

**Usage Notes**:
- Called once per recurring cart package
- Useful for adding custom shipping information or notices
- Can access all package contents and rates
- `$selection_displayed` tells if customer can select method

**Related Hooks**:
- `woocommerce_after_shipping_rate`

---

### wcs_recurring_shipping_package_rates_match_standard_rates

**Type**: Filter

**Description**: Filters whether recurring shipping package rates match the initial/standard shipping rates.

**Parameters**:
- `$rates_match` (bool) - Whether rates match
- `$recurring_rates` (array) - Array of recurring shipping rates
- `$initial_rates` (array) - Array of initial shipping rates
- `$recurring_cart_key` (string) - The recurring cart key

**Source**: `class-wc-subscriptions-cart.php:1146`

**When it fires**: During shipping rate comparison to determine if separate recurring shipping selection is needed.

**Example**:
```php
add_filter( 'wcs_recurring_shipping_package_rates_match_standard_rates', 'force_separate_recurring_shipping', 10, 4 );

function force_separate_recurring_shipping( $rates_match, $recurring_rates, $initial_rates, $recurring_cart_key ) {
    // Always show separate recurring shipping for monthly subscriptions
    if ( strpos( $recurring_cart_key, '_month' ) !== false ) {
        return false; // Force display of recurring shipping selection
    }

    // Check if any rate prices differ
    foreach ( $recurring_rates as $rate_id => $rate ) {
        if ( isset( $initial_rates[ $rate_id ] ) ) {
            $initial_cost = $initial_rates[ $rate_id ]->get_cost();
            $recurring_cost = $rate->get_cost();

            // Force separate selection if costs differ
            if ( $initial_cost != $recurring_cost ) {
                return false;
            }
        }
    }

    return $rates_match;
}
```

**Usage Notes**:
- If true, recurring shipping inherits initial package selection
- If false, separate shipping method selection is displayed
- Considers shipping method IDs and costs
- Cart display simplifies when rates match

**Related Hooks**:
- `wcs_cart_totals_shipping_html_price_only`

---

### wcs_cart_totals_shipping_html_price_only

**Type**: Filter

**Description**: Filters whether to display only the price for recurring shipping (no selection).

**Parameters**:
- `$price_only` (bool) - Whether to show price only
- `$package` (array) - The shipping package
- `$recurring_cart` (WC_Cart) - The recurring cart object

**Source**: `class-wc-subscriptions-cart.php:1155`

**When it fires**: When determining how to display recurring shipping in cart totals.

**Example**:
```php
add_filter( 'wcs_cart_totals_shipping_html_price_only', 'always_show_shipping_selection', 10, 3 );

function always_show_shipping_selection( $price_only, $package, $recurring_cart ) {
    // Always show shipping method selection for annual subscriptions
    $recurring_cart_key = $recurring_cart->recurring_cart_key;

    if ( strpos( $recurring_cart_key, '_year' ) !== false ) {
        return false; // Show full selection UI
    }

    return $price_only;
}
```

**Usage Notes**:
- True when recurring rates match initial rates
- Controls display of recurring shipping selector
- When true, shows shipping cost but no method selection
- Simplifies checkout when shipping is same for all periods

**Related Hooks**:
- `wcs_recurring_shipping_package_rates_match_standard_rates`

---

### wcs_cart_totals_shipping_method

**Type**: Filter

**Description**: Filters the display label for a recurring shipping method.

**Parameters**:
- `$label` (string) - The shipping method label with price
- `$method` (WC_Shipping_Rate) - The shipping rate object
- `$cart` (WC_Cart) - The recurring cart

**Source**:
- `wcs-cart-functions.php:220`
- `wcs-cart-functions.php:232`

**When it fires**: When displaying shipping method options for recurring carts.

**Example**:
```php
add_filter( 'wcs_cart_totals_shipping_method', 'customize_recurring_shipping_label', 10, 3 );

function customize_recurring_shipping_label( $label, $method, $cart ) {
    // Add "per renewal" to label
    $label .= ' <small>(' . __( 'per renewal', 'text-domain' ) . ')</small>';

    // Highlight free shipping
    if ( $method->get_cost() == 0 ) {
        $label = '<strong class="free-shipping">' . $label . '</strong>';
    }

    // Add estimated delivery time
    $method_id = $method->get_method_id();
    $delivery_estimates = array(
        'flat_rate'     => __( '5-7 days', 'text-domain' ),
        'free_shipping' => __( '7-10 days', 'text-domain' ),
        'local_pickup'  => __( 'Same day', 'text-domain' ),
    );

    if ( isset( $delivery_estimates[ $method_id ] ) ) {
        $label .= sprintf(
            ' <small class="delivery-estimate">(%s)</small>',
            $delivery_estimates[ $method_id ]
        );
    }

    return $label;
}
```

**Usage Notes**:
- Already includes price formatted with subscription period
- Can include HTML markup
- Shows in recurring totals shipping section
- Keep label concise for mobile users

**Related Hooks**:
- `wcs_cart_totals_shipping_method_price_label`

---

### wcs_cart_totals_shipping_method_price_label

**Type**: Filter

**Description**: Filters just the price portion of a recurring shipping method label.

**Parameters**:
- `$price_label` (string) - The formatted price
- `$method` (WC_Shipping_Rate) - The shipping rate object
- `$cart` (WC_Cart) - The recurring cart

**Source**: `wcs-cart-functions.php:263`

**When it fires**: When building the price label for recurring shipping methods.

**Example**:
```php
add_filter( 'wcs_cart_totals_shipping_method_price_label', 'show_shipping_savings', 10, 3 );

function show_shipping_savings( $price_label, $method, $cart ) {
    // Compare with initial shipping cost
    $initial_packages = WC()->shipping->get_packages();

    if ( ! empty( $initial_packages ) ) {
        $initial_package = reset( $initial_packages );
        $method_id = $method->get_id();

        if ( isset( $initial_package['rates'][ $method_id ] ) ) {
            $initial_cost = $initial_package['rates'][ $method_id ]->get_cost();
            $recurring_cost = $method->get_cost();

            if ( $initial_cost > $recurring_cost ) {
                $savings = wc_price( $initial_cost - $recurring_cost );
                $price_label .= sprintf(
                    ' <small class="shipping-savings">(Save %s)</small>',
                    $savings
                );
            }
        }
    }

    return $price_label;
}
```

**Usage Notes**:
- Already formatted with subscription period string
- Includes tax labels when applicable
- Returns "Free" for zero-cost shipping with recurring cart key
- Price label is part of the full shipping method label

**Related Hooks**:
- `wcs_cart_totals_shipping_method`

---

### woocommerce_cart_contains_subscriptions_needing_shipping

**Type**: Filter

**Description**: Filters whether the cart contains subscription products that need shipping.

**Parameters**:
- `$cart_contains_subscriptions_needing_shipping` (bool) - Whether cart has subscriptions needing shipping

**Source**: `class-wc-subscriptions-cart.php:632`

**When it fires**: When determining if subscription shipping is required.

**Example**:
```php
add_filter( 'woocommerce_cart_contains_subscriptions_needing_shipping', 'override_subscription_shipping_check' );

function override_subscription_shipping_check( $needs_shipping ) {
    // Don't require shipping for trial-only subscriptions
    if ( WC_Subscriptions_Cart::all_cart_items_have_free_trial() ) {
        $all_virtual_after_trial = true;

        foreach ( WC()->cart->get_cart() as $cart_item ) {
            if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
                // Check if product ships after trial
                $ships_after_trial = get_post_meta(
                    $cart_item['product_id'],
                    '_ships_after_trial',
                    true
                );

                if ( $ships_after_trial !== 'no' ) {
                    $all_virtual_after_trial = false;
                    break;
                }
            }
        }

        if ( $all_virtual_after_trial ) {
            return false;
        }
    }

    return $needs_shipping;
}
```

**Usage Notes**:
- Checks all subscription products for `needs_shipping()`
- Accounts for one-time shipping products during recurring calculation
- False if shipping calculations are disabled
- Used to determine if shipping section should display

**Related Hooks**:
- `woocommerce_cart_needs_shipping`
- `woocommerce_subscriptions_cart_has_next_shipment`

---

## Cart Fee Hooks

### woocommerce_subscriptions_is_recurring_fee

**Type**: Filter

**Description**: Filters whether a fee should be applied to recurring payments.

**Parameters**:
- `$is_recurring` (bool) - Whether the fee recurs (default: false)
- `$fee` (object) - The fee object
- `$cart` (WC_Cart) - The cart or recurring cart object

**Source**:
- `class-wc-subscriptions-cart.php:1295`
- `class-wcs-cart-renewal.php:1350`

**When it fires**: When determining which fees should apply to recurring payments.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_is_recurring_fee', 'make_processing_fee_recurring', 10, 3 );

function make_processing_fee_recurring( $is_recurring, $fee, $cart ) {
    // Make processing fees recur
    if ( strpos( $fee->name, 'Processing' ) !== false ) {
        return true;
    }

    // Make premium support fee recur
    if ( $fee->id === 'premium_support_fee' ) {
        return true;
    }

    // Only make fees recur for annual subscriptions
    if ( isset( $cart->recurring_cart_key ) && strpos( $cart->recurring_cart_key, '_year' ) !== false ) {
        // Check if it's a custom recurring fee
        if ( get_post_meta( $fee->id, '_is_recurring', true ) === 'yes' ) {
            return true;
        }
    }

    return $is_recurring;
}
```

**Usage Notes**:
- By default, NO fees recur (all are one-time)
- Return true to make a fee apply to every renewal
- Fee is checked for both cart and recurring cart contexts
- Be careful with percentage-based fees as they apply to recurring total

**Related Hooks**:
- `woocommerce_cart_calculate_fees`
- `wcs_remove_fees_from_initial_cart`

---

### wcs_remove_fees_from_initial_cart

**Type**: Filter

**Description**: Filters whether fees should be removed from the initial cart payment.

**Parameters**:
- `$remove_fees` (bool) - Whether to remove fees from initial payment
- `$cart` (WC_Cart) - The main cart object
- `$recurring_carts` (array) - Array of recurring cart objects

**Source**: `class-wc-subscriptions-cart.php:406`

**When it fires**: When calculating cart totals and determining if fees should be charged initially.

**Example**:
```php
add_filter( 'wcs_remove_fees_from_initial_cart', 'charge_setup_fee_initially', 10, 3 );

function charge_setup_fee_initially( $remove_fees, $cart, $recurring_carts ) {
    // Always charge fees initially if there's a setup/signup fee
    $signup_fee = WC_Subscriptions_Cart::get_cart_subscription_sign_up_fee();

    if ( $signup_fee > 0 ) {
        return false; // Keep fees on initial payment
    }

    // Check for specific fee types that should always be charged
    $cart_fees = $cart->get_fees();

    foreach ( $cart_fees as $fee ) {
        if ( strpos( $fee->name, 'Setup' ) !== false ) {
            return false; // Keep fees
        }
    }

    return $remove_fees;
}
```

**Usage Notes**:
- Default: remove fees if no signup fee and all items have trial
- Affects initial payment only, recurring fees handled separately
- Useful for setup/onboarding fees that should charge initially
- When true, fees are set to $0 for initial payment

**Related Hooks**:
- `woocommerce_subscriptions_is_recurring_fee`

---

## Additional Filter Hooks

### woocommerce_subscriptions_all_cart_items_have_free_trial

**Type**: Filter

**Description**: Filters whether all subscription items in the cart have a free trial.

**Parameters**:
- `$all_items_have_free_trial` (bool) - Whether all items have free trials

**Source**: `class-wc-subscriptions-cart.php:596`

**When it fires**: When checking if the entire cart has free trials.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_all_cart_items_have_free_trial', 'consider_trial_minimum' );

function consider_trial_minimum( $all_items_have_free_trial ) {
    // Only consider it a true trial if all trials are at least 7 days
    if ( $all_items_have_free_trial ) {
        $min_trial_days = 7;

        foreach ( WC()->cart->get_cart() as $cart_item ) {
            if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
                $trial_length = WC_Subscriptions_Product::get_trial_length( $cart_item['data'] );
                $trial_period = WC_Subscriptions_Product::get_trial_period( $cart_item['data'] );

                // Convert trial to days
                $trial_days = wcs_estimate_periods_in_days( $trial_length, $trial_period );

                if ( $trial_days < $min_trial_days ) {
                    return false;
                }
            }
        }
    }

    return $all_items_have_free_trial;
}
```

**Usage Notes**:
- Returns false if cart contains any non-subscription products
- Used to determine initial shipping and fee charges
- Affects whether payment is required at checkout
- Checked multiple times during cart calculations

**Related Hooks**:
- `woocommerce_subscriptions_cart_shipping_up_front`
- `wcs_remove_fees_from_initial_cart`

---

### woocommerce_cart_recurring_tax_totals

**Type**: Filter

**Description**: Filters the tax totals for recurring cart calculations.

**Parameters**:
- `$tax_totals` (array) - Array of tax total objects
- `$cart` (WC_Cart) - The recurring cart object

**Source**: `class-wc-subscriptions-cart.php:1670`

**When it fires**: When calculating tax totals for recurring carts.

**Example**:
```php
add_filter( 'woocommerce_cart_recurring_tax_totals', 'modify_recurring_tax_display', 10, 2 );

function modify_recurring_tax_display( $tax_totals, $cart ) {
    // Combine all taxes into single line for simplified display
    if ( count( $tax_totals ) > 1 ) {
        $combined_total = 0;

        foreach ( $tax_totals as $tax ) {
            $combined_total += $tax->amount;
        }

        $tax_totals = array(
            'combined-tax' => (object) array(
                'label'            => __( 'Tax', 'text-domain' ),
                'amount'           => $combined_total,
                'formatted_amount' => wc_price( $combined_total ),
            ),
        );
    }

    return $tax_totals;
}
```

**Usage Notes**:
- Only applies to recurring cart calculations
- Each tax total has label, amount, and formatted_amount
- Used in recurring totals display
- Respects store tax display settings

**Related Hooks**:
- `woocommerce_cart_tax_totals` (WooCommerce core)

---

### woocommerce_subscriptions_cart_period

**Type**: Filter

**Description**: Filters the subscription period for cart display.

**Parameters**:
- `$period` (string) - The billing period (day, week, month, year)

**Source**: `class-wc-subscriptions-cart.php:1743`

**When it fires**: When getting the cart's subscription period for display.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_period', 'translate_period_for_display' );

function translate_period_for_display( $period ) {
    // Use abbreviated periods for mobile
    if ( wp_is_mobile() ) {
        $abbreviations = array(
            'day'   => 'd',
            'week'  => 'wk',
            'month' => 'mo',
            'year'  => 'yr',
        );

        return isset( $abbreviations[ $period ] ) ? $abbreviations[ $period ] : $period;
    }

    return $period;
}
```

**Usage Notes**:
- Returns period from first subscription product in cart
- Used throughout cart/checkout display
- Should be lowercase singular form
- Valid values: day, week, month, year

**Related Hooks**:
- `woocommerce_subscriptions_cart_interval`
- `woocommerce_subscriptions_cart_length`

---

### woocommerce_subscriptions_cart_interval

**Type**: Filter

**Description**: Filters the subscription billing interval for cart display.

**Parameters**:
- `$interval` (int) - The billing interval (e.g., 1, 2, 3)

**Source**: `class-wc-subscriptions-cart.php:1766`

**When it fires**: When getting the cart's subscription interval for display.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_interval', 'normalize_interval_display' );

function normalize_interval_display( $interval ) {
    // Show 1 as empty for cleaner display
    if ( $interval == 1 ) {
        return '';
    }

    return $interval;
}
```

**Usage Notes**:
- Combined with period for display (e.g., "2 months")
- Returns interval from first subscription in cart
- Always a positive integer
- Typically 1-6, but no hard limit

**Related Hooks**:
- `woocommerce_subscriptions_cart_period`

---

### woocommerce_subscriptions_cart_length

**Type**: Filter

**Description**: Filters the subscription length (duration) for cart display.

**Parameters**:
- `$length` (int) - The subscription length in periods, 0 for unlimited

**Source**: `class-wc-subscriptions-cart.php:1791`

**When it fires**: When getting the cart's subscription length for display.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_length', 'cap_subscription_length' );

function cap_subscription_length( $length ) {
    // Cap all subscriptions at 24 months
    if ( $length > 24 ) {
        return 24;
    }

    return $length;
}
```

**Usage Notes**:
- 0 means subscription never expires
- Length is in billing periods (not always months)
- Used to calculate end date
- Returns value from first subscription in cart

**Related Hooks**:
- `woocommerce_subscriptions_cart_period`
- `woocommerce_subscriptions_cart_interval`

---

### woocommerce_subscriptions_cart_trial_length

**Type**: Filter

**Description**: Filters the trial period length for cart display.

**Parameters**:
- `$trial_length` (int) - The trial length in periods, 0 for no trial

**Source**: `class-wc-subscriptions-cart.php:1816`

**When it fires**: When getting the cart's trial length for display.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_trial_length', 'extend_trial_for_vips' );

function extend_trial_for_vips( $trial_length ) {
    // Double trial length for VIP customers
    if ( is_user_logged_in() && current_user_can( 'vip_member' ) ) {
        return $trial_length * 2;
    }

    return $trial_length;
}
```

**Usage Notes**:
- 0 means no trial period
- Length is in trial periods (not always days)
- Used to calculate trial end date
- Returns value from first subscription in cart

**Related Hooks**:
- `woocommerce_subscriptions_cart_trial_period`

---

### woocommerce_subscriptions_cart_trial_period

**Type**: Filter

**Description**: Filters the trial period unit for cart display.

**Parameters**:
- `$trial_period` (string) - The trial period (day, week, month, year)

**Source**: `class-wc-subscriptions-cart.php:1842`

**When it fires**: When getting the cart's trial period for display.

**Example**:
```php
add_filter( 'woocommerce_subscriptions_cart_trial_period', 'normalize_trial_period' );

function normalize_trial_period( $trial_period ) {
    // Always show trials in days for consistency
    return 'day';
}
```

**Usage Notes**:
- Returns period from first subscription with trial in cart
- Empty string if no trials
- Should be lowercase singular form
- Valid values: day, week, month, year

**Related Hooks**:
- `woocommerce_subscriptions_cart_trial_length`

---

## Renewal Cart Hooks

### wcs_before_renewal_setup_cart_subscriptions

**Type**: Action

**Description**: Fires before subscriptions are added to the cart during renewal cart setup.

**Parameters**:
- `$subscriptions` (array) - Array of WC_Subscription objects being renewed
- `$order` (WC_Order) - The renewal order

**Source**: `class-wcs-cart-renewal.php:207`

**When it fires**: At the start of renewal cart setup, before any items are added.

**Example**:
```php
add_action( 'wcs_before_renewal_setup_cart_subscriptions', 'prepare_renewal_cart', 10, 2 );

function prepare_renewal_cart( $subscriptions, $order ) {
    // Clear any existing cart data
    WC()->cart->empty_cart();

    // Log renewal attempt
    foreach ( $subscriptions as $subscription ) {
        error_log( sprintf(
            'Setting up renewal cart for subscription #%d',
            $subscription->get_id()
        ) );
    }

    // Set custom session data for renewal
    WC()->session->set( 'renewal_order_id', $order->get_id() );
    WC()->session->set( 'renewal_subscription_ids', array_keys( $subscriptions ) );
}
```

**Usage Notes**:
- Called once per renewal order, before individual subscriptions processed
- Good place to clear cart or set session data
- Subscriptions array is keyed by subscription ID
- Cart is typically empty at this point

**Related Hooks**:
- `wcs_after_renewal_setup_cart_subscriptions`
- `wcs_before_renewal_setup_cart_subscription`

---

### wcs_before_renewal_setup_cart_subscription

**Type**: Action

**Description**: Fires before a specific subscription's items are added to the renewal cart.

**Parameters**:
- `$subscription` (WC_Subscription) - The subscription being renewed
- `$order` (WC_Order) - The renewal order

**Source**: `class-wcs-cart-renewal.php:211`

**When it fires**: Before each subscription's items are added to the cart during renewal setup.

**Example**:
```php
add_action( 'wcs_before_renewal_setup_cart_subscription', 'customize_renewal_items', 10, 2 );

function customize_renewal_items( $subscription, $order ) {
    // Check if subscription needs product updates
    $needs_update = get_post_meta( $subscription->get_id(), '_needs_product_update', true );

    if ( $needs_update ) {
        // Flag that this renewal needs attention
        WC()->session->set( 'renewal_needs_update_' . $subscription->get_id(), true );

        wc_add_notice(
            __( 'Some products in your subscription have been updated. Please review before completing payment.', 'text-domain' ),
            'notice'
        );
    }
}
```

**Usage Notes**:
- Called once per subscription in the renewal order
- Subscription object reflects current state
- Items haven't been added to cart yet
- Good place for subscription-specific validation

**Related Hooks**:
- `wcs_after_renewal_setup_cart_subscription`
- `wcs_before_renewal_setup_cart_subscriptions`

---

### wcs_after_renewal_setup_cart_subscription

**Type**: Action

**Description**: Fires after a specific subscription's items have been added to the renewal cart.

**Parameters**:
- `$subscription` (WC_Subscription) - The subscription that was renewed
- `$order` (WC_Order) - The renewal order

**Source**: `class-wcs-cart-renewal.php:228`

**When it fires**: After each subscription's items have been added to the cart during renewal setup.

**Example**:
```php
add_action( 'wcs_after_renewal_setup_cart_subscription', 'apply_renewal_discounts', 10, 2 );

function apply_renewal_discounts( $subscription, $order ) {
    // Apply loyalty discount based on subscription age
    $start_date = $subscription->get_date( 'start' );
    $months_active = ( current_time( 'timestamp' ) - strtotime( $start_date ) ) / ( 30 * DAY_IN_SECONDS );

    if ( $months_active >= 12 ) {
        // 10% loyalty discount for subscribers over 1 year
        $coupon_code = 'LOYALTY10';

        if ( ! WC()->cart->has_discount( $coupon_code ) ) {
            WC()->cart->apply_coupon( $coupon_code );

            wc_add_notice(
                sprintf(
                    __( 'Loyalty discount applied! Thank you for %d months of subscription.', 'text-domain' ),
                    floor( $months_active )
                ),
                'success'
            );
        }
    }
}
```

**Usage Notes**:
- Subscription items are now in cart
- Can modify cart items or apply coupons
- Called once per subscription
- Good place for subscription-specific discounts

**Related Hooks**:
- `wcs_before_renewal_setup_cart_subscription`
- `wcs_after_renewal_setup_cart_subscriptions`

---

### wcs_after_renewal_setup_cart_subscriptions

**Type**: Action

**Description**: Fires after all subscriptions have been added to the renewal cart.

**Parameters**:
- `$subscriptions` (array) - Array of WC_Subscription objects that were renewed
- `$order` (WC_Order) - The renewal order

**Source**: `class-wcs-cart-renewal.php:231`

**When it fires**: After all subscriptions' items have been added to the cart.

**Example**:
```php
add_action( 'wcs_after_renewal_setup_cart_subscriptions', 'finalize_renewal_cart', 10, 2 );

function finalize_renewal_cart( $subscriptions, $order ) {
    // Calculate total subscriptions being renewed
    $total_subscriptions = count( $subscriptions );

    // Apply multi-subscription discount
    if ( $total_subscriptions > 1 ) {
        WC()->cart->add_fee(
            __( 'Multi-subscription discount', 'text-domain' ),
            -10 * $total_subscriptions
        );
    }

    // Add renewal notice to cart
    wc_add_notice(
        sprintf(
            _n(
                'Renewing %d subscription',
                'Renewing %d subscriptions',
                $total_subscriptions,
                'text-domain'
            ),
            $total_subscriptions
        ),
        'notice'
    );

    // Update cart totals
    WC()->cart->calculate_totals();
}
```

**Usage Notes**:
- All renewal items are now in cart
- Final opportunity to modify renewal cart
- Good place for multi-subscription logic
- Cart totals not yet calculated

**Related Hooks**:
- `wcs_before_renewal_setup_cart_subscriptions`

---

### woocommerce_setup_cart_for_subscription_renewal

**Type**: Action (via dynamic hook)

**Description**: Fires when setting up the cart for a subscription renewal.

**Parameters**:
- `$subscription` (WC_Subscription) - The subscription being renewed
- `$cart_item_data` (array) - The cart item data for renewal

**Source**: `class-wcs-cart-renewal.php:379`

**When it fires**: During renewal cart setup after items are added.

**Example**:
```php
add_action( 'woocommerce_setup_cart_for_subscription_renewal', 'handle_renewal_setup', 10, 2 );

function handle_renewal_setup( $subscription, $cart_item_data ) {
    // Track renewal in analytics
    if ( function_exists( 'track_renewal_event' ) ) {
        track_renewal_event( array(
            'subscription_id' => $subscription->get_id(),
            'user_id'         => $subscription->get_user_id(),
            'renewal_total'   => $subscription->get_total(),
        ) );
    }

    // Check for payment method issues
    $payment_method = $subscription->get_payment_method();

    if ( empty( $payment_method ) || ! wcs_is_manual_renewal_required() && ! $subscription->is_manual() ) {
        wc_add_notice(
            __( 'Please select a payment method for this renewal.', 'text-domain' ),
            'notice'
        );
    }
}
```

**Usage Notes**:
- Dynamic hook, actual name is `woocommerce_setup_cart_for_subscription_renewal`
- Fires per subscription during renewal
- Cart items already added when this fires
- Good for tracking and validation

**Related Hooks**:
- `woocommerce_setup_cart_for_subscription_initial_payment`

---

### wcs_cart_contains_initial_payment

**Type**: Filter

**Description**: Filters whether the cart contains an initial payment for a subscription.

**Parameters**:
- `$contains_initial_payment` (array|false) - The cart item if found, false otherwise

**Source**: `class-wcs-cart-initial-payment.php:132`

**When it fires**: When checking if cart contains a pending initial payment.

**Example**:
```php
add_filter( 'wcs_cart_contains_initial_payment', 'verify_initial_payment_cart' );

function verify_initial_payment_cart( $contains_initial_payment ) {
    if ( $contains_initial_payment ) {
        $cart_item = $contains_initial_payment;
        $order_id = $cart_item['subscription_initial_payment']['order_id'];
        $order = wc_get_order( $order_id );

        // Verify order is still pending
        if ( ! $order || ! $order->has_status( array( 'pending', 'failed' ) ) ) {
            // Clear invalid initial payment cart
            WC()->cart->empty_cart();
            return false;
        }

        // Add helpful notice
        wc_add_notice(
            sprintf(
                __( 'Completing payment for order #%d', 'text-domain' ),
                $order_id
            ),
            'notice'
        );
    }

    return $contains_initial_payment;
}
```

**Usage Notes**:
- Returns cart item array if initial payment found, false otherwise
- Initial payment is when paying for a failed subscription order
- Cart item contains `subscription_initial_payment` array with order_id
- Only one initial payment allowed per cart

**Related Hooks**:
- `wcs_setup_cart_for_subscription_initial_payment`

---

### wcs_setup_cart_for_subscription_initial_payment

**Type**: Filter

**Description**: Filters whether to set up the cart for an initial payment during pay-for-order flow.

**Parameters**:
- `$recreate_cart` (bool) - Whether to recreate the cart
- `$order` (WC_Order) - The order being paid for
- `$order_key` (string) - The order key
- `$order_id` (int) - The order ID

**Source**: `class-wcs-cart-initial-payment.php:69`

**When it fires**: During pay-for-order flow when order contains subscriptions.

**Example**:
```php
add_filter( 'wcs_setup_cart_for_subscription_initial_payment', 'prevent_cart_recreation', 10, 4 );

function prevent_cart_recreation( $recreate_cart, $order, $order_key, $order_id ) {
    // Don't recreate cart if order has specific meta
    if ( $order->meta_exists( '_lock_initial_payment' ) ) {
        wc_add_notice(
            __( 'This order cannot be modified. Please contact support.', 'text-domain' ),
            'error'
        );
        return false;
    }

    // Don't recreate for orders over 30 days old
    $order_date = $order->get_date_created();
    $days_old = ( current_time( 'timestamp' ) - $order_date->getTimestamp() ) / DAY_IN_SECONDS;

    if ( $days_old > 30 ) {
        wc_add_notice(
            __( 'This order has expired. Please create a new subscription.', 'text-domain' ),
            'error'
        );
        return false;
    }

    return $recreate_cart;
}
```

**Usage Notes**:
- Return false to prevent cart recreation (useful for protecting order data)
- Cart is recreated from order items when true
- Used for paying pending initial subscription orders
- Allows bypassing cart setup for special cases

**Related Hooks**:
- `wcs_before_parent_order_setup_cart`
- `wcs_after_parent_order_setup_cart`

---

### wcs_before_parent_order_setup_cart

**Type**: Action

**Description**: Fires before setting up the cart for a parent order initial payment.

**Parameters**:
- `$subscriptions` (array) - Array of subscriptions linked to the order
- `$order` (WC_Order) - The parent order

**Source**: `class-wcs-cart-initial-payment.php:90`

**When it fires**: Before cart is populated with parent order items.

**Example**:
```php
add_action( 'wcs_before_parent_order_setup_cart', 'prepare_initial_payment_cart', 10, 2 );

function prepare_initial_payment_cart( $subscriptions, $order ) {
    // Verify payment can proceed
    foreach ( $subscriptions as $subscription ) {
        if ( $subscription->has_status( array( 'cancelled', 'expired' ) ) ) {
            wc_add_notice(
                sprintf(
                    __( 'Subscription #%d is no longer active and cannot be paid for.', 'text-domain' ),
                    $subscription->get_id()
                ),
                'error'
            );

            wp_safe_redirect( wc_get_account_endpoint_url( 'subscriptions' ) );
            exit;
        }
    }

    // Log payment attempt
    $order->add_order_note(
        __( 'Customer attempting to complete initial payment', 'text-domain' )
    );
}
```

**Usage Notes**:
- Called before any cart modifications
- Good place for validation and logging
- Cart may not be empty yet
- Can redirect to prevent cart setup

**Related Hooks**:
- `wcs_after_parent_order_setup_cart`

---

### wcs_after_parent_order_setup_cart

**Type**: Action

**Description**: Fires after setting up the cart for a parent order initial payment.

**Parameters**:
- `$subscriptions` (array) - Array of subscriptions linked to the order
- `$order` (WC_Order) - The parent order

**Source**: `class-wcs-cart-initial-payment.php:100`

**When it fires**: After cart has been populated with parent order items.

**Example**:
```php
add_action( 'wcs_after_parent_order_setup_cart', 'finalize_initial_payment_cart', 10, 2 );

function finalize_initial_payment_cart( $subscriptions, $order ) {
    // Apply special pricing for late payments
    $order_date = $order->get_date_created();
    $days_since_order = ( current_time( 'timestamp' ) - $order_date->getTimestamp() ) / DAY_IN_SECONDS;

    if ( $days_since_order > 7 ) {
        // Add late payment fee
        WC()->cart->add_fee(
            __( 'Late payment fee', 'text-domain' ),
            10
        );

        wc_add_notice(
            __( 'A late payment fee has been applied to your order.', 'text-domain' ),
            'notice'
        );
    }

    // Ensure cart totals are current
    WC()->cart->calculate_totals();
}
```

**Usage Notes**:
- Cart now contains all order items
- Good place to add fees or discounts
- Can modify cart items before checkout
- Cart totals not yet calculated

**Related Hooks**:
- `wcs_before_parent_order_setup_cart`

---

## Validation and Error Hooks

### wc_ajax_add_to_cart

**Type**: Action (triggered conditionally)

**Description**: Triggered to force an error response during AJAX add to cart operations when validation fails.

**Parameters**: None

**Source**: `class-wc-subscriptions-cart-validator.php:181`

**When it fires**: When cart validation fails during AJAX add to cart and redirect is needed.

**Example**:
```php
// This hook is triggered internally by Subscriptions, but you can hook into it
add_action( 'wc_ajax_add_to_cart', 'handle_subscription_add_to_cart_error', 5 );

function handle_subscription_add_to_cart_error() {
    // Custom logging for subscription cart errors
    if ( WC_Subscriptions_Cart::cart_contains_subscription() ) {
        error_log( 'Subscription cart validation triggered AJAX error' );

        // You could send data to analytics here
        if ( function_exists( 'track_cart_error' ) ) {
            track_cart_error( array(
                'type'    => 'subscription_validation',
                'cart'    => WC()->cart->get_cart_contents_count(),
                'user_id' => get_current_user_id(),
            ) );
        }
    }
}
```

**Usage Notes**:
- Not intended for direct use by developers
- Triggered by Subscriptions to force error response
- Part of internal validation flow
- Better to use `woocommerce_add_to_cart_validation` filter

**Related Hooks**:
- `woocommerce_add_to_cart_validation`

---

## Summary

This document covers **60+ hooks** across cart and checkout functionality:

- **Cart Management**: 6 hooks for cart operations and lifecycle
- **Cart Validation**: 3 hooks for validating cart contents
- **Recurring Carts**: 10 hooks for recurring cart dates, keys, and structure
- **Checkout**: 8 hooks for subscription creation and checkout process
- **Cart Items**: 2 hooks for cart item data and metadata
- **Cart Totals**: 9 hooks for pricing, totals, and display
- **Cart Shipping**: 9 hooks for shipping methods and display
- **Cart Fees**: 2 hooks for fee management
- **Additional Filters**: 8 hooks for various cart properties
- **Renewal Carts**: 7 hooks for renewal cart setup
- **Validation**: 1 hook for error handling

Each hook includes:
- ✅ Hook type (action/filter)
- ✅ Complete parameter list with types
- ✅ Source file and line number
- ✅ Detailed explanation of when it fires
- ✅ Working code example
- ✅ Usage notes and best practices
- ✅ Related hooks for reference

---

## Best Practices

1. **Always Check Context**: Verify if cart contains subscriptions before applying subscription-specific logic
2. **Return Values**: Always return the filtered value, even if unchanged
3. **Performance**: Avoid heavy processing in frequently-called hooks like price filters
4. **Validation**: Use appropriate hooks for validation vs. modification
5. **Priority**: Use higher priority numbers to run after Subscriptions' internal logic
6. **Testing**: Test with various subscription configurations (trials, sync, multiple products)
7. **Error Handling**: Always display clear messages when blocking actions
8. **Compatibility**: Check for gateway and extension support before modifying behavior

---

## Additional Resources

- [WooCommerce Subscriptions Developer Documentation](https://woocommerce.com/document/subscriptions/develop/)
- [WooCommerce Action and Filter Hook Reference](https://woocommerce.com/documentation/plugins/woocommerce/woocommerce-codex/hooks/)
- [WooCommerce Subscriptions GitHub Repository](https://github.com/woocommerce/woocommerce-subscriptions)

---

**Document Version**: 1.0
**Last Updated**: 2025-11-21
**Plugin Version**: WooCommerce Subscriptions 6.9.0+
