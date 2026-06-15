# ACE Intent Examples

## Search

### Request
```json
{
  "ace_version": "0.1",
  "intent": "search",
  "session_id": "sess_abc123",
  "query": {
    "text": "zapatillas negras talle 42",
    "language": "es-AR",
    "filters": {
      "max_price": { "amount": 30000, "currency": "ARS" },
      "in_stock_only": true
    },
    "limit": 5
  }
}
```

### Response
```json
{
  "ace_version": "0.1",
  "intent": "search",
  "session_id": "sess_abc123",
  "status": "ok",
  "results": [
    {
      "id": "prod_789",
      "name": "Nike Air Max 90 — Negro",
      "price": { "amount": 25000, "currency": "ARS" },
      "stock": { "available": true, "quantity": 3 },
      "images": ["https://..."],
      "variants": [
        { "id": "var_001", "name": "Talle 42 — Negro", "price": { "amount": 25000, "currency": "ARS" }, "stock": 2 }
      ]
    }
  ],
  "total_results": 1,
  "message": "Encontré 1 producto que coincide con tu búsqueda."
}
```

---

## Check Stock

### Request
```json
{
  "ace_version": "0.1",
  "intent": "check_stock",
  "session_id": "sess_abc123",
  "product_id": "prod_789",
  "variant_id": "var_001"
}
```

### Response
```json
{
  "ace_version": "0.1",
  "intent": "check_stock",
  "session_id": "sess_abc123",
  "status": "ok",
  "stock": {
    "product_id": "prod_789",
    "variant_id": "var_001",
    "available": true,
    "quantity": 2
  },
  "message": "Hay 2 unidades disponibles."
}
```

---

## Buy

### Request
```json
{
  "ace_version": "0.1",
  "intent": "buy",
  "session_id": "sess_abc123",
  "items": [
    {
      "product_id": "prod_789",
      "variant_id": "var_001",
      "quantity": 1,
      "unit_price": { "amount": 25000, "currency": "ARS" }
    }
  ],
  "customer": {
    "email": "juan@email.com",
    "name": "Juan Pérez",
    "phone": "+5491112345678"
  },
  "shipping_address": {
    "street": "Av. Corrientes 1234",
    "city": "Buenos Aires",
    "state": "CABA",
    "postal_code": "C1043",
    "country": "AR"
  },
  "payment_method_id": "mercadopago",
  "extensions": {
    "ace:ar": {
      "installments": 6,
      "invoice_type": "B"
    }
  }
}
```

### Response
```json
{
  "ace_version": "0.1",
  "intent": "buy",
  "session_id": "sess_abc123",
  "status": "order_created",
  "order": {
    "order_id": "ace_ord_xyz789",
    "external_order_id": "tn_12345",
    "created_at": "2026-06-15T10:01:00Z",
    "totals": {
      "subtotal": { "amount": 25000, "currency": "ARS" },
      "shipping": { "amount": 2500, "currency": "ARS" },
      "total":    { "amount": 27500, "currency": "ARS" }
    },
    "payment": {
      "method": "mercadopago",
      "status": "pending",
      "payment_url": "https://www.mercadopago.com.ar/checkout/v1/redirect?pref_id=...",
      "expires_at": "2026-06-15T11:01:00Z"
    }
  },
  "message": "Orden creada. El total es $27.500 ARS. Completá el pago en este link."
}
```

---

## Check Order

### Request
```json
{
  "ace_version": "0.1",
  "intent": "check_order",
  "session_id": "sess_abc123",
  "order_id": "ace_ord_xyz789"
}
```

### Response
```json
{
  "ace_version": "0.1",
  "intent": "check_order",
  "session_id": "sess_abc123",
  "status": "ok",
  "order": {
    "order_id": "ace_ord_xyz789",
    "payment_status": "approved",
    "fulfillment_status": "processing",
    "shipping": {
      "status": "preparing",
      "carrier": "andreani",
      "tracking_number": null,
      "estimated_delivery": "2026-06-18"
    }
  },
  "message": "El pago fue aprobado. La tienda está preparando tu pedido. Llega el 18 de junio vía Andreani."
}
```

---

## Error Response

```json
{
  "ace_version": "0.1",
  "status": "error",
  "session_id": "sess_abc123",
  "error": {
    "code": "PRODUCT_OUT_OF_STOCK",
    "message": "El producto no tiene stock disponible en el talle seleccionado.",
    "suggestion": "Podés buscar el mismo modelo en talle 43, que tiene 1 unidad disponible."
  }
}
```
