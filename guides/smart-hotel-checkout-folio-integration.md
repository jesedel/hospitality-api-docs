# Smart Hotel Checkout - Oracle Hospitality Folio Integration Guide

This guide explains how to integrate Oracle Hospitality OPERA Cloud REST APIs to add items from a smart hotel store to a guest's folio for automated checkout.

## Overview

When guests purchase items from your smart hotel store, you'll need to:
1. Authenticate with Oracle Hospitality API
2. Get available transaction codes for your hotel
3. Post charges to the guest's folio
4. Verify the charges were added successfully

## Prerequisites

- **OPERA Cloud credentials**: CLIENT_ID, CLIENT_SECRET, AppKey
- **Hotel credentials**: HotelId, Username, Password
- **Guest information**: ReservationId (from room key or guest lookup)

## Step 1: Authentication

All API requests require OAuth 2.0 authentication. You'll need to obtain an access token first.

### OAuth Token Endpoint

```
POST https://{{HostName}}/oauth/v1/tokens
```

### Headers

```http
Content-Type: application/x-www-form-urlencoded
x-app-key: {{AppKey}}
Authorization: Basic {{Base64(CLIENT_ID:CLIENT_SECRET)}}
```

### Request Body (URL-encoded)

```
username={{Username}}
password={{Password}}
grant_type=password
```

### Example Request (cURL)

```bash
curl -X POST "https://your-opera-hostname/oauth/v1/tokens" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "x-app-key: YOUR_APP_KEY" \
  --user "CLIENT_ID:CLIENT_SECRET" \
  -d "username=YOUR_USERNAME&password=YOUR_PASSWORD&grant_type=password"
```

### Response

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Important**: Store the `access_token` and reuse it for subsequent API calls. The token expires after the time specified in `expires_in` (in seconds).

## Step 2: Get Transaction Codes

Before posting charges, you need to know which transaction codes are configured for your hotel. Transaction codes represent different types of charges (e.g., food, beverages, merchandise).

### Get Transaction Codes Endpoint

```
GET https://{{HostName}}/csh/v1/hotels/{{HotelId}}/transactionCodes
```

### Headers

```http
Content-Type: application/json
Authorization: Bearer {{access_token}}
x-app-key: {{AppKey}}
x-hotelid: {{HotelId}}
```

### Query Parameters (Optional)

- `manualPostAllowed=true` - Only return transaction codes that can be manually posted
- `code=STORE` - Filter by transaction code
- `description=Store` - Filter by description

### Example Request (cURL)

```bash
curl -X GET "https://your-opera-hostname/csh/v1/hotels/HOTEL123/transactionCodes?manualPostAllowed=true" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-app-key: YOUR_APP_KEY" \
  -H "x-hotelid: HOTEL123"
```

### Example Response

```json
{
  "transactionCodes": {
    "transactionCode": [
      {
        "code": "5016",
        "description": "Store Merchandise",
        "transactionGroup": "RETAIL",
        "manualPostAllowed": true,
        "priceRequired": true
      },
      {
        "code": "5020",
        "description": "Minibar",
        "transactionGroup": "MINIBAR",
        "manualPostAllowed": true,
        "priceRequired": true
      }
    ]
  }
}
```

**Note**: Save the transaction codes relevant to your smart store (e.g., "5016" for Store Merchandise). You'll use these codes when posting charges.

## Step 3: Post Charges to Guest Folio

This is the main operation to add purchased items to a guest's folio.

### Post Billing Charges Endpoint

```
POST https://{{HostName}}/csh/v1/hotels/{{HotelId}}/reservations/{{ReservationId}}/charges
```

### Headers

```http
Content-Type: application/json
Authorization: Bearer {{access_token}}
x-app-key: {{AppKey}}
x-hotelid: {{HotelId}}
```

### Request Body Structure

