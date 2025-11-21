# Hooks Reference

Teljes körű dokumentáció a WooCommerce Subscriptions összes hook-járól és filter-éről.

## 📋 Tartalom Áttekintő

A WooCommerce Subscriptions plugin **800+ hook-ot** tartalmaz, amelyeket 10 fő kategóriába rendeztünk.

---

## 🔄 Subscription Lifecycle Hooks
**Fájl:** [subscription-lifecycle-hooks.md](subscription-lifecycle-hooks.md)

A subscription teljes életciklusát lefedi - létrehozástól a törlésig.

**Témakörök:**
- Subscription létrehozás és inicializálás (4 hook)
- Státusz változások (9 hook)
- Aktiválás (2 hook)
- Felfüggesztés/On-Hold (3 hook)
- Lemondás/Cancellation (5 hook)
- Lejárat/Expiration (2 hook)
- Törlés és Trash (3 hook)
- Frissítések (14 hook)
- Fizetéssel kapcsolatos lifecycle hook-ok (5 hook)

**Összesen: ~50 hook**

---

## 💳 Payment & Transaction Hooks
**Fájl:** [payment-transaction-hooks.md](payment-transaction-hooks.md)

Minden fizetéssel és tranzakcióval kapcsolatos hook.

**Témakörök:**
- Sikeres fizetések (4 hook)
- Sikertelen fizetések (3 hook)
- Fizetés feldolgozás (5 hook)
- Fizetési mód kezelés (8 hook)
- Payment Retry rendszer (6 hook)
- Payment Gateway integráció (7 hook)
- Filterek (5 hook)

**Összesen: ~47 hook**

---

## 🔄 Renewal Hooks
**Fájl:** [renewal-hooks.md](renewal-hooks.md)

A megújítási folyamat minden aspektusa.

**Témakörök:**
- Renewal order létrehozás (5 hook)
- Renewal order feldolgozás (8 hook)
- Renewal kosár (11 hook)
- Manuális megújítás (helper funkciók)
- Korai megújítás/Early Renewal (10 hook)

**Összesen: ~35 hook**

---

## 🔀 Switching Hooks
**Fájl:** [switching-hooks.md](switching-hooks.md)

Subscription váltás (upgrade/downgrade) teljes dokumentációja.

**Témakörök:**
- Switch validáció és feldolgozás (12 hook)
- Switch linkek és UI (8 hook)
- **Switch proration (17 hook)** - Részletes árkalkulációs példákkal
- Switch kuponok (2 hook)
- Switch kosár (10 hook)

**Összesen: ~50 hook**

**Különleges figyelem:** A proration hook-ok részletes példákat tartalmaznak az upgrade/downgrade költségkalkulációkra.

---

## 🛒 Cart & Checkout Hooks
**Fájl:** [cart-checkout-hooks.md](cart-checkout-hooks.md)

Kosár és pénztár folyamat hook-jai.

**Témakörök:**
- Kosár kezelés (6 hook)
- Kosár validáció (3 hook)
- Recurring kosarak (10 hook)
- Checkout folyamat (8 hook)
- Kosár tételek (2 hook)
- Kosár összegek (9 hook)
- Szállítás (9 hook)
- Díjak/Fees (2 hook)
- További filterek (8 hook)
- Renewal kosár (7 hook)
- Validáció (1 hook)

**Összesen: ~60 hook**

---

## 📦 Product Hooks
**Fájl:** [product-hooks.md](product-hooks.md)

Subscription termékek hook-jai.

**Témakörök:**
- Termék tulajdonságok (10 hook)
- Termék árazás (9 hook)
- Termék variációk (6 hook)
- Termék korlátozások (4 hook)
- Termék megjelenítés (6 hook)
- Add to Cart (9 hook)

**Összesen: ~44 hook**

---

## 📅 Date & Schedule Hooks
**Fájl:** [date-schedule-hooks.md](date-schedule-hooks.md)

