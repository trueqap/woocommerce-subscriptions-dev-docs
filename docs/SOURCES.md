# Documentation Sources

This document lists all official sources used to create this documentation.

## Official Documentation

### WooCommerce Subscriptions Documentation
- **URL**: https://woocommerce.com/documentation/products/extensions/woocommerce-subscriptions/
- **Type**: Official product documentation
- **Content**: Store manager guides, use cases, troubleshooting, add-ons
- **Last Accessed**: 2025-11-21

### WooCommerce Subscriptions REST API
- **URL**: https://woocommerce.github.io/subscriptions-rest-api-docs/#introduction
- **Type**: Official REST API documentation
- **Content**: API v3 endpoints, authentication, request/response formats
- **Requirements**:
  - WooCommerce Subscriptions 3.1+
  - WooCommerce 3.7+
  - WordPress 4.4+
- **Last Accessed**: 2025-11-21

## Plugin Source Code
- **Location**: `/plugin/woocommerce-subscriptions 3/`
- **Version**: 3.x
- **Analysis Date**: 2025-11-21

## Key API Endpoints

### Base URL
```
/wp-json/wc/v3/subscriptions
```

### Main Endpoints
- `POST /subscriptions` - Create subscription
- `GET /subscriptions` - List subscriptions
- `GET /subscriptions/<id>` - Get subscription
- `PUT /subscriptions/<id>` - Update subscription
- `DELETE /subscriptions/<id>` - Delete subscription
- `POST /subscriptions/batch` - Batch operations

## Authentication
- API Key-based authentication
- Standard WordPress REST API methods
- Generate credentials via WooCommerce account settings

## Important Notes
- HTTPS strongly recommended for production
- Pretty permalinks must be enabled
- Dates use RFC3339 format (UTC)
- Monetary amounts returned as strings with 2 decimals
