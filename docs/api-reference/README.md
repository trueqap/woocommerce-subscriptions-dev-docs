# API Reference

Teljes API dokumentáció a WooCommerce Subscriptions bővítményhez (v8.1.0).

## 📋 Tartalom Áttekintő

### ✨ Core Classes Documentation
**Fájl:** [core-classes.md](core-classes.md)

Részletes dokumentáció a 6 fő osztályról, összesen **150+ metódussal**:

#### 1. **WC_Subscription** (50+ metódus)
A fő subscription objektum osztály. Extends WC_Order.

**Főbb területek:**
- Constructor és alapvető műveletek
- Dátum kezelés (get/update/calculate dates)
- Fizetés kezelés (payment methods, tokens)
- Státusz kezelés (status transitions)
- Related orders (renewals, switches)
- Meta data és properties
- Validation és helper metódusok

**Példa metódusok:**
- `get_date()` - Bármilyen dátum lekérdezése
- `update_dates()` - Dátumok frissítése
- `update_status()` - Státusz változtatás
- `calculate_date()` - Következő dátum kalkuláció
- `get_related_orders()` - Kapcsolódó orderek

#### 2. **WC_Subscriptions_Manager** (20+ metódus)
Subscription lifecycle és műveletek kezelése.

**Főbb területek:**
- Subscription lekérdezések (get subscriptions)
- User subscriptions (felhasználói előfizetések)
- Státusz transitions (aktiválás, lemondás, stb.)
- Payment processing
- Scheduled actions

**Példa metódusok:**
- `get_users_subscriptions()` - User előfizetései
- `activate_subscriptions_for_order()` - Order alapú aktiválás
- `process_subscription_payment_failure_on_order()` - Fizetési hiba kezelés

#### 3. **WC_Subscriptions_Product** (15+ metódus)
Subscription termékek kezelése - static metódusok.

**Főbb területek:**
- Product validation (is subscription?)
- Price getters (regular, sale, sign-up fee)
- Period getters (interval, period, length)
- Trial getters (trial length, period)
- Product metadata
- Price string formatting

**Példa metódusok:**
- `is_subscription()` - Termék típus ellenőrzés
- `get_price()` - Termék ár lekérdezés
- `get_period()` - Billing periódus
- `get_sign_up_fee()` - Belépési díj
- `get_price_string()` - Formázott ár string

#### 4. **WC_Subscriptions_Cart** (30+ metódus)
Cart és checkout subscription műveletek - static metódusok.

**Főbb területek:**
- Cart detection (contains subscription?)
- Recurring total calculations
- Trial period handling
- Sign-up fee calculations
- Shipping management
- Cart display methods

**Példa metódusok:**
- `cart_contains_subscription()` - Subscription a kosárban?
- `get_recurring_cart_key()` - Recurring cart azonosítás
- `calculate_subscription_totals()` - Összegek kalkuláció
- `get_cart_subscription_string()` - Display string

#### 5. **WC_Subscriptions_Order** (20+ metódus)
Order és subscription kapcsolatok - static metódusok.

**Főbb területek:**
- Order validation (is renewal, is switch?)
- Subscription data extraction from orders
- Total calculations
- User order queries
- Order-subscription relationships

**Példa metódusok:**
- `get_subscriptions_for_order()` - Order subscriptionjei
- `get_total_initial_payment()` - Kezdő fizetés
- `get_meta()` - Subscription meta orderből

#### 6. **WC_Subscriptions_Renewal_Order** (8 metódus)
Renewal order processing és lifecycle.

**Főbb területek:**
- Renewal payment processing
- Order lifecycle management
- Subscription synchronization
- Date management

**Példa metódusok:**
- `create_renewal_order()` - Renewal order létrehozás
- `process_renewal_payment()` - Fizetés feldolgozás

---

### REST API
**Forrás:** [SOURCES.md](../SOURCES.md)