```json
{
  "criteria": {
    "charges": {
      "postingQuantity": 1,
      "usePackageAllowance": false,
      "price": {
        "amount": 15.99,
        "currencyCode": "USD"
      },
      "transactionCode": "5016",
      "applyRoutingInstructions": false,
      "postingReference": "SMART-STORE-001",
      "postingRemark": "Smart Hotel Store - Bottled Water"
    },
    "reservationId": {
      "idContext": "OPERA",
      "id": 123456,
      "type": "Reservation"
    },
    "cashierId": 3,
    "hotelId": "HOTEL123",
    "postIt": false
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `criteria.charges.postingQuantity` | integer | Quantity of items being charged (e.g., 1, 2, 3) |
| `criteria.charges.price.amount` | decimal | Total charge amount |
| `criteria.charges.price.currencyCode` | string | Currency code (e.g., "USD", "EUR") |
| `criteria.charges.transactionCode` | string | Transaction code from Step 2 |
| `criteria.charges.applyRoutingInstructions` | boolean | Whether to apply room routing rules |
| `criteria.charges.usePackageAllowance` | boolean | Whether to use package allowances |
| `criteria.reservationId.idContext` | string | Always "OPERA" |
| `criteria.reservationId.id` | integer | Guest's reservation ID |
| `criteria.reservationId.type` | string | Always "Reservation" |
| `criteria.hotelId` | string | Hotel identifier |
| `criteria.cashierId` | integer | Cashier ID for the posting |
| `criteria.postIt` | boolean | Set to false for regular postings |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `criteria.charges.postingReference` | string | Custom reference for tracking (max 2000 chars) |
| `criteria.charges.postingRemark` | string | Description of the charge (max 2000 chars) |
| `criteria.charges.articleCode` | string | Specific article code if applicable |
| `criteria.charges.checkNumber` | string | Check/receipt number from your system |
| `criteria.charges.folioWindowNo` | integer | Specific folio window number (if guest has multiple folios) |

### Example Request - Single Item (cURL)

```bash
curl -X POST "https://your-opera-hostname/csh/v1/hotels/HOTEL123/reservations/123456/charges" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-app-key: YOUR_APP_KEY" \
  -H "x-hotelid: HOTEL123" \
  -d '{
    "criteria": {
      "charges": {
        "postingQuantity": 1,
        "usePackageAllowance": false,
        "price": {
          "amount": 15.99,
          "currencyCode": "USD"
        },
        "transactionCode": "5016",
        "applyRoutingInstructions": false,
        "postingReference": "SMART-STORE-001",
        "postingRemark": "Smart Hotel Store - Bottled Water"
      },
      "reservationId": {
        "idContext": "OPERA",
        "id": 123456,
        "type": "Reservation"
      },
      "cashierId": 3,
      "hotelId": "HOTEL123",
      "postIt": false
    }
  }'
```

### Example Request - Multiple Items

For multiple items in a single transaction, you can make multiple API calls or batch them:

```bash
# Item 1: Bottled Water
curl -X POST "https://your-opera-hostname/csh/v1/hotels/HOTEL123/reservations/123456/charges" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-app-key: YOUR_APP_KEY" \
  -H "x-hotelid: HOTEL123" \
  -d '{
    "criteria": {
      "charges": {
        "postingQuantity": 2,
        "usePackageAllowance": false,
        "price": {
          "amount": 31.98,
          "currencyCode": "USD"
        },
        "transactionCode": "5016",
        "applyRoutingInstructions": false,
        "postingReference": "SMART-STORE-001-A",
        "postingRemark": "Smart Hotel Store - Bottled Water (x2)"
      },
      "reservationId": {
        "idContext": "OPERA",
        "id": 123456,
        "type": "Reservation"
      },
      "cashierId": 3,
      "hotelId": "HOTEL123",
      "postIt": false
    }
  }'

# Item 2: Snacks
curl -X POST "https://your-opera-hostname/csh/v1/hotels/HOTEL123/reservations/123456/charges" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-app-key: YOUR_APP_KEY" \
  -H "x-hotelid: HOTEL123" \
  -d '{
    "criteria": {
      "charges": {
        "postingQuantity": 1,
        "usePackageAllowance": false,
        "price": {
          "amount": 8.50,
          "currencyCode": "USD"
        },
        "transactionCode": "5016",
        "applyRoutingInstructions": false,
        "postingReference": "SMART-STORE-001-B",
        "postingRemark": "Smart Hotel Store - Chips"
      },
      "reservationId": {
        "idContext": "OPERA",
        "id": 123456,
        "type": "Reservation"
      },
      "cashierId": 3,
      "hotelId": "HOTEL123",
      "postIt": false
    }
  }'
```

### Response (Success - 201 Created)

```json
{
  "postings": {
    "posting": [
      {
        "postingId": "987654",
        "transactionCode": "5016",
        "amount": 15.99,
        "currencyCode": "USD",
        "postingDate": "2025-11-12",
        "reference": "SMART-STORE-001",
        "remark": "Smart Hotel Store - Bottled Water"
      }
    ]
  },
  "links": {
    "href": "/csh/v1/hotels/HOTEL123/reservations/123456/folios",
    "rel": "folio"
  }
}
```

The response includes:
- `postingId`: Unique identifier for this charge posting
- Details of the posted charge
- Links to view the complete folio

## Step 4: Verify Charges (Optional)

You can retrieve the guest's folio to verify the charges were posted correctly.

### Get Folio Endpoint

```
GET https://{{HostName}}/csh/v1/hotels/{{HotelId}}/reservations/{{ReservationId}}/folios
```

### Headers

```http
Content-Type: application/json
Authorization: Bearer {{access_token}}
x-app-key: {{AppKey}}
x-hotelid: {{HotelId}}
```

### Example Request (cURL)

```bash
curl -X GET "https://your-opera-hostname/csh/v1/hotels/HOTEL123/reservations/123456/folios" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "x-app-key: YOUR_APP_KEY" \
  -H "x-hotelid: HOTEL123"
