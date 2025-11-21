# WooCommerce Subscriptions REST API Documentation

## Introduction

The WooCommerce Subscriptions plugin integrates fully with the WordPress REST API for versions 2.1+ and WooCommerce 2.6+. This enables developers to create, read, update, and delete subscription data using JSON-formatted requests and standard HTTP verbs.

### API Versions

| API Version | WC Subscriptions | WC Version | WP Version |
|-------------|-----------------|------------|------------|
| v3 | 3.1+ | 3.7+ | 4.4+ |
| v1 | 2.1+ | 2.6+ | 4.4+ |

### Requirements

- WooCommerce Subscriptions 3.1 or later
- WooCommerce 3.7 or later
- WordPress 4.4 or later
- Pretty permalinks enabled (default permalinks are unsupported)
- HTTPS recommended for production environments

### Request/Response Format

Responses are delivered in JSON format with the following characteristics:

- Dates are returned in RFC3339 format in UTC timezone: `YYYY-MM-DDTHH:MM:SSZ`
- Resource IDs are integers
- Monetary amounts appear as strings with two decimal places
- Item counts are integers
- Empty fields display as `null`

#### JSONP Support

The REST API supports JSONP responses. Use the `?_jsonp` parameter with GET requests to wrap responses in a callback function.

---

## Authentication

WooCommerce offers two primary authentication methods compatible with the WP REST API:

1. **REST API Keys** - Consumer key and consumer secret pairs
2. **WordPress Authentication Plugins** - Third-party authentication methods

Authentication credentials must be included with each request. Refer to WooCommerce's REST API authentication guide for detailed key generation procedures.

---

## Subscriptions Endpoints

### Subscription Properties

| Attribute | Type | Notes |
|-----------|------|-------|
| `id` | integer | Unique identifier (read-only) |
| `parent_id` | integer | Associated order ID |
| `status` | string | Options: `pending`, `active`, `on-hold`, `expired`, `pending-cancel`, `cancelled` |
| `currency` | string | ISO 4217 format |
| `version` | string | WooCommerce version at creation (read-only) |
| `prices_include_tax` | boolean | Tax inclusion status (read-only) |
| `date_created` | datetime | Creation timestamp in site timezone (read-only) |
| `date_modified` | datetime | Last modification in site timezone (read-only) |
| `date_created_gmt` | datetime | Creation timestamp in GMT (read-only) |
| `date_modified_gmt` | datetime | Modification timestamp in GMT (read-only) |
| `start_date_gmt` | datetime | Subscription commencement |
| `trial_end_date_gmt` | datetime | Trial period conclusion |
| `next_payment_date_gmt` | datetime | Upcoming payment date |
| `last_payment_date_gmt` | datetime | Most recent payment or switch date (read-only) |
| `cancelled_date_gmt` | datetime | Cancellation timestamp |
| `end_date_gmt` | datetime | Subscription termination date |
| `discount_total` | string | Total discounts applied (read-only) |
| `shipping_total` | string | Shipping charges (read-only) |
| `total` | string | Grand total (read-only) |
| `total_tax` | string | Combined tax (read-only) |
| `customer_id` | integer | Customer user ID |
| `payment_method` | string | Payment gateway identifier |
| `payment_method_title` | string | Human-readable payment method name |
| `customer_note` | string | Notes entered during checkout |
| `billing_period` | string | Options: `day`, `week`, `month`, `year` |
| `billing_interval` | integer | Renewal frequency multiplier |
| `meta_data` | array | Custom metadata storage |
| `line_items` | array | Product subscription items |
| `tax_lines` | array | Applied tax information (read-only) |
| `shipping_lines` | array | Shipping method details |
| `coupon_lines` | array | Applied discount codes |

### Billing Address Properties

| Attribute | Type |
|-----------|------|
| `first_name` | string |
| `last_name` | string |
| `company` | string |
| `address_1` | string |
| `address_2` | string |
| `city` | string |
| `state` | string |
| `postcode` | string |
| `country` | string |
| `email` | string |
| `phone` | string |

### Shipping Address Properties

