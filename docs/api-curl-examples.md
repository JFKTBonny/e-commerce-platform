# API curl examples

All calls go through the API gateway (`http://localhost:3000`), or through the
frontend's nginx proxy (`http://localhost/api/...`).

## Register

```bash
curl -s -X POST http://localhost:3000/api/users/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123","firstName":"Jane","lastName":"Doe"}' \
  | python3 -m json.tool
```

## Login and grab token

```bash
TOKEN=$(curl -s -X POST http://localhost:3000/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
echo "TOKEN: $TOKEN"
```

## Create products (admin role required)

```bash
curl -s -X POST http://localhost:3000/api/products \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Laptop","price":999.99,"sku":"LAP-001","stock":10,"category_id":1}' \
  | python3 -m json.tool
```

## Create an order (multi-item)

```bash
curl -s -X POST http://localhost:3000/api/orders \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"notes":"leave at door","items":[{"product_id":1,"quantity":2,"unit_price":999.99}]}' \
  | python3 -m json.tool
```

## Public endpoints

```bash
curl -s http://localhost:3000/api/categories | python3 -m json.tool
curl -s http://localhost:3000/health
```