```

### Example Response

```json
{
  "folios": {
    "folio": [
      {
        "folioWindowNo": 1,
        "totalCharges": 155.99,
        "totalPayments": 0.00,
        "balance": 155.99,
        "postings": [
          {
            "postingId": "987654",
            "transactionCode": "5016",
            "description": "Smart Hotel Store - Bottled Water",
            "amount": 15.99,
            "postingDate": "2025-11-12"
          },
          {
            "transactionCode": "1000",
            "description": "Room Charge",
            "amount": 140.00,
            "postingDate": "2025-11-12"
          }
        ]
      }
    ]
  }
}
```

## Error Handling

### Common Error Responses

#### 400 Bad Request
```json
{
  "type": "https://docs.oracle.com/cd/E98457_01/opera_5_6_core_help/index.htm",
  "title": "Bad Request",
  "status": 400,
  "detail": "Invalid transaction code",
  "o:errorCode": "CSH-00123"
}
```

**Common causes**:
- Invalid transaction code
- Missing required fields
- Invalid currency code

#### 401 Unauthorized
```json
{
  "type": "Unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Invalid or expired access token"
}
```

**Solution**: Obtain a new access token using the OAuth endpoint.

#### 404 Not Found
```json
{
  "type": "Not Found",
  "title": "Not Found",
  "status": 404,
  "detail": "Reservation not found",
  "o:errorCode": "RSV-00456"
}
```

**Common causes**:
- Invalid reservation ID
- Reservation already checked out
- Guest is not checked in yet

#### 500 Internal Server Error
```json
{
  "type": "Internal Server Error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "An error occurred while processing the request"
}
```

**Solution**: Retry the request. If the error persists, contact Oracle Hospitality support.

## Implementation Tips

### 1. **Token Management**
- Cache the OAuth token and reuse it until it expires
- Implement automatic token refresh before expiration
- Handle 401 errors by refreshing the token

### 2. **Transaction Code Mapping**
- Fetch transaction codes once and cache them
- Map your product categories to appropriate transaction codes
- Consider creating specific transaction codes for "Smart Store" items

### 3. **Error Recovery**
- Implement retry logic for network errors
- Store failed transactions locally and retry later
- Log all API requests and responses for troubleshooting

### 4. **Guest Identification**
- Use room number to look up reservation ID
- Use the reservation search API: `GET /rsv/v1/hotels/{hotelId}/reservations?roomNumber={roomNumber}`
- Verify guest is checked in before posting charges

### 5. **Posting Reference Strategy**
- Use unique references for each transaction (e.g., "SMART-STORE-{timestamp}-{transactionId}")
- Include references in posting remarks for easy reconciliation
- Keep a local log mapping your transaction IDs to OPERA posting IDs

## Sample Integration Flow

```
┌─────────────────┐
│ Guest scans     │
│ items in        │
│ smart store     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Get OAuth token │
│ (if expired)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Lookup guest    │
│ reservation ID  │
│ by room number  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ For each item:  │
│ POST billing    │
│ charge to folio │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Verify charges  │
│ were posted     │
│ successfully    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Display receipt │
│ to guest        │
└─────────────────┘
```

## Complete Example: Node.js Implementation

```javascript
const axios = require('axios');

class OracleHospitalityClient {
  constructor(config) {
    this.hostName = config.hostName;
    this.clientId = config.clientId;
    this.clientSecret = config.clientSecret;
    this.appKey = config.appKey;
    this.username = config.username;
    this.password = config.password;
    this.hotelId = config.hotelId;
    this.accessToken = null;
    this.tokenExpiry = null;
  }

