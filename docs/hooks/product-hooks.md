# WooCommerce Subscriptions - Product Hooks

Comprehensive documentation for all product-related hooks in WooCommerce Subscriptions.

## Table of Contents

1. [Product Properties Hooks](#product-properties-hooks)
2. [Product Pricing Hooks](#product-pricing-hooks)
3. [Product Variations Hooks](#product-variations-hooks)
4. [Product Limitations Hooks](#product-limitations-hooks)
5. [Product Display Hooks](#product-display-hooks)
6. [Add to Cart Hooks](#add-to-cart-hooks)

---

## Product Properties Hooks

### `woocommerce_is_subscription`

**Type:** Filter

**Parameters:**
- `$is_subscription` (bool) - Whether the product is a subscription
- `$product_id` (int) - The product ID
- `$product` (WC_Product) - The product object

**When it fires:** When checking if a product is a subscription type

**Purpose:** Allows modification of the subscription type check, enabling custom logic to determine if a product should be treated as a subscription.

**File Location:** `includes/core/class-wc-subscriptions-product.php:115`

**Related Hooks:**
- `woocommerce_subscription_is_purchasable`

**Code Example:**

```php
/**
 * Mark products in a specific category as subscriptions
 *
 * @param bool       $is_subscription Whether the product is a subscription
 * @param int        $product_id     The product ID
 * @param WC_Product $product        The product object
 * @return bool
 */
add_filter( 'woocommerce_is_subscription', function( $is_subscription, $product_id, $product ) {
    // If already a subscription, return true
    if ( $is_subscription ) {
        return $is_subscription;
    }

    // Check if product has a specific category
    if ( has_term( 'subscription-category', 'product_cat', $product_id ) ) {
        return true;
    }

    return $is_subscription;
}, 10, 3 );
```

**Usage Notes:**
- This hook fires in `WC_Subscriptions_Product::is_subscription()`
- Runs after the product type check is performed
- Useful for treating non-subscription products as subscriptions
- Changes here affect purchasability and cart behavior

**Best Practices:**
- Always check the existing `$is_subscription` value before overriding
- Ensure your custom logic doesn't conflict with core subscription types
- Be cautious as this affects critical subscription functionality

---

### `woocommerce_subscriptions_product_period`

**Type:** Filter

**Parameters:**
- `$period` (string) - The billing period (day, week, month, year)
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's billing period

**Purpose:** Allows modification of the subscription period retrieved from product meta.

**File Location:** `includes/core/class-wc-subscriptions-product.php:499`

**Related Hooks:**
- `woocommerce_subscriptions_product_period_interval`
- `woocommerce_subscriptions_product_length`

**Code Example:**

```php
/**
 * Force all products in a category to bill monthly
 *
 * @param string     $period  The billing period
 * @param WC_Product $product The product object
 * @return string
 */
add_filter( 'woocommerce_subscriptions_product_period', function( $period, $product ) {
    // Check if product is in a specific category
    if ( has_term( 'monthly-only', 'product_cat', $product->get_id() ) ) {
        return 'month';
    }

    return $period;
}, 10, 2 );
```

**Usage Notes:**
- Returns one of: 'day', 'week', 'month', 'year'
- Empty string is returned if the product is not a subscription
- Used in price string generation and subscription creation
- Affects all subscription-related calculations

**Best Practices:**
- Always return a valid period string
- Ensure the period makes sense with the interval
- Consider the subscription length when changing periods

---

### `woocommerce_subscriptions_product_period_interval`

**Type:** Filter

**Parameters:**
- `$interval` (int) - The billing interval (e.g., 1, 2, 3)
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's billing interval

**Purpose:** Allows modification of the subscription interval that determines how often charges occur.

**File Location:** `includes/core/class-wc-subscriptions-product.php:510`

**Related Hooks:**
- `woocommerce_subscriptions_product_period`
- `woocommerce_subscriptions_product_length`

**Code Example:**

```php
/**
 * Convert weekly intervals to bi-weekly for specific products
 *
 * @param int        $interval The billing interval
 * @param WC_Product $product  The product object
 * @return int
 */
add_filter( 'woocommerce_subscriptions_product_period_interval', function( $interval, $product ) {
    $period = WC_Subscriptions_Product::get_period( $product );

    // Convert weekly to bi-weekly
    if ( 'week' === $period && 1 === $interval ) {
        // Check product meta for custom flag
        if ( 'yes' === $product->get_meta( '_force_biweekly' ) ) {
            return 2;
        }
    }

    return $interval;
}, 10, 2 );
```

**Usage Notes:**
- Default value is 1 if not set
- Must be a positive integer
- Combined with period to determine billing schedule
- Affects subscription creation and renewal dates

**Best Practices:**
- Always return a positive integer
- Consider the maximum valid interval for the period
- Document any interval changes for merchants
- Test billing schedule calculations thoroughly

---

### `woocommerce_subscriptions_product_length`

**Type:** Filter

**Parameters:**
- `$length` (int) - The subscription length (0 for perpetual)
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's total length

**Purpose:** Allows modification of how long a subscription will run before ending.

**File Location:** `includes/core/class-wc-subscriptions-product.php:521`

**Related Hooks:**
- `woocommerce_subscriptions_product_period`
- `woocommerce_subscriptions_product_expiration_date`

**Code Example:**

```php
/**
 * Set a maximum subscription length for specific products
 *
 * @param int        $length  The subscription length
 * @param WC_Product $product The product object
 * @return int
 */
add_filter( 'woocommerce_subscriptions_product_length', function( $length, $product ) {
    // Force 12 month maximum for specific category
    if ( has_term( 'annual-max', 'product_cat', $product->get_id() ) ) {
        $period = WC_Subscriptions_Product::get_period( $product );

        if ( 'month' === $period ) {
            return min( $length > 0 ? $length : 12, 12 );
        }
    }

    return $length;
}, 10, 2 );
```

**Usage Notes:**
- 0 means the subscription continues until cancelled (perpetual)
- Positive integers represent the number of periods
- Combined with period to calculate end date
- Affects subscription expiration date calculation

**Best Practices:**
- 0 is a valid value for never-ending subscriptions
- Ensure length makes sense with period and interval
- Consider trial periods in calculations
- Account for synchronized renewals

---

### `woocommerce_subscriptions_product_trial_length`

**Type:** Filter

**Parameters:**
- `$trial_length` (int) - The trial length (0 for no trial)
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's trial length

**Purpose:** Allows modification of the free trial period length before the first payment.

**File Location:** `includes/core/class-wc-subscriptions-product.php:532`

**Related Hooks:**
- `woocommerce_subscriptions_product_trial_period`
- `woocommerce_subscriptions_product_trial_expiration_date`

**Code Example:**

```php
/**
 * Extend trial period for first-time customers
 *
 * @param int        $trial_length The trial length
 * @param WC_Product $product      The product object
 * @return int
 */
add_filter( 'woocommerce_subscriptions_product_trial_length', function( $trial_length, $product ) {
    // Check if customer is new
    if ( is_user_logged_in() ) {
        $customer_id = get_current_user_id();
        $subscriptions = wcs_get_subscriptions( array( 'customer_id' => $customer_id ) );

        // If no previous subscriptions, double the trial
        if ( empty( $subscriptions ) && $trial_length > 0 ) {
            return $trial_length * 2;
        }
    }

    return $trial_length;
}, 10, 2 );
```

**Usage Notes:**
- 0 means no trial period
- Positive integers represent the number of trial periods
- Trial period is in addition to the subscription length
- Sign-up fees are still charged immediately during trials

**Best Practices:**
- Ensure trial length is appropriate for the trial period
- Don't set trials too long to avoid revenue issues
- Consider one-time shipping with trials
- Document trial behavior for merchants

---

### `woocommerce_subscriptions_product_trial_period`

**Type:** Filter

**Parameters:**
- `$trial_period` (string) - The trial period (day, week, month, year)
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's trial period type

**Purpose:** Allows modification of the time unit for the free trial period.

**File Location:** `includes/core/class-wc-subscriptions-product.php:543`

**Related Hooks:**
- `woocommerce_subscriptions_product_trial_length`
- `woocommerce_subscriptions_product_trial_expiration_date`

**Code Example:**

```php
/**
 * Convert trial periods to days for easier management
 *
 * @param string     $trial_period The trial period
 * @param WC_Product $product      The product object
 * @return string
 */
add_filter( 'woocommerce_subscriptions_product_trial_period', function( $trial_period, $product ) {
    // If there's a trial and it's not in days, adjust
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );

    if ( $trial_length > 0 && 'day' !== $trial_period ) {
        // Update meta to store in days
        $days = $trial_length;

        switch ( $trial_period ) {
            case 'week':
                $days *= 7;
                break;
            case 'month':
                $days *= 30;
                break;
            case 'year':
                $days *= 365;
                break;
        }

        // Update product meta
        update_post_meta( $product->get_id(), '_subscription_trial_length', $days );

        return 'day';
    }

    return $trial_period;
}, 10, 2 );
```

**Usage Notes:**
- Empty string is returned if no trial
- Returns one of: 'day', 'week', 'month', 'year'
- Combined with trial length to calculate trial end date
- Affects first renewal payment date

**Best Practices:**
- Always return a valid period string if trial length > 0
- Keep trials reasonable (typically days or weeks)
- Consider UX when displaying trial periods
- Ensure trial period doesn't exceed subscription period

---

### `woocommerce_subscriptions_product_sign_up_fee`

**Type:** Filter

**Parameters:**
- `$sign_up_fee` (float) - The sign-up fee amount
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's sign-up fee

**Purpose:** Allows modification of the one-time fee charged at subscription start.

**File Location:** `includes/core/class-wc-subscriptions-product.php:554`

**Related Hooks:**
- `woocommerce_subscriptions_product_price`
- `woocommerce_subscriptions_product_price_string`

**Code Example:**

```php
/**
 * Add dynamic sign-up fee based on product price
 *
 * @param float      $sign_up_fee The sign-up fee
 * @param WC_Product $product     The product object
 * @return float
 */
add_filter( 'woocommerce_subscriptions_product_sign_up_fee', function( $sign_up_fee, $product ) {
    // If no sign-up fee is set, calculate based on subscription price
    if ( 0 == $sign_up_fee ) {
        $subscription_price = WC_Subscriptions_Product::get_price( $product );

        // Set sign-up fee to 50% of subscription price
        if ( $subscription_price > 0 ) {
            $sign_up_fee = $subscription_price * 0.5;
        }
    }

    return $sign_up_fee;
}, 10, 2 );

/**
 * Waive sign-up fee for VIP customers
 */
add_filter( 'woocommerce_subscriptions_product_sign_up_fee', function( $sign_up_fee, $product ) {
    if ( is_user_logged_in() ) {
        $user = wp_get_current_user();

        // Check if user has VIP role
        if ( in_array( 'vip_customer', $user->roles ) ) {
            return 0;
        }
    }

    return $sign_up_fee;
}, 20, 2 );
```

**Usage Notes:**
- 0 means no sign-up fee
- Charged immediately on subscription purchase
- Not affected by free trials
- Included in initial payment calculation
- Appears in price strings

**Best Practices:**
- Keep sign-up fees reasonable
- Consider tax implications
- Document clearly in product descriptions
- Test with free trials
- Consider proration scenarios

---

### `woocommerce_subscriptions_product_gifting`

**Type:** Filter (Undocumented in codebase)

**Parameters:**
- `$gifting` (string) - The gifting setting ('', 'enabled', 'disabled')
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's gifting setting

**Purpose:** Allows modification of whether a subscription can be purchased as a gift.

**File Location:** `includes/core/class-wc-subscriptions-product.php:565`

**Related Hooks:**
- `woocommerce_subscription_is_purchasable`

**Code Example:**

```php
/**
 * Disable gifting for high-value subscriptions
 *
 * @param string     $gifting The gifting setting
 * @param WC_Product $product The product object
 * @return string
 */
add_filter( 'woocommerce_subscriptions_product_gifting', function( $gifting, $product ) {
    $subscription_price = WC_Subscriptions_Product::get_price( $product );

    // Disable gifting for subscriptions over $100
    if ( $subscription_price > 100 ) {
        return 'disabled';
    }

    return $gifting;
}, 10, 2 );
```

**Usage Notes:**
- Empty string means use global setting
- 'enabled' explicitly enables gifting
- 'disabled' explicitly disables gifting
- Requires WooCommerce Subscriptions Gifting extension
- Only works with compatible subscription types

**Best Practices:**
- Default to empty string to respect global settings
- Consider business logic for gifting restrictions
- Document gifting availability clearly
- Test recipient notification workflows

---

## Product Pricing Hooks

### `woocommerce_subscriptions_product_price`

**Type:** Filter

**Parameters:**
- `$price` (float) - The active subscription price
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's active price (considers sales)

**Purpose:** Allows modification of the subscription's recurring price per billing period.

**File Location:** `includes/core/class-wc-subscriptions-product.php:452`

**Related Hooks:**
- `woocommerce_subscriptions_product_regular_price`
- `woocommerce_subscriptions_product_sale_price`
- `woocommerce_subscriptions_product_sign_up_fee`

**Code Example:**

```php
/**
 * Apply member discount to subscription prices
 *
 * @param float      $price   The subscription price
 * @param WC_Product $product The product object
 * @return float
 */
add_filter( 'woocommerce_subscriptions_product_price', function( $price, $product ) {
    if ( is_user_logged_in() ) {
        $user = wp_get_current_user();

        // Give 10% discount to members
        if ( in_array( 'member', $user->roles ) ) {
            $price = $price * 0.9;
        }
    }

    return $price;
}, 10, 2 );

/**
 * Apply volume pricing based on subscription interval
 */
add_filter( 'woocommerce_subscriptions_product_price', function( $price, $product ) {
    $interval = WC_Subscriptions_Product::get_interval( $product );
    $period = WC_Subscriptions_Product::get_period( $product );

    // Discount for longer intervals
    if ( 'month' === $period ) {
        switch ( $interval ) {
            case 3: // Quarterly
                $price = $price * 0.95;
                break;
            case 6: // Semi-annually
                $price = $price * 0.90;
                break;
            case 12: // Annually
                $price = $price * 0.85;
                break;
        }
    }

    return $price;
}, 10, 2 );
```

**Usage Notes:**
- This is the price charged per billing period
- Already considers sale prices
- Used in price strings and checkout
- Affects renewal payments
- Does not include sign-up fee

**Best Practices:**
- Don't set negative prices
- Consider currency and tax implications
- Test with sale price scenarios
- Document dynamic pricing logic
- Consider minimum price thresholds

---

### `woocommerce_subscriptions_product_regular_price`

**Type:** Filter

**Parameters:**
- `$regular_price` (float) - The regular subscription price
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's regular price (before sales)

**Purpose:** Allows modification of the subscription's base recurring price.

**File Location:** `includes/core/class-wc-subscriptions-product.php:470`

**Related Hooks:**
- `woocommerce_subscriptions_product_price`
- `woocommerce_subscriptions_product_sale_price`

**Code Example:**

```php
/**
 * Add cost-of-living adjustment to regular prices
 *
 * @param float      $regular_price The regular price
 * @param WC_Product $product       The product object
 * @return float
 */
add_filter( 'woocommerce_subscriptions_product_regular_price', function( $regular_price, $product ) {
    // Get inflation adjustment rate from options
    $adjustment_rate = get_option( 'subscription_price_adjustment', 1.0 );

    // Apply adjustment
    $adjusted_price = $regular_price * $adjustment_rate;

    // Log for audit trail
    if ( $regular_price !== $adjusted_price ) {
        error_log( sprintf(
            'Subscription %d price adjusted from %s to %s',
            $product->get_id(),
            $regular_price,
            $adjusted_price
        ) );
    }

    return $adjusted_price;
}, 10, 2 );
```

**Usage Notes:**
- This is the base price before any discounts
- Used for displaying strikethrough pricing
- Affects sale price calculations
- Should always be >= sale price
- Used in admin displays

**Best Practices:**
- Maintain price consistency
- Don't make regular price less than sale price
- Consider historical price tracking
- Document price change policies
- Test with existing subscriptions

---

### `woocommerce_subscriptions_product_sale_price`

**Type:** Filter

**Parameters:**
- `$sale_price` (float) - The sale subscription price
- `$product` (WC_Product) - The product object

**When it fires:** When retrieving a subscription product's sale price

**Purpose:** Allows modification of the subscription's discounted recurring price.

**File Location:** `includes/core/class-wc-subscriptions-product.php:488`

**Related Hooks:**
- `woocommerce_subscriptions_product_price`
- `woocommerce_subscriptions_product_regular_price`

**Code Example:**

```php
/**
 * Apply flash sale pricing during specific hours
 *
 * @param float      $sale_price The sale price
 * @param WC_Product $product    The product object
 * @return float
 */
add_filter( 'woocommerce_subscriptions_product_sale_price', function( $sale_price, $product ) {
    // Get current hour in site timezone
    $current_hour = (int) current_time( 'H' );

    // Flash sale between 2 PM and 4 PM
    if ( $current_hour >= 14 && $current_hour < 16 ) {
        $regular_price = WC_Subscriptions_Product::get_regular_price( $product );

        // 20% off during flash sale
        if ( $regular_price > 0 ) {
            $sale_price = $regular_price * 0.8;
        }
    }

    return $sale_price;
}, 10, 2 );

/**
 * Add early bird discount for new subscription products
 */
add_filter( 'woocommerce_subscriptions_product_sale_price', function( $sale_price, $product ) {
    $post_date = get_post_time( 'U', false, $product->get_id() );
    $days_old = ( time() - $post_date ) / DAY_IN_SECONDS;

    // 15% off for first 7 days after publication
    if ( $days_old <= 7 && empty( $sale_price ) ) {
        $regular_price = WC_Subscriptions_Product::get_regular_price( $product );
        $sale_price = $regular_price * 0.85;
    }

    return $sale_price;
}, 10, 2 );
```

**Usage Notes:**
- Empty string means no sale
- Used when product is marked "on sale"
- Should be less than regular price
- Affects the active price returned by `get_price()`
- Appears in price displays with strikethrough

**Best Practices:**
- Validate sale price is less than regular price
- Consider sale period start/end dates
- Don't set negative sale prices
- Test sale price transitions
- Log sale price changes for auditing

---

### `woocommerce_subscriptions_product_price_string_inclusions`

**Type:** Filter

**Parameters:**
- `$include` (array) - Array of flags determining what to include in the price string
- `$product` (WC_Product) - The product object

**Include Array Structure:**
```php
array(
    'tax_calculation'     => 'incl'|'excl'|false,
    'subscription_price'  => true|false,
    'subscription_period' => true|false,
    'subscription_length' => true|false,
    'sign_up_fee'         => true|false,
    'trial_length'        => true|false,
    'price'               => string|null
)
```

**When it fires:** When generating the subscription price string for display

**Purpose:** Controls which elements appear in the subscription price string.

**File Location:** `includes/core/class-wc-subscriptions-product.php:256`

**Related Hooks:**
- `woocommerce_subscriptions_product_price_string`

**Code Example:**

```php
/**
 * Simplify price display by hiding certain details
 *
 * @param array      $include Array of inclusion flags
 * @param WC_Product $product The product object
 * @return array
 */
add_filter( 'woocommerce_subscriptions_product_price_string_inclusions', function( $include, $product ) {
    // For products in "simple-pricing" category, show minimal info
    if ( has_term( 'simple-pricing', 'product_cat', $product->get_id() ) ) {
        $include['subscription_length'] = false;
        $include['trial_length'] = false;
    }

    return $include;
}, 10, 2 );

/**
 * Always show sign-up fee prominently
 */
add_filter( 'woocommerce_subscriptions_product_price_string_inclusions', function( $include, $product ) {
    $sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );

    // Always show sign-up fee if it exists
    if ( $sign_up_fee > 0 ) {
        $include['sign_up_fee'] = true;
    }

    return $include;
}, 10, 2 );

/**
 * Hide subscription details in cart for privacy
 */
add_filter( 'woocommerce_subscriptions_product_price_string_inclusions', function( $include, $product ) {
    // Simplify display in cart/checkout
    if ( is_cart() || is_checkout() ) {
        $include['subscription_length'] = false;
        $include['trial_length'] = false;
    }

    return $include;
}, 10, 2 );
```

**Usage Notes:**
- `tax_calculation`: false to ignore tax, 'incl' or 'excl' for tax display
- `subscription_price`: Whether to show the recurring price
- `subscription_period`: Whether to show the billing period
- `subscription_length`: Whether to show total duration
- `sign_up_fee`: Whether to show the sign-up fee
- `trial_length`: Whether to show free trial details
- `price`: Custom price string to use instead of calculated

**Best Practices:**
- Keep displays customer-friendly
- Be consistent across your site
- Consider mobile display constraints
- Test internationalization
- Document customizations for merchants

---

### `woocommerce_subscriptions_product_price_string`

**Type:** Filter

**Parameters:**
- `$subscription_string` (string) - The formatted subscription price string
- `$product` (WC_Product) - The product object
- `$include` (array) - The inclusion flags array

**When it fires:** After the subscription price string is generated

**Purpose:** Allows modification of the final subscription price display string.

**File Location:** `includes/core/class-wc-subscriptions-product.php:425`

**Related Hooks:**
- `woocommerce_subscriptions_product_price_string_inclusions`
- `woocommerce_subscriptions_product_price`

**Code Example:**

```php
/**
 * Add custom badge to subscription price strings
 *
 * @param string     $subscription_string The price string
 * @param WC_Product $product             The product object
 * @param array      $include             Inclusion flags
 * @return string
 */
add_filter( 'woocommerce_subscriptions_product_price_string', function( $subscription_string, $product, $include ) {
    // Add "Popular" badge to featured subscriptions
    if ( $product->is_featured() ) {
        $subscription_string = '<span class="popular-badge">Popular!</span> ' . $subscription_string;
    }

    return $subscription_string;
}, 10, 3 );

/**
 * Highlight savings in price string
 */
add_filter( 'woocommerce_subscriptions_product_price_string', function( $subscription_string, $product, $include ) {
    $regular_price = WC_Subscriptions_Product::get_regular_price( $product );
    $sale_price = WC_Subscriptions_Product::get_sale_price( $product );

    // Calculate and show savings
    if ( $sale_price && $regular_price > $sale_price ) {
        $savings = $regular_price - $sale_price;
        $percentage = round( ( $savings / $regular_price ) * 100 );

        $subscription_string .= sprintf(
            ' <span class="subscription-savings">(Save %d%%)</span>',
            $percentage
        );
    }

    return $subscription_string;
}, 10, 3 );

/**
 * Add payment method info to price string
 */
add_filter( 'woocommerce_subscriptions_product_price_string', function( $subscription_string, $product, $include ) {
    // Add note about payment methods for high-value subscriptions
    $price = WC_Subscriptions_Product::get_price( $product );

    if ( $price > 100 ) {
        $subscription_string .= '<br><small class="payment-note">Supports credit card and PayPal</small>';
    }

    return $subscription_string;
}, 10, 3 );
```

**Usage Notes:**
- Contains HTML markup
- Already wrapped in `<span class="subscription-details">`
- Displayed on product pages, cart, checkout
- Should be translatable
- Includes all selected elements (price, period, trial, etc.)

**Best Practices:**
- Preserve HTML structure
- Keep strings concise
- Use proper i18n functions for translations
- Test across different themes
- Consider mobile display
- Maintain accessibility standards

---

### `woocommerce_subscriptions_cart_get_price`

**Type:** Filter

**Parameters:**
- `$price` (float) - The product price to be used in cart
- `$product` (WC_Product) - The product object

**When it fires:** When calculating the subscription price in the cart

**Purpose:** Allows modification of the subscription price as it's being added to cart calculations.

**File Location:** `includes/core/class-wc-subscriptions-cart.php:231`

**Related Hooks:**
- `woocommerce_subscriptions_product_price`

**Code Example:**

```php
/**
 * Apply cart-level pricing adjustments
 *
 * @param float      $price   The cart price
 * @param WC_Product $product The product object
 * @return float
 */
add_filter( 'woocommerce_subscriptions_cart_get_price', function( $price, $product ) {
    // Check if user has items in cart already
    $cart_count = WC()->cart->get_cart_contents_count();

    // Bulk discount: 5% off for multiple subscriptions
    if ( $cart_count > 1 ) {
        $price = $price * 0.95;
    }

    return $price;
}, 10, 2 );

/**
 * Apply promo code pricing without using coupons
 */
add_filter( 'woocommerce_subscriptions_cart_get_price', function( $price, $product ) {
    // Check for promo code in session
    $promo_code = WC()->session->get( 'promo_discount_percentage' );

    if ( $promo_code && $promo_code > 0 && $promo_code <= 100 ) {
        $discount = 1 - ( $promo_code / 100 );
        $price = $price * $discount;
    }

    return $price;
}, 10, 2 );
```

**Usage Notes:**
- Fires during cart total calculations
- Affects displayed cart totals
- Does not modify stored product price
- Applied per cart item
- Consider tax implications

**Best Practices:**
- Don't return negative prices
- Consider minimum price limits
- Test with multiple cart items
- Document cart-level pricing logic
- Consider currency conversions

---

### `woocommerce_variation_prices_price`

**Type:** Filter

**Parameters:**
- `$price` (float) - The variation price
- `$variation` (WC_Product_Variation) - The variation product object
- `$variable_product` (WC_Product_Variable) - The parent variable product

**When it fires:** When building variation price arrays for variable subscriptions

**Purpose:** Allows modification of variation prices used in min/max calculations.

**File Location:** `includes/core/wcs-product-functions.php:86`

**Related Hooks:**
- `woocommerce_variation_prices_regular_price`
- `woocommerce_variation_prices_sale_price`
- `woocommerce_variation_prices_sign_up_fee`

**Code Example:**

```php
/**
 * Apply variation-level pricing rules
 *
 * @param float                 $price            The variation price
 * @param WC_Product_Variation  $variation        The variation
 * @param WC_Product_Variable   $variable_product The parent product
 * @return float
 */
add_filter( 'woocommerce_variation_prices_price', function( $price, $variation, $variable_product ) {
    // Apply discount based on variation attribute
    $size = $variation->get_attribute( 'pa_size' );

    if ( 'large' === $size ) {
        // 10% discount on large sizes
        $price = $price * 0.9;
    }

    return $price;
}, 10, 3 );

/**
 * Implement tiered pricing for variations
 */
add_filter( 'woocommerce_variation_prices_price', function( $price, $variation, $variable_product ) {
    // Get user's subscription count
    if ( is_user_logged_in() ) {
        $subscriptions = wcs_get_subscriptions( array(
            'customer_id' => get_current_user_id(),
            'status' => 'active'
        ) );

        $count = count( $subscriptions );

        // Loyalty discount
        if ( $count >= 3 ) {
            $price = $price * 0.85; // 15% off
        } elseif ( $count >= 1 ) {
            $price = $price * 0.95; // 5% off
        }
    }

    return $price;
}, 10, 3 );
```

**Usage Notes:**
- Used to determine min/max prices for variable subscriptions
- Affects "From" price displays
- Applied during price sorting
- Impacts variation selection logic
- Cached by WooCommerce

**Best Practices:**
- Keep logic consistent across variations
- Consider performance with many variations
- Test price range displays
- Clear caches after changes
- Document tier structures

---

### `woocommerce_variation_prices_sign_up_fee`

**Type:** Filter

**Parameters:**
- `$sign_up_fee` (float) - The variation sign-up fee
- `$variation` (WC_Product_Variation) - The variation product object
- `$variable_product` (WC_Product_Variable) - The parent variable product

**When it fires:** When building variation sign-up fee arrays for calculations

**Purpose:** Allows modification of variation sign-up fees used in min/max calculations.

**File Location:** `includes/core/wcs-product-functions.php:89`

**Related Hooks:**
- `woocommerce_subscriptions_product_sign_up_fee`
- `woocommerce_variation_prices_price`

**Code Example:**

```php
/**
 * Apply progressive sign-up fees based on tier
 *
 * @param float                 $sign_up_fee      The sign-up fee
 * @param WC_Product_Variation  $variation        The variation
 * @param WC_Product_Variable   $variable_product The parent product
 * @return float
 */
add_filter( 'woocommerce_variation_prices_sign_up_fee', function( $sign_up_fee, $variation, $variable_product ) {
    $tier = $variation->get_attribute( 'pa_tier' );

    // Different setup fees per tier
    switch ( $tier ) {
        case 'basic':
            $sign_up_fee = 10;
            break;
        case 'premium':
            $sign_up_fee = 25;
            break;
        case 'enterprise':
            $sign_up_fee = 50;
            break;
    }

    return $sign_up_fee;
}, 10, 3 );

/**
 * Waive sign-up fee for specific variation combinations
 */
add_filter( 'woocommerce_variation_prices_sign_up_fee', function( $sign_up_fee, $variation, $variable_product ) {
    $billing_period = WC_Subscriptions_Product::get_period( $variation );
    $interval = WC_Subscriptions_Product::get_interval( $variation );

    // No sign-up fee for annual billing
    if ( 'year' === $billing_period || ( 'month' === $billing_period && 12 === $interval ) ) {
        return 0;
    }

    return $sign_up_fee;
}, 10, 3 );
```

**Usage Notes:**
- Used in variable subscription min/max calculations
- Affects initial payment displays
- Combined with variation price in calculations
- Impacts customer decision making
- May differ per variation

**Best Practices:**
- Keep sign-up fees clear and justified
- Consider waiving for longer commitments
- Test with all variation combinations
- Document fee structure
- Consider competitive pricing

---

## Product Variations Hooks

### `woocommerce_available_variation`

**Type:** Filter

**Parameters:**
- `$variation_data` (array) - Array of variation data for JavaScript
- `$variable_product` (WC_Product_Variable) - The parent variable product
- `$variation` (WC_Product_Variation) - The variation product object

**When it fires:** When preparing variation data for the add to cart form

**Purpose:** Allows modification of variation data sent to JavaScript for dynamic display.

**File Location:** `includes/core/class-wc-subscriptions-product.php:47`

**Related Hooks:**
- `woocommerce_product_variation_get_price`

**Code Example:**

```php
/**
 * Add custom variation data for display
 *
 * @param array                 $variation_data   Variation data array
 * @param WC_Product_Variable   $variable_product Parent product
 * @param WC_Product_Variation  $variation        Variation product
 * @return array
 */
add_filter( 'woocommerce_available_variation', function( $variation_data, $variable_product, $variation ) {
    // Add subscription details to variation data
    if ( WC_Subscriptions_Product::is_subscription( $variation ) ) {
        $variation_data['subscription_period'] = WC_Subscriptions_Product::get_period( $variation );
        $variation_data['subscription_interval'] = WC_Subscriptions_Product::get_interval( $variation );
        $variation_data['subscription_length'] = WC_Subscriptions_Product::get_length( $variation );

        // Add custom trial info
        $trial_length = WC_Subscriptions_Product::get_trial_length( $variation );
        if ( $trial_length > 0 ) {
            $trial_period = WC_Subscriptions_Product::get_trial_period( $variation );
            $variation_data['trial_info'] = sprintf(
                '%d %s free trial',
                $trial_length,
                $trial_period
            );
        }
    }

    return $variation_data;
}, 10, 3 );

/**
 * Add stock level warning for variations
 */
add_filter( 'woocommerce_available_variation', function( $variation_data, $variable_product, $variation ) {
    // Add low stock warning
    if ( $variation->managing_stock() && $variation->get_stock_quantity() <= 5 ) {
        $variation_data['availability_html'] .= sprintf(
            ' <span class="low-stock-warning">Only %d left!</span>',
            $variation->get_stock_quantity()
        );
    }

    return $variation_data;
}, 10, 3 );
```

**Usage Notes:**
- Data is JSON-encoded and passed to JavaScript
- Used by WooCommerce's variation.js
- Affects dynamic price and description updates
- Can include custom HTML
- Should be escaped properly for JSON

**Best Practices:**
- Keep data lightweight for performance
- Escape HTML properly
- Test with JavaScript errors enabled
- Consider mobile display
- Validate data types

---

### `woocommerce_product_class`

**Type:** Filter

**Parameters:**
- `$classname` (string) - The product class name to instantiate
- `$product_type` (string) - The product type slug
- `$post_type` (string) - The post type
- `$product_id` (int) - The product ID

**When it fires:** When determining which product class to instantiate

**Purpose:** Allows changing the product class for subscription variations.

**File Location:** `includes/core/class-wc-subscriptions-product.php:711`

**Related Hooks:**
- None directly related

**Code Example:**

```php
/**
 * Use custom class for subscription variations
 *
 * @param string $classname   The class name
 * @param string $product_type The product type
 * @param string $post_type   The post type
 * @param int    $product_id  The product ID
 * @return string
 */
add_filter( 'woocommerce_product_class', function( $classname, $product_type, $post_type, $product_id ) {
    // Use custom class for specific category
    if ( 'subscription_variation' === $product_type ) {
        $variation = wc_get_product( $product_id );
        $parent_id = $variation->get_parent_id();

        if ( has_term( 'custom-subscriptions', 'product_cat', $parent_id ) ) {
            return 'Custom_Subscription_Variation';
        }
    }

    return $classname;
}, 10, 4 );
```

**Usage Notes:**
- Changes the object class instantiated
- Affects all product object methods
- Custom class must extend proper WC class
- Runs early in product instantiation
- Can break functionality if misused

**Best Practices:**
- Only use for extending functionality
- Ensure custom class is properly defined
- Extend the correct parent class
- Test thoroughly
- Document custom class requirements
- Use namespaces to avoid conflicts

---

### `woocommerce_variable_product_sync_data`

**Type:** Action

**Parameters:**
- `$product` (WC_Product_Variable) - The variable product being synced

**When it fires:** When variable product prices are being synchronized with variations

**Purpose:** Allows custom handling during variation price synchronization.

**File Location:** `includes/core/class-wc-subscriptions-product.php:50`

**Related Hooks:**
- `wcs_subscriptions_min_and_max_variation_data_set`

**Code Example:**

```php
/**
 * Log variation sync operations
 *
 * @param WC_Product_Variable $product The variable product
 */
add_action( 'woocommerce_variable_product_sync_data', function( $product ) {
    if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
        error_log( sprintf(
            'Syncing variation data for subscription product %d (%s)',
            $product->get_id(),
            $product->get_name()
        ) );
    }
}, 20 );

/**
 * Update custom meta during variation sync
 */
add_action( 'woocommerce_variable_product_sync_data', function( $product ) {
    if ( ! WC_Subscriptions_Product::is_variable_subscription( $product ) ) {
        return;
    }

    // Calculate and store average variation price
    $variations = $product->get_available_variations();
    $prices = array();

    foreach ( $variations as $variation_data ) {
        $variation = wc_get_product( $variation_data['variation_id'] );
        $prices[] = WC_Subscriptions_Product::get_price( $variation );
    }

    if ( ! empty( $prices ) ) {
        $average_price = array_sum( $prices ) / count( $prices );
        update_post_meta( $product->get_id(), '_average_variation_price', $average_price );
    }
}, 20 );
```

**Usage Notes:**
- Fires during product save operations
- Runs when variations are updated
- Used to calculate min/max prices
- Can be resource intensive
- May fire multiple times per request

**Best Practices:**
- Keep operations lightweight
- Avoid nested database queries
- Use caching where possible
- Log critical operations
- Handle errors gracefully

---

### `wcs_subscriptions_min_and_max_variation_data_set`

**Type:** Action

**Parameters:**
- `$product` (WC_Product_Variable_Subscription) - The variable subscription product
- `$min_and_max_data` (array) - The min and max variation data
- `$variation_ids` (array) - Array of variation IDs

**When it fires:** After min/max variation data is calculated and set

**Purpose:** Allows custom handling after variation min/max data is determined.

**File Location:** `includes/core/class-wc-product-variable-subscription.php:201`

**Related Hooks:**
- `woocommerce_variable_product_sync_data`

**Code Example:**

```php
/**
 * Update product tags based on variation pricing
 *
 * @param WC_Product_Variable_Subscription $product          The product
 * @param array                            $min_and_max_data Min/max data
 * @param array                            $variation_ids    Variation IDs
 */
add_action( 'wcs_subscriptions_min_and_max_variation_data_set', function( $product, $min_and_max_data, $variation_ids ) {
    // Auto-tag products based on pricing
    $min_price = $min_and_max_data['min']['price'];

    // Remove existing price tags
    wp_remove_object_terms( $product->get_id(), array( 'budget', 'mid-range', 'premium' ), 'product_tag' );

    // Add appropriate tag
    if ( $min_price < 20 ) {
        wp_set_object_terms( $product->get_id(), 'budget', 'product_tag', true );
    } elseif ( $min_price < 50 ) {
        wp_set_object_terms( $product->get_id(), 'mid-range', 'product_tag', true );
    } else {
        wp_set_object_terms( $product->get_id(), 'premium', 'product_tag', true );
    }
}, 10, 3 );

/**
 * Send alert if price variation is too wide
 */
add_action( 'wcs_subscriptions_min_and_max_variation_data_set', function( $product, $min_and_max_data, $variation_ids ) {
    $min_price = $min_and_max_data['min']['price'];
    $max_price = $min_and_max_data['max']['price'];

    // Check if price range is too wide
    if ( $max_price > ( $min_price * 3 ) ) {
        // Send notification to admin
        wp_mail(
            get_option( 'admin_email' ),
            'Wide Price Variation Alert',
            sprintf(
                'Product %s has a wide price variation: %s to %s',
                $product->get_name(),
                wc_price( $min_price ),
                wc_price( $max_price )
            )
        );
    }
}, 10, 3 );
```

**Usage Notes:**
- Fires after data is stored in meta
- Includes complete min/max structure
- `$min_and_max_data` contains price, period, interval, etc.
- Used for post-processing operations
- May fire during admin saves

**Best Practices:**
- Don't modify the product again (avoid loops)
- Use for notifications or related data updates
- Keep operations fast
- Handle empty data gracefully
- Log for debugging

---

### `woocommerce_variable_subscription_pricing`

**Type:** Action

**Parameters:**
- `$loop` (int) - The variation loop index
- `$variation_data` (array) - The variation data array
- `$variation` (WP_Post) - The variation post object

**When it fires:** After variable subscription pricing fields are output in admin

**Purpose:** Allows adding custom fields to variation pricing section.

**File Location:** `includes/core/admin/class-wc-subscriptions-admin.php:498`

**Related Hooks:**
- `woocommerce_subscriptions_product_options_pricing`

**Code Example:**

```php
/**
 * Add custom fields to variation pricing
 *
 * @param int     $loop           Loop index
 * @param array   $variation_data Variation data
 * @param WP_Post $variation      Variation post
 */
add_action( 'woocommerce_variable_subscription_pricing', function( $loop, $variation_data, $variation ) {
    $variation_product = wc_get_product( $variation );

    // Add custom tier field
    $tier = $variation_product->get_meta( '_subscription_tier' );

    echo '<div class="form-row form-row-full">';
    echo '<label>' . __( 'Subscription Tier', 'your-plugin' ) . '</label>';
    echo '<select name="_subscription_tier[' . $loop . ']">';
    echo '<option value="">Select tier...</option>';
    echo '<option value="basic" ' . selected( $tier, 'basic', false ) . '>Basic</option>';
    echo '<option value="pro" ' . selected( $tier, 'pro', false ) . '>Pro</option>';
    echo '<option value="enterprise" ' . selected( $tier, 'enterprise', false ) . '>Enterprise</option>';
    echo '</select>';
    echo '</div>';
}, 10, 3 );

/**
 * Save custom variation fields
 */
add_action( 'woocommerce_save_product_variation', function( $variation_id, $i ) {
    if ( isset( $_POST['_subscription_tier'][ $i ] ) ) {
        $variation = wc_get_product( $variation_id );
        $variation->update_meta_data( '_subscription_tier', sanitize_text_field( $_POST['_subscription_tier'][ $i ] ) );
        $variation->save();
    }
}, 10, 2 );
```

**Usage Notes:**
- Runs in admin variation editor
- Add fields for subscription-specific variation data
- Use proper field naming with loop index
- Must also hook save action to persist data
- Nonce verification handled by WooCommerce

**Best Practices:**
- Use WooCommerce form helpers when possible
- Match WooCommerce styling
- Validate and sanitize on save
- Use appropriate input types
- Add help text for clarity
- Consider conditional display

---

## Product Limitations Hooks

### `woocommerce_subscription_is_purchasable`

**Type:** Filter

**Parameters:**
- `$purchasable` (bool) - Whether the subscription is purchasable
- `$product` (WC_Product) - The subscription product object

**When it fires:** When determining if a subscription product can be purchased

**Purpose:** Allows modification of whether a subscription product can be added to cart.

**File Location:** `includes/core/class-wc-product-subscription.php:99`

**Related Hooks:**
- `woocommerce_subscription_variation_is_purchasable`
- `woocommerce_is_subscription`

**Code Example:**

```php
/**
 * Limit subscriptions based on customer status
 *
 * @param bool       $purchasable Whether purchasable
 * @param WC_Product $product     The product
 * @return bool
 */
add_filter( 'woocommerce_subscription_is_purchasable', function( $purchasable, $product ) {
    // Only allow logged-in users to purchase
    if ( ! is_user_logged_in() ) {
        return false;
    }

    // Check if user has verified email
    $user = wp_get_current_user();
    $email_verified = get_user_meta( $user->ID, 'email_verified', true );

    if ( 'yes' !== $email_verified ) {
        return false;
    }

    return $purchasable;
}, 10, 2 );

/**
 * Limit based on active subscription count
 */
add_filter( 'woocommerce_subscription_is_purchasable', function( $purchasable, $product ) {
    if ( ! $purchasable || ! is_user_logged_in() ) {
        return $purchasable;
    }

    // Get user's active subscriptions
    $subscriptions = wcs_get_subscriptions( array(
        'customer_id' => get_current_user_id(),
        'status' => 'active'
    ) );

    // Maximum 3 active subscriptions
    if ( count( $subscriptions ) >= 3 ) {
        wc_add_notice( __( 'You have reached the maximum number of active subscriptions.', 'your-plugin' ), 'error' );
        return false;
    }

    return $purchasable;
}, 10, 2 );

/**
 * Require minimum account age
 */
add_filter( 'woocommerce_subscription_is_purchasable', function( $purchasable, $product ) {
    if ( ! $purchasable || ! is_user_logged_in() ) {
        return $purchasable;
    }

    $user = wp_get_current_user();
    $registration_date = strtotime( $user->user_registered );
    $days_since_registration = ( time() - $registration_date ) / DAY_IN_SECONDS;

    // Require 7 days minimum
    if ( $days_since_registration < 7 ) {
        wc_add_notice( sprintf(
            __( 'Account must be at least 7 days old to purchase subscriptions. %d days remaining.', 'your-plugin' ),
            ceil( 7 - $days_since_registration )
        ), 'error' );
        return false;
    }

    return $purchasable;
}, 10, 2 );
```

**Usage Notes:**
- Runs before adding to cart
- Use `wc_add_notice()` to inform customers why it's not purchasable
- Considers product limitation settings
- Affects add to cart button display
- Checked during cart validation

**Best Practices:**
- Always provide clear error messages
- Consider logged-out users
- Check if already non-purchasable
- Don't override limitations arbitrarily
- Test with switching/resubscribing
- Document business rules

---

### `woocommerce_subscription_variation_is_purchasable`

**Type:** Filter

**Parameters:**
- `$purchasable` (bool) - Whether the variation is purchasable
- `$product` (WC_Product_Subscription_Variation) - The variation product object

**When it fires:** When determining if a subscription variation can be purchased

**Purpose:** Allows modification of whether a subscription variation can be added to cart.

**File Location:** `includes/core/class-wc-product-subscription-variation.php:95`

**Related Hooks:**
- `woocommerce_subscription_is_purchasable`

**Code Example:**

```php
/**
 * Limit specific variations based on customer tier
 *
 * @param bool                              $purchasable Whether purchasable
 * @param WC_Product_Subscription_Variation $product     The variation
 * @return bool
 */
add_filter( 'woocommerce_subscription_variation_is_purchasable', function( $purchasable, $product ) {
    if ( ! $purchasable || ! is_user_logged_in() ) {
        return $purchasable;
    }

    // Get variation attributes
    $tier = $product->get_attribute( 'pa_tier' );

    // Check if customer can purchase this tier
    if ( 'enterprise' === $tier ) {
        $user_tier = get_user_meta( get_current_user_id(), 'customer_tier', true );

        if ( 'enterprise' !== $user_tier ) {
            return false;
        }
    }

    return $purchasable;
}, 10, 2 );

/**
 * Prevent purchasing same variation twice
 */
add_filter( 'woocommerce_subscription_variation_is_purchasable', function( $purchasable, $product ) {
    if ( ! $purchasable || ! is_user_logged_in() ) {
        return $purchasable;
    }

    // Check if user already has this variation
    $subscriptions = wcs_get_subscriptions( array(
        'customer_id' => get_current_user_id(),
        'product_id' => $product->get_id(),
        'status' => array( 'active', 'on-hold' )
    ) );

    if ( ! empty( $subscriptions ) ) {
        wc_add_notice( __( 'You already have an active subscription to this product.', 'your-plugin' ), 'error' );
        return false;
    }

    return $purchasable;
}, 10, 2 );
```

**Usage Notes:**
- Variation-specific version of is_purchasable
- Can check variation attributes
- Inherits parent product limitations
- Affects variation selection in UI
- Used in add to cart validation

**Best Practices:**
- Check parent product first
- Consider variation-specific limitations
- Provide clear variation-specific messages
- Test with all variation combinations
- Handle sold-out variations gracefully

---

### `woocommerce_subscriptions_product_options_advanced`

**Type:** Action

**Parameters:** None

**When it fires:** After subscription limitation fields in product admin

**Purpose:** Allows adding custom fields to the advanced subscription options section.

**File Location:** `includes/core/class-wcs-limiter.php:57`

**Related Hooks:**
- `woocommerce_subscriptions_product_options_pricing`
- `woocommerce_subscriptions_product_options_shipping`

**Code Example:**

```php
/**
 * Add custom limitation fields
 */
add_action( 'woocommerce_subscriptions_product_options_advanced', function() {
    global $post;

    echo '<div class="options_group custom_subscription_limits">';

    // Maximum active subscriptions per customer
    woocommerce_wp_text_input( array(
        'id' => '_subscription_max_per_customer',
        'label' => __( 'Max active per customer', 'your-plugin' ),
        'description' => __( 'Maximum number of active subscriptions of this product per customer. Leave empty for no limit.', 'your-plugin' ),
        'type' => 'number',
        'custom_attributes' => array(
            'step' => '1',
            'min' => '0'
        ),
        'desc_tip' => true
    ) );

    // Minimum purchase history requirement
    woocommerce_wp_select( array(
        'id' => '_subscription_minimum_orders',
        'label' => __( 'Require previous purchases', 'your-plugin' ),
        'description' => __( 'Require customer to have completed this many orders before purchasing.', 'your-plugin' ),
        'options' => array(
            '0' => __( 'No requirement', 'your-plugin' ),
            '1' => __( '1 previous order', 'your-plugin' ),
            '3' => __( '3 previous orders', 'your-plugin' ),
            '5' => __( '5 previous orders', 'your-plugin' )
        ),
        'desc_tip' => true
    ) );

    echo '</div>';
} );

/**
 * Save custom limitation fields
 */
add_action( 'woocommerce_process_product_meta_subscription', function( $post_id ) {
    if ( isset( $_POST['_subscription_max_per_customer'] ) ) {
        update_post_meta( $post_id, '_subscription_max_per_customer', absint( $_POST['_subscription_max_per_customer'] ) );
    }

    if ( isset( $_POST['_subscription_minimum_orders'] ) ) {
        update_post_meta( $post_id, '_subscription_minimum_orders', absint( $_POST['_subscription_minimum_orders'] ) );
    }
} );
```

**Usage Notes:**
- Appears in Advanced tab on product edit screen
- Only visible for subscription products
- Use WooCommerce field helpers for consistency
- Must hook save action separately
- Consider showing/hiding fields conditionally

**Best Practices:**
- Match WooCommerce admin styling
- Use appropriate field types
- Add helpful descriptions
- Validate on save
- Consider default values
- Test with all product types

---

## Product Display Hooks

### `woocommerce_variable_subscription_price_html`

**Type:** Filter

**Parameters:**
- `$price_html` (string) - The formatted price HTML
- `$product` (WC_Product_Variable_Subscription) - The variable subscription product

**When it fires:** After variable subscription price HTML is generated

**Purpose:** Allows modification of how variable subscription prices are displayed.

**File Location:** `includes/core/class-wc-product-variable-subscription.php:109`

**Related Hooks:**
- `woocommerce_variable_price_html`
- `woocommerce_get_price_html`

**Code Example:**

```php
/**
 * Add "Starting at" text to variable subscription prices
 *
 * @param string                           $price_html The price HTML
 * @param WC_Product_Variable_Subscription $product    The product
 * @return string
 */
add_filter( 'woocommerce_variable_subscription_price_html', function( $price_html, $product ) {
    // Add "Starting at" before the price
    if ( ! empty( $price_html ) ) {
        $price_html = '<span class="from-text">' . __( 'Starting at', 'your-plugin' ) . '</span> ' . $price_html;
    }

    return $price_html;
}, 10, 2 );

/**
 * Show price range for variable subscriptions
 */
add_filter( 'woocommerce_variable_subscription_price_html', function( $price_html, $product ) {
    $prices = $product->get_variation_prices( true );

    if ( ! empty( $prices['price'] ) ) {
        $min_price = min( $prices['price'] );
        $max_price = max( $prices['price'] );

        if ( $min_price !== $max_price ) {
            $price_html = sprintf(
                '<span class="price-range">%s - %s</span>',
                wc_price( $min_price ),
                wc_price( $max_price )
            );

            // Add subscription details
            $period = WC_Subscriptions_Product::get_period( $product );
            $interval = WC_Subscriptions_Product::get_interval( $product );

            $price_html .= ' ' . sprintf(
                '<span class="subscription-period">/ %s %s</span>',
                $interval > 1 ? $interval : '',
                $period
            );
        }
    }

    return $price_html;
}, 10, 2 );
```

**Usage Notes:**
- Includes HTML markup
- Displays on product listings and single product
- Already includes subscription period formatting
- Consider mobile display
- Affects search results and archives

**Best Practices:**
- Preserve HTML structure
- Test with various themes
- Keep mobile-friendly
- Consider RTL languages
- Use proper i18n functions
- Test with price ranges

---

### `wc_subscription_product_add_to_cart_text`

**Type:** Filter

**Parameters:**
- `$button_text` (string) - The add to cart button text

**When it fires:** When retrieving add to cart button text for subscription products

**Purpose:** Allows customization of the add to cart button text for subscriptions.

**File Location:** `includes/core/class-wc-subscriptions-product.php:1246`

**Related Hooks:**
- `woocommerce_product_add_to_cart_text`
- `woocommerce_product_single_add_to_cart_text`

**Code Example:**

```php
/**
 * Customize subscription add to cart button text
 *
 * @param string $button_text The button text
 * @return string
 */
add_filter( 'wc_subscription_product_add_to_cart_text', function( $button_text ) {
    return __( 'Subscribe Now', 'your-plugin' );
} );

/**
 * Dynamic button text based on context
 */
add_filter( 'wc_subscription_product_add_to_cart_text', function( $button_text ) {
    global $product;

    if ( ! $product ) {
        return $button_text;
    }

    // Different text for trial products
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );

    if ( $trial_length > 0 ) {
        return __( 'Start Free Trial', 'your-plugin' );
    }

    // Different text based on sign-up fee
    $sign_up_fee = WC_Subscriptions_Product::get_sign_up_fee( $product );

    if ( $sign_up_fee > 0 ) {
        return __( 'Join Now', 'your-plugin' );
    }

    return $button_text;
} );

/**
 * Add price to button text on archives
 */
add_filter( 'wc_subscription_product_add_to_cart_text', function( $button_text ) {
    if ( ! is_singular( 'product' ) ) {
        global $product;

        if ( $product && WC_Subscriptions_Product::is_subscription( $product ) ) {
            $price = WC_Subscriptions_Product::get_price( $product );
            $button_text .= ' - ' . wc_price( $price );
        }
    }

    return $button_text;
} );
```

**Usage Notes:**
- Default is "Add to cart"
- Displayed on product pages and archives
- Should be translatable
- Keep text concise
- Consider mobile display

**Best Practices:**
- Use i18n functions
- Keep text action-oriented
- Consider trial periods
- Test on mobile devices
- Maintain consistency
- A/B test different texts

---

### `woocommerce_grouped_price_html`

**Type:** Filter

**Parameters:**
- `$price` (string) - The price HTML
- `$grouped_product` (WC_Product_Grouped) - The grouped product

**When it fires:** When displaying prices for grouped products containing subscriptions

**Purpose:** Ensures subscription products in grouped products display properly.

**File Location:** `includes/core/class-wc-subscriptions-product.php:146`

**Related Hooks:**
- `woocommerce_get_price_html`

**Code Example:**

```php
/**
 * Customize grouped product price display with subscriptions
 *
 * @param string              $price           The price HTML
 * @param WC_Product_Grouped $grouped_product The grouped product
 * @return string
 */
add_filter( 'woocommerce_grouped_price_html', function( $price, $grouped_product ) {
    $has_subscription = false;

    // Check if any children are subscriptions
    foreach ( $grouped_product->get_children() as $child_id ) {
        if ( WC_Subscriptions_Product::is_subscription( $child_id ) ) {
            $has_subscription = true;
            break;
        }
    }

    // Add notice if contains subscriptions
    if ( $has_subscription ) {
        $price .= ' <span class="contains-subscriptions">' . __( '(Contains subscription products)', 'your-plugin' ) . '</span>';
    }

    return $price;
}, 20, 2 );
```

**Usage Notes:**
- Only affects grouped products
- Handles mixed subscription/simple products
- Considers sign-up fees and trials
- Uses tax settings
- Rare use case

**Best Practices:**
- Test with mixed product types
- Consider sign-up fees in calculations
- Handle trials appropriately
- Maintain price formatting
- Document grouped product behavior

---

### `woocommerce_subscriptions_product_options_pricing`

**Type:** Action

**Parameters:** None

**When it fires:** After subscription pricing fields in product admin

**Purpose:** Allows adding custom fields to the subscription pricing section.

**File Location:** `includes/core/admin/class-wc-subscriptions-admin.php:419`

**Related Hooks:**
- `woocommerce_subscriptions_product_options_shipping`
- `woocommerce_subscriptions_product_options_advanced`

**Code Example:**

```php
/**
 * Add custom pricing fields to subscription products
 */
add_action( 'woocommerce_subscriptions_product_options_pricing', function() {
    global $post;

    // Add promotional price field
    woocommerce_wp_text_input( array(
        'id' => '_subscription_promo_price',
        'label' => __( 'Promotional Price', 'your-plugin' ) . ' (' . get_woocommerce_currency_symbol() . ')',
        'description' => __( 'Special promotional price for first 3 months.', 'your-plugin' ),
        'type' => 'text',
        'data_type' => 'price',
        'desc_tip' => true,
        'custom_attributes' => array(
            'step' => 'any',
            'min' => '0'
        )
    ) );

    // Add price lock checkbox
    woocommerce_wp_checkbox( array(
        'id' => '_subscription_price_lock',
        'label' => __( 'Lock price for existing subscribers', 'your-plugin' ),
        'description' => __( 'Prevent price changes from affecting existing subscriptions.', 'your-plugin' )
    ) );
} );

/**
 * Save custom pricing fields
 */
add_action( 'woocommerce_process_product_meta_subscription', function( $post_id ) {
    if ( isset( $_POST['_subscription_promo_price'] ) ) {
        update_post_meta( $post_id, '_subscription_promo_price', wc_format_decimal( $_POST['_subscription_promo_price'] ) );
    }

    $price_lock = isset( $_POST['_subscription_price_lock'] ) ? 'yes' : 'no';
    update_post_meta( $post_id, '_subscription_price_lock', $price_lock );
}, 20 );
```

**Usage Notes:**
- Appears in Product Data meta box
- Only for subscription products
- Use WooCommerce field helpers
- Nonce verified by WooCommerce
- Fires after default fields

**Best Practices:**
- Match WooCommerce styling
- Use appropriate field types
- Add clear descriptions
- Validate and sanitize
- Consider field dependencies
- Test with variations

---

### `woocommerce_subscriptions_product_options_shipping`

**Type:** Action

**Parameters:** None

**When it fires:** After subscription shipping fields in product admin

**Purpose:** Allows adding custom fields to the subscription shipping section.

**File Location:** `includes/core/admin/class-wc-subscriptions-admin.php:454`

**Related Hooks:**
- `woocommerce_subscriptions_product_options_pricing`

**Code Example:**

```php
/**
 * Add custom shipping options for subscriptions
 */
add_action( 'woocommerce_subscriptions_product_options_shipping', function() {
    global $post;

    // Add shipping frequency option
    woocommerce_wp_select( array(
        'id' => '_subscription_shipping_frequency',
        'label' => __( 'Shipping frequency', 'your-plugin' ),
        'description' => __( 'How often to ship physical items.', 'your-plugin' ),
        'options' => array(
            'every_delivery' => __( 'Every delivery', 'your-plugin' ),
            'every_2nd' => __( 'Every 2nd delivery', 'your-plugin' ),
            'every_3rd' => __( 'Every 3rd delivery', 'your-plugin' ),
            'first_only' => __( 'First delivery only', 'your-plugin' )
        ),
        'desc_tip' => true
    ) );

    // Add special handling checkbox
    woocommerce_wp_checkbox( array(
        'id' => '_subscription_requires_signature',
        'label' => __( 'Requires signature', 'your-plugin' ),
        'description' => __( 'Renewal shipments require signature confirmation.', 'your-plugin' )
    ) );
} );

/**
 * Save custom shipping fields
 */
add_action( 'woocommerce_process_product_meta_subscription', function( $post_id ) {
    if ( isset( $_POST['_subscription_shipping_frequency'] ) ) {
        update_post_meta( $post_id, '_subscription_shipping_frequency', sanitize_text_field( $_POST['_subscription_shipping_frequency'] ) );
    }

    $requires_signature = isset( $_POST['_subscription_requires_signature'] ) ? 'yes' : 'no';
    update_post_meta( $post_id, '_subscription_requires_signature', $requires_signature );
} );
```

**Usage Notes:**
- Appears in Shipping tab
- Visible for subscription products
- Consider one-time shipping setting
- May need to integrate with shipping methods
- Affects renewal orders

**Best Practices:**
- Consider one-time shipping interaction
- Test with various shipping methods
- Document shipping behavior
- Consider international shipping
- Test with renewals

---

## Add to Cart Hooks

### `woocommerce_before_add_to_cart_form`

**Type:** Action

**Parameters:** None

**When it fires:** Before the add to cart form on product pages

**Purpose:** Allows adding content before the subscription add to cart form.

**File Location:** `templates/single-product/add-to-cart/subscription.php:24` and `variable-subscription.php:17`

**Related Hooks:**
- `woocommerce_after_add_to_cart_form`
- `woocommerce_before_add_to_cart_button`

**Code Example:**

```php
/**
 * Add subscription notice before add to cart
 */
add_action( 'woocommerce_before_add_to_cart_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    // Show notice for subscriptions with trials
    $trial_length = WC_Subscriptions_Product::get_trial_length( $product );

    if ( $trial_length > 0 ) {
        $trial_period = WC_Subscriptions_Product::get_trial_period( $product );

        echo '<div class="subscription-trial-notice">';
        printf(
            __( 'This subscription includes a %1$d %2$s free trial. You will not be charged until the trial ends.', 'your-plugin' ),
            $trial_length,
            $trial_period
        );
        echo '</div>';
    }

    // Show recurring information
    $price = WC_Subscriptions_Product::get_price( $product );
    $period = WC_Subscriptions_Product::get_period( $product );
    $interval = WC_Subscriptions_Product::get_interval( $product );

    echo '<div class="subscription-info">';
    printf(
        __( 'You will be charged %1$s every %2$s %3$s until you cancel.', 'your-plugin' ),
        wc_price( $price ),
        $interval > 1 ? $interval : '',
        $period
    );
    echo '</div>';
} );

/**
 * Show subscription benefits
 */
add_action( 'woocommerce_before_add_to_cart_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    // Get custom benefits from product meta
    $benefits = get_post_meta( $product->get_id(), '_subscription_benefits', true );

    if ( ! empty( $benefits ) ) {
        echo '<div class="subscription-benefits">';
        echo '<h4>' . __( 'Subscription Benefits:', 'your-plugin' ) . '</h4>';
        echo '<ul>';

        foreach ( explode( "\n", $benefits ) as $benefit ) {
            echo '<li>' . esc_html( trim( $benefit ) ) . '</li>';
        }

        echo '</ul>';
        echo '</div>';
    }
} );
```

**Usage Notes:**
- Runs on single product pages only
- Inside the product page template
- Before the form element
- For both simple and variable subscriptions
- No parameters passed

**Best Practices:**
- Check if product is a subscription
- Keep content concise
- Consider mobile display
- Use proper i18n
- Add appropriate CSS classes
- Test with various themes

---

### `woocommerce_before_add_to_cart_button`

**Type:** Action

**Parameters:** None

**When it fires:** Inside the form, before the add to cart button

**Purpose:** Allows adding content or fields inside the add to cart form.

**File Location:** `templates/single-product/add-to-cart/subscription.php:49`

**Related Hooks:**
- `woocommerce_after_add_to_cart_button`
- `woocommerce_before_add_to_cart_quantity`

**Code Example:**

```php
/**
 * Add subscription agreement checkbox
 */
add_action( 'woocommerce_before_add_to_cart_button', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    echo '<div class="subscription-agreement">';
    echo '<label>';
    echo '<input type="checkbox" name="subscription_terms_agreed" value="yes" required />';
    printf(
        __( 'I agree to the %ssubscription terms and conditions%s', 'your-plugin' ),
        '<a href="' . esc_url( get_permalink( wc_get_page_id( 'terms' ) ) ) . '" target="_blank">',
        '</a>'
    );
    echo '</label>';
    echo '</div>';
} );

/**
 * Add delivery date selector for subscriptions
 */
add_action( 'woocommerce_before_add_to_cart_button', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    echo '<div class="subscription-start-date">';
    echo '<label for="subscription_start_date">' . __( 'When would you like to start?', 'your-plugin' ) . '</label>';
    echo '<select name="subscription_start_date" id="subscription_start_date">';

    // Generate next 4 weeks of delivery dates
    for ( $i = 0; $i < 4; $i++ ) {
        $date = strtotime( "+$i week" );
        $formatted_date = date_i18n( get_option( 'date_format' ), $date );
        echo '<option value="' . esc_attr( date( 'Y-m-d', $date ) ) . '">' . esc_html( $formatted_date ) . '</option>';
    }

    echo '</select>';
    echo '</div>';
} );

/**
 * Validate custom fields
 */
add_filter( 'woocommerce_add_to_cart_validation', function( $passed, $product_id ) {
    if ( ! WC_Subscriptions_Product::is_subscription( $product_id ) ) {
        return $passed;
    }

    // Validate agreement checkbox
    if ( ! isset( $_POST['subscription_terms_agreed'] ) ) {
        wc_add_notice( __( 'You must agree to the subscription terms.', 'your-plugin' ), 'error' );
        return false;
    }

    return $passed;
}, 10, 2 );
```

**Usage Notes:**
- Appears inside the `<form>` element
- Before quantity input and button
- Can add form fields
- Must validate any added fields
- Affects both logged-in and guest users

**Best Practices:**
- Validate any added fields
- Use proper form field naming
- Consider required fields
- Test with AJAX add to cart
- Provide clear labels
- Consider mobile UX

---

### `woocommerce_after_add_to_cart_button`

**Type:** Action

**Parameters:** None

**When it fires:** Inside the form, after the add to cart button

**Purpose:** Allows adding content after the subscription add to cart button.

**File Location:** `templates/single-product/add-to-cart/subscription.php:67`

**Related Hooks:**
- `woocommerce_before_add_to_cart_button`

**Code Example:**

```php
/**
 * Add subscription information after add to cart button
 */
add_action( 'woocommerce_after_add_to_cart_button', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    // Show cancellation policy
    echo '<div class="subscription-cancellation-policy">';
    echo '<p class="cancellation-info">';
    echo '<strong>' . __( 'Cancellation Policy:', 'your-plugin' ) . '</strong> ';
    _e( 'Cancel anytime. No fees or penalties.', 'your-plugin' );
    echo '</p>';
    echo '</div>';

    // Show payment methods accepted
    $gateways = WC()->payment_gateways->get_available_payment_gateways();
    $subscription_gateways = array_filter( $gateways, function( $gateway ) {
        return $gateway->supports( 'subscriptions' );
    } );

    if ( ! empty( $subscription_gateways ) ) {
        echo '<div class="subscription-payment-methods">';
        echo '<p>' . __( 'Accepted payment methods:', 'your-plugin' ) . ' ';

        $method_names = array_map( function( $gateway ) {
            return $gateway->get_title();
        }, $subscription_gateways );

        echo esc_html( implode( ', ', $method_names ) );
        echo '</p>';
        echo '</div>';
    }
} );

/**
 * Add subscription FAQ link
 */
add_action( 'woocommerce_after_add_to_cart_button', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    $faq_page_id = get_option( 'subscription_faq_page_id' );

    if ( $faq_page_id ) {
        echo '<div class="subscription-faq-link">';
        printf(
            '<a href="%s" class="subscription-faq">%s</a>',
            esc_url( get_permalink( $faq_page_id ) ),
            __( 'Questions? View Subscription FAQ', 'your-plugin' )
        );
        echo '</div>';
    }
} );
```

**Usage Notes:**
- Inside the form element
- After the add to cart button
- Good for informational content
- Not for form fields (use before button)
- Visible to all users

**Best Practices:**
- Keep content brief
- Don't add form fields here
- Use for trust indicators
- Consider mobile layout
- Add appropriate CSS
- Test with themes

---

### `woocommerce_after_add_to_cart_form`

**Type:** Action

**Parameters:** None

**When it fires:** After the add to cart form closes

**Purpose:** Allows adding content after the entire subscription add to cart form.

**File Location:** `templates/single-product/add-to-cart/subscription.php:72`

**Related Hooks:**
- `woocommerce_before_add_to_cart_form`

**Code Example:**

```php
/**
 * Add subscription comparison table
 */
add_action( 'woocommerce_after_add_to_cart_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    // Get related subscription products
    $category_ids = $product->get_category_ids();

    if ( empty( $category_ids ) ) {
        return;
    }

    $related_subscriptions = wc_get_products( array(
        'limit' => 3,
        'category' => $category_ids,
        'type' => array( 'subscription', 'variable-subscription' ),
        'exclude' => array( $product->get_id() ),
        'return' => 'ids'
    ) );

    if ( ! empty( $related_subscriptions ) ) {
        echo '<div class="subscription-comparison">';
        echo '<h3>' . __( 'Compare Subscriptions', 'your-plugin' ) . '</h3>';
        echo '<table>';
        echo '<tr><th>' . __( 'Product', 'your-plugin' ) . '</th>';
        echo '<th>' . __( 'Price', 'your-plugin' ) . '</th>';
        echo '<th>' . __( 'Billing', 'your-plugin' ) . '</th></tr>';

        foreach ( $related_subscriptions as $sub_id ) {
            $sub = wc_get_product( $sub_id );
            echo '<tr>';
            echo '<td><a href="' . esc_url( $sub->get_permalink() ) . '">' . esc_html( $sub->get_name() ) . '</a></td>';
            echo '<td>' . $sub->get_price_html() . '</td>';
            echo '<td>' . esc_html( WC_Subscriptions_Product::get_period( $sub ) ) . '</td>';
            echo '</tr>';
        }

        echo '</table>';
        echo '</div>';
    }
} );

/**
 * Add trust badges for subscriptions
 */
add_action( 'woocommerce_after_add_to_cart_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_subscription( $product ) ) {
        return;
    }

    echo '<div class="subscription-trust-badges">';
    echo '<div class="trust-badge">';
    echo '<span class="dashicons dashicons-shield"></span>';
    echo '<span>' . __( 'Secure Payments', 'your-plugin' ) . '</span>';
    echo '</div>';

    echo '<div class="trust-badge">';
    echo '<span class="dashicons dashicons-update"></span>';
    echo '<span>' . __( 'Cancel Anytime', 'your-plugin' ) . '</span>';
    echo '</div>';

    echo '<div class="trust-badge">';
    echo '<span class="dashicons dashicons-email"></span>';
    echo '<span>' . __( 'Email Reminders', 'your-plugin' ) . '</span>';
    echo '</div>';
    echo '</div>';
} );
```

**Usage Notes:**
- Outside the form element
- After all form content
- Good for additional product info
- Can include complex markup
- Appears on all product types

**Best Practices:**
- Check product type first
- Consider page layout
- Add appropriate styling
- Test with various themes
- Keep content relevant
- Consider SEO implications

---

### `woocommerce_before_variations_form`

**Type:** Action

**Parameters:** None

**When it fires:** Before the variations form for variable subscriptions

**Purpose:** Allows adding content before variable subscription variation selectors.

**File Location:** `templates/single-product/add-to-cart/variable-subscription.php:20`

**Related Hooks:**
- `woocommerce_after_variations_form`

**Code Example:**

```php
/**
 * Add variation selection helper
 */
add_action( 'woocommerce_before_variations_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_variable_subscription( $product ) ) {
        return;
    }

    echo '<div class="variation-helper">';
    echo '<h4>' . __( 'Choose your subscription plan:', 'your-plugin' ) . '</h4>';
    echo '<p>' . __( 'Select your preferred options below. Pricing will update automatically.', 'your-plugin' ) . '</p>';
    echo '</div>';
} );

/**
 * Add popular variation badge
 */
add_action( 'woocommerce_before_variations_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_variable_subscription( $product ) ) {
        return;
    }

    // Get the most popular variation
    $variations = $product->get_available_variations();
    $popular_variation_id = get_post_meta( $product->get_id(), '_popular_variation', true );

    if ( $popular_variation_id ) {
        $variation = wc_get_product( $popular_variation_id );

        echo '<div class="popular-variation-notice">';
        printf(
            __( 'Most popular choice: %s', 'your-plugin' ),
            '<strong>' . $variation->get_name() . '</strong>'
        );
        echo '</div>';
    }
} );
```

**Usage Notes:**
- Variable subscriptions only
- Before variation dropdowns
- Outside the form element
- Good for instructions
- Can include complex markup

**Best Practices:**
- Check product type
- Keep instructions clear
- Consider mobile layout
- Add helpful guidance
- Test with themes

---

### `woocommerce_after_variations_form`

**Type:** Action

**Parameters:** None

**When it fires:** After the variations form for variable subscriptions

**Purpose:** Allows adding content after variable subscription variation selectors.

**File Location:** `templates/single-product/add-to-cart/variable-subscription.php:109`

**Related Hooks:**
- `woocommerce_before_variations_form`

**Code Example:**

```php
/**
 * Add variation comparison tool
 */
add_action( 'woocommerce_after_variations_form', function() {
    global $product;

    if ( ! WC_Subscriptions_Product::is_variable_subscription( $product ) ) {
        return;
    }

    $variations = $product->get_available_variations();

    if ( count( $variations ) > 1 ) {
        echo '<div class="variation-comparison-toggle">';
        echo '<button type="button" class="compare-variations">' . __( 'Compare All Options', 'your-plugin' ) . '</button>';
        echo '</div>';

        echo '<div class="variation-comparison-table" style="display:none;">';
        echo '<table>';
        echo '<tr><th>' . __( 'Option', 'your-plugin' ) . '</th>';
        echo '<th>' . __( 'Price', 'your-plugin' ) . '</th>';
        echo '<th>' . __( 'Billing Period', 'your-plugin' ) . '</th></tr>';

        foreach ( $variations as $variation_data ) {
            $variation = wc_get_product( $variation_data['variation_id'] );
            $period = WC_Subscriptions_Product::get_period( $variation );
            $interval = WC_Subscriptions_Product::get_interval( $variation );

            echo '<tr>';
            echo '<td>' . implode( ', ', $variation_data['attributes'] ) . '</td>';
            echo '<td>' . wc_price( $variation_data['display_price'] ) . '</td>';
            echo '<td>' . sprintf( _n( 'Every %s', 'Every %d %ss', $interval, 'your-plugin' ), $interval > 1 ? $interval : '', $period ) . '</td>';
            echo '</tr>';
        }

        echo '</table>';
        echo '</div>';
    }
} );
```

**Usage Notes:**
- Variable subscriptions only
- After all variation controls
- Outside the form
- Can include scripts
- Good for comparison tools

**Best Practices:**
- Verify product type
- Consider performance with many variations
- Add clear styling
- Test interactions
- Consider mobile UX

---

### `woocommerce_subscription_cart_before_grouping`

**Type:** Action

**Parameters:** None

**When it fires:** Before subscription products are grouped into recurring carts

**Purpose:** Allows performing actions before cart grouping logic runs.

**File Location:** `includes/core/class-wc-subscriptions-cart.php:312`

**Related Hooks:**
- `woocommerce_subscription_cart_after_grouping`

**Code Example:**

```php
/**
 * Log cart state before grouping
 */
add_action( 'woocommerce_subscription_cart_before_grouping', function() {
    if ( defined( 'WP_DEBUG' ) && WP_DEBUG ) {
        error_log( 'Cart before subscription grouping: ' . print_r( WC()->cart->get_cart(), true ) );
    }
} );

/**
 * Validate cart before grouping
 */
add_action( 'woocommerce_subscription_cart_before_grouping', function() {
    // Check if mixed checkout is allowed
    $mixed_checkout = get_option( WC_Subscriptions_Admin::$option_prefix . '_multiple_purchase', 'no' );

    if ( 'no' === $mixed_checkout ) {
        // Ensure only one subscription product type in cart
        $subscription_types = array();

        foreach ( WC()->cart->get_cart() as $cart_item ) {
            if ( WC_Subscriptions_Product::is_subscription( $cart_item['data'] ) ) {
                $period = WC_Subscriptions_Product::get_period( $cart_item['data'] );
                $interval = WC_Subscriptions_Product::get_interval( $cart_item['data'] );
                $key = $period . '_' . $interval;

                $subscription_types[] = $key;
            }
        }

        if ( count( array_unique( $subscription_types ) ) > 1 ) {
            wc_add_notice( __( 'You can only purchase subscriptions with the same billing schedule together.', 'your-plugin' ), 'error' );
        }
    }
} );
```

**Usage Notes:**
- Fires during cart calculation
- Before recurring cart creation
- No parameters provided
- Use WC()->cart to access cart
- May fire multiple times per request

**Best Practices:**
- Keep processing lightweight
- Don't modify cart structure here
- Use for validation only
- Consider performance
- Log carefully (can be verbose)

---

### `woocommerce_subscription_cart_after_grouping`

**Type:** Action

**Parameters:** None

**When it fires:** After subscription products are grouped into recurring carts

**Purpose:** Allows performing actions after cart grouping logic completes.

**File Location:** `includes/core/class-wc-subscriptions-cart.php:323`

**Related Hooks:**
- `woocommerce_subscription_cart_before_grouping`

**Code Example:**

```php
/**
 * Log recurring cart information
 */
add_action( 'woocommerce_subscription_cart_after_grouping', function() {
    $recurring_carts = WC()->cart->recurring_carts;

    if ( defined( 'WP_DEBUG' ) && WP_DEBUG && ! empty( $recurring_carts ) ) {
        error_log( sprintf(
            'Created %d recurring cart(s)',
            count( $recurring_carts )
        ) );

        foreach ( $recurring_carts as $recurring_cart_key => $recurring_cart ) {
            error_log( sprintf(
                'Recurring cart %s: %d items, total: %s',
                $recurring_cart_key,
                $recurring_cart->get_cart_contents_count(),
                $recurring_cart->get_total( 'edit' )
            ) );
        }
    }
} );

/**
 * Apply bulk discount for multiple subscriptions
 */
add_action( 'woocommerce_subscription_cart_after_grouping', function() {
    $recurring_carts = WC()->cart->recurring_carts;

    // If customer has multiple different subscriptions, apply discount
    if ( count( $recurring_carts ) > 1 ) {
        // Add a virtual discount item to cart
        $discount_amount = count( $recurring_carts ) * 5; // $5 off per additional subscription

        // Note: This is illustrative - actual discount implementation
        // would need to use coupons or fee manipulation
        WC()->session->set( 'multi_subscription_discount', $discount_amount );
    }
} );
```

**Usage Notes:**
- Fires after recurring carts are created
- Access via `WC()->cart->recurring_carts`
- Each cart has own totals and items
- Good for analytics or logging
- May fire multiple times

**Best Practices:**
- Don't modify cart items directly
- Use for post-processing only
- Consider performance
- Handle empty recurring carts
- Test with multiple billing schedules

---

## Related Documentation

- [Core Hooks Documentation](core-hooks.md)
- [Cart Hooks Documentation](cart-hooks.md)
- [Order Hooks Documentation](order-hooks.md)
- [Subscription Hooks Documentation](subscription-hooks.md)

---

## Changelog

### Version 1.0.0
- Initial documentation of all product hooks
- Complete code examples for all hooks
- Best practices and usage notes added
- Comprehensive parameter documentation

---

*This documentation is maintained for WooCommerce Subscriptions plugin version 6.0+*