#### Endpoints
- **POST** `/wp-json/wc/v3/subscriptions` - Create subscription
- **GET** `/wp-json/wc/v3/subscriptions` - List subscriptions
- **GET** `/wp-json/wc/v3/subscriptions/<id>` - Get subscription
- **PUT** `/wp-json/wc/v3/subscriptions/<id>` - Update subscription
- **DELETE** `/wp-json/wc/v3/subscriptions/<id>` - Delete subscription
- **POST** `/wp-json/wc/v3/subscriptions/batch` - Batch operations

#### Authentication
- API Key-based authentication
- Standard WordPress REST API methods
- Generate credentials via WooCommerce account settings

#### Requirements
- WooCommerce Subscriptions 3.1+
- WooCommerce 3.7+
- WordPress 4.4+
- Pretty permalinks enabled
- HTTPS recommended

---

### Helper Functions (Tervezett)
A következő dokumentációs fájlok készülnek:
- `subscription-functions.md` - Core subscription functions
- `date-functions.md` - Date and time helpers
- `payment-functions.md` - Payment processing functions
- `status-functions.md` - Status management

### Data Structures (Tervezett)
- `subscription-object.md` - Subscription data structure
- `subscription-meta.md` - Meta data reference
- `status-types.md` - Available status types
- `period-intervals.md` - Billing period definitions

---

## 📚 Kapcsolódó Dokumentáció

### Hooks Reference
A [Hooks](../hooks/) szekcióban található **800+ hook** részletes dokumentációja:
- Lifecycle hooks
- Payment hooks
- Product hooks
- Cart hooks
- Date hooks
- És még sok más...

### Code Examples
Az [Examples](../examples/) szekcióban valós használati példák.

---

## 🎯 API Conventions

### Naming Conventions
- **Classes:** `WC_Subscription*` vagy `WCS_*` prefix
- **Methods:** `snake_case` formátum
- **Properties:** `snake_case` formátum
- **Hooks:** `woocommerce_subscription_*` vagy `wcs_*` prefix

### Coding Standards
- WordPress Coding Standards betartása
- WooCommerce coding conventions
- Type hints ahol lehetséges (PHP 7.4+)
- DocBlock kommentek minden publikus metódusnál

### Return Values
- **Boolean** - Sikeres/sikertelen műveletek
- **Object** - Subscription, Order objektumok
- **Array** - Többszörös eredmények
- **null** - Nem található
- **WP_Error** - Hibák esetén (egyes esetekben)

### Error Handling
- Exceptions kritikus hibáknál
- WP_Error objektumok validációs hibáknál
- Silent failures minimalizálása
- Proper logging használata

---

## 💡 Használati Tippek

### Object-Oriented Approach
```php
// Subscription objektum lekérése
$subscription = wcs_get_subscription( $subscription_id );

// Metódus hívás
if ( $subscription && $subscription->has_status( 'active' ) ) {
    $next_payment = $subscription->get_date( 'next_payment' );
}
```

### Static Methods
```php
// Static helper használata
if ( WC_Subscriptions_Product::is_subscription( $product ) ) {
    $price = WC_Subscriptions_Product::get_price( $product );
}
```

### Hooks Integration
```php
// Hook használata API metódusokkal
add_action( 'woocommerce_subscription_status_updated', function( $subscription, $new_status, $old_status ) {
    // API metódusok használata
    $user_id = $subscription->get_user_id();
    $next_payment = $subscription->get_date( 'next_payment' );
}, 10, 3 );
```

---

## 🔗 Források

- [Hivatalos dokumentáció](https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/)
- [REST API dokumentáció](https://woocommerce.github.io/subscriptions-rest-api-docs/)
- [WooCommerce API](https://woocommerce.github.io/code-reference/)
- [WordPress Developer Resources](https://developer.wordpress.org/)

---

**Verzió:** WooCommerce Subscriptions 8.1.0
**PHP Minimum:** 7.4
**WooCommerce Minimum:** 10.2.0
**WordPress Minimum:** 5.6+
