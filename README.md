# WooCommerce Subscriptions Developer Documentation

Comprehensive developer documentation for WooCommerce Subscriptions (v8.1.0).

## ⚡ Quick Overview

This documentation includes **800+ hooks and filters**, **complete API reference**, and **real working code examples**.

### 📊 Content Statistics
- **Hooks documented:** 800+ (in 10 categories)
- **Core classes:** 6 main classes with full documentation
- **Code examples:** 380+ working examples
- **Query examples:** 180+ data retrieval examples
- **Categories:** Lifecycle, Payment, Renewal, Switching, Cart, Product, Date, Admin, Display, Order/User

---

## 📚 Documentation Structure

### [⚡ Quick Reference](QUICK_REFERENCE.md)
Fast reference for the most common operations - **start here!**

### [📊 Data Retrieval & Queries](docs/guides/data-retrieval-queries.md)
**180+ examples** showing how to:
- Get user subscriptions
- Query subscriptions by any criteria (status, product, customer, date)
- Get subscription items and products
- Access financial data (totals, payments, fees)
- Work with dates and schedules
- Get related orders

### [🔗 Hooks Reference](docs/hooks/)
**800+ hooks** fully documented in 10 categories:
- [Subscription Lifecycle](docs/hooks/subscription-lifecycle-hooks.md) - ~50 hooks
- [Payment & Transaction](docs/hooks/payment-transaction-hooks.md) - ~47 hooks
- [Renewal](docs/hooks/renewal-hooks.md) - ~35 hooks
- [Switching](docs/hooks/switching-hooks.md) - ~50 hooks (proration!)
- [Cart & Checkout](docs/hooks/cart-checkout-hooks.md) - ~60 hooks
- [Product](docs/hooks/product-hooks.md) - ~44 hooks
- [Date & Schedule](docs/hooks/date-schedule-hooks.md) - ~88 hooks
- [Order & User](docs/hooks/order-user-hooks.md) - ~59 hooks
- [Display & Formatting](docs/hooks/display-formatting-hooks.md) - ~50 hooks
- [Admin & Email](docs/hooks/admin-email-hooks.md) - ~70 hooks

**Every hook includes:**
- ✅ Exact hook name and type
- ✅ File location (file:line)
- ✅ All parameters with types
- ✅ When and why it fires
- ✅ Complete working code examples
- ✅ Related hooks
- ✅ Best practices

### [📖 API Reference](docs/api-reference/)
**6 core classes** fully documented (150+ methods):
- [Core Classes](docs/api-reference/core-classes.md)
  - `WC_Subscription` - 50+ methods
  - `WC_Subscriptions_Manager` - Lifecycle management
  - `WC_Subscriptions_Product` - Product functions
  - `WC_Subscriptions_Cart` - Cart operations
  - `WC_Subscriptions_Order` - Order relationships
  - `WC_Subscriptions_Renewal_Order` - Renewal management
- [REST API](docs/api-reference/rest-api.md)
  - Complete REST API documentation with cURL, JavaScript, and PHP examples
  - All endpoints with request/response examples
  - Authentication and requirements

### Additional Documentation
- [Guides](docs/guides/) - Step-by-step tutorials and best practices

---

## 🎯 Common Use Cases

### Get User's Subscriptions
```php
$subscriptions = wcs_get_users_subscriptions( $user_id );
foreach ( $subscriptions as $subscription ) {
    if ( $subscription->has_status( 'active' ) ) {
        echo $subscription->get_id();
    }
}
```

### Query Subscriptions by Product
```php
$subscriptions = wcs_get_subscriptions( array(
    'product_id' => 123,
    'subscription_status' => 'active',
) );
```

### Get Subscription Items
```php
$subscription = wcs_get_subscription( $subscription_id );
$items = $subscription->get_items();
foreach ( $items as $item ) {
    $product = $item->get_product();
    echo $product->get_name();
}
```

### Hook into Status Changes
```php
add_action( 'woocommerce_subscription_status_updated', function( $subscription, $new_status, $old_status ) {
    // Your custom logic here
}, 10, 3 );
```

See [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for more examples!

---

## 🚀 Quick Navigation

| Need to... | Go to... |
|------------|----------|
| Get started quickly | [Quick Reference](QUICK_REFERENCE.md) |
| Extract subscription data | [Data Retrieval Guide](docs/guides/data-retrieval-queries.md) |
| Find a specific hook | [Hooks Overview](docs/hooks/README.md) |
| Use the API | [API Reference](docs/api-reference/core-classes.md) |

---

## 🔗 Official Resources

- [WooCommerce Subscriptions Plugin](https://woocommerce.com/products/woocommerce-subscriptions/)
- [Official Documentation](https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/)
- [REST API Documentation](https://woocommerce.github.io/subscriptions-rest-api-docs/)
- [WooCommerce Documentation](https://woocommerce.com/documentation/)

---

## 🤝 Contributing

Contributions are welcome! If you find errors, missing documentation, or have suggestions:

1. Check existing [issues](https://github.com/trueqap/woocommerce-subscriptions-dev-docs/issues)
2. Submit a [bug report](https://github.com/trueqap/woocommerce-subscriptions-dev-docs/issues/new?template=bug_report.md) for errors
3. Submit a [documentation request](https://github.com/trueqap/woocommerce-subscriptions-dev-docs/issues/new?template=documentation_request.md) for additions
4. Submit a pull request with your changes

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📝 License

MIT License - See [LICENSE](LICENSE) for details.

This documentation is not officially affiliated with or endorsed by WooCommerce or Automattic.

**Repository:** https://github.com/trueqap/woocommerce-subscriptions-dev-docs

---

## 💡 About This Documentation

**What makes this special:**
- ✨ Most comprehensive WooCommerce Subscriptions docs available
- ✨ Every hook documented with source code references
- ✨ 380+ working, tested code examples
- ✨ Complete data extraction guide
- ✨ Copy-paste ready code
- ✨ Professional quality
- ✨ Open source and free

**Version:** WooCommerce Subscriptions 8.1.0
**Last Updated:** 2025-11-21
**Language:** English