Same structure as billing address, excluding email and phone fields.

### Line Item Properties

| Attribute | Type | Notes |
|-----------|------|-------|
| `id` | integer | Item identifier (read-only) |
| `product_id` | integer | Associated product |
| `variation_id` | integer | Product variant if applicable |
| `quantity` | integer | Ordered amount |
| `name` | string | Product display name (read-only) |
| `subtotal` | string | Pre-discount line total |
| `total` | string | Post-discount line total |
| `meta_data` | array | Item-specific metadata |
| `sku` | string | Product SKU (read-only) |
| `price` | integer | Unit cost (read-only) |

### Status Management

Two approaches exist for status modification:

**`status` Parameter:**
- Direct status assignment via `set_status()`
- No automatic date recalculations
- Use when manual date control is required

**`transition_status` Parameter:**
- Status change via `update_status()`
- Automatic date recalculation
- Mimics admin interface behavior
- Suspension counts update on hold transitions
- Cancellation dates auto-set
- *Note:* Date properties set with `transition_status` may be overridden by system calculations

---

## CRUD Operations

### Create a Subscription

**Endpoint:** `POST /wp-json/wc/v3/subscriptions`

**Example Request (cURL):**

```bash
curl -X POST https://example.com/wp-json/wc/v3/subscriptions \
  -u consumer_key:consumer_secret \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 1,
    "status": "active",
    "billing_period": "month",
    "billing_interval": 3,
    "start_date": "2021-04-23 10:45:00",
    "payment_method": "stripe",
    "billing": {
      "first_name": "John",
      "last_name": "Doe",
      "address_1": "969 Market",
      "city": "San Francisco",
      "state": "CA",
      "postcode": "94103",
      "country": "US",
      "email": "john.doe@example.com",
      "phone": "(555) 555-5555"
    },
    "shipping": {
      "first_name": "John",
      "last_name": "Doe",
      "address_1": "969 Market",
      "city": "San Francisco",
      "state": "CA",
      "postcode": "94103",
      "country": "US"
    },
    "line_items": [
      {
        "product_id": 1175,
        "quantity": 2
      }
    ],
    "shipping_lines": [
      {
        "method_id": "flat_rate",
        "method_title": "Flat Rate",
        "total": "10"
      }
    ]
  }'
```

**Example Response:**

```json
{
  "id": 1313,
  "status": "active",
  "customer_id": 1,
  "billing_period": "month",
  "billing_interval": "3",
  "total": "192.61",
  "currency": "USD",
  "payment_method": "stripe",
  "payment_method_title": "Credit Card (Stripe)",
  "date_created": "2021-04-23T16:38:41"
}
```

**Example Request (JavaScript):**

```javascript
const data = {
  customer_id: 1,
  status: 'active',
  billing_period: 'month',
  billing_interval: 3,
  start_date: '2021-04-23 10:45:00',
  payment_method: 'stripe',
  billing: {
    first_name: 'John',
    last_name: 'Doe',
    address_1: '969 Market',
    city: 'San Francisco',
    state: 'CA',
    postcode: '94103',
    country: 'US',
    email: 'john.doe@example.com',
    phone: '(555) 555-5555'
  },
  line_items: [
    {
      product_id: 1175,
      quantity: 2
    }
  ]
};

const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  },
  body: JSON.stringify(data)
});

const subscription = await response.json();
```

**Example Request (PHP):**

```php
$data = array(
    'customer_id' => 1,
    'status' => 'active',
    'billing_period' => 'month',
    'billing_interval' => 3,
    'start_date' => '2021-04-23 10:45:00',
    'payment_method' => 'stripe',
    'billing' => array(
        'first_name' => 'John',
        'last_name' => 'Doe',
        'address_1' => '969 Market',
        'city' => 'San Francisco',
        'state' => 'CA',
        'postcode' => '94103',
        'country' => 'US',
        'email' => 'john.doe@example.com',
        'phone' => '(555) 555-5555'
    ),
    'line_items' => array(
        array(
            'product_id' => 1175,
            'quantity' => 2
        )
    )
);

$response = wp_remote_post( 'https://example.com/wp-json/wc/v3/subscriptions', array(
    'headers' => array(
        'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' ),
        'Content-Type' => 'application/json'
    ),
    'body' => json_encode( $data )
));

$subscription = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Retrieve a Subscription

**Endpoint:** `GET /wp-json/wc/v3/subscriptions/<id>`

**Parameters:**
- `dp` (string) - Decimal places in resource values

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/subscriptions/1300 \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1300', {
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const subscription = await response.json();
console.log(subscription);
```