  // Get OAuth token
  async authenticate() {
    const basicAuth = Buffer.from(`${this.clientId}:${this.clientSecret}`).toString('base64');

    try {
      const response = await axios.post(
        `${this.hostName}/oauth/v1/tokens`,
        new URLSearchParams({
          username: this.username,
          password: this.password,
          grant_type: 'password'
        }),
        {
          headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
            'x-app-key': this.appKey,
            'Authorization': `Basic ${basicAuth}`
          }
        }
      );

      this.accessToken = response.data.access_token;
      this.tokenExpiry = Date.now() + (response.data.expires_in * 1000);

      return this.accessToken;
    } catch (error) {
      throw new Error(`Authentication failed: ${error.message}`);
    }
  }

  // Ensure valid token
  async ensureAuthenticated() {
    if (!this.accessToken || Date.now() >= this.tokenExpiry - 60000) {
      await this.authenticate();
    }
  }

  // Get transaction codes
  async getTransactionCodes() {
    await this.ensureAuthenticated();

    try {
      const response = await axios.get(
        `${this.hostName}/csh/v1/hotels/${this.hotelId}/transactionCodes`,
        {
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.accessToken}`,
            'x-app-key': this.appKey,
            'x-hotelid': this.hotelId
          },
          params: {
            manualPostAllowed: true
          }
        }
      );

      return response.data.transactionCodes.transactionCode;
    } catch (error) {
      throw new Error(`Failed to get transaction codes: ${error.message}`);
    }
  }

  // Post charge to folio
  async postCharge(reservationId, charge) {
    await this.ensureAuthenticated();

    const requestBody = {
      criteria: {
        charges: {
          postingQuantity: charge.quantity,
          usePackageAllowance: false,
          price: {
            amount: charge.amount,
            currencyCode: charge.currencyCode || 'USD'
          },
          transactionCode: charge.transactionCode,
          applyRoutingInstructions: false,
          postingReference: charge.reference,
          postingRemark: charge.description
        },
        reservationId: {
          idContext: 'OPERA',
          id: reservationId,
          type: 'Reservation'
        },
        cashierId: 3,
        hotelId: this.hotelId,
        postIt: false
      }
    };

    try {
      const response = await axios.post(
        `${this.hostName}/csh/v1/hotels/${this.hotelId}/reservations/${reservationId}/charges`,
        requestBody,
        {
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.accessToken}`,
            'x-app-key': this.appKey,
            'x-hotelid': this.hotelId
          }
        }
      );

      return response.data;
    } catch (error) {
      if (error.response) {
        throw new Error(`Failed to post charge: ${error.response.data.detail || error.message}`);
      }
      throw new Error(`Failed to post charge: ${error.message}`);
    }
  }

  // Get folio details
  async getFolio(reservationId) {
    await this.ensureAuthenticated();

    try {
      const response = await axios.get(
        `${this.hostName}/csh/v1/hotels/${this.hotelId}/reservations/${reservationId}/folios`,
        {
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${this.accessToken}`,
            'x-app-key': this.appKey,
            'x-hotelid': this.hotelId
          }
        }
      );

      return response.data;
    } catch (error) {
      throw new Error(`Failed to get folio: ${error.message}`);
    }
  }
}

// Usage Example
async function processSmartStoreCheckout() {
  const client = new OracleHospitalityClient({
    hostName: 'https://your-opera-hostname',
    clientId: 'YOUR_CLIENT_ID',
    clientSecret: 'YOUR_CLIENT_SECRET',
    appKey: 'YOUR_APP_KEY',
    username: 'YOUR_USERNAME',
    password: 'YOUR_PASSWORD',
    hotelId: 'HOTEL123'
  });

  try {
    // Authenticate
    await client.authenticate();
    console.log('Authenticated successfully');

    // Guest's reservation ID (you would get this from room lookup)
    const reservationId = 123456;

    // Items purchased in smart store
    const items = [
      {
        quantity: 2,
        amount: 31.98,
        currencyCode: 'USD',
        transactionCode: '5016',
        reference: `SMART-STORE-${Date.now()}-1`,
        description: 'Smart Hotel Store - Bottled Water (x2)'
      },
      {
        quantity: 1,
        amount: 8.50,
        currencyCode: 'USD',
        transactionCode: '5016',
        reference: `SMART-STORE-${Date.now()}-2`,
        description: 'Smart Hotel Store - Chips'
      }
    ];

    // Post charges for each item
    for (const item of items) {
      const result = await client.postCharge(reservationId, item);
      console.log(`Posted charge: ${item.description} - $${item.amount}`);
      console.log(`Posting ID: ${result.postings.posting[0].postingId}`);
    }

    // Get updated folio
    const folio = await client.getFolio(reservationId);
    console.log(`Total balance: $${folio.folios.folio[0].balance}`);

  } catch (error) {
    console.error('Error:', error.message);
  }
}

// Run the example
processSmartStoreCheckout();
```

## API Reference Links

For complete API documentation, refer to:

- **Cashiering Module**: `/rest-api-specs/property/csh.json`
- **Workflows Guide**: `/postman-collections/property/WORKFLOWS.md`
- **Postman Collection**: `/postman-collections/property/oracle-hospitality-property.postman_collection.json`

## Support

For technical support or questions:
- Email: hospitality-integrations_ww@oracle.com
- GitHub Issues: https://github.com/oracle/hospitality-api-docs/issues

## Summary

This integration allows your smart hotel store to automatically post charges to guest folios:

1. **Authenticate** once and reuse the token
2. **Get transaction codes** to know which codes to use for store items
3. **Post charges** using the reservation ID and transaction codes
4. **Verify** the charges were posted successfully

The guest's purchases will automatically appear on their folio and be settled when they check out.
