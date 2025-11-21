# WooCommerce Subscriptions - Admin & Email Hooks

Complete documentation for all admin and email hooks in WooCommerce Subscriptions.

**Last Updated:** 2025-11-21
**Plugin Version:** Latest (Core)

---

## Table of Contents

1. [Admin Hooks](#admin-hooks)
   - [Admin UI Hooks](#admin-ui-hooks)
   - [Admin Actions](#admin-actions)
   - [Meta Box Hooks](#meta-box-hooks)
   - [Admin Reports Hooks](#admin-reports-hooks)
   - [Bulk Actions Hooks](#bulk-actions-hooks)
   - [Search & Filter Hooks](#search--filter-hooks)
   - [Product Admin Hooks](#product-admin-hooks)
2. [Email Hooks](#email-hooks)
   - [Email Triggers](#email-triggers)
   - [Email Content Filters](#email-content-filters)
   - [Email Recipients](#email-recipients)
   - [Email Notification Scheduling](#email-notification-scheduling)

---

## Admin Hooks

### Admin UI Hooks

#### `woocommerce_subscriptions_admin_meta_boxes_script_parameters`

**Type:** Filter
**Parameters:**
- `$script_params` (array) - JavaScript parameters for admin meta boxes

**Description:** Filters the JavaScript parameters passed to subscription meta box scripts on the edit subscription screen.

**File Location:** `/includes/core/admin/class-wcs-admin-meta-boxes.php:171`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_admin_meta_boxes_script_parameters', function( $script_params ) {
    // Customize JavaScript parameters
    $script_params['custom_param'] = 'custom_value';
    $script_params['i18n_custom_notice'] = __( 'Custom notice message', 'your-plugin' );

    return $script_params;
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_subscriptions_admin_script_parameters`

---

#### `woocommerce_subscription_list_table_column_status_content`

**Type:** Filter
**Parameters:**
- `$column_content` (string) - HTML content for the status column
- `$the_subscription` (WC_Subscription) - The subscription object
- `$actions` (array) - Available row actions

**Description:** Filters the status column content on the subscriptions list table.

**File Location:** `/includes/core/admin/class-wcs-admin-post-types.php:552`

**Usage:**
```php
add_filter( 'woocommerce_subscription_list_table_column_status_content', function( $column_content, $subscription, $actions ) {
    // Add custom badge or indicator
    if ( $subscription->has_status( 'active' ) && $subscription->get_total() > 1000 ) {
        $column_content .= ' <span class="high-value-badge">Premium</span>';
    }

    return $column_content;
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscription_list_table_actions`

---

#### `woocommerce_subscriptions_admin_pointer_script_parameters`

**Type:** Filter
**Parameters:**
- `$pointer_script_params` (array) - Parameters for admin pointer scripts

**Description:** Filters the parameters for admin UI pointers (help/tutorial tooltips).

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:963`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_admin_pointer_script_parameters', function( $pointer_script_params ) {
    // Add custom pointer
    $pointer_script_params['custom_pointer'] = array(
        'target' => '#custom-element',
        'options' => array(
            'content' => '<h3>Custom Feature</h3><p>This is a custom pointer.</p>',
            'position' => array( 'edge' => 'top', 'align' => 'left' ),
        ),
    );

    return $pointer_script_params;
}, 10, 1 );
```

---

### Admin Actions

#### `woocommerce_admin_order_data_after_order_details`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Description:** Fires after the order details section in the subscription data meta box, allowing custom fields to be added.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-subscription-data.php:152`

**Usage:**
```php
add_action( 'woocommerce_admin_order_data_after_order_details', function( $subscription ) {
    if ( ! wcs_is_subscription( $subscription ) ) {
        return;
    }

    echo '<p class="form-field form-field-wide">';
    echo '<label>' . __( 'Custom Field:', 'your-plugin' ) . '</label>';
    echo '<span>' . esc_html( $subscription->get_meta( '_custom_field', true ) ) . '</span>';
    echo '</p>';
}, 10, 1 );
```

**Related Hooks:**
- `woocommerce_admin_order_data_after_billing_address`
- `woocommerce_admin_order_data_after_shipping_address`

---

#### `woocommerce_admin_order_data_after_billing_address`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Description:** Fires after the billing address section in the subscription data meta box.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-subscription-data.php:234`

**Usage:**
```php
add_action( 'woocommerce_admin_order_data_after_billing_address', function( $subscription ) {
    if ( ! wcs_is_subscription( $subscription ) ) {
        return;
    }

    // Display custom billing-related information
    $custom_tax_id = $subscription->get_meta( '_billing_tax_id', true );
    if ( $custom_tax_id ) {
        echo '<p><strong>' . __( 'Tax ID:', 'your-plugin' ) . '</strong> ' . esc_html( $custom_tax_id ) . '</p>';
    }
}, 10, 1 );
```

---

#### `woocommerce_admin_order_data_after_shipping_address`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The subscription object

**Description:** Fires after the shipping address section in the subscription data meta box.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-subscription-data.php:336`

**Usage:**
```php
add_action( 'woocommerce_admin_order_data_after_shipping_address', function( $subscription ) {
    if ( ! wcs_is_subscription( $subscription ) ) {
        return;
    }

    // Add custom shipping instructions
    $special_instructions = $subscription->get_meta( '_special_shipping_instructions', true );
    if ( $special_instructions ) {
        echo '<p class="form-field form-field-wide">';
        echo '<strong>' . __( 'Special Instructions:', 'your-plugin' ) . '</strong><br>';
        echo wp_kses_post( nl2br( $special_instructions ) );
        echo '</p>';
    }
}, 10, 1 );
```

---

#### `woocommerce_admin_created_subscription`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The newly created subscription object

**Description:** Fires when a subscription is created via the WordPress admin. Useful for initialization tasks.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-subscription-data.php:461`

**When It Fires:** After a subscription is created via the admin (not programmatically) and the post status transitions from 'auto-draft'.

**Usage:**
```php
add_action( 'woocommerce_admin_created_subscription', function( $subscription ) {
    // Initialize custom meta data
    $subscription->update_meta_data( '_created_by_admin', 'yes' );
    $subscription->update_meta_data( '_admin_creation_date', current_time( 'mysql' ) );
    $subscription->save();

    // Log the creation
    wcs_get_logger()->info( sprintf(
        'Subscription #%d created via admin by user #%d',
        $subscription->get_id(),
        get_current_user_id()
    ) );
}, 10, 1 );
```

**Best Practices:**
- Use this hook for one-time initialization only
- Don't perform expensive operations here as it runs during the save process
- Consider using `$subscription->save()` if you modify subscription data

**Related Hooks:**
- `woocommerce_process_shop_subscription_meta`

---

#### `woocommerce_process_shop_subscription_meta`

**Type:** Action
**Parameters:**
- `$subscription_id` (int) - The subscription ID
- `$subscription` (WC_Subscription) - The subscription object

**Description:** Fires when subscription meta data is being processed and saved via admin.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-subscription-data.php:464`

**Usage:**
```php
add_action( 'woocommerce_process_shop_subscription_meta', function( $subscription_id, $subscription ) {
    // Save custom fields
    if ( isset( $_POST['_custom_subscription_field'] ) ) {
        $custom_value = wc_clean( wp_unslash( $_POST['_custom_subscription_field'] ) );
        $subscription->update_meta_data( '_custom_subscription_field', $custom_value );
        $subscription->save();
    }
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_admin_created_subscription`

---

#### `woocommerce_scheduled_subscription_payment`

**Type:** Action
**Parameters:**
- `$subscription_id` (int) - The subscription ID

**Description:** Fires when an admin manually triggers a subscription renewal payment via the "Process renewal" action.

**File Location:** `/includes/core/admin/class-wcs-admin-meta-boxes.php:253`

**Usage:**
```php
add_action( 'woocommerce_scheduled_subscription_payment', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    // Log manual renewal trigger
    wcs_get_logger()->info( sprintf(
        'Admin triggered manual renewal for subscription #%d',
        $subscription_id
    ) );

    // Send notification to merchant
    wp_mail(
        get_option( 'admin_email' ),
        'Manual Renewal Triggered',
        sprintf( 'Renewal manually triggered for subscription #%d', $subscription_id )
    );
}, 10, 1 );
```

---

#### `woocommerce_admin_changed_subscription_to_{$new_status}`

**Type:** Action
**Parameters:**
- `$subscription_id` (int) - The subscription ID

**Description:** Dynamic hook that fires when a subscription status is changed via admin bulk actions. Replace `{$new_status}` with the target status (e.g., `active`, `cancelled`, `on-hold`).

**File Location:** `/includes/core/admin/class-wcs-admin-post-types.php:1527`

**Usage:**
```php
// Hook for when subscriptions are activated
add_action( 'woocommerce_admin_changed_subscription_to_active', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    // Send reactivation email to customer
    do_action( 'custom_subscription_reactivated', $subscription );
}, 10, 1 );

// Hook for when subscriptions are cancelled
add_action( 'woocommerce_admin_changed_subscription_to_cancelled', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    // Trigger cleanup tasks
    do_action( 'custom_subscription_cancelled_cleanup', $subscription );
}, 10, 1 );
```

---

### Meta Box Hooks

#### `wcs_related_orders_meta_box`

**Type:** Action
**Parameters:**
- `$order` (WC_Order|WC_Subscription) - The order or subscription being displayed

**Description:** Fires after the Related Orders meta box has been displayed on the edit subscription/order screen.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-related-orders.php:56`

**Usage:**
```php
add_action( 'wcs_related_orders_meta_box', function( $order ) {
    if ( wcs_is_subscription( $order ) ) {
        // Add custom content after related orders table
        echo '<div class="custom-related-info">';
        echo '<h4>' . __( 'Subscription History', 'your-plugin' ) . '</h4>';
        echo '<p>' . __( 'Additional subscription information...', 'your-plugin' ) . '</p>';
        echo '</div>';
    }
}, 10, 1 );
```

**Related Hooks:**
- `wcs_related_orders_meta_box_rows`
- `woocommerce_subscriptions_related_orders_meta_box` (deprecated)

---

#### `wcs_related_orders_meta_box_rows`

**Type:** Action
**Parameters:**
- `$order` (WC_Order|WC_Subscription) - The order or subscription object

**Description:** Fires within the Related Orders meta box to display order rows. Used internally to render order rows.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-related-orders.php:29` (added), `/includes/core/admin/meta-boxes/views/html-related-orders-table.php:57` (fired)

**Usage:**
```php
add_action( 'wcs_related_orders_meta_box_rows', function( $order ) {
    // Add custom row to related orders table
    if ( wcs_is_subscription( $order ) ) {
        $custom_orders = get_posts( array(
            'post_type' => 'shop_order',
            'meta_key' => '_custom_related_subscription',
            'meta_value' => $order->get_id(),
        ) );

        foreach ( $custom_orders as $custom_order_post ) {
            $custom_order = wc_get_order( $custom_order_post->ID );
            // Render custom order row
            echo '<tr class="custom-related-order">';
            echo '<td><a href="' . esc_url( $custom_order->get_edit_order_url() ) . '">#' . $custom_order->get_order_number() . '</a></td>';
            echo '<td>' . esc_html( $custom_order->get_status() ) . '</td>';
            echo '</tr>';
        }
    }
}, 20, 1 ); // Priority 20 to run after default rows
```

---

#### `wcs_admin_subscription_related_orders_to_display`

**Type:** Filter
**Parameters:**
- `$orders_to_display` (array) - Array of order/subscription objects to display
- `$subscriptions` (array) - Array of subscriptions related to the order
- `$order` (WC_Order) - The current order object

**Description:** Filters the orders displayed in the Related Orders meta box.

**File Location:** `/includes/core/admin/meta-boxes/class-wcs-meta-box-related-orders.php:164`

**Usage:**
```php
add_filter( 'wcs_admin_subscription_related_orders_to_display', function( $orders_to_display, $subscriptions, $order ) {
    // Add custom related orders
    foreach ( $subscriptions as $subscription ) {
        $custom_order_ids = $subscription->get_meta( '_custom_related_orders', true );

        if ( ! empty( $custom_order_ids ) ) {
            foreach ( $custom_order_ids as $order_id ) {
                $custom_order = wc_get_order( $order_id );
                if ( $custom_order ) {
                    $custom_order->update_meta_data( '_relationship', __( 'Custom Order', 'your-plugin' ) );
                    $orders_to_display[] = $custom_order;
                }
            }
        }
    }

    return $orders_to_display;
}, 10, 3 );
```

**Related Hooks:**
- `woocommerce_subscriptions_admin_related_orders_to_display` (deprecated)

---

#### `wcs_related_orders_table_header_columns`

**Type:** Filter
**Parameters:**
- `$columns` (array) - Column headers for the related orders table

**Description:** Filters the column headers in the Related Orders meta box table.

**File Location:** `/includes/core/admin/meta-boxes/views/html-related-orders-table.php:21`

**Usage:**
```php
add_filter( 'wcs_related_orders_table_header_columns', function( $columns ) {
    // Add custom column
    $new_columns = array();

    foreach ( $columns as $key => $label ) {
        $new_columns[ $key ] = $label;

        // Add custom column after 'status'
        if ( 'status' === $key ) {
            $new_columns['custom_field'] = __( 'Custom Field', 'your-plugin' );
        }
    }

    return $new_columns;
}, 10, 1 );
```

**Related Hooks:**
- `wcs_related_orders_table_row_columns`

---

#### `wcs_related_orders_table_row_columns`

**Type:** Filter
**Parameters:**
- `$columns` (array) - Column data for the related order row

**Description:** Filters the column data for each row in the Related Orders meta box table.

**File Location:** `/includes/core/admin/meta-boxes/views/html-related-orders-row.php:77`

**Usage:**
```php
add_filter( 'wcs_related_orders_table_row_columns', function( $columns ) {
    global $order; // The order object in current row context

    // Add data for custom column
    if ( isset( $columns['status'] ) ) {
        $custom_value = $order->get_meta( '_custom_field', true );

        // Insert after status column
        $new_columns = array();
        foreach ( $columns as $key => $value ) {
            $new_columns[ $key ] = $value;

            if ( 'status' === $key ) {
                $new_columns['custom_field'] = $custom_value ? esc_html( $custom_value ) : '-';
            }
        }

        return $new_columns;
    }

    return $columns;
}, 10, 1 );
```

---

#### `wcs_subscription_schedule_after_billing_schedule`

**Type:** Action
**Parameters:**
- `$the_subscription` (WC_Subscription) - The subscription object

**Description:** Fires after the billing schedule fields in the subscription schedule meta box.

**File Location:** `/includes/core/admin/meta-boxes/views/html-subscription-schedule.php:50`

**Usage:**
```php
add_action( 'wcs_subscription_schedule_after_billing_schedule', function( $subscription ) {
    // Add custom schedule fields
    ?>
    <div class="custom-schedule-field">
        <p class="form-field">
            <label for="_custom_pause_date"><?php _e( 'Custom Pause Date:', 'your-plugin' ); ?></label>
            <input type="text"
                   id="_custom_pause_date"
                   name="_custom_pause_date"
                   class="date-picker"
                   value="<?php echo esc_attr( $subscription->get_meta( '_custom_pause_date', true ) ); ?>"
                   placeholder="YYYY-MM-DD" />
        </p>
    </div>
    <?php
}, 10, 1 );
```

---

### Admin Reports Hooks

#### `wcs_system_status`

**Type:** Filter
**Parameters:**
- `$subscriptions_data` (array) - Subscription-related system status data

**Description:** Filters the subscription data displayed in WooCommerce system status report.

**File Location:** `/includes/core/admin/class-wcs-admin-system-status.php:102`

**Usage:**
```php
add_filter( 'wcs_system_status', function( $subscriptions_data ) {
    // Add custom diagnostic data
    $subscriptions_data['custom_integration'] = array(
        'name' => __( 'Custom Integration Status', 'your-plugin' ),
        'value' => class_exists( 'Custom_Integration' ) ? 'Active' : 'Inactive',
    );

    return $subscriptions_data;
}, 10, 1 );
```

---

### Bulk Actions Hooks

#### `woocommerce_subscription_bulk_actions`

**Type:** Filter
**Parameters:**
- `$bulk_actions` (array) - Available bulk actions for subscriptions

**Description:** Filters the bulk actions available on the subscriptions list table.

**File Location:** `/includes/core/admin/class-wcs-admin-post-types.php:326`

**Usage:**
```php
add_filter( 'woocommerce_subscription_bulk_actions', function( $bulk_actions ) {
    // Add custom bulk action
    $bulk_actions['custom_bulk_action'] = __( 'Custom Action', 'your-plugin' );

    return $bulk_actions;
}, 10, 1 );

// Handle the custom bulk action
add_action( 'load-edit.php', function() {
    if ( ! isset( $_REQUEST['post_type'] ) || 'shop_subscription' !== $_REQUEST['post_type'] ) {
        return;
    }

    $action = isset( $_REQUEST['action'] ) ? $_REQUEST['action'] : '';

    if ( 'custom_bulk_action' === $action ) {
        check_admin_referer( 'bulk-posts' );

        $subscription_ids = isset( $_REQUEST['post'] ) ? array_map( 'absint', $_REQUEST['post'] ) : array();

        foreach ( $subscription_ids as $subscription_id ) {
            $subscription = wcs_get_subscription( $subscription_id );
            // Perform custom action
            $subscription->update_meta_data( '_custom_action_performed', 'yes' );
            $subscription->save();
        }

        wp_safe_redirect( wp_get_referer() );
        exit;
    }
}, 10 );
```

**Best Practices:**
- Always verify nonce when handling bulk actions
- Provide user feedback after bulk actions complete
- Consider performance for large selections

---

#### `woocommerce_subscription_list_table_actions`

**Type:** Filter
**Parameters:**
- `$actions` (array) - Row actions for a subscription
- `$subscription` (WC_Subscription) - The subscription object

**Description:** Filters the row actions displayed on each subscription in the list table.

**File Location:** `/includes/core/admin/class-wcs-admin-post-types.php:1453`

**Usage:**
```php
add_filter( 'woocommerce_subscription_list_table_actions', function( $actions, $subscription ) {
    // Add custom row action
    if ( $subscription->has_status( 'active' ) ) {
        $actions['custom_action'] = array(
            'url' => wp_nonce_url(
                add_query_arg(
                    array(
                        'subscription_id' => $subscription->get_id(),
                        'action' => 'custom_subscription_action',
                    ),
                    admin_url( 'admin.php' )
                ),
                'custom_subscription_action'
            ),
            'name' => __( 'Custom Action', 'your-plugin' ),
            'action' => 'custom_action',
        );
    }

    return $actions;
}, 10, 2 );
```

---

### Search & Filter Hooks

#### `woocommerce_subscriptions_not_found_label`

**Type:** Filter
**Parameters:**
- `$content` (string) - The message displayed when no subscriptions are found

**Description:** Filters the "no subscriptions found" message label.

**File Location:** `/includes/core/admin/class-wcs-admin-empty-list-content-manager.php:54`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_not_found_label', function( $content ) {
    return __( 'No subscriptions yet. Start selling subscription products!', 'your-plugin' );
}, 10, 1 );
```

---

#### `woocommerce_subscriptions_not_found_content`

**Type:** Filter
**Parameters:**
- `$content` (string) - The full HTML content displayed when no subscriptions exist

**Description:** Filters the complete empty state content for the subscriptions list.

**File Location:** `/includes/core/admin/class-wcs-admin-empty-list-content-manager.php:63`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_not_found_content', function( $content ) {
    ob_start();
    ?>
    <div class="custom-empty-state">
        <h2><?php _e( 'Welcome to Subscriptions!', 'your-plugin' ); ?></h2>
        <p><?php _e( 'Get started by creating your first subscription product.', 'your-plugin' ); ?></p>
        <a href="<?php echo admin_url( 'post-new.php?post_type=product' ); ?>" class="button button-primary">
            <?php _e( 'Create Subscription Product', 'your-plugin' ); ?>
        </a>
    </div>
    <?php
    return ob_get_clean();
}, 10, 1 );
```

---

### Product Admin Hooks

#### `woocommerce_subscriptions_product_options_pricing`

**Type:** Action
**Parameters:** None

**Description:** Fires after the default subscription pricing fields on the Edit Product screen, allowing additional pricing options to be added.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:420`

**Usage:**
```php
add_action( 'woocommerce_subscriptions_product_options_pricing', function() {
    global $post;

    // Add custom pricing field
    woocommerce_wp_text_input( array(
        'id' => '_custom_subscription_fee',
        'label' => __( 'Custom Fee', 'your-plugin' ) . ' (' . get_woocommerce_currency_symbol() . ')',
        'description' => __( 'Additional custom fee for this subscription.', 'your-plugin' ),
        'desc_tip' => true,
        'type' => 'text',
        'data_type' => 'price',
        'custom_attributes' => array(
            'step' => 'any',
            'min' => '0',
        ),
    ) );
}, 10 );

// Save the custom field
add_action( 'save_post', function( $post_id ) {
    if ( isset( $_POST['_custom_subscription_fee'] ) ) {
        update_post_meta( $post_id, '_custom_subscription_fee', wc_clean( $_POST['_custom_subscription_fee'] ) );
    }
}, 20 );
```

---

#### `woocommerce_subscriptions_product_options_shipping`

**Type:** Action
**Parameters:** None

**Description:** Fires after the subscription shipping options on the Edit Product screen.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:455`

**Usage:**
```php
add_action( 'woocommerce_subscriptions_product_options_shipping', function() {
    global $post;

    // Add custom shipping option
    woocommerce_wp_checkbox( array(
        'id' => '_requires_special_handling',
        'label' => __( 'Requires Special Handling', 'your-plugin' ),
        'description' => __( 'Check if this subscription requires special shipping handling.', 'your-plugin' ),
        'desc_tip' => true,
    ) );
}, 10 );
```

---

#### `woocommerce_variable_subscription_pricing`

**Type:** Action
**Parameters:**
- `$loop` (int) - The variation loop index
- `$variation_data` (array) - Variation data
- `$variation` (WP_Post) - The variation post object

**Description:** Fires after the default variable subscription pricing fields for each variation.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:499`

**Usage:**
```php
add_action( 'woocommerce_variable_subscription_pricing', function( $loop, $variation_data, $variation ) {
    $variation_product = wc_get_product( $variation->ID );

    // Add custom field to variation
    woocommerce_wp_text_input( array(
        'id' => '_custom_variation_field[' . $loop . ']',
        'name' => '_custom_variation_field[' . $loop . ']',
        'value' => get_post_meta( $variation->ID, '_custom_variation_field', true ),
        'label' => __( 'Custom Variation Field', 'your-plugin' ),
        'wrapper_class' => 'form-row form-row-full',
    ) );
}, 10, 3 );

// Save variation custom field
add_action( 'woocommerce_save_product_variation', function( $variation_id, $i ) {
    if ( isset( $_POST['_custom_variation_field'][ $i ] ) ) {
        update_post_meta( $variation_id, '_custom_variation_field', wc_clean( $_POST['_custom_variation_field'][ $i ] ) );
    }
}, 10, 2 );
```

---

#### `woocommerce_subscription_product_types`

**Type:** Filter
**Parameters:**
- `$product_types` (array) - Array of subscription product type slugs

**Description:** Filters the product types considered as subscriptions when saving product meta.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:532`

**Usage:**
```php
add_filter( 'woocommerce_subscription_product_types', function( $product_types ) {
    // Add custom subscription product type
    $product_types[] = 'custom-subscription';

    return $product_types;
}, 10, 1 );
```

---

#### `woocommerce_subscription_variable_product_types`

**Type:** Filter
**Parameters:**
- `$product_types` (array) - Array of variable subscription product type slugs

**Description:** Filters the variable product types considered as subscriptions.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:611`

**Usage:**
```php
add_filter( 'woocommerce_subscription_variable_product_types', function( $product_types ) {
    // Add custom variable subscription type
    $product_types[] = 'custom-variable-subscription';

    return $product_types;
}, 10, 1 );
```

---

#### `woocommerce_subscriptions_allow_switching_options`

**Type:** Filter
**Parameters:**
- `$switching_options` (array) - Additional switching option values

**Description:** Filters the switching options available for subscription products.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:1168`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_allow_switching_options', function( $switching_options ) {
    // Add custom switching option
    $switching_options['custom_switch'] = __( 'Custom Switching Rules', 'your-plugin' );

    return $switching_options;
}, 10, 1 );
```

---

#### `woocommerce_subscriptions_admin_script_parameters`

**Type:** Filter
**Parameters:**
- `$script_params` (array) - JavaScript parameters for admin scripts

**Description:** Filters the JavaScript parameters passed to subscription admin scripts.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:947`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_admin_script_parameters', function( $script_params ) {
    // Add custom JavaScript configuration
    $script_params['custom_config'] = array(
        'enable_feature' => get_option( 'enable_custom_feature', 'no' ) === 'yes',
        'api_endpoint' => admin_url( 'admin-ajax.php' ),
    );

    return $script_params;
}, 10, 1 );
```

---

#### `woocommerce_payment_gateways_renewal_support_status_html`

**Type:** Filter
**Parameters:**
- `$status_html` (string) - HTML markup for gateway renewal support status
- `$gateway` (WC_Payment_Gateway) - The gateway object

**Description:** Filters the HTML displayed for a payment gateway's renewal support status.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:1834`

**Usage:**
```php
add_filter( 'woocommerce_payment_gateways_renewal_support_status_html', function( $status_html, $gateway ) {
    // Customize renewal support status display
    if ( 'custom_gateway' === $gateway->id ) {
        $status_html = '<mark class="yes"><span class="dashicons dashicons-yes"></span> Full Support with Custom Features</mark>';
    }

    return $status_html;
}, 10, 2 );
```

---

#### `wcs_admin_is_subscription_product_save_request`

**Type:** Filter
**Parameters:**
- `$is_subscription_product_save_request` (bool) - Whether this is a subscription product save
- `$post_id` (int) - The product post ID
- `$product_types` (array) - Subscription product types being checked

**Description:** Filters whether the current save request is for a subscription product.

**File Location:** `/includes/core/admin/class-wc-subscriptions-admin.php:1992`

**Usage:**
```php
add_filter( 'wcs_admin_is_subscription_product_save_request', function( $is_subscription, $post_id, $product_types ) {
    // Custom logic to determine if this is a subscription save
    if ( isset( $_POST['_custom_subscription_marker'] ) ) {
        return true;
    }

    return $is_subscription;
}, 10, 3 );
```

---

## Email Hooks

### Email Triggers

#### `cancelled_subscription_notification`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The cancelled subscription object

**Description:** Triggers the Cancelled Subscription email sent to admin when a subscription is cancelled.

**File Location:** `/includes/core/emails/class-wcs-email-cancelled-subscription.php:36`

**Usage:**
```php
// Manually trigger the cancelled subscription email
do_action( 'cancelled_subscription_notification', $subscription );

// Hook into the trigger to perform additional actions
add_action( 'cancelled_subscription_notification', function( $subscription ) {
    // Log cancellation
    wcs_get_logger()->info( sprintf(
        'Subscription #%d cancelled - admin notification triggered',
        $subscription->get_id()
    ) );

    // Send to external CRM
    do_action( 'sync_cancelled_subscription_to_crm', $subscription );
}, 10, 1 );
```

**Related Hooks:**
- `expired_subscription_notification`
- `on-hold_subscription_notification`

---

#### `expired_subscription_notification`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The expired subscription object

**Description:** Triggers the Expired Subscription email.

**File Location:** `/includes/core/emails/class-wcs-email-expired-subscription.php:36`

**Usage:**
```php
// Trigger expired subscription email
do_action( 'expired_subscription_notification', $subscription );
```

---

#### `on-hold_subscription_notification`

**Type:** Action
**Parameters:**
- `$subscription` (WC_Subscription) - The subscription put on hold

**Description:** Triggers the On-Hold Subscription email.

**File Location:** `/includes/core/emails/class-wcs-email-on-hold-subscription.php:35`

**Usage:**
```php
// Trigger on-hold email
do_action( 'on-hold_subscription_notification', $subscription );
```

---

#### `woocommerce_order_status_{$from}_to_{$to}_renewal_notification`

**Type:** Action (Dynamic)
**Parameters:**
- `$order_id` (int) - The renewal order ID
- `$order` (WC_Order) - The renewal order object (optional)

**Description:** Dynamic hook that triggers renewal order status change emails. Replace `{$from}` and `{$to}` with order statuses.

**File Location:** Multiple email class files in `/includes/core/emails/`

**Available Hooks:**
- `woocommerce_order_status_pending_to_processing_renewal_notification`
- `woocommerce_order_status_pending_to_completed_renewal_notification`
- `woocommerce_order_status_pending_to_on-hold_renewal_notification`
- `woocommerce_order_status_failed_to_processing_renewal_notification`
- `woocommerce_order_status_failed_to_completed_renewal_notification`
- `woocommerce_order_status_failed_to_on-hold_renewal_notification`
- `woocommerce_order_status_cancelled_to_processing_renewal_notification`
- `woocommerce_order_status_cancelled_to_completed_renewal_notification`
- `woocommerce_order_status_cancelled_to_on-hold_renewal_notification`
- `woocommerce_order_status_on-hold_to_processing_renewal_notification`
- `woocommerce_order_status_completed_renewal_notification`
- `woocommerce_order_status_failed_renewal_notification`

**Usage:**
```php
// Hook into completed renewal notification
add_action( 'woocommerce_order_status_completed_renewal_notification', function( $order_id, $order ) {
    if ( ! $order ) {
        $order = wc_get_order( $order_id );
    }

    // Send to analytics
    do_action( 'track_renewal_completion', $order );

    // Award loyalty points
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );
    foreach ( $subscriptions as $subscription ) {
        $subscription->update_meta_data( '_renewal_count', $subscription->get_meta( '_renewal_count', true ) + 1 );
        $subscription->save();
    }
}, 10, 2 );
```

---

#### `woocommerce_generated_manual_renewal_order_renewal_notification`

**Type:** Action
**Parameters:**
- `$order_id` (int) - The renewal order ID
- `$order` (WC_Order) - The renewal order object (optional)

**Description:** Triggers the renewal invoice email when a manual renewal order is generated.

**File Location:** `/includes/core/emails/class-wcs-email-customer-renewal-invoice.php:51`

**Usage:**
```php
add_action( 'woocommerce_generated_manual_renewal_order_renewal_notification', function( $order_id, $order ) {
    if ( ! $order ) {
        $order = wc_get_order( $order_id );
    }

    // Log manual renewal generation
    wcs_get_logger()->info( sprintf(
        'Manual renewal order #%d generated and invoice sent',
        $order_id
    ) );
}, 10, 2 );
```

---

#### `woocommerce_subscriptions_switch_completed_switch_notification`

**Type:** Action
**Parameters:**
- `$order_id` (int) - The switch order ID

**Description:** Triggers switch order completion emails (both admin and customer).

**File Location:**
- `/includes/core/emails/class-wcs-email-new-switch-order.php:37`
- `/includes/core/emails/class-wcs-email-completed-switch-order.php:42`

**Usage:**
```php
add_action( 'woocommerce_subscriptions_switch_completed_switch_notification', function( $order_id ) {
    $order = wc_get_order( $order_id );

    // Track subscription switches
    $subscriptions = wcs_get_subscriptions_for_switch_order( $order );
    foreach ( $subscriptions as $subscription ) {
        $switch_count = (int) $subscription->get_meta( '_switch_count', true );
        $subscription->update_meta_data( '_switch_count', $switch_count + 1 );
        $subscription->save();
    }
}, 10, 1 );
```

---

#### `woocommerce_scheduled_subscription_customer_notification_{$type}`

**Type:** Action (Dynamic)
**Parameters:**
- `$subscription_id` (int) - The subscription ID

**Description:** Triggers customer notification emails for upcoming subscription events. Types: `renewal`, `trial_expiration`, `expiration`.

**File Location:** `/includes/core/class-wc-subscriptions-email-notifications.php:131-133`

**Available Hooks:**
- `woocommerce_scheduled_subscription_customer_notification_renewal`
- `woocommerce_scheduled_subscription_customer_notification_trial_expiration`
- `woocommerce_scheduled_subscription_customer_notification_expiration`

**Usage:**
```php
// Hook into renewal notification
add_action( 'woocommerce_scheduled_subscription_customer_notification_renewal', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    // Log notification sent
    $subscription->add_order_note( __( 'Renewal notification email sent to customer.', 'your-plugin' ) );

    // Update last notification date
    $subscription->update_meta_data( '_last_renewal_notification', current_time( 'timestamp' ) );
    $subscription->save();
}, 10, 1 );

// Hook into trial expiration notification
add_action( 'woocommerce_scheduled_subscription_customer_notification_trial_expiration', function( $subscription_id ) {
    $subscription = wcs_get_subscription( $subscription_id );

    // Trigger custom actions before trial ends
    do_action( 'custom_trial_ending_soon', $subscription );
}, 10, 1 );
```

**When It Fires:**
- These hooks fire based on the notification timing settings in WooCommerce > Settings > Subscriptions
- Default is 3 days before the event
- Only fires if customer notifications are enabled globally

---

### Email Content Filters

#### `woocommerce_subscriptions_email_subject_new_renewal_order`

**Type:** Filter
**Parameters:**
- `$subject` (string) - The email subject
- `$order` (WC_Order) - The renewal order object

**Description:** Filters the subject line for renewal invoice emails.

**File Location:** `/includes/core/emails/class-wcs-email-customer-renewal-invoice.php:130`

**Usage:**
```php
add_filter( 'woocommerce_subscriptions_email_subject_new_renewal_order', function( $subject, $order ) {
    // Customize subject for high-value renewals
    if ( $order->get_total() > 500 ) {
        $subject = sprintf(
            __( 'Premium Renewal Invoice - Order %s', 'your-plugin' ),
            $order->get_order_number()
        );
    }

    return $subject;
}, 10, 2 );
```

**Related Hooks:**
- `woocommerce_subscriptions_email_subject_customer_completed_renewal_order`
- `woocommerce_subscriptions_email_subject_customer_processing_renewal_order`
- `woocommerce_subscriptions_email_subject_customer_completed_switch_order`

---

#### `woocommerce_email_heading_customer_renewal_order`

**Type:** Filter
**Parameters:**
- `$heading` (string) - The email heading
- `$order` (WC_Order) - The renewal order object

**Description:** Filters the heading for renewal order emails.

**File Location:**
- `/includes/core/emails/class-wcs-email-customer-renewal-invoice.php:140`
- `/includes/core/emails/class-wcs-email-completed-renewal-order.php:119`
- `/includes/core/emails/class-wcs-email-processing-renewal-order.php:120`

**Usage:**
```php
add_filter( 'woocommerce_email_heading_customer_renewal_order', function( $heading, $order ) {
    // Get subscriptions for this renewal
    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );
    $subscription = reset( $subscriptions );

    if ( $subscription ) {
        $renewal_count = count( $subscription->get_related_orders( 'ids', 'renewal' ) );

        // Customize heading based on renewal count
        if ( $renewal_count >= 12 ) {
            $heading = __( 'Thank you for your continued loyalty!', 'your-plugin' );
        }
    }

    return $heading;
}, 10, 2 );
```

---

#### `woocommerce_email_heading_customer_switch_order`

**Type:** Filter
**Parameters:**
- `$heading` (string) - The email heading
- `$order` (WC_Order) - The switch order object

**Description:** Filters the heading for subscription switch order emails.

**File Location:** `/includes/core/emails/class-wcs-email-completed-switch-order.php:126`

**Usage:**
```php
add_filter( 'woocommerce_email_heading_customer_switch_order', function( $heading, $order ) {
    // Customize heading for switches
    $heading = __( 'Your subscription has been successfully upgraded!', 'your-plugin' );

    return $heading;
}, 10, 2 );
```

---

### Email Recipients

All subscription emails support the standard WooCommerce email recipient filters. Each email class has its own recipient setting.

**Pattern:** `woocommerce_email_recipient_{$email_id}`

**Available Email IDs:**
- `cancelled_subscription` - Admin notification
- `expired_subscription` - Admin notification
- `on_hold_subscription` - Admin notification
- `new_renewal_order` - Admin notification
- `new_switch_order` - Admin notification
- `customer_renewal_invoice` - Customer notification
- `customer_completed_renewal_order` - Customer notification
- `customer_processing_renewal_order` - Customer notification
- `customer_completed_switch_order` - Customer notification
- `customer_on_hold_renewal_order` - Customer notification
- `customer_notification_auto_renewal` - Customer notification
- `customer_notification_manual_renewal` - Customer notification
- `customer_notification_auto_trial_expiration` - Customer notification
- `customer_notification_manual_trial_expiration` - Customer notification
- `customer_notification_subscription_expiration` - Customer notification

**Usage:**
```php
// Add additional recipients to admin cancelled subscription email
add_filter( 'woocommerce_email_recipient_cancelled_subscription', function( $recipient, $order ) {
    // Add billing manager to recipients
    $recipient .= ',billing@example.com';

    return $recipient;
}, 10, 2 );

// Conditionally change recipient for high-value subscriptions
add_filter( 'woocommerce_email_recipient_new_renewal_order', function( $recipient, $order ) {
    if ( $order->get_total() > 1000 ) {
        // Send to VIP manager instead
        $recipient = 'vip-manager@example.com';
    }

    return $recipient;
}, 10, 2 );
```

---

### Email Notification Scheduling

#### Customer Notification Settings

Customer notifications for upcoming renewals, trial expirations, and subscription expirations can be configured and filtered.

**Settings Location:** WooCommerce > Settings > Subscriptions > Customer notifications

**Key Settings:**
- **Enable Reminders** - Global on/off switch
- **Reminder Timing** - How far in advance to send notifications (default: 3 days)

**Related Functions:**
- `WC_Subscriptions_Email_Notifications::notifications_globally_enabled()` - Check if notifications are enabled
- `WC_Subscriptions_Email_Notifications::should_send_notification()` - Check if notifications should be sent (includes staging/environment checks)

**Usage:**
```php
// Check if customer notifications are enabled
if ( WC_Subscriptions_Email_Notifications::notifications_globally_enabled() ) {
    // Perform notification-related tasks
}

// Hook into notification settings update
add_action( 'update_option_woocommerce_subscriptions_customer_notifications_enabled', function( $old_value, $new_value ) {
    if ( 'yes' === $new_value ) {
        // Notifications were just enabled
        wcs_get_logger()->info( 'Customer notifications enabled' );
    }
}, 10, 2 );

add_action( 'update_option_woocommerce_subscriptions_customer_notifications_offset', function( $old_value, $new_value ) {
    // Notification timing changed
    wcs_get_logger()->info( sprintf(
        'Notification timing changed from %s to %s',
        print_r( $old_value, true ),
        print_r( $new_value, true )
    ) );
}, 10, 2 );
```

---

## Best Practices

### General Guidelines

1. **Always check object types** - Verify you're working with the correct object type (subscription vs order)
2. **Use proper escaping** - Escape all output using `esc_html()`, `esc_attr()`, etc.
3. **Verify nonces** - Always verify nonces when processing form submissions
4. **Performance** - Avoid expensive operations in frequently-fired hooks
5. **Logging** - Use `wcs_get_logger()` for debugging and audit trails

### Hook Priority

- Use priority `10` (default) for most hooks
- Use priority `< 10` to run before default handlers
- Use priority `> 10` to run after default handlers
- Use priority `20` or higher to ensure all default processing is complete

### Error Handling

```php
add_action( 'woocommerce_process_shop_subscription_meta', function( $subscription_id, $subscription ) {
    try {
        // Your custom logic
        $custom_value = isset( $_POST['custom_field'] ) ? wc_clean( $_POST['custom_field'] ) : '';

        if ( empty( $custom_value ) ) {
            throw new Exception( __( 'Custom field is required', 'your-plugin' ) );
        }

        $subscription->update_meta_data( '_custom_field', $custom_value );
        $subscription->save();

    } catch ( Exception $e ) {
        // Log error
        wcs_get_logger()->error( $e->getMessage(), array( 'subscription_id' => $subscription_id ) );

        // Display admin notice
        wcs_add_admin_notice( $e->getMessage(), 'error' );
    }
}, 10, 2 );
```

---

## Examples

### Example 1: Add Custom Field to Subscription Edit Screen

```php
// Add field to subscription data meta box
add_action( 'woocommerce_admin_order_data_after_order_details', function( $subscription ) {
    if ( ! wcs_is_subscription( $subscription ) ) {
        return;
    }

    $custom_reference = $subscription->get_meta( '_custom_reference', true );

    ?>
    <p class="form-field form-field-wide">
        <label for="_custom_reference"><?php _e( 'Custom Reference:', 'your-plugin' ); ?></label>
        <input type="text"
               id="_custom_reference"
               name="_custom_reference"
               value="<?php echo esc_attr( $custom_reference ); ?>"
               class="short" />
    </p>
    <?php
}, 10, 1 );

// Save the custom field
add_action( 'woocommerce_process_shop_subscription_meta', function( $subscription_id, $subscription ) {
    if ( isset( $_POST['_custom_reference'] ) ) {
        $custom_reference = wc_clean( wp_unslash( $_POST['_custom_reference'] ) );
        $subscription->update_meta_data( '_custom_reference', $custom_reference );
        $subscription->save();
    }
}, 10, 2 );
```

### Example 2: Send Custom Email on Renewal Payment

```php
add_action( 'woocommerce_order_status_completed_renewal_notification', function( $order_id, $order ) {
    if ( ! $order ) {
        $order = wc_get_order( $order_id );
    }

    $subscriptions = wcs_get_subscriptions_for_renewal_order( $order );

    foreach ( $subscriptions as $subscription ) {
        // Check if this is the 5th renewal
        $renewal_count = count( $subscription->get_related_orders( 'ids', 'renewal' ) );

        if ( 5 === $renewal_count ) {
            // Send special loyalty email
            $mailer = WC()->mailer();
            $recipient = $subscription->get_billing_email();
            $subject = __( 'Thank you for your loyalty!', 'your-plugin' );
            $message = sprintf(
                __( 'Congratulations! This is your 5th renewal. Here is a 10%% discount code: %s', 'your-plugin' ),
                'LOYAL5'
            );

            $mailer->send( $recipient, $subject, $message );
        }
    }
}, 10, 2 );
```

### Example 3: Customize Subscription List Table

```php
// Add custom column
add_filter( 'manage_edit-shop_subscription_columns', function( $columns ) {
    $new_columns = array();

    foreach ( $columns as $key => $label ) {
        $new_columns[ $key ] = $label;

        // Add custom column after status
        if ( 'status' === $key ) {
            $new_columns['custom_data'] = __( 'Custom Data', 'your-plugin' );
        }
    }

    return $new_columns;
}, 10, 1 );

// Populate custom column
add_action( 'manage_shop_subscription_posts_custom_column', function( $column, $post_id ) {
    if ( 'custom_data' === $column ) {
        $subscription = wcs_get_subscription( $post_id );
        $custom_value = $subscription->get_meta( '_custom_data', true );

        echo esc_html( $custom_value ? $custom_value : '-' );
    }
}, 10, 2 );

// Make column sortable
add_filter( 'manage_edit-shop_subscription_sortable_columns', function( $columns ) {
    $columns['custom_data'] = 'custom_data';
    return $columns;
}, 10, 1 );
```

### Example 4: Modify Renewal Email Subject Based on Customer

```php
add_filter( 'woocommerce_email_heading_customer_renewal_order', function( $heading, $order ) {
    $customer = $order->get_user();

    if ( ! $customer ) {
        return $heading;
    }

    // Get customer's total orders
    $total_orders = count( wc_get_orders( array(
        'customer' => $customer->ID,
        'status' => array( 'completed', 'processing' ),
    ) ) );

    // Personalize heading based on loyalty
    if ( $total_orders >= 20 ) {
        $heading = sprintf(
            __( 'Thank you for your continued support, %s!', 'your-plugin' ),
            $customer->first_name
        );
    } elseif ( $total_orders >= 10 ) {
        $heading = sprintf(
            __( 'We appreciate your business, %s!', 'your-plugin' ),
            $customer->first_name
        );
    }

    return $heading;
}, 10, 2 );
```

### Example 5: Add Bulk Action to Subscriptions List

```php
// Add bulk action
add_filter( 'woocommerce_subscription_bulk_actions', function( $bulk_actions ) {
    $bulk_actions['add_custom_tag'] = __( 'Add Custom Tag', 'your-plugin' );
    return $bulk_actions;
}, 10, 1 );

// Handle bulk action
add_action( 'load-edit.php', function() {
    global $typenow;

    if ( 'shop_subscription' !== $typenow ) {
        return;
    }

    // Check if our bulk action was triggered
    $action = '';

    if ( isset( $_REQUEST['action'] ) && -1 != $_REQUEST['action'] ) {
        $action = wc_clean( wp_unslash( $_REQUEST['action'] ) );
    } elseif ( isset( $_REQUEST['action2'] ) && -1 != $_REQUEST['action2'] ) {
        $action = wc_clean( wp_unslash( $_REQUEST['action2'] ) );
    }

    if ( 'add_custom_tag' !== $action ) {
        return;
    }

    // Verify nonce
    check_admin_referer( 'bulk-posts' );

    // Get selected subscriptions
    $subscription_ids = isset( $_REQUEST['post'] ) ? array_map( 'absint', $_REQUEST['post'] ) : array();

    $processed = 0;

    foreach ( $subscription_ids as $subscription_id ) {
        $subscription = wcs_get_subscription( $subscription_id );

        if ( $subscription ) {
            $subscription->update_meta_data( '_custom_tag', 'bulk_tagged' );
            $subscription->save();
            $processed++;
        }
    }

    // Redirect with success message
    $redirect_url = add_query_arg(
        array(
            'post_type' => 'shop_subscription',
            'bulk_action' => 'add_custom_tag',
            'processed' => $processed,
        ),
        admin_url( 'edit.php' )
    );

    wp_safe_redirect( $redirect_url );
    exit;
}, 10 );

// Display admin notice
add_action( 'admin_notices', function() {
    global $typenow;

    if ( 'shop_subscription' !== $typenow || ! isset( $_GET['bulk_action'] ) ) {
        return;
    }

    if ( 'add_custom_tag' === $_GET['bulk_action'] && isset( $_GET['processed'] ) ) {
        $processed = intval( $_GET['processed'] );

        echo '<div class="notice notice-success is-dismissible">';
        echo '<p>' . sprintf(
            _n(
                '%s subscription tagged successfully.',
                '%s subscriptions tagged successfully.',
                $processed,
                'your-plugin'
            ),
            $processed
        ) . '</p>';
        echo '</div>';
    }
}, 10 );
```

---

## Changelog

**2025-11-21**
- Initial comprehensive documentation
- Documented all admin hooks from core files
- Documented all email hooks and triggers
- Added usage examples and best practices

---

## Additional Resources

- [WooCommerce Subscriptions Documentation](https://woocommerce.com/document/subscriptions/)
- [WooCommerce Action & Filter Reference](https://woocommerce.github.io/code-reference/hooks/hooks.html)
- [WordPress Plugin API](https://developer.wordpress.org/plugins/hooks/)

---

## Support

For issues with these hooks, please refer to:
- Plugin repository issues
- WooCommerce Subscriptions support
- Developer documentation at woocommerce.com

---

**End of Documentation**