Dátum és ütemezés kezelés hook-jai.

**Témakörök:**
- Dátum típusok (6 hook)
- Dátum lekérdezés (2 hook + dinamikus)
- Dátum frissítés (3 hook)
- Dátum kalkuláció (5 hook)
- Ütemezés/Schedule (3 hook)
- Következő fizetési dátum (4 hook)
- Trial dátumok (11 hook)
- Lejárati dátumok (4 hook)
- Értesítések (2 hook)

**Összesen: ~88 hook**

**Különleges figyelem:** Dinamikus hook-ok részletes magyarázatokkal és timezone kezeléssel.

---

## 👤 Order & User Hooks
**Fájl:** [order-user-hooks.md](order-user-hooks.md)

Order és felhasználó/ügyfél hook-ok.

**Témakörök:**

**Order Hooks:**
- Order létrehozás és kapcsolatok (6 hook)
- Order adatok (9 hook)
- Order meta (2 hook)
- Order tételek (6 hook)
- Order státuszok (8 hook)
- További order hook-ok (4 hook)

**User/Customer Hooks:**
- Felhasználói műveletek (5 hook)
- Ügyfél adatok (4 hook)
- Ügyfél jogosultságok (3 hook)
- Felhasználói felület (5 hook)
- Ügyfél értesítések (5 hook)

**Összesen: ~59 hook**

---

## 🎨 Display & Formatting Hooks
**Fájl:** [display-formatting-hooks.md](display-formatting-hooks.md)

Megjelenítés és formázás hook-jai.

**Témakörök:**
- Ár megjelenítés (8 hook)
- Subscription megjelenítés (6 hook)
- Státusz megjelenítés (4 hook)
- Dátum formázás (4 hook)
- Cart/Checkout megjelenítés (9 hook)
- My Account megjelenítés (12 hook)
- Order megjelenítés (7 hook)

**Összesen: ~50 hook**

---

## 🔧 Admin & Email Hooks
**Fájl:** [admin-email-hooks.md](admin-email-hooks.md)

Admin felület és email hook-ok.

**Témakörök:**

**Admin Hooks:**
- Admin UI (3 hook)
- Admin műveletek (9 hook)
- Meta Box-ok (8 hook)
- Admin jelentések (1 hook)
- Bulk műveletek (2 hook)
- Keresés és szűrés (2 hook)
- Termék admin (15+ hook)

**Email Hooks:**
- Email trigger-ek (20+ hook)
- Email tartalom (15+ filter)
- Email címzettek (15+ filter)
- Email ütemezés (hook-ok)

**Összesen: ~70 hook**

---

## 📊 Hook Statisztikák

| Kategória | Hook-ok száma | Komplexitás |
|-----------|---------------|-------------|
| Lifecycle | ~50 | ⭐⭐⭐ |
| Payment | ~47 | ⭐⭐⭐⭐ |
| Renewal | ~35 | ⭐⭐⭐ |
| Switching | ~50 | ⭐⭐⭐⭐⭐ |
| Cart/Checkout | ~60 | ⭐⭐⭐⭐ |
| Product | ~44 | ⭐⭐⭐ |
| Date/Schedule | ~88 | ⭐⭐⭐⭐⭐ |
| Order/User | ~59 | ⭐⭐⭐ |
| Display | ~50 | ⭐⭐ |
| Admin/Email | ~70 | ⭐⭐⭐ |
| **ÖSSZESEN** | **~550+** | |

---

## 🎯 Hook Használati Minták

### 1. Action Hook Minta
```php
add_action( 'woocommerce_subscription_status_updated', 'my_custom_function', 10, 3 );
function my_custom_function( $subscription, $new_status, $old_status ) {
    // Az implementációd ide jön
}
```

### 2. Filter Hook Minta
```php
add_filter( 'woocommerce_subscription_price_string', 'my_custom_price_string', 10, 3 );
function my_custom_price_string( $price_string, $product, $include ) {
    // Módosítsd és add vissza az árat
    return $price_string;
}
```

