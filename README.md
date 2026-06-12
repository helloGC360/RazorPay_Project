# Razorpay Test Server Setup Guide

## Overview
This project integrates **Razorpay** payment gateway in **TEST MODE** for testing payments without actual transactions.

## Files Structure
```
├── index.html      ← Frontend (DO NOT CHANGE)
├── server.js       ← Original server (DO NOT CHANGE)
├── app.js          ← New Razorpay backend (CREATED)
├── .env            ← Environment credentials
├── package.json    ← Dependencies
└── pay.html        ← Payment UI
```

## Test Mode Credentials
Your test credentials are already configured in `.env`:
- **Key ID**: `rzp_test_T0cJNPIfAVf8R4`
- **Secret Key**: `cjIjCoR7Pw475MapDIGZW79W`

These are **test credentials** - no real payments will be processed.

## Running the Server

### Option 1: Run app.js (Recommended)
```bash
node app.js
```
Server runs on: `http://localhost:5000`

### Option 2: Run server.js
```bash
node server.js
```
Server runs on: `http://localhost:3000`

## Available API Endpoints

### 1. Health Check
```
GET /
```
Verify server is running.

### 2. Get Razorpay Key
```
GET /api/get-key
```
Returns your public Key ID for frontend.

### 3. Create Payment Order
```
POST /api/create-order
Content-Type: application/json

{
  "amount": 100,           // Amount in INR (rupees)
  "currency": "INR",       // Optional, defaults to INR
  "description": "Test Payment"  // Optional
}
```
**Response:**
```json
{
  "success": true,
  "order": {
    "id": "order_xyz123",
    "amount": 10000,
    "currency": "INR",
    "status": "created"
  }
}
```

### 4. Verify Payment
```
POST /api/verify-payment
Content-Type: application/json

{
  "razorpay_order_id": "order_xyz123",
  "razorpay_payment_id": "pay_xyz123",
  "razorpay_signature": "signature_hash"
}
```

### 5. Get Payment Details
```
GET /api/payment/:paymentId
```

### 6. Get Order Details
```
GET /api/order/:orderId
```

### 7. Refund Payment
```
POST /api/refund
Content-Type: application/json

{
  "paymentId": "pay_xyz123",
  "amount": 50  // Optional: partial refund amount
}
```

## Test Payment Cards (Razorpay Sandbox)

### Successful Payments
- **Card Number**: 4111111111111111
- **Expiry**: Any future date (MM/YY)
- **CVV**: Any 3 digits

### Failed Payments
- **Card Number**: 4222222222222220

## Frontend Integration

Update your `pay.html` or `index.html` with:

```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>

<script>
async function initiatePayment() {
  // Step 1: Create order from backend
  const response = await fetch('http://localhost:5000/api/create-order', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ amount: 100 })
  });
  
  const data = await response.json();
  const orderId = data.order.id;
  
  // Step 2: Get Key ID
  const keyResponse = await fetch('http://localhost:5000/api/get-key');
  const keyData = await keyResponse.json();
  
  // Step 3: Initialize Razorpay
  const options = {
    key: keyData.keyId,
    amount: data.order.amount,
    currency: data.order.currency,
    order_id: orderId,
    handler: function(response) {
      // Step 4: Verify payment on backend
      verifyPayment(response);
    }
  };
  
  const rzp = new Razorpay(options);
  rzp.open();
}

async function verifyPayment(response) {
  const verifyResponse = await fetch('http://localhost:5000/api/verify-payment', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      razorpay_order_id: response.razorpay_order_id,
      razorpay_payment_id: response.razorpay_payment_id,
      razorpay_signature: response.razorpay_signature
    })
  });
  
  const result = await verifyResponse.json();
  if (result.success) {
    alert('Payment Successful! ID: ' + result.paymentId);
  } else {
    alert('Payment Failed: ' + result.message);
  }
}
</script>
```

## Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `RAZORPAY_KEY_ID` | `rzp_test_...` | Public key for API calls |
| `RAZORPAY_KEY_SECRET` | `cjIj...` | Secret key for signature verification |
| `PORT` | `5000` | Server port |
| `NODE_ENV` | `development` | Environment type |

## Getting Real Credentials

1. Visit: https://dashboard.razorpay.com
2. Sign up or log in
3. Go to **Settings → API Keys**
4. Copy **Test Mode** keys:
   - **Key ID**
   - **Secret Key**
5. Update `.env` file with your credentials

## Testing Checklist

- [x] Create `.env` with test credentials
- [x] Create `app.js` backend
- [x] Test order creation endpoint
- [x] Test payment verification
- [x] Test with sample cards
- [ ] Integrate frontend with your UI
- [ ] Test end-to-end payment flow

## Troubleshooting

### Issue: "Cannot find module 'razorpay'"
**Solution**: Install dependencies
```bash
npm install
```

### Issue: "Invalid API Key"
**Solution**: Check `.env` file has correct credentials

### Issue: CORS errors
**Solution**: Already configured in `app.js` with `cors()` middleware

### Issue: Payment verification fails
**Solution**: Ensure signature calculation uses correct Key Secret

## API Documentation
Official Razorpay Docs: https://razorpay.com/docs/

---

**Mode**: TEST (No real payments)  
**Created**: 2026-06-12
# RazorPay_Project