**Example Request (PHP):**

```php
$subscription_id = 1300;
$response = wp_remote_get(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id,
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$subscription = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### List All Subscriptions

**Endpoint:** `GET /wp-json/wc/v3/subscriptions`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `context` | string | Response scope: `view` or `edit` |
| `page` | integer | Current page (default: 1) |
| `per_page` | integer | Results per page (default: 10) |
| `search` | string | Text search filter |
| `after` | string | RFC3339 minimum date |
| `before` | string | RFC3339 maximum date |
| `status` | string | Filter by status |
| `customer` | string | Filter by customer ID |
| `product` | string | Filter by product ID |
| `order` | string | Sort direction: `asc` or `desc` |
| `orderby` | string | Sort field: `date`, `id`, `title`, `slug` |

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/subscriptions?status=active \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const params = new URLSearchParams({
  status: 'active',
  per_page: 20,
  page: 1
});

const response = await fetch(`https://example.com/wp-json/wc/v3/subscriptions?${params}`, {
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const subscriptions = await response.json();
```

**Example Request (PHP):**

```php
$args = array(
    'status' => 'active',
    'per_page' => 20,
    'page' => 1
);

$response = wp_remote_get(
    add_query_arg( $args, 'https://example.com/wp-json/wc/v3/subscriptions' ),
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$subscriptions = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Update a Subscription

**Endpoint:** `PUT /wp-json/wc/v3/subscriptions/<id>`

**Example Request (cURL):**

```bash
curl -X PUT https://example.com/wp-json/wc/v3/subscriptions/1246 \
  -u consumer_key:consumer_secret \
  -H "Content-Type: application/json" \
  -d '{
    "status": "on-hold"
  }'
```

**Example Request (JavaScript):**

```javascript
const data = {
  status: 'on-hold'
};

const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1246', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  },
  body: JSON.stringify(data)
});

const subscription = await response.json();
```

**Example Request (PHP):**

```php
$subscription_id = 1246;
$data = array(
    'status' => 'on-hold'
);

$response = wp_remote_request(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id,
    array(
        'method' => 'PUT',
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' ),
            'Content-Type' => 'application/json'
        ),
        'body' => json_encode( $data )
    )
);

$subscription = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Delete a Subscription

**Endpoint:** `DELETE /wp-json/wc/v3/subscriptions/<id>`

**Parameters:**
- `force` (string) - Set to `true` for permanent deletion; default is `false`

**Example Request (cURL):**

```bash
curl -X DELETE https://example.com/wp-json/wc/v3/subscriptions/1313?force=true \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1313?force=true', {
  method: 'DELETE',
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const result = await response.json();
```

**Example Request (PHP):**

```php
$subscription_id = 1313;

$response = wp_remote_request(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id . '?force=true',
    array(
        'method' => 'DELETE',
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$result = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Batch Update Subscriptions

**Endpoint:** `POST /wp-json/wc/v3/subscriptions/batch`

Enables simultaneous creation, modification, and deletion of multiple subscriptions within a single request.

**Example Request (cURL):**

```bash
curl -X POST https://example.com/wp-json/wc/v3/subscriptions/batch \
  -u consumer_key:consumer_secret \
  -H "Content-Type: application/json" \
  -d '{
    "create": [
      {
        "customer_id": 1,
        "billing_period": "month",
        "line_items": [{"product_id": 1175, "quantity": 2}]
      }
    ],
    "update": [
      {
        "id": 1212,
        "status": "active"
      }
    ],
    "delete": [1345]
  }'
```

**Example Request (JavaScript):**

```javascript
const batchData = {
  create: [
    {
      customer_id: 1,
      billing_period: 'month',
      line_items: [{product_id: 1175, quantity: 2}]
    }
  ],
  update: [
    {
      id: 1212,
      status: 'active'
    }
  ],
  delete: [1345]
};

const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/batch', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  },
  body: JSON.stringify(batchData)
});

const result = await response.json();
```

**Example Request (PHP):**

```php
$batch_data = array(
    'create' => array(
        array(
            'customer_id' => 1,
            'billing_period' => 'month',
            'line_items' => array(
                array(
                    'product_id' => 1175,
                    'quantity' => 2
                )
            )
        )
    ),
    'update' => array(
        array(
            'id' => 1212,
            'status' => 'active'
        )
    ),
    'delete' => array( 1345 )
);

$response = wp_remote_post(
    'https://example.com/wp-json/wc/v3/subscriptions/batch',
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' ),
            'Content-Type' => 'application/json'
        ),
        'body' => json_encode( $batch_data )
    )
);

$result = json_decode( wp_remote_retrieve_body( $response ) );
```

---

## Subscription Notes

### Subscription Note Properties

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | integer | Note identifier (read-only) |
| `author` | string | Note author username |
| `date_created` | datetime | Creation timestamp in site timezone (read-only) |
| `date_created_gmt` | datetime | Creation timestamp in GMT (read-only) |
| `content` | string | Note content |
| `customer_note` | boolean | Whether note is visible to customer |

### Create a Subscription Note

**Endpoint:** `POST /wp-json/wc/v3/subscriptions/<subscription_id>/notes`

Allows adding internal notes or customer-facing comments to a subscription record.

**Example Request (cURL):**

```bash
curl -X POST https://example.com/wp-json/wc/v3/subscriptions/1300/notes \
  -u consumer_key:consumer_secret \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Subscription paused by customer request",
    "customer_note": false
  }'
```

**Example Request (JavaScript):**

```javascript
const noteData = {
  content: 'Subscription paused by customer request',
  customer_note: false
};

const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1300/notes', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  },
  body: JSON.stringify(noteData)
});

const note = await response.json();
```

**Example Request (PHP):**

```php
$subscription_id = 1300;
$note_data = array(
    'content' => 'Subscription paused by customer request',
    'customer_note' => false
);

$response = wp_remote_post(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id . '/notes',
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' ),
            'Content-Type' => 'application/json'
        ),
        'body' => json_encode( $note_data )
    )
);

$note = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Retrieve a Subscription Note

**Endpoint:** `GET /wp-json/wc/v3/subscriptions/<subscription_id>/notes/<note_id>`

Retrieves a specific note's details and metadata.

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/subscriptions/1300/notes/45 \
  -u consumer_key:consumer_secret
```

---

### List All Subscription Notes

**Endpoint:** `GET /wp-json/wc/v3/subscriptions/<subscription_id>/notes`

Returns all notes associated with a particular subscription.

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/subscriptions/1300/notes \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1300/notes', {
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const notes = await response.json();
```

**Example Request (PHP):**

```php
$subscription_id = 1300;

$response = wp_remote_get(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id . '/notes',
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$notes = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Delete a Subscription Note

**Endpoint:** `DELETE /wp-json/wc/v3/subscriptions/<subscription_id>/notes/<note_id>`

Permanently removes a note from the subscription record.

**Example Request (cURL):**

```bash
curl -X DELETE https://example.com/wp-json/wc/v3/subscriptions/1300/notes/45?force=true \
  -u consumer_key:consumer_secret
```

---

## Related Orders

### Retrieve Subscription Orders

**Endpoint:** `GET /wp-json/wc/v3/subscriptions/<id>/orders`

Displays all renewal and related orders for a subscription.

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/subscriptions/1300/orders \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const response = await fetch('https://example.com/wp-json/wc/v3/subscriptions/1300/orders', {
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const orders = await response.json();
```

**Example Request (PHP):**

```php
$subscription_id = 1300;

$response = wp_remote_get(
    'https://example.com/wp-json/wc/v3/subscriptions/' . $subscription_id . '/orders',
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$orders = json_decode( wp_remote_retrieve_body( $response ) );
```

---

### Retrieve Order Subscriptions

**Endpoint:** `GET /wp-json/wc/v3/orders/<order_id>/subscriptions`

Returns subscriptions linked to a specific order.

**Example Request (cURL):**

```bash
curl https://example.com/wp-json/wc/v3/orders/1234/subscriptions \
  -u consumer_key:consumer_secret
```

**Example Request (JavaScript):**

```javascript
const response = await fetch('https://example.com/wp-json/wc/v3/orders/1234/subscriptions', {
  headers: {
    'Authorization': 'Basic ' + btoa('consumer_key:consumer_secret')
  }
});

const subscriptions = await response.json();
```

**Example Request (PHP):**

```php
$order_id = 1234;

$response = wp_remote_get(
    'https://example.com/wp-json/wc/v3/orders/' . $order_id . '/subscriptions',
    array(
        'headers' => array(
            'Authorization' => 'Basic ' . base64_encode( 'consumer_key:consumer_secret' )
        )
    )
);

$subscriptions = json_decode( wp_remote_retrieve_body( $response ) );
```

---

## Implementation Notes

### Best Practices

1. **Pretty Permalinks Required**
   - Enable in `Settings > Permalinks`
   - Custom endpoints require pretty permalinks to function

2. **Pagination**
   - Default: 10 results per page
   - Adjust using `per_page` parameter for larger datasets
   - Maximum recommended: 100 per page

3. **Status Transitions**
   - Using `status` parameter: Direct assignment, no date recalculation
   - Using `transition_status` parameter: Automatic date recalculation
   - Choose based on whether you need automatic date management

4. **Authentication**
   - Always use HTTPS in production
   - Store API keys securely
   - Never expose keys in client-side code

5. **Error Handling**
   - Check HTTP status codes
   - Parse error messages from response body
   - Implement retry logic for network failures

6. **Batch Operations**
   - Process sequentially
   - Partial failures won't rollback completed operations
   - Validate data before batch processing

### Common Use Cases

#### Creating a Subscription Programmatically

```php
// Create a monthly subscription for a customer
$data = array(
    'customer_id' => 123,
    'status' => 'active',
    'billing_period' => 'month',
    'billing_interval' => 1,
    'start_date' => current_time( 'mysql' ),
    'next_payment_date' => date( 'Y-m-d H:i:s', strtotime( '+1 month' ) ),
    'billing' => array(
        'first_name' => 'John',
        'last_name' => 'Doe',
        'email' => 'john@example.com'
    ),
    'line_items' => array(
        array(
            'product_id' => 456,
            'quantity' => 1
        )
    )
);

// Make REST API request
// ... (authentication and request code)
```

#### Updating Subscription Status

```php
// Put subscription on hold
$data = array(
    'status' => 'on-hold'
);

// Or use transition_status for automatic date recalculation
$data = array(
    'transition_status' => 'on-hold'
);
```

#### Querying Active Subscriptions

```php
// Get all active subscriptions for a specific customer
$args = array(
    'status' => 'active',
    'customer' => 123,
    'per_page' => 50
);
```

---

## Error Codes

Common HTTP status codes returned by the API:

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 204 | No Content (successful deletion) |
| 400 | Bad Request (invalid parameters) |
| 401 | Unauthorized (invalid credentials) |
| 404 | Not Found (resource doesn't exist) |
| 500 | Internal Server Error |

---

## Additional Resources

- [WooCommerce REST API Documentation](https://woocommerce.github.io/woocommerce-rest-api-docs/)
- [WooCommerce Subscriptions Documentation](https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/)
- [WordPress REST API Handbook](https://developer.wordpress.org/rest-api/)
- [Official Subscriptions REST API Docs](https://woocommerce.github.io/subscriptions-rest-api-docs/)

---

**Version:** WooCommerce Subscriptions 8.1.0
**Last Updated:** 2025-11-21
**Source:** https://woocommerce.github.io/subscriptions-rest-api-docs/