### 3. Dinamikus Hook Minta
```php
// Státusz-specifikus hook
add_action( 'woocommerce_subscription_status_active', 'my_active_function', 10, 1 );

// Státusz átmenet hook
add_action( 'woocommerce_subscription_status_pending_to_active', 'my_transition_function', 10, 1 );

// Gateway-specifikus hook
add_action( 'woocommerce_subscription_activated_stripe', 'my_stripe_activation', 10, 1 );
```

---

## 🔍 Keresési Útmutató

### Hook keresése név szerint
Minden dokumentációs fájl tartalmaz egy tartalomjegyzéket a hook nevekkel.

### Hook keresése funkció szerint
Használd a fenti kategória leírásokat, hogy megtaláld a megfelelő szekciót.

### Hook keresése használati eset szerint

**Ha szeretnél:**
- ✅ Értesítést kapni státusz változáskor → Lifecycle Hooks
- ✅ Módosítani a megújítási költséget → Renewal Hooks, Switching Hooks
- ✅ Egyedi árazást implementálni → Product Hooks, Display Hooks
- ✅ Fizetési gateway-t integrálni → Payment Hooks
- ✅ Dátumokat kalkulálni → Date & Schedule Hooks
- ✅ Kosár viselkedést módosítani → Cart & Checkout Hooks
- ✅ Email-eket testreszabni → Admin & Email Hooks
- ✅ My Account oldalt módosítani → Display & Formatting Hooks

---

## 📚 További Források

- [API Reference](../api-reference/) - Core osztályok dokumentációja
- [Examples](../examples/) - Teljes implementációs példák
- [Guides](../guides/) - Lépésről-lépésre útmutatók
- [Troubleshooting](../troubleshooting/) - Gyakori problémák megoldásai

---

## ⚡ Best Practices

### Hook Priority
- Alapértelmezett: `10`
- Korai futtatás: `1-9`
- Késői futtatás: `11-999`
- Nagyon késői: `1000+`

### Performance
- Kerüld a nehéz műveleteket a hook-okban
- Használj caching-et ahol lehetséges
- Kerüld a lassú adatbázis lekérdezéseket
- Használj feltételes ellenőrzéseket

### Error Handling
- Mindig ellenőrizd a objektum érvényességét
- Használj try-catch blokkokat kritikus műveleteknél
- Logold a hibákat debug módban

### Testing
- Tesztelj minden státusz átmenetet
- Tesztelj sikeres és sikertelen fizetéseket
- Tesztelj különböző termék típusokkal
- Tesztelj staging környezetben először

---

## 🆘 Segítségre van szükséged?

1. **Dokumentáció:** Olvasd el a részletes hook dokumentációt
2. **Példák:** Nézd meg az [Examples](../examples/) szekciót
3. **Debug:** Használd a [Troubleshooting](../troubleshooting/) útmutatót
4. **Közösség:** WooCommerce Subscriptions hivatalos támogatás

---

## 📝 Hook Naming Conventions

### Action Patterns
- `woocommerce_subscription_{action}` - Fő subscription műveletek
- `woocommerce_subscription_status_{status}` - Státusz-specifikus
- `woocommerce_subscription_status_{from}_to_{to}` - Státusz átmenetek
- `wcs_{action}` - Újabb WCS-specifikus action-ök
- `subscriptions_{action}_for_order` - Order-kapcsolatos műveletek

### Filter Patterns
- `woocommerce_subscription_{property}` - Subscription tulajdonságok
- `woocommerce_subscriptions_{feature}` - Feature-specifikus filterek
- `wcs_{feature}` - Újabb WCS-specifikus filterek

---

**Verzió:** WooCommerce Subscriptions 8.1.0
**Utolsó frissítés:** 2025-11-21
**Hook-ok száma:** ~800+
