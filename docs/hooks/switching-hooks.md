# WooCommerce Subscriptions Switching Hooks

A comprehensive guide to all hooks available in the WooCommerce Subscriptions switching system. Switching allows customers to upgrade, downgrade, or change their subscription products.

## Table of Contents

1. [Switch Validation & Processing](#switch-validation--processing)
2. [Switch Links & UI](#switch-links--ui)
3. [Switch Proration](#switch-proration)
4. [Switch Coupons](#switch-coupons)
5. [Switch Cart](#switch-cart)

---

## Switch Validation & Processing

### woocommerce_subscriptions_is_switch_valid

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:1434`

**Description:** Filters whether a subscription switch request is valid. This is the final validation check after all error checks have been performed.

**Parameters:**
- `$is_valid` (bool): Whether the switch is valid
- `$product_id` (int): The product ID being switched to
- `$quantity` (int): The quantity
- `$variation_id` (int): The variation ID if applicable
- `$subscription` (WC_Subscription|null): The subscription being switched
- `$item` (array|null): The existing subscription item

**When it fires:** After all validation checks when adding a switch product to cart

**Usage Example:**
```php
/**
 * Prevent switching if subscription has pending orders
 *
 * @param bool               $is_valid     Whether the switch is valid
 * @param int                $product_id   Product being switched to
 * @param int                $quantity     Quantity
 * @param int                $variation_id Variation ID
 * @param WC_Subscription    $subscription Subscription being switched
 * @param array              $item         Existing item
 * @return bool
 */
function custom_validate_subscription_switch( $is_valid, $product_id, $quantity, $variation_id, $subscription, $item ) {
    if ( ! $is_valid ) {
        return $is_valid;
    }

    if ( $subscription ) {
        $pending_orders = wcs_get_subscriptions_for_renewal_order( $subscription );

        if ( ! empty( $pending_orders ) ) {
            foreach ( $pending_orders as $order ) {
                if ( $order->has_status( array( 'pending', 'on-hold' ) ) ) {
                    wc_add_notice( __( 'Please complete payment on your pending order before switching.', 'your-textdomain' ), 'error' );
                    return false;
                }
            }
        }
    }

    return $is_valid;
}
add_filter( 'woocommerce_subscriptions_is_switch_valid', 'custom_validate_subscription_switch', 10, 6 );
```

**Related Hooks:**
- `woocommerce_subscriptions_switch_error_message`
- `woocommerce_subscriptions_switch_is_identical_product`

---

### woocommerce_subscriptions_switch_error_message

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:1427`

**Description:** Filters the error message displayed when a subscription switch fails validation.

**Parameters:**
- `$error_message` (string): The error message
- `$product_id` (int): The product ID being switched to
- `$quantity` (int): The quantity
- `$variation_id` (int): The variation ID if applicable
- `$subscription` (WC_Subscription|null): The subscription being switched
- `$item` (array|null): The existing subscription item

**When it fires:** After validation checks, before displaying the error to the user

**Usage Example:**
```php
/**
 * Customize switch error messages
 *
 * @param string             $error_message Error message
 * @param int                $product_id    Product being switched to
 * @param int                $quantity      Quantity
 * @param int                $variation_id  Variation ID
 * @param WC_Subscription    $subscription  Subscription being switched
 * @param array              $item          Existing item
 * @return string
 */
function custom_switch_error_messages( $error_message, $product_id, $quantity, $variation_id, $subscription, $item ) {
    // Customize error message for identical products
    if ( strpos( $error_message, 'same subscription' ) !== false ) {
        return __( 'You are already subscribed to this product. Please choose a different option.', 'your-textdomain' );
    }

    return $error_message;
}
add_filter( 'woocommerce_subscriptions_switch_error_message', 'custom_switch_error_messages', 10, 6 );
```

**Related Hooks:**
- `woocommerce_subscriptions_is_switch_valid`

---

### woocommerce_subscriptions_switch_is_identical_product

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:1403`

**Description:** Filters whether the product being switched to is considered identical to the existing subscription product.

**Parameters:**
- `$is_identical_product` (bool): Whether products are identical
- `$product_id` (int): The product ID being switched to
- `$quantity` (int): The quantity
- `$variation_id` (int): The variation ID if applicable
- `$subscription` (WC_Subscription): The subscription being switched
- `$item` (array): The existing subscription item

**When it fires:** During validation to determine if customer is switching to the same product

**Usage Example:**
```php
/**
 * Allow switching between variations with the same price
 *
 * @param bool            $is_identical Whether products are identical
 * @param int             $product_id   Product being switched to
 * @param int             $quantity     Quantity
 * @param int             $variation_id Variation ID
 * @param WC_Subscription $subscription Subscription being switched
 * @param array           $item         Existing item
 * @return bool
 */
function allow_same_price_variation_switch( $is_identical, $product_id, $quantity, $variation_id, $subscription, $item ) {
    if ( ! $is_identical ) {
        return $is_identical;
    }

    // Allow switching if it's different variations but same price
    if ( $variation_id && $variation_id != $item['variation_id'] ) {
        $old_product = wc_get_product( $item['variation_id'] );
        $new_product = wc_get_product( $variation_id );

        if ( $old_product && $new_product && $old_product->get_price() === $new_product->get_price() ) {
            return false; // Not identical for switching purposes
        }
    }

    return $is_identical;
}
add_filter( 'woocommerce_subscriptions_switch_is_identical_product', 'allow_same_price_variation_switch', 10, 6 );
```

**Related Hooks:**
- `woocommerce_subscriptions_is_switch_valid`

---

### woocommerce_subscriptions_can_item_be_switched

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:714`

**Description:** Filters whether a subscription item can be switched. Determines if switching is technically possible based on product type, subscription status, and payment method capabilities.

**Parameters:**
- `$can_be_switched` (bool): Whether the item can be switched
- `$item` (WC_Order_Item_Product): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** Before displaying switch links or allowing switch requests

**Usage Example:**
```php
/**
 * Prevent switching for subscriptions with specific meta
 *
 * @param bool                  $can_be_switched Whether item can be switched
 * @param WC_Order_Item_Product $item            Subscription item
 * @param WC_Subscription       $subscription    Subscription object
 * @return bool
 */
function prevent_switch_for_locked_subscriptions( $can_be_switched, $item, $subscription ) {
    if ( ! $can_be_switched ) {
        return $can_be_switched;
    }

    // Prevent switching if subscription is marked as locked
    if ( 'yes' === $subscription->get_meta( '_switching_locked' ) ) {
        return false;
    }

    // Prevent switching during first 30 days
    $start_date = $subscription->get_date( 'start' );
    $days_since_start = floor( ( current_time( 'timestamp' ) - strtotime( $start_date ) ) / DAY_IN_SECONDS );

    if ( $days_since_start < 30 ) {
        return false;
    }

    return $can_be_switched;
}
add_filter( 'woocommerce_subscriptions_can_item_be_switched', 'prevent_switch_for_locked_subscriptions', 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_can_item_be_switched_by_user`
- `woocommerce_subscriptions_can_item_be_added`

---

### woocommerce_subscriptions_can_item_be_switched_by_user

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:776`

**Description:** Filters whether a specific user can switch a subscription item. Includes user permission checks in addition to technical switching capabilities.

**Parameters:**
- `$can_be_switched` (bool): Whether the user can switch the item
- `$item` (WC_Order_Item_Product): The subscription item
- `$subscription` (WC_Subscription): The subscription
- `$user_id` (int): The user ID (defaults to current user)

**When it fires:** Before allowing a user to initiate or complete a switch

**Usage Example:**
```php
/**
 * Allow admins to switch any subscription
 *
 * @param bool                  $can_be_switched Whether user can switch
 * @param WC_Order_Item_Product $item            Subscription item
 * @param WC_Subscription       $subscription    Subscription object
 * @param int                   $user_id         User ID
 * @return bool
 */
function allow_admin_switch_any_subscription( $can_be_switched, $item, $subscription, $user_id ) {
    if ( user_can( $user_id, 'manage_woocommerce' ) ) {
        return true;
    }

    return $can_be_switched;
}
add_filter( 'woocommerce_subscriptions_can_item_be_switched_by_user', 'allow_admin_switch_any_subscription', 10, 4 );
```

**Related Hooks:**
- `woocommerce_subscriptions_can_item_be_switched`
- `woocommerce_subscriptions_can_item_be_added_by_user`

---

### woocommerce_subscriptions_can_item_be_added

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:698`

**Description:** Filters whether an item can be added to an existing subscription (as opposed to switching an existing item).

**Parameters:**
- `$can_be_added` (bool): Whether the item can be added
- `$item` (array): The cart item to be added
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When determining if a new product can be added to a subscription

**Usage Example:**
```php
/**
 * Limit maximum items per subscription
 *
 * @param bool            $can_be_added Whether item can be added
 * @param array           $item         Cart item
 * @param WC_Subscription $subscription Subscription object
 * @return bool
 */
function limit_subscription_items( $can_be_added, $item, $subscription ) {
    if ( ! $can_be_added ) {
        return $can_be_added;
    }

    $max_items = 3;
    $current_item_count = count( $subscription->get_items() );

    if ( $current_item_count >= $max_items ) {
        wc_add_notice(
            sprintf( __( 'This subscription is limited to %d items.', 'your-textdomain' ), $max_items ),
            'error'
        );
        return false;
    }

    return $can_be_added;
}
add_filter( 'woocommerce_subscriptions_can_item_be_added', 'limit_subscription_items', 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_can_item_be_added_by_user`

---

### woocommerce_subscriptions_can_item_be_added_by_user

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:764`

**Description:** Filters whether a specific user can add an item to a subscription. Includes user permission checks.

**Parameters:**
- `$can_be_added` (bool): Whether the user can add the item
- `$item` (array): The cart item to be added
- `$subscription` (WC_Subscription): The subscription
- `$user_id` (int): The user ID

**When it fires:** Before allowing a user to add a product to a subscription

**Usage Example:**
```php
/**
 * Require specific user role to add items
 *
 * @param bool            $can_be_added Whether user can add
 * @param array           $item         Cart item
 * @param WC_Subscription $subscription Subscription object
 * @param int             $user_id      User ID
 * @return bool
 */
function require_premium_role_to_add_items( $can_be_added, $item, $subscription, $user_id ) {
    if ( ! $can_be_added ) {
        return $can_be_added;
    }

    $user = get_user_by( 'id', $user_id );

    if ( ! in_array( 'premium_subscriber', $user->roles ) ) {
        wc_add_notice( __( 'Only premium subscribers can add items to subscriptions.', 'your-textdomain' ), 'error' );
        return false;
    }

    return $can_be_added;
}
add_filter( 'woocommerce_subscriptions_can_item_be_added_by_user', 'require_premium_role_to_add_items', 10, 4 );
```

---

### woocommerce_subscriptions_switch_completed

**Type:** Action

**Location:** `class-wc-subscriptions-switcher.php:1782`

**Description:** Fires after a subscription switch has been completed successfully. All subscription modifications have been saved.

**Parameters:**
- `$order` (WC_Order): The switch order

**When it fires:** After the switch order is completed and all subscription changes are processed

**Usage Example:**
```php
/**
 * Send custom email after switch completion
 *
 * @param WC_Order $order The switch order
 */
function send_switch_completion_email( $order ) {
    $subscriptions = wcs_get_subscriptions_for_switch_order( $order );

    foreach ( $subscriptions as $subscription ) {
        $customer_email = $subscription->get_billing_email();

        // Get switch details
        $switch_data = wcs_get_objects_property( $order, 'subscription_switch_data' );

        if ( ! empty( $switch_data ) ) {
            $subject = __( 'Your subscription has been updated', 'your-textdomain' );
            $message = sprintf(
                __( 'Your subscription #%d has been successfully updated. Your next payment of %s will be on %s.', 'your-textdomain' ),
                $subscription->get_id(),
                $subscription->get_total(),
                $subscription->get_date( 'next_payment' )
            );

            wp_mail( $customer_email, $subject, $message );
        }
    }
}
add_action( 'woocommerce_subscriptions_switch_completed', 'send_switch_completion_email' );
```

**Related Hooks:**
- `woocommerce_subscriptions_switched_item`
- `woocommerce_subscription_item_switched`

---

### woocommerce_subscriptions_switched_item

**Type:** Action

**Location:** `class-wc-subscriptions-switcher.php:1896`

**Description:** Fires when an individual subscription item has been switched. Provides details about the old and new items.

**Parameters:**
- `$subscription` (WC_Subscription): The subscription
- `$new_order_item` (WC_Order_Item_Product): The new subscription item
- `$old_order_item` (WC_Order_Item_Product): The old subscription item

**When it fires:** During switch completion, for each item that was switched

**Usage Example:**
```php
/**
 * Log item switches for analytics
 *
 * @param WC_Subscription       $subscription   Subscription object
 * @param WC_Order_Item_Product $new_order_item New item
 * @param WC_Order_Item_Product $old_order_item Old item
 */
function log_subscription_item_switches( $subscription, $new_order_item, $old_order_item ) {
    $old_product = $old_order_item->get_product();
    $new_product = $new_order_item->get_product();

    if ( ! $old_product || ! $new_product ) {
        return;
    }

    $log_data = array(
        'subscription_id' => $subscription->get_id(),
        'user_id'         => $subscription->get_user_id(),
        'old_product_id'  => $old_product->get_id(),
        'old_product_name' => $old_product->get_name(),
        'old_price'       => $old_product->get_price(),
        'new_product_id'  => $new_product->get_id(),
        'new_product_name' => $new_product->get_name(),
        'new_price'       => $new_product->get_price(),
        'switch_date'     => current_time( 'mysql' ),
    );

    // Log to custom table or analytics service
    custom_log_switch( $log_data );
}
add_action( 'woocommerce_subscriptions_switched_item', 'log_subscription_item_switches', 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscription_item_switched`
- `woocommerce_subscriptions_switch_completed`

---

### woocommerce_subscription_item_switched

**Type:** Action

**Location:** `class-wc-subscriptions-switcher.php:1964`

**Description:** Fires when a subscription item has been switched within the same subscription. Similar to `woocommerce_subscriptions_switched_item` but includes the order.

**Parameters:**
- `$order` (WC_Order): The switch order
- `$subscription` (WC_Subscription): The subscription
- `$new_item_id` (int): The new subscription item ID
- `$old_item_id` (int): The old subscription item ID

**When it fires:** During switch completion when item is switched on same subscription

**Usage Example:**
```php
/**
 * Update custom subscription metadata after switch
 *
 * @param WC_Order        $order           Switch order
 * @param WC_Subscription $subscription    Subscription object
 * @param int             $new_item_id     New item ID
 * @param int             $old_item_id     Old item ID
 */
function update_subscription_custom_meta_on_switch( $order, $subscription, $new_item_id, $old_item_id ) {
    // Increment switch counter
    $switch_count = (int) $subscription->get_meta( '_switch_count', true );
    $subscription->update_meta_data( '_switch_count', $switch_count + 1 );

    // Store last switch date
    $subscription->update_meta_data( '_last_switch_date', current_time( 'mysql' ) );

    // Store switch history
    $switch_history = $subscription->get_meta( '_switch_history', true );
    if ( ! is_array( $switch_history ) ) {
        $switch_history = array();
    }

    $switch_history[] = array(
        'date'        => current_time( 'mysql' ),
        'order_id'    => $order->get_id(),
        'old_item_id' => $old_item_id,
        'new_item_id' => $new_item_id,
    );

    $subscription->update_meta_data( '_switch_history', $switch_history );
    $subscription->save();
}
add_action( 'woocommerce_subscription_item_switched', 'update_subscription_custom_meta_on_switch', 10, 4 );
```

---

### woocommerce_subscription_checkout_switch_order_processed

**Type:** Action

**Location:** `class-wc-subscriptions-switcher.php:1172`

**Description:** Fires after a switch order has been processed during checkout, but before the order is marked as completed.

**Parameters:**
- `$order` (WC_Order): The switch order
- `$switch_order_data` (array): Array of switch data indexed by subscription ID

**When it fires:** After checkout processing, before payment completion

**Usage Example:**
```php
/**
 * Add order note with switch details
 *
 * @param WC_Order $order             Switch order
 * @param array    $switch_order_data Switch data
 */
function add_switch_order_notes( $order, $switch_order_data ) {
    foreach ( $switch_order_data as $subscription_id => $switch_data ) {
        $subscription = wcs_get_subscription( $subscription_id );

        if ( ! $subscription ) {
            continue;
        }

        $note_parts = array();

        if ( ! empty( $switch_data['switches'] ) ) {
            $note_parts[] = sprintf( __( 'Switching %d item(s)', 'your-textdomain' ), count( $switch_data['switches'] ) );
        }

        if ( ! empty( $switch_data['dates']['update'] ) ) {
            $note_parts[] = __( 'Payment dates updated', 'your-textdomain' );
        }

        if ( ! empty( $switch_data['billing_schedule'] ) ) {
            $note_parts[] = __( 'Billing schedule changed', 'your-textdomain' );
        }

        if ( ! empty( $note_parts ) ) {
            $order->add_order_note(
                sprintf( __( 'Subscription #%d: %s', 'your-textdomain' ), $subscription_id, implode( ', ', $note_parts ) )
            );
        }
    }
}
add_action( 'woocommerce_subscription_checkout_switch_order_processed', 'add_switch_order_notes', 10, 2 );
```

---

### wcs_initiate_auto_switch

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:310`

**Description:** Filters whether to automatically initiate a switch when a customer visits a limited product page they're already subscribed to.

**Parameters:**
- `$initiate_auto_switch` (bool): Whether to auto-initiate the switch
- `$item` (array): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When customer visits a product page for a limited subscription product they already have

**Usage Example:**
```php
/**
 * Disable auto-switch for certain products
 *
 * @param bool            $initiate        Whether to initiate auto-switch
 * @param array           $item            Subscription item
 * @param WC_Subscription $subscription    Subscription object
 * @return bool
 */
function disable_auto_switch_for_certain_products( $initiate, $item, $subscription ) {
    $product_id = $item['product_id'];
    $no_auto_switch_products = array( 123, 456, 789 );

    if ( in_array( $product_id, $no_auto_switch_products ) ) {
        return false;
    }

    return $initiate;
}
add_filter( 'wcs_initiate_auto_switch', 'disable_auto_switch_for_certain_products', 10, 3 );
```

---

## Switch Links & UI

### woocommerce_subscriptions_switch_link

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:560`

**Description:** Filters the complete HTML for the switch link displayed on the subscription view page.

**Parameters:**
- `$switch_link` (string): The HTML for the switch link
- `$item_id` (int): The subscription item ID
- `$item` (array): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When displaying the subscription items table

**Usage Example:**
```php
/**
 * Customize switch link HTML
 *
 * @param string          $switch_link  Switch link HTML
 * @param int             $item_id      Item ID
 * @param array           $item         Subscription item
 * @param WC_Subscription $subscription Subscription object
 * @return string
 */
function customize_switch_link_html( $switch_link, $item_id, $item, $subscription ) {
    $product = $item->get_product();

    if ( ! $product ) {
        return $switch_link;
    }

    // Add icon before text
    $switch_link = str_replace(
        'class="wcs-switch-link',
        'class="wcs-switch-link custom-icon',
        $switch_link
    );

    // Add data attributes
    $switch_link = str_replace(
        '<a href=',
        '<a data-product-id="' . $product->get_id() . '" data-subscription-id="' . $subscription->get_id() . '" href=',
        $switch_link
    );

    return $switch_link;
}
add_filter( 'woocommerce_subscriptions_switch_link', 'customize_switch_link_html', 10, 4 );
```

**Related Hooks:**
- `woocommerce_subscriptions_switch_link_text`
- `woocommerce_subscriptions_switch_link_classes`

---

### woocommerce_subscriptions_switch_link_text

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:555`

**Description:** Filters the text displayed on the switch link button.

**Parameters:**
- `$switch_text` (string): The switch link text
- `$item_id` (int): The subscription item ID
- `$item` (array): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When generating the switch link

**Usage Example:**
```php
/**
 * Change switch link text based on product type
 *
 * @param string          $switch_text  Switch link text
 * @param int             $item_id      Item ID
 * @param array           $item         Subscription item
 * @param WC_Subscription $subscription Subscription object
 * @return string
 */
function customize_switch_link_text( $switch_text, $item_id, $item, $subscription ) {
    $product = $item->get_product();

    if ( ! $product ) {
        return $switch_text;
    }

    // Use different text for different product types
    if ( $product->is_virtual() ) {
        return __( 'Change Plan', 'your-textdomain' );
    }

    if ( $product->is_type( 'variable-subscription' ) ) {
        return __( 'Switch Variation', 'your-textdomain' );
    }

    return $switch_text;
}
add_filter( 'woocommerce_subscriptions_switch_link_text', 'customize_switch_link_text', 10, 4 );
```

**Related Hooks:**
- `woocommerce_subscriptions_switch_link`
- `woocommerce_subscriptions_switch_link_classes`

---

### woocommerce_subscriptions_switch_link_classes

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:556`

**Description:** Filters the CSS classes applied to the switch link.

**Parameters:**
- `$switch_classes` (array): Array of CSS classes
- `$item_id` (int): The subscription item ID
- `$item` (array): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When generating the switch link

**Usage Example:**
```php
/**
 * Add custom CSS classes to switch link
 *
 * @param array           $switch_classes CSS classes
 * @param int             $item_id        Item ID
 * @param array           $item           Subscription item
 * @param WC_Subscription $subscription   Subscription object
 * @return array
 */
function add_custom_switch_link_classes( $switch_classes, $item_id, $item, $subscription ) {
    $product = $item->get_product();

    if ( ! $product ) {
        return $switch_classes;
    }

    // Add product-specific class
    $switch_classes[] = 'switch-product-' . $product->get_id();

    // Add subscription status class
    $switch_classes[] = 'switch-status-' . $subscription->get_status();

    // Add custom class for variations
    if ( $product->is_type( 'subscription_variation' ) ) {
        $switch_classes[] = 'switch-variation';
    }

    return $switch_classes;
}
add_filter( 'woocommerce_subscriptions_switch_link_classes', 'add_custom_switch_link_classes', 10, 4 );
```

---

### woocommerce_subscriptions_switch_url

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:601`

**Description:** Filters the URL for the switch link. This is the URL the customer will be directed to when clicking the switch button.

**Parameters:**
- `$switch_url` (string): The switch URL
- `$item_id` (int): The subscription item ID
- `$item` (array): The subscription item
- `$subscription` (WC_Subscription): The subscription

**When it fires:** When generating the switch link URL

**Usage Example:**
```php
/**
 * Redirect switch to custom landing page
 *
 * @param string          $switch_url   Switch URL
 * @param int             $item_id      Item ID
 * @param array           $item         Subscription item
 * @param WC_Subscription $subscription Subscription object
 * @return string
 */
function custom_switch_landing_page( $switch_url, $item_id, $item, $subscription ) {
    $product = wc_get_product( $item['product_id'] );

    if ( ! $product ) {
        return $switch_url;
    }

    // For certain categories, redirect to custom comparison page
    $categories = $product->get_category_ids();
    $premium_category = 15; // Category ID

    if ( in_array( $premium_category, $categories ) ) {
        $custom_page = get_permalink( get_page_by_path( 'subscription-upgrade' ) );

        if ( $custom_page ) {
            return add_query_arg(
                array(
                    'switch-subscription' => $subscription->get_id(),
                    'item'                => $item_id,
                    '_wcsnonce'           => wp_create_nonce( 'wcs_switch_request' ),
                ),
                $custom_page
            );
        }
    }

    return $switch_url;
}
add_filter( 'woocommerce_subscriptions_switch_url', 'custom_switch_landing_page', 10, 4 );
```

---

### woocommerce_subscriptions_add_switch_query_args

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:627`

**Description:** Filters the URL after switch query arguments have been added.

**Parameters:**
- `$permalink` (string): The URL with switch query args
- `$subscription_id` (int): The subscription ID
- `$item_id` (int): The item ID

**When it fires:** After adding switch parameters to a URL

**Usage Example:**
```php
/**
 * Add custom tracking parameters to switch URLs
 *
 * @param string $permalink       URL with switch args
 * @param int    $subscription_id Subscription ID
 * @param int    $item_id         Item ID
 * @return string
 */
function add_switch_tracking_params( $permalink, $subscription_id, $item_id ) {
    return add_query_arg(
        array(
            'utm_source'   => 'subscription-switch',
            'utm_campaign' => 'subscription-' . $subscription_id,
        ),
        $permalink
    );
}
add_filter( 'woocommerce_subscriptions_add_switch_query_args', 'add_switch_tracking_params', 10, 3 );
```

---

### woocommerce_product_single_add_to_cart_text

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:147`

**Description:** WordPress core filter that's used by the switcher to modify the "Add to Cart" button text when viewing a product with switch parameters.

**Parameters:**
- `$text` (string): The button text
- `$product` (WC_Product): The product (added by Subscriptions)

**When it fires:** When displaying product single page with switch parameters in URL

**Usage Example:**
```php
/**
 * Customize add to cart text during switch
 *
 * @param string     $text    Button text
 * @param WC_Product $product Product object
 * @return string
 */
function customize_switch_add_to_cart_text( $text, $product ) {
    if ( ! isset( $_GET['switch-subscription'] ) ) {
        return $text;
    }

    return __( 'Complete Switch', 'your-textdomain' );
}
add_filter( 'woocommerce_product_single_add_to_cart_text', 'customize_switch_add_to_cart_text', 20, 2 );
```

---

### woocommerce_subscriptions_allow_switching_options

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:516`

**Description:** Allows adding custom switching options to the admin settings page.

**Parameters:**
- `$extra_switching_options` (array): Array of additional switching options

**When it fires:** When rendering the switching settings in WooCommerce > Settings > Subscriptions

**Usage Example:**
```php
/**
 * Add custom switching option
 *
 * @param array $extra_options Additional switching options
 * @return array
 */
function add_custom_switching_options( $extra_options ) {
    $extra_options[] = array(
        'id'       => 'cross_category',
        'label'    => __( 'Allow Switching Between Different Categories', 'your-textdomain' ),
        'desc_tip' => __( 'Enable switching even when products are in different categories.', 'your-textdomain' ),
    );

    return $extra_options;
}
add_filter( 'woocommerce_subscriptions_allow_switching_options', 'add_custom_switching_options' );
```

---

## Switch Proration

Proration hooks control how costs are calculated when switching between subscriptions, including handling prepaid amounts and calculating upgrade/downgrade costs.

### wcs_switch_proration_switch_type

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:324`

**Description:** Filters the switch type (upgrade, downgrade, or crossgrade) based on price comparison. This is crucial for determining proration behavior.

**Parameters:**
- `$switch_type` (string): The switch type ('upgrade', 'downgrade', or 'crossgrade')
- `$subscription` (WC_Subscription): The subscription being switched
- `$cart_item` (array): The cart item for the new product
- `$old_price_per_day` (float): The old product's price per day
- `$new_price_per_day` (float): The new product's price per day

**When it fires:** During proration calculations when determining switch type

**Usage Example:**
```php
/**
 * Treat all switches as upgrades for specific products
 * This will charge the customer the difference immediately
 *
 * @param string          $switch_type      Switch type
 * @param WC_Subscription $subscription     Subscription object
 * @param array           $cart_item        Cart item
 * @param float           $old_price_per_day Old price per day
 * @param float           $new_price_per_day New price per day
 * @return string
 */
function force_upgrade_type_for_premium_products( $switch_type, $subscription, $cart_item, $old_price_per_day, $new_price_per_day ) {
    $product_id = $cart_item['product_id'];
    $premium_products = array( 123, 456, 789 );

    if ( in_array( $product_id, $premium_products ) ) {
        return 'upgrade'; // Force upgrade treatment
    }

    return $switch_type;
}
add_filter( 'wcs_switch_proration_switch_type', 'force_upgrade_type_for_premium_products', 10, 5 );
```

**Related Hooks:**
- `wcs_switch_proration_extra_to_pay`
- `wcs_switch_should_prorate_recurring_price`

---

### wcs_switch_proration_extra_to_pay

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:374`

**Description:** Filters the prorated amount to charge for an upgrade. This is the key hook for customizing upgrade costs.

**Parameters:**
- `$extra_to_pay` (float): The amount to charge now
- `$subscription` (WC_Subscription): The subscription being switched
- `$cart_item` (array): The cart item for the new product
- `$days_in_old_cycle` (int): Days in the old billing cycle

**When it fires:** During upgrade cost calculations

**Usage Example:**
```php
/**
 * Apply minimum upgrade charge
 *
 * @param float           $extra_to_pay     Amount to charge
 * @param WC_Subscription $subscription     Subscription object
 * @param array           $cart_item        Cart item
 * @param int             $days_in_old_cycle Days in old cycle
 * @return float
 */
function apply_minimum_upgrade_charge( $extra_to_pay, $subscription, $cart_item, $days_in_old_cycle ) {
    $minimum_charge = 5.00; // Minimum $5 upgrade fee

    // If calculated charge is less than minimum, use minimum
    if ( $extra_to_pay > 0 && $extra_to_pay < $minimum_charge ) {
        return $minimum_charge;
    }

    return $extra_to_pay;
}
add_filter( 'wcs_switch_proration_extra_to_pay', 'apply_minimum_upgrade_charge', 10, 4 );
```

**Complete Proration Example:**
```php
/**
 * Custom proration calculation for specific category
 * Charges 75% of the difference instead of 100%
 *
 * @param float           $extra_to_pay     Amount to charge
 * @param WC_Subscription $subscription     Subscription object
 * @param array           $cart_item        Cart item
 * @param int             $days_in_old_cycle Days in old cycle
 * @return float
 */
function custom_category_proration( $extra_to_pay, $subscription, $cart_item, $days_in_old_cycle ) {
    $product = $cart_item['data'];
    $special_category = 25; // Category ID

    if ( ! $product || ! has_term( $special_category, 'product_cat', $product->get_id() ) ) {
        return $extra_to_pay;
    }

    // Apply 25% discount to upgrade cost as loyalty benefit
    $discounted_amount = $extra_to_pay * 0.75;

    // Add note to order about the discount
    if ( WC()->cart ) {
        WC()->session->set( 'switch_proration_discount', $extra_to_pay - $discounted_amount );
    }

    return $discounted_amount;
}
add_filter( 'wcs_switch_proration_extra_to_pay', 'custom_category_proration', 10, 4 );
```

**Related Hooks:**
- `wcs_switch_proration_switch_type`
- `wcs_switch_proration_new_price_per_day`
- `wcs_switch_proration_old_price_per_day`

---

### wcs_switch_proration_old_price_per_day

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:185`

**Description:** Filters the old subscription's price per day used in proration calculations.

**Parameters:**
- `$old_price_per_day` (float): The old price per day
- `$subscription` (WC_Subscription): The subscription
- `$cart_item` (array): The cart item
- `$total_paid_for_current_period` (float): Total already paid
- `$days_in_old_cycle` (int): Days in the old billing cycle

**When it fires:** When calculating the old product's daily price for proration

**Usage Example:**
```php
/**
 * Adjust old price calculation for products with usage fees
 * Include average usage fees in the old price per day
 *
 * @param float           $old_price_per_day Old price per day
 * @param WC_Subscription $subscription      Subscription object
 * @param array           $cart_item         Cart item
 * @param float           $total_paid        Total paid for period
 * @param int             $days_in_old_cycle Days in old cycle
 * @return float
 */
function include_usage_fees_in_old_price( $old_price_per_day, $subscription, $cart_item, $total_paid, $days_in_old_cycle ) {
    // Get average usage fees from past 3 renewals
    $renewal_orders = $subscription->get_related_orders( 'all', 'renewal' );
    $usage_fees = array();
    $count = 0;

    foreach ( array_slice( $renewal_orders, 0, 3 ) as $order ) {
        foreach ( $order->get_fees() as $fee ) {
            if ( strpos( $fee->get_name(), 'Usage Fee' ) !== false ) {
                $usage_fees[] = $fee->get_total();
                $count++;
            }
        }
    }

    if ( $count > 0 ) {
        $average_usage_fee = array_sum( $usage_fees ) / $count;
        $usage_fee_per_day = $average_usage_fee / $days_in_old_cycle;
        $old_price_per_day += $usage_fee_per_day;
    }

    return $old_price_per_day;
}
add_filter( 'wcs_switch_proration_old_price_per_day', 'include_usage_fees_in_old_price', 10, 5 );
```

**Related Hooks:**
- `wcs_switch_proration_new_price_per_day`
- `wcs_switch_total_paid_for_current_period`

---

### wcs_switch_proration_new_price_per_day

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:224`

**Description:** Filters the new product's price per day used in proration calculations.

**Parameters:**
- `$new_price_per_day` (float): The new price per day
- `$subscription` (WC_Subscription): The subscription
- `$cart_item` (array): The cart item
- `$days_in_new_cycle` (int): Days in the new billing cycle

**When it fires:** When calculating the new product's daily price for proration

**Usage Example:**
```php
/**
 * Apply volume discount to new price per day calculation
 *
 * @param float           $new_price_per_day New price per day
 * @param WC_Subscription $subscription      Subscription object
 * @param array           $cart_item         Cart item
 * @param int             $days_in_new_cycle Days in new cycle
 * @return float
 */
function apply_volume_discount_to_new_price( $new_price_per_day, $subscription, $cart_item, $days_in_new_cycle ) {
    // Count total active subscriptions for this customer
    $customer_subscriptions = wcs_get_users_subscriptions( $subscription->get_user_id() );
    $active_count = 0;

    foreach ( $customer_subscriptions as $sub ) {
        if ( $sub->has_status( 'active' ) ) {
            $active_count++;
        }
    }

    // Apply discount based on number of subscriptions
    if ( $active_count >= 3 ) {
        $discount = 0.15; // 15% discount for 3+ subscriptions
    } elseif ( $active_count >= 2 ) {
        $discount = 0.10; // 10% discount for 2+ subscriptions
    } else {
        $discount = 0;
    }

    if ( $discount > 0 ) {
        $new_price_per_day = $new_price_per_day * ( 1 - $discount );
    }

    return $new_price_per_day;
}
add_filter( 'wcs_switch_proration_new_price_per_day', 'apply_volume_discount_to_new_price', 10, 4 );
```

**Related Hooks:**
- `wcs_switch_proration_old_price_per_day`
- `wcs_switch_proration_days_in_new_cycle`

---

### wcs_switch_proration_days_in_old_cycle

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:376`

**Description:** Filters the number of days in the old subscription's billing cycle for proration calculations.

**Parameters:**
- `$days_in_old_cycle` (int): Days in the old cycle
- `$subscription` (WC_Subscription): The subscription
- `$cart_item` (array): The cart item

**When it fires:** When calculating proration amounts

**Usage Example:**
```php
/**
 * Adjust old cycle days for promotional subscriptions
 * Promotional subscriptions had extended first billing period
 *
 * @param int             $days_in_old_cycle Days in old cycle
 * @param WC_Subscription $subscription      Subscription object
 * @param array           $cart_item         Cart item
 * @return int
 */
function adjust_promo_cycle_days( $days_in_old_cycle, $subscription, $cart_item ) {
    // Check if this was a promotional subscription with extended period
    $is_promo = $subscription->get_meta( '_is_promotional_subscription' );

    if ( 'yes' === $is_promo ) {
        // Promotional subscriptions had 45 days instead of 30
        $normal_cycle = wcs_get_days_in_cycle(
            $subscription->get_billing_period(),
            $subscription->get_billing_interval()
        );

        if ( $days_in_old_cycle > $normal_cycle ) {
            // Use normal cycle length for proration fairness
            return $normal_cycle;
        }
    }

    return $days_in_old_cycle;
}
add_filter( 'wcs_switch_proration_days_in_old_cycle', 'adjust_promo_cycle_days', 10, 3 );
```

---

### wcs_switch_proration_days_in_new_cycle

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:408`

**Description:** Filters the number of days in the new product's billing cycle for proration calculations.

**Parameters:**
- `$days_in_new_cycle` (int): Days in the new cycle
- `$subscription` (WC_Subscription): The subscription
- `$cart_item` (array): The cart item
- `$days_in_old_cycle` (int): Days in the old cycle

**When it fires:** When calculating proration amounts

**Usage Example:**
```php
/**
 * Normalize billing cycles for proration calculations
 *
 * @param int             $days_in_new_cycle Days in new cycle
 * @param WC_Subscription $subscription      Subscription object
 * @param array           $cart_item         Cart item
 * @param int             $days_in_old_cycle Days in old cycle
 * @return int
 */
function normalize_new_cycle_days( $days_in_new_cycle, $subscription, $cart_item, $days_in_old_cycle ) {
    // Normalize monthly cycles to exactly 30 days for consistent proration
    $product = $cart_item['data'];
    $period = WC_Subscriptions_Product::get_period( $product );
    $interval = WC_Subscriptions_Product::get_interval( $product );

    if ( 'month' === $period && 1 === $interval ) {
        return 30;
    }

    return $days_in_new_cycle;
}
add_filter( 'wcs_switch_proration_days_in_new_cycle', 'normalize_new_cycle_days', 10, 4 );
```

---

### wcs_switch_total_paid_for_current_period

**Type:** Filter

**Location:** `class-wcs-switch-cart-item.php:287`

**Description:** Filters the total amount paid for the current billing period, used in proration calculations.

**Parameters:**
- `$total_paid_for_current_period` (float): Total paid for current period
- `$subscription` (WC_Subscription): The subscription
- `$existing_item` (WC_Order_Item_Product): The existing subscription item

**When it fires:** When calculating how much credit the customer has from their current subscription

**Usage Example:**
```php
/**
 * Exclude one-time setup fees from proration credit
 *
 * @param float                  $total_paid    Total paid
 * @param WC_Subscription        $subscription  Subscription object
 * @param WC_Order_Item_Product  $existing_item Existing item
 * @return float
 */
function exclude_setup_fees_from_proration( $total_paid, $subscription, $existing_item ) {
    // Get the parent order
    $parent_order = $subscription->get_parent();

    if ( ! $parent_order ) {
        return $total_paid;
    }

    // Subtract any setup fees that were charged
    foreach ( $parent_order->get_fees() as $fee ) {
        if ( strpos( strtolower( $fee->get_name() ), 'setup' ) !== false ) {
            $total_paid -= abs( $fee->get_total() );
        }
    }

    return max( 0, $total_paid ); // Ensure non-negative
}
add_filter( 'wcs_switch_total_paid_for_current_period', 'exclude_setup_fees_from_proration', 10, 3 );
```

---

### wcs_switch_should_prorate_recurring_price

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:225`

**Description:** Filters whether the recurring price should be prorated for the switch. This overrides the admin setting on a per-switch basis.

**Parameters:**
- `$should_prorate` (bool): Whether to prorate
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** Before calculating prorated totals

**Usage Example:**
```php
/**
 * Always prorate for specific product categories
 *
 * @param bool                  $should_prorate Whether to prorate
 * @param WCS_Switch_Cart_Item  $switch_item    Switch item object
 * @return bool
 */
function force_proration_for_category( $should_prorate, $switch_item ) {
    $product = $switch_item->product;
    $always_prorate_category = 30;

    if ( has_term( $always_prorate_category, 'product_cat', $product->get_id() ) ) {
        return true;
    }

    // Never prorate for certain products
    $never_prorate_products = array( 100, 200, 300 );
    if ( in_array( $product->get_id(), $never_prorate_products ) ) {
        return false;
    }

    return $should_prorate;
}
add_filter( 'wcs_switch_should_prorate_recurring_price', 'force_proration_for_category', 10, 2 );
```

**Related Hooks:**
- `wcs_switch_proration_reduce_pre_paid_term`
- `wcs_switch_should_extend_prepaid_term`

---

### wcs_switch_proration_reduce_pre_paid_term

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:266`

**Description:** Filters whether to reduce the prepaid term when switching. This affects when the next payment will be charged.

**Parameters:**
- `$should_reduce` (bool): Whether to reduce prepaid term
- `$subscription` (WC_Subscription): The subscription
- `$cart_item` (array): The cart item
- `$days_in_old_cycle` (int): Days in old cycle
- `$days_in_new_cycle` (int): Days in new cycle
- `$old_price_per_day` (float): Old price per day
- `$new_price_per_day` (float): New price per day

**When it fires:** When determining if the next payment date should be moved earlier

**Usage Example:**
```php
/**
 * Reduce prepaid term based on custom logic
 *
 * @param bool            $should_reduce     Whether to reduce
 * @param WC_Subscription $subscription      Subscription object
 * @param array           $cart_item         Cart item
 * @param int             $days_in_old_cycle Days in old cycle
 * @param int             $days_in_new_cycle Days in new cycle
 * @param float           $old_price_per_day Old price per day
 * @param float           $new_price_per_day New price per day
 * @return bool
 */
function custom_prepaid_term_reduction( $should_reduce, $subscription, $cart_item, $days_in_old_cycle, $days_in_new_cycle, $old_price_per_day, $new_price_per_day ) {
    // Don't reduce prepaid term if customer has been a subscriber for over a year
    $start_date = $subscription->get_date( 'start' );
    $days_subscribed = floor( ( current_time( 'timestamp' ) - strtotime( $start_date ) ) / DAY_IN_SECONDS );

    if ( $days_subscribed > 365 ) {
        return false; // Loyalty benefit: keep existing prepaid term
    }

    // Always reduce for significant frequency changes
    if ( abs( $days_in_old_cycle - $days_in_new_cycle ) > 7 ) {
        return true;
    }

    return $should_reduce;
}
add_filter( 'wcs_switch_proration_reduce_pre_paid_term', 'custom_prepaid_term_reduction', 10, 7 );
```

**Related Hooks:**
- `wcs_switch_should_extend_prepaid_term`
- `wcs_switch_days_to_extend_prepaid_term`

---

### wcs_switch_should_extend_prepaid_term

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:120`

**Description:** Filters whether to extend the prepaid term for downgrades. Gives customers credit for unused time by pushing the next payment date further.

**Parameters:**
- `$should_extend` (bool): Whether to extend prepaid term
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** When calculating if next payment should be delayed for downgrades

**Usage Example:**
```php
/**
 * Extend prepaid term for all downgrades, not just virtual products
 *
 * @param bool                  $should_extend Whether to extend
 * @param WCS_Switch_Cart_Item  $switch_item   Switch item object
 * @return bool
 */
function always_extend_for_downgrades( $should_extend, $switch_item ) {
    $switch_type = $switch_item->get_switch_type();

    // Extend prepaid term for all downgrades
    if ( 'downgrade' === $switch_type ) {
        return true;
    }

    return $should_extend;
}
add_filter( 'wcs_switch_should_extend_prepaid_term', 'always_extend_for_downgrades', 10, 2 );
```

**Complete Prepaid Extension Example:**
```php
/**
 * Custom prepaid term extension with maximum limit
 *
 * @param bool                  $should_extend Whether to extend
 * @param WCS_Switch_Cart_Item  $switch_item   Switch item object
 * @return bool
 */
function limit_prepaid_extension( $should_extend, $switch_item ) {
    if ( ! $should_extend ) {
        return $should_extend;
    }

    $subscription = $switch_item->subscription;
    $next_payment = $subscription->get_time( 'next_payment' );
    $now = current_time( 'timestamp' );

    // Calculate how many days the extension would add
    $days_until_next_payment = floor( ( $next_payment - $now ) / DAY_IN_SECONDS );

    // Don't extend if next payment is already more than 60 days away
    if ( $days_until_next_payment > 60 ) {
        return false;
    }

    return true;
}
add_filter( 'wcs_switch_should_extend_prepaid_term', 'limit_prepaid_extension', 10, 2 );
```

**Related Hooks:**
- `wcs_switch_days_to_extend_prepaid_term`
- `wcs_switch_proration_reduce_pre_paid_term`

---

### wcs_switch_days_to_extend_prepaid_term

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:415`

**Description:** Filters the number of days to extend the prepaid term for downgrades.

**Parameters:**
- `$days_to_add` (int): Days to add to next payment date
- `$cart_item_key` (string): The cart item key
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** When calculating how many days to push the next payment date

**Usage Example:**
```php
/**
 * Add bonus days when extending prepaid term
 *
 * @param int                   $days_to_add   Days to add
 * @param string                $cart_item_key Cart item key
 * @param WCS_Switch_Cart_Item  $switch_item   Switch item object
 * @return int
 */
function add_bonus_extension_days( $days_to_add, $cart_item_key, $switch_item ) {
    $subscription = $switch_item->subscription;

    // Check if customer has been loyal (1+ years)
    $start_date = $subscription->get_date( 'start' );
    $months_subscribed = ( current_time( 'timestamp' ) - strtotime( $start_date ) ) / ( 30 * DAY_IN_SECONDS );

    if ( $months_subscribed >= 12 ) {
        // Add 7 bonus days for loyal customers
        $days_to_add += 7;
    }

    return $days_to_add;
}
add_filter( 'wcs_switch_days_to_extend_prepaid_term', 'add_bonus_extension_days', 10, 3 );
```

---

### wcs_switch_should_prorate_sign_up_fee

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:302`

**Description:** Filters whether sign-up fees should be prorated when switching.

**Parameters:**
- `$should_prorate` (bool): Whether to prorate sign-up fees
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** Before calculating sign-up fee amounts

**Usage Example:**
```php
/**
 * Always prorate sign-up fees for switches from trial subscriptions
 *
 * @param bool                  $should_prorate Whether to prorate
 * @param WCS_Switch_Cart_Item  $switch_item    Switch item object
 * @return bool
 */
function prorate_signup_fee_for_trial_switches( $should_prorate, $switch_item ) {
    $subscription = $switch_item->subscription;

    // If switching during or just after trial, prorate sign-up fee
    if ( $switch_item->is_switch_during_trial() ) {
        return true;
    }

    return $should_prorate;
}
add_filter( 'wcs_switch_should_prorate_sign_up_fee', 'prorate_signup_fee_for_trial_switches', 10, 2 );
```

---

### wcs_switch_sign_up_fee

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:320`

**Description:** Filters the sign-up fee amount to charge for the switch.

**Parameters:**
- `$subscription_sign_up_fee` (float): The sign-up fee amount
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** After calculating the prorated sign-up fee

**Usage Example:**
```php
/**
 * Waive sign-up fee for downgrades
 *
 * @param float                 $sign_up_fee Sign-up fee amount
 * @param WCS_Switch_Cart_Item  $switch_item Switch item object
 * @return float
 */
function waive_signup_fee_for_downgrades( $sign_up_fee, $switch_item ) {
    $switch_type = $switch_item->get_switch_type();

    if ( 'downgrade' === $switch_type ) {
        return 0; // No sign-up fee for downgrades
    }

    return $sign_up_fee;
}
add_filter( 'wcs_switch_sign_up_fee', 'waive_signup_fee_for_downgrades', 10, 2 );
```

---

### wcs_switch_should_prorate_length

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:288`

**Description:** Filters whether the subscription length should be prorated. This affects how many payments remain.

**Parameters:**
- `$should_prorate` (bool): Whether to prorate length
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** Before calculating remaining payment count

**Usage Example:**
```php
/**
 * Always prorate length for subscriptions with more than 6 months remaining
 *
 * @param bool                  $should_prorate Whether to prorate
 * @param WCS_Switch_Cart_Item  $switch_item    Switch item object
 * @return bool
 */
function prorate_length_for_long_subscriptions( $should_prorate, $switch_item ) {
    $subscription = $switch_item->subscription;
    $end_date = $subscription->get_time( 'end' );

    if ( ! $end_date ) {
        return $should_prorate; // Unlimited subscription
    }

    $months_remaining = ( $end_date - current_time( 'timestamp' ) ) / ( 30 * DAY_IN_SECONDS );

    if ( $months_remaining > 6 ) {
        return true; // Prorate to give fair payment count
    }

    return $should_prorate;
}
add_filter( 'wcs_switch_should_prorate_length', 'prorate_length_for_long_subscriptions', 10, 2 );
```

---

### wcs_switch_length_remaining

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:446`

**Description:** Filters the number of payments remaining after the switch.

**Parameters:**
- `$length_remaining` (int): Number of payments remaining
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object

**When it fires:** After calculating the remaining payment count

**Usage Example:**
```php
/**
 * Add bonus renewal cycles for upgrades
 *
 * @param int                   $length_remaining Payments remaining
 * @param WCS_Switch_Cart_Item  $switch_item      Switch item object
 * @return int
 */
function add_bonus_cycles_for_upgrades( $length_remaining, $switch_item ) {
    $switch_type = $switch_item->get_switch_type();

    if ( 'upgrade' === $switch_type ) {
        // Add 2 bonus cycles for upgrades
        $length_remaining += 2;
    }

    return $length_remaining;
}
add_filter( 'wcs_switch_length_remaining', 'add_bonus_cycles_for_upgrades', 10, 2 );
```

---

### wcs_switch_calculations_completed

**Type:** Action

**Location:** `class-wcs-switch-totals-calculator.php:134`

**Description:** Fires after all switch calculations have been completed for an item.

**Parameters:**
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object
- `$cart_item_key` (string): The cart item key

**When it fires:** After calculating all prorated amounts and dates

**Usage Example:**
```php
/**
 * Log switch calculations for debugging
 *
 * @param WCS_Switch_Cart_Item $switch_item    Switch item object
 * @param string               $cart_item_key  Cart item key
 */
function log_switch_calculations( $switch_item, $cart_item_key ) {
    if ( ! defined( 'WCS_DEBUG' ) || ! WCS_DEBUG ) {
        return;
    }

    $log_data = array(
        'subscription_id'      => $switch_item->subscription->get_id(),
        'switch_type'          => $switch_item->get_switch_type(),
        'old_price_per_day'    => $switch_item->get_old_price_per_day(),
        'new_price_per_day'    => $switch_item->get_new_price_per_day(),
        'days_in_old_cycle'    => $switch_item->get_days_in_old_cycle(),
        'days_in_new_cycle'    => $switch_item->get_days_in_new_cycle(),
        'days_until_payment'   => $switch_item->get_days_until_next_payment(),
        'total_paid'           => $switch_item->get_total_paid_for_current_period(),
    );

    error_log( 'Switch Calculation: ' . print_r( $log_data, true ) );
}
add_action( 'wcs_switch_calculations_completed', 'log_switch_calculations', 10, 2 );
```

---

### wcs_proration_switch_item_from_cart_item

**Type:** Filter

**Location:** `class-wcs-switch-totals-calculator.php:195`

**Description:** Filters the switch item object after it's created from the cart item. Allows modifying switch item properties before calculations.

**Parameters:**
- `$switch_item` (WCS_Switch_Cart_Item): The switch item object
- `$cart_item` (array): The cart item
- `$cart_item_key` (string): The cart item key

**When it fires:** When converting cart items to switch item objects

**Usage Example:**
```php
/**
 * Modify switch item properties before calculations
 *
 * @param WCS_Switch_Cart_Item $switch_item    Switch item object
 * @param array                $cart_item      Cart item
 * @param string               $cart_item_key  Cart item key
 * @return WCS_Switch_Cart_Item
 */
function modify_switch_item_before_calculations( $switch_item, $cart_item, $cart_item_key ) {
    // Force specific next payment timestamp for special cases
    $product = $cart_item['data'];

    if ( has_term( 'priority', 'product_tag', $product->get_id() ) ) {
        // Priority products process immediately
        $switch_item->next_payment_timestamp = current_time( 'timestamp' ) + DAY_IN_SECONDS;
    }

    return $switch_item;
}
add_filter( 'wcs_proration_switch_item_from_cart_item', 'modify_switch_item_before_calculations', 10, 3 );
```

---

## Switch Coupons

### woocommerce_subscriptions_retain_coupon_on_switch

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:1339`

**Description:** Filters whether a coupon should be retained (automatically applied) when switching subscriptions.

**Parameters:**
- `$retain` (bool): Whether to retain the coupon (default: false)
- `$coupon_code` (string): The coupon code
- `$coupon` (WC_Coupon): The coupon object
- `$subscription` (WC_Subscription): The subscription being switched

**When it fires:** When a subscription switch is added to cart, before applying coupons

**Usage Example:**
```php
/**
 * Retain lifetime discount coupons on switch
 *
 * @param bool            $retain       Whether to retain coupon
 * @param string          $coupon_code  Coupon code
 * @param WC_Coupon       $coupon       Coupon object
 * @param WC_Subscription $subscription Subscription object
 * @return bool
 */
function retain_lifetime_discount_coupons( $retain, $coupon_code, $coupon, $subscription ) {
    // Retain coupons with 'lifetime' in meta
    if ( 'yes' === $coupon->get_meta( 'lifetime_discount' ) ) {
        return true;
    }

    // Retain coupons for VIP customers
    $customer_id = $subscription->get_user_id();
    $is_vip = get_user_meta( $customer_id, '_is_vip_customer', true );

    if ( 'yes' === $is_vip ) {
        return true;
    }

    return $retain;
}
add_filter( 'woocommerce_subscriptions_retain_coupon_on_switch', 'retain_lifetime_discount_coupons', 10, 4 );
```

**Complete Example:**
```php
/**
 * Advanced coupon retention with category and product restrictions
 *
 * @param bool            $retain       Whether to retain coupon
 * @param string          $coupon_code  Coupon code
 * @param WC_Coupon       $coupon       Coupon object
 * @param WC_Subscription $subscription Subscription object
 * @return bool
 */
function advanced_coupon_retention( $retain, $coupon_code, $coupon, $subscription ) {
    // Always retain "first order" or "welcome" coupons
    $always_retain = array( 'WELCOME10', 'FIRSTORDER', 'LOYALTY20' );
    if ( in_array( $coupon_code, $always_retain ) ) {
        return true;
    }

    // Check if coupon is valid for products in the cart
    $cart = WC()->cart;
    if ( ! $cart ) {
        return $retain;
    }

    foreach ( $cart->get_cart() as $cart_item ) {
        if ( ! isset( $cart_item['subscription_switch'] ) ) {
            continue;
        }

        $product = $cart_item['data'];

        // Check if coupon applies to this product's categories
        $product_categories = wp_get_post_terms( $product->get_id(), 'product_cat', array( 'fields' => 'ids' ) );
        $coupon_categories = $coupon->get_product_categories();

        if ( ! empty( $coupon_categories ) && ! empty( array_intersect( $product_categories, $coupon_categories ) ) ) {
            return true;
        }

        // Check excluded categories
        $excluded_categories = $coupon->get_excluded_product_categories();
        if ( ! empty( $excluded_categories ) && ! empty( array_intersect( $product_categories, $excluded_categories ) ) ) {
            return false;
        }
    }

    return $retain;
}
add_filter( 'woocommerce_subscriptions_retain_coupon_on_switch', 'advanced_coupon_retention', 10, 4 );
```

**Usage Notes:**
- By default, coupons are NOT retained when switching
- Use this filter to specify which coupons should carry over
- Retained coupons are automatically added to the cart
- Consider checking coupon validity for new products

---

### woocommerce_subscriptions_switch_added_to_cart

**Type:** Action

**Location:** `class-wc-subscriptions-switcher.php:1324`

**Description:** Fires when a subscription switch product has been successfully added to the cart.

**Parameters:**
- `$subscription` (WC_Subscription): The subscription being switched
- `$existing_item` (WC_Order_Item_Product): The existing subscription item being replaced
- `$cart_item_key` (string): The cart item key for the new product
- `$cart_item` (array): The cart item data

**When it fires:** After a product is added to cart with switch parameters

**Usage Example:**
```php
/**
 * Automatically apply coupon based on switch type
 *
 * @param WC_Subscription       $subscription   Subscription object
 * @param WC_Order_Item_Product $existing_item  Existing item
 * @param string                $cart_item_key  Cart item key
 * @param array                 $cart_item      Cart item data
 */
function apply_switch_type_coupon( $subscription, $existing_item, $cart_item_key, $cart_item ) {
    // Determine switch type from cart item
    $switch_type = isset( $cart_item['subscription_switch']['upgraded_or_downgraded'] )
        ? $cart_item['subscription_switch']['upgraded_or_downgraded']
        : '';

    // Apply coupon based on switch type
    $coupon_code = '';

    if ( 'upgraded' === $switch_type ) {
        $coupon_code = 'UPGRADE10'; // 10% off upgrades
    } elseif ( 'downgraded' === $switch_type ) {
        $coupon_code = 'DOWNGRADE5'; // 5% off downgrades
    }

    if ( $coupon_code && ! WC()->cart->has_discount( $coupon_code ) ) {
        // Check if coupon exists and is valid
        $coupon = new WC_Coupon( $coupon_code );

        if ( $coupon->get_id() ) {
            WC()->cart->add_discount( $coupon_code );
            wc_add_notice(
                sprintf( __( 'Switch discount "%s" applied!', 'your-textdomain' ), $coupon_code ),
                'success'
            );
        }
    }
}
add_action( 'woocommerce_subscriptions_switch_added_to_cart', 'apply_switch_type_coupon', 10, 4 );
```

**Related Hooks:**
- `woocommerce_subscriptions_retain_coupon_on_switch`

---

## Switch Cart

### woocommerce_subscriptions_calculated_total

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:117`, `134`, `149`

**Description:** Standard WooCommerce filter that's used multiple times during switch processing to set fees, check payment requirements, and clean up.

**Parameters:**
- `$total` (float): The calculated cart total

**When it fires:** Multiple times during cart total calculations

**Usage Example:**
```php
/**
 * Add switch processing fee
 *
 * @param float $total Cart total
 * @return float
 */
function add_switch_processing_fee( $total ) {
    if ( ! WC_Subscriptions_Switcher::cart_contains_switches( 'any' ) ) {
        return $total;
    }

    // Add $2 processing fee for switches
    $fee_amount = 2.00;

    // Only add fee once
    static $fee_added = false;
    if ( ! $fee_added ) {
        WC()->cart->add_fee( __( 'Switch Processing Fee', 'your-textdomain' ), $fee_amount );
        $fee_added = true;
    }

    return $total;
}
add_filter( 'woocommerce_subscriptions_calculated_total', 'add_switch_processing_fee', 10 );
```

---

### woocommerce_cart_needs_payment

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:120`

**Description:** WooCommerce filter used to determine if payment is required for a $0 cart when switching from manual to automatic renewals.

**Parameters:**
- `$needs_payment` (bool): Whether cart needs payment
- `$cart` (WC_Cart): The cart object

**When it fires:** When checking if cart requires payment

**Usage Example:**
```php
/**
 * Always require payment method for switches
 *
 * @param bool    $needs_payment Whether payment needed
 * @param WC_Cart $cart          Cart object
 * @return bool
 */
function require_payment_for_all_switches( $needs_payment, $cart ) {
    if ( WC_Subscriptions_Switcher::cart_contains_switches( 'any' ) ) {
        return true; // Always show payment gateway selection
    }

    return $needs_payment;
}
add_filter( 'woocommerce_cart_needs_payment', 'require_payment_for_all_switches', 60, 2 );
```

---

### wcs_recurring_cart_next_payment_date

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:86`

**Description:** Filters the next payment date for recurring carts when they contain switches. Ensures prorated dates are used.

**Parameters:**
- `$first_renewal_date` (string): The next payment date (Y-m-d H:i:s format)
- `$cart` (WC_Cart): The recurring cart object

**When it fires:** When calculating the next payment date for display and processing

**Usage Example:**
```php
/**
 * Align switch payment dates to first of month
 *
 * @param string  $first_renewal_date Next payment date
 * @param WC_Cart $cart               Recurring cart
 * @return string
 */
function align_switch_payment_to_month_start( $first_renewal_date, $cart ) {
    foreach ( $cart->get_cart() as $cart_item ) {
        if ( ! isset( $cart_item['subscription_switch'] ) ) {
            continue;
        }

        // If there's a calculated first payment timestamp
        if ( isset( $cart_item['subscription_switch']['first_payment_timestamp'] ) &&
             0 != $cart_item['subscription_switch']['first_payment_timestamp'] ) {

            $timestamp = $cart_item['subscription_switch']['first_payment_timestamp'];

            // Move to first of next month
            $date = new DateTime();
            $date->setTimestamp( $timestamp );
            $date->modify( 'first day of next month' );
            $date->setTime( 0, 0, 0 );

            return $date->format( 'Y-m-d H:i:s' );
        }
    }

    return $first_renewal_date;
}
add_filter( 'wcs_recurring_cart_next_payment_date', 'align_switch_payment_to_month_start', 110, 2 );
```

---

### wcs_recurring_cart_end_date

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:89`

**Description:** Filters the end date for recurring carts when they contain switches.

**Parameters:**
- `$end_date` (string): The end date (Y-m-d H:i:s format)
- `$cart` (WC_Cart): The recurring cart object
- `$product` (WC_Product): The product being switched to

**When it fires:** When calculating the end date for display and processing

**Usage Example:**
```php
/**
 * Extend end date for annual upgrades
 *
 * @param string     $end_date End date
 * @param WC_Cart    $cart     Recurring cart
 * @param WC_Product $product  Product
 * @return string
 */
function extend_annual_upgrade_end_date( $end_date, $cart, $product ) {
    if ( ! $end_date || '0' === $end_date ) {
        return $end_date;
    }

    foreach ( $cart->get_cart() as $cart_item ) {
        if ( ! isset( $cart_item['subscription_switch'] ) ) {
            continue;
        }

        // If switching to annual and upgrading, add bonus 2 months
        if ( $product && $cart_item['data']->get_id() === $product->get_id() ) {
            $period = WC_Subscriptions_Product::get_period( $product );
            $upgraded = isset( $cart_item['subscription_switch']['upgraded_or_downgraded'] ) &&
                       'upgraded' === $cart_item['subscription_switch']['upgraded_or_downgraded'];

            if ( 'year' === $period && $upgraded ) {
                $end_timestamp = strtotime( $end_date );
                $end_timestamp += ( 2 * 30 * DAY_IN_SECONDS ); // Add 2 months
                return gmdate( 'Y-m-d H:i:s', $end_timestamp );
            }
        }
    }

    return $end_date;
}
add_filter( 'wcs_recurring_cart_end_date', 'extend_annual_upgrade_end_date', 110, 3 );
```

---

### woocommerce_subscriptions_recurring_cart_key

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:83`

**Description:** Filters the recurring cart key to ensure switch items are grouped correctly and separately from regular subscription purchases.

**Parameters:**
- `$cart_key` (string): The recurring cart key
- `$cart_item` (array): The cart item

**When it fires:** When grouping cart items into recurring carts

**Usage Example:**
```php
/**
 * Separate switches by subscription ID in cart
 *
 * @param string $cart_key  Cart key
 * @param array  $cart_item Cart item
 * @return string
 */
function separate_switches_by_subscription( $cart_key, $cart_item ) {
    if ( isset( $cart_item['subscription_switch']['subscription_id'] ) ) {
        // Already handled by default, but you can modify grouping logic
        // For example, group by customer meta:
        $subscription = wcs_get_subscription( $cart_item['subscription_switch']['subscription_id'] );

        if ( $subscription ) {
            $priority = $subscription->get_meta( '_priority_level' );
            if ( $priority ) {
                $cart_key .= '_priority_' . $priority;
            }
        }
    }

    return $cart_key;
}
add_filter( 'woocommerce_subscriptions_recurring_cart_key', 'separate_switches_by_subscription', 20, 2 );
```

---

### woocommerce_order_item_quantity

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:126`

**Description:** WooCommerce filter used to prevent stock reduction for switch order items.

**Parameters:**
- `$quantity` (int): The quantity to reduce from stock
- `$order` (WC_Order): The order
- `$order_item` (WC_Order_Item): The order item

**When it fires:** When processing order stock reduction

**Usage Example:**
```php
/**
 * Custom stock handling for switches
 *
 * @param int              $quantity   Quantity to reduce
 * @param WC_Order         $order      Order object
 * @param WC_Order_Item    $order_item Order item
 * @return int
 */
function custom_switch_stock_handling( $quantity, $order, $order_item ) {
    if ( ! wcs_order_contains_switch( $order ) ) {
        return $quantity;
    }

    // For digital products in switches, never reduce stock
    $product = $order_item->get_product();

    if ( $product && $product->is_virtual() ) {
        return 0; // Don't reduce stock
    }

    return $quantity;
}
add_filter( 'woocommerce_order_item_quantity', 'custom_switch_stock_handling', 20, 3 );
```

---

### woocommerce_subscriptions_product_price_string_inclusions

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:77`

**Description:** Filters which price components to display in the product price string when switching.

**Parameters:**
- `$inclusions` (array): Array of price string inclusions
- `$product` (WC_Product): The product

**When it fires:** When displaying product prices during switch flow

**Usage Example:**
```php
/**
 * Customize price string display during switching
 *
 * @param array      $inclusions Price inclusions
 * @param WC_Product $product    Product object
 * @return array
 */
function customize_switch_price_display( $inclusions, $product ) {
    if ( ! isset( $_GET['switch-subscription'] ) &&
         ! WC_Subscriptions_Switcher::cart_contains_switch_for_product( $product ) ) {
        return $inclusions;
    }

    // Always hide trial length during switch
    $inclusions['trial_length'] = false;

    // Show prominent "Prorated" label
    $inclusions['prorated_label'] = true;

    return $inclusions;
}
add_filter( 'woocommerce_subscriptions_product_price_string_inclusions', 'customize_switch_price_display', 20, 2 );
```

---

### woocommerce_subscriptions_hide_switch_itemmeta

**Type:** Filter

**Location:** `class-wc-subscriptions-switcher.php:1802`

**Description:** Filters whether switch-related item meta should be hidden from display.

**Parameters:**
- `$hide` (bool): Whether to hide switch meta (default: true unless WCS_DEBUG is enabled)

**When it fires:** When displaying order/subscription item meta

**Usage Example:**
```php
/**
 * Show switch metadata for admin users
 *
 * @param bool $hide Whether to hide switch meta
 * @return bool
 */
function show_switch_meta_for_admins( $hide ) {
    if ( current_user_can( 'manage_woocommerce' ) ) {
        return false; // Show meta for admins
    }

    return $hide;
}
add_filter( 'woocommerce_subscriptions_hide_switch_itemmeta', 'show_switch_meta_for_admins' );
```

---

### woocommerce_subscriptions_is_switch_order

**Type:** Filter

**Location:** `wcs-switch-functions.php:33`

**Description:** Filters whether an order is considered a switch order.

**Parameters:**
- `$is_switch_order` (bool): Whether the order is a switch order
- `$order` (WC_Order): The order object

**When it fires:** When checking if an order contains subscription switches

**Usage Example:**
```php
/**
 * Mark specific orders as switch orders
 *
 * @param bool     $is_switch_order Whether order is switch order
 * @param WC_Order $order            Order object
 * @return bool
 */
function custom_switch_order_detection( $is_switch_order, $order ) {
    // Check custom meta
    if ( 'yes' === $order->get_meta( '_custom_switch_order' ) ) {
        return true;
    }

    return $is_switch_order;
}
add_filter( 'woocommerce_subscriptions_is_switch_order', 'custom_switch_order_detection', 10, 2 );
```

---

### wcs_is_product_switchable

**Type:** Filter

**Location:** `wcs-switch-functions.php:105`

**Description:** Filters whether a product is considered switchable based on product type and settings.

**Parameters:**
- `$is_product_switchable` (bool): Whether the product can be switched
- `$product` (WC_Product): The product object
- `$variation` (WC_Product|null): The variation object if applicable

**When it fires:** When determining if a product supports switching

**Usage Example:**
```php
/**
 * Make specific products switchable regardless of settings
 *
 * @param bool            $is_switchable Whether product is switchable
 * @param WC_Product      $product       Product object
 * @param WC_Product|null $variation     Variation object
 * @return bool
 */
function force_switchable_for_products( $is_switchable, $product, $variation ) {
    $always_switchable = array( 100, 200, 300 ); // Product IDs

    if ( in_array( $product->get_id(), $always_switchable ) ) {
        return true;
    }

    // Prevent certain products from being switchable
    if ( has_term( 'non-switchable', 'product_tag', $product->get_id() ) ) {
        return false;
    }

    return $is_switchable;
}
add_filter( 'wcs_is_product_switchable', 'force_switchable_for_products', 10, 3 );
```

---

## Best Practices

### Performance

1. **Avoid Heavy Operations in Proration Hooks**: Proration calculations run multiple times during cart updates
2. **Cache Results**: If your hook does expensive calculations, cache the results
3. **Check Switch Existence**: Always verify a switch is present before running logic

### Data Integrity

1. **Validate Subscriptions**: Always check subscription exists and has valid status
2. **Use Transactions**: When modifying multiple records, use WCS_SQL_Transaction
3. **Preserve History**: Store switch metadata for audit trails

### User Experience

1. **Clear Messaging**: Update switch link text to match your terminology
2. **Explain Proration**: Add notices explaining how upgrade costs are calculated
3. **Preview Changes**: Show customers what their new payment schedule will be

### Testing

1. **Test All Switch Types**: Upgrade, downgrade, and crossgrade scenarios
2. **Test Proration**: Verify calculations at different points in billing cycle
3. **Test With Coupons**: Ensure discounts apply correctly to switches
4. **Test Payment Methods**: Verify automatic/manual payment method changes

---

## Complete Working Examples

### Example 1: Custom Switch Type Based on Product Attributes

```php
/**
 * Determine switch type based on product tier instead of price
 */
function custom_tier_based_switch_type( $switch_type, $subscription, $cart_item, $old_price_per_day, $new_price_per_day ) {
    $old_item = $subscription->get_items();
    $old_item = reset( $old_item );
    $old_product = $old_item->get_product();
    $new_product = $cart_item['data'];

    if ( ! $old_product || ! $new_product ) {
        return $switch_type;
    }

    // Get tier values
    $old_tier = (int) $old_product->get_meta( '_product_tier' );
    $new_tier = (int) $new_product->get_meta( '_product_tier' );

    if ( $new_tier > $old_tier ) {
        return 'upgrade';
    } elseif ( $new_tier < $old_tier ) {
        return 'downgrade';
    }

    return 'crossgrade';
}
add_filter( 'wcs_switch_proration_switch_type', 'custom_tier_based_switch_type', 10, 5 );
```

### Example 2: Flexible Proration with Grace Period

```php
/**
 * Implement grace period where switches within first 7 days are free
 */
function grace_period_proration( $extra_to_pay, $subscription, $cart_item, $days_in_old_cycle ) {
    // Get days since last payment
    $last_payment_time = $subscription->get_time( 'last_order_date_paid' );
    if ( ! $last_payment_time ) {
        $last_payment_time = $subscription->get_time( 'start' );
    }

    $days_since_payment = floor( ( current_time( 'timestamp' ) - $last_payment_time ) / DAY_IN_SECONDS );

    // Free switch within 7 days
    if ( $days_since_payment <= 7 ) {
        wc_add_notice( __( 'Switch within grace period - no additional charge!', 'your-textdomain' ), 'success' );
        return 0;
    }

    return $extra_to_pay;
}
add_filter( 'wcs_switch_proration_extra_to_pay', 'grace_period_proration', 10, 4 );
```

### Example 3: Switch Limit Enforcement

```php
/**
 * Limit switches to once per billing cycle
 */
function limit_switches_per_cycle( $is_valid, $product_id, $quantity, $variation_id, $subscription, $item ) {
    if ( ! $subscription ) {
        return $is_valid;
    }

    // Check if already switched this cycle
    $last_payment_time = $subscription->get_time( 'last_order_date_paid' );
    if ( ! $last_payment_time ) {
        $last_payment_time = $subscription->get_time( 'start' );
    }

    // Get all switch orders since last payment
    $switch_orders = wcs_get_switch_orders_for_subscription( $subscription->get_id() );

    foreach ( $switch_orders as $switch_order ) {
        if ( $switch_order->get_time( 'date_paid' ) > $last_payment_time ) {
            wc_add_notice(
                __( 'You can only switch once per billing cycle. Please wait until your next payment date.', 'your-textdomain' ),
                'error'
            );
            return false;
        }
    }

    return $is_valid;
}
add_filter( 'woocommerce_subscriptions_is_switch_valid', 'limit_switches_per_cycle', 10, 6 );
```

### Example 4: Advanced Coupon Retention with Notification

```php
/**
 * Retain VIP coupons and notify customer
 */
function retain_vip_coupons_with_notice( $retain, $coupon_code, $coupon, $subscription ) {
    // Check if coupon is VIP coupon
    $is_vip_coupon = 'yes' === $coupon->get_meta( 'vip_coupon' );

    if ( $is_vip_coupon ) {
        // Add notice about retained discount
        $discount_amount = $coupon->get_amount();
        $discount_type = $coupon->get_discount_type();

        $message = sprintf(
            __( 'Your VIP discount (%s) has been applied to your new subscription!', 'your-textdomain' ),
            $discount_type === 'percent' ? $discount_amount . '%' : wc_price( $discount_amount )
        );

        wc_add_notice( $message, 'success' );

        return true;
    }

    return $retain;
}
add_filter( 'woocommerce_subscriptions_retain_coupon_on_switch', 'retain_vip_coupons_with_notice', 10, 4 );
```

### Example 5: Complete Switch Analytics Tracking

```php
/**
 * Track complete switch analytics
 */
class Switch_Analytics_Tracker {

    public function __construct() {
        add_action( 'woocommerce_subscriptions_switched_item', array( $this, 'track_switch' ), 10, 3 );
        add_action( 'wcs_switch_calculations_completed', array( $this, 'track_proration' ), 10, 2 );
    }

    /**
     * Track switch completion
     */
    public function track_switch( $subscription, $new_item, $old_item ) {
        $old_product = $old_item->get_product();
        $new_product = $new_item->get_product();

        if ( ! $old_product || ! $new_product ) {
            return;
        }

        $analytics_data = array(
            'event' => 'subscription_switched',
            'subscription_id' => $subscription->get_id(),
            'customer_id' => $subscription->get_user_id(),
            'old_product' => array(
                'id' => $old_product->get_id(),
                'name' => $old_product->get_name(),
                'price' => $old_product->get_price(),
            ),
            'new_product' => array(
                'id' => $new_product->get_id(),
                'name' => $new_product->get_name(),
                'price' => $new_product->get_price(),
            ),
            'timestamp' => current_time( 'mysql' ),
        );

        // Send to analytics service (Google Analytics, Mixpanel, etc.)
        $this->send_to_analytics( $analytics_data );

        // Store in custom table for reporting
        $this->store_switch_record( $analytics_data );
    }

    /**
     * Track proration details
     */
    public function track_proration( $switch_item, $cart_item_key ) {
        $proration_data = array(
            'switch_type' => $switch_item->get_switch_type(),
            'old_price_per_day' => $switch_item->get_old_price_per_day(),
            'new_price_per_day' => $switch_item->get_new_price_per_day(),
            'days_remaining' => $switch_item->get_days_until_next_payment(),
            'prorated_amount' => WC()->cart->cart_contents[ $cart_item_key ]['data']->get_meta( '_subscription_price_prorated' ),
        );

        WC()->session->set( 'switch_proration_data', $proration_data );
    }

    /**
     * Send to analytics service
     */
    private function send_to_analytics( $data ) {
        // Example: Send to Google Analytics 4
        if ( function_exists( 'gtag' ) ) {
            ?>
            <script>
            gtag('event', 'subscription_switch', <?php echo json_encode( $data ); ?>);
            </script>
            <?php
        }
    }

    /**
     * Store switch record in database
     */
    private function store_switch_record( $data ) {
        global $wpdb;

        $table_name = $wpdb->prefix . 'subscription_switches';

        $wpdb->insert(
            $table_name,
            array(
                'subscription_id' => $data['subscription_id'],
                'customer_id' => $data['customer_id'],
                'old_product_id' => $data['old_product']['id'],
                'new_product_id' => $data['new_product']['id'],
                'old_price' => $data['old_product']['price'],
                'new_price' => $data['new_product']['price'],
                'switched_at' => $data['timestamp'],
            ),
            array( '%d', '%d', '%d', '%d', '%f', '%f', '%s' )
        );
    }
}

new Switch_Analytics_Tracker();
```

---

## Troubleshooting

### Common Issues

**Issue: Proration calculation is incorrect**
- Check `wcs_switch_proration_old_price_per_day` and `wcs_switch_proration_new_price_per_day` filters
- Verify `wcs_switch_total_paid_for_current_period` returns correct amount
- Enable `WCS_DEBUG` to log calculations

**Issue: Switch link not appearing**
- Verify product is switchable type (variable subscription or grouped)
- Check `woocommerce_subscriptions_can_item_be_switched` filter
- Ensure subscription status is 'active'
- Verify payment method supports `subscription_amount_changes` and `subscription_date_changes`

**Issue: Coupons not retained**
- Check `woocommerce_subscriptions_retain_coupon_on_switch` filter
- Verify coupon is valid for new product
- Check coupon usage restrictions

**Issue: Next payment date wrong after switch**
- Review `wcs_recurring_cart_next_payment_date` filter
- Check proration settings in WooCommerce > Settings > Subscriptions
- Verify `wcs_switch_proration_reduce_pre_paid_term` filter

---

## Summary

This document covered all switching hooks in WooCommerce Subscriptions:

- **Validation & Processing**: Control when and how switches occur
- **Links & UI**: Customize the switching interface
- **Proration**: Fine-tune cost calculations and payment schedules
- **Coupons**: Manage discount retention during switches
- **Cart**: Control cart behavior and requirements

For the complete list of non-switching hooks, see:
- [Cart Hooks](cart-hooks.md)
- [Checkout Hooks](checkout-hooks.md)
- [Subscription Lifecycle Hooks](lifecycle-hooks.md)
- [Payment Hooks](payment-hooks.md)

---

**Last Updated:** 2025
**Version:** WooCommerce Subscriptions 6.9.0+
