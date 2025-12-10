Reto **Ivonne Chinchin 

Verificar la instalación de git y node o instalar.

entonces ejecute desde la consola:

1. git clone 

2. npm install  

3. npx playwright test

To open last HTML report run:

  npx playwright show-report
  
 
 --las pruebas en json se encuentran en la carpeta reporte de pruebas.
  
 REPORTE DE PRUEBAS  
----------------------------------------------------

D:\reto\playwright-api-petstore-main>npx playwright test

Running 4 tests using 2 workers

     1 [API] › src\tests\api\store\store-inventory.spec.ts:8:7 › store /store/inventory › GET: Should return success
     2 …src\tests\api\store\store-order-orderId.spec.ts:27:7 › store /store/order/{orderId} › GET: Should return success
Sending GET request to https://petstore.swagger.io/v2/store/inventory
Sending POST request to https://petstore.swagger.io/v2/store/order
Sending GET request to https://petstore.swagger.io/v2/store/inventory
Payload: {
  "id": 12345,
  "petId": 123456,
  "quantity": 1,
  "shipDate": "2025-12-10T20:34:34.658Z",
  "status": "approved",
  "complete": true
}
Sending POST request to https://petstore.swagger.io/v2/store/order
Payload: {
  "id": 12345,
  "petId": 123456,
  "quantity": 1,
  "shipDate": "2025-12-10T20:34:34.658Z",
  "status": "approved",
  "complete": true
}
Response from https://petstore.swagger.io/v2/store/order: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:34.658+0000',
  status: 'approved',
  complete: true
}
Response from https://petstore.swagger.io/v2/store/order: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:34.658+0000',
  status: 'approved',
  complete: true
}
Response from https://petstore.swagger.io/v2/store/inventory: {
  '5000': 1,
  totvs: 4,
  sold: 62,
  new: 1,
  'NOT available': 1,
  'sold ': 1,
  d: 1,
  unavailable: 4,
  pass: 1,
  pending: 70,
  available: 795,
  weisskeiner1: 1,
  delivered: 1,
  availabl: 1,
  soldout: 1,
  '>󿑱': 1,
  undefined: 1,
  approved: 2,
  deleted: 1,
  invalid_status: 5,
  'available, sold': 1,
  sold1: 1,
  Available: 1,
  status: 1
}
Response from https://petstore.swagger.io/v2/store/inventory: {
  '5000': 1,
  totvs: 4,
  sold: 62,
  new: 1,
  'NOT available': 1,
  'sold ': 1,
  d: 1,
  unavailable: 4,
  pass: 1,
  pending: 70,
  available: 795,
  weisskeiner1: 1,
  delivered: 1,
  availabl: 1,
  ok 1 … › src\tests\api\store\store-inventory.spec.ts:8:7 › store /store/inventory › GET: Should return success (929ms)  '>󿑱': 1,
  undefined: 1,
  approved: 2,
  deleted: 1,
  invalid_status: 5,
  'available, sold': 1,
  sold1: 1,
  Available: 1,
  status: 1
}
Sending GET request to https://petstore.swagger.io/v2/store/order/12345
Sending GET request to https://petstore.swagger.io/v2/store/order/12345
Response from https://petstore.swagger.io/v2/store/order/12345: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:34.658+0000',
  status: 'approved',
  complete: true
}
Response from https://petstore.swagger.io/v2/store/order/12345: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:34.658+0000',
  status: 'approved',
  complete: true
}
     3 …\tests\api\store\store-order-orderId.spec.ts:33:7 › store /store/order/{orderId} › DELETE: Should return success
     4 [API] › src\tests\api\store\store-order.spec.ts:8:7 › store /store/order › POST: Should return success
Sending POST request to https://petstore.swagger.io/v2/store/order
Payload: {
  "id": 12345,
  "petId": 123456,
  "quantity": 1,
  "shipDate": "2025-12-10T20:34:35.608Z",
  "status": "approved",
  "complete": true
}
Sending POST request to https://petstore.swagger.io/v2/store/order
Payload: {
  "id": 12345,
  "petId": 123456,
  "quantity": 1,
  "shipDate": "2025-12-10T20:34:35.608Z",
  "status": "approved",
  "complete": true
}
Sending POST request to https://petstore.swagger.io/v2/store/order
Payload: {
  "id": 54321,
  "petId": 123456,
  "quantity": 2,
  "shipDate": "2025-12-10T20:34:35.642Z",
  "status": "placed",
  "complete": true
}
Sending POST request to https://petstore.swagger.io/v2/store/order
Payload: {
  "id": 54321,
  "petId": 123456,
  "quantity": 2,
  "shipDate": "2025-12-10T20:34:35.642Z",
  "status": "placed",
  "complete": true
}
Response from https://petstore.swagger.io/v2/store/order: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:35.608+0000',
  ok 4 [API] › src\tests\api\store\store-order.spec.ts:8:7 › store /store/order › POST: Should return success (184ms)
  complete: true
  ok 3 …pi\store\store-order-orderId.spec.ts:33:7 › store /store/order/{orderId} › DELETE: Should return success (279ms)Response from https://petstore.swagger.io/v2/store/order: {
  id: 12345,
  petId: 123456,
  quantity: 1,
  shipDate: '2025-12-10T20:34:35.608+0000',
  status: 'approved',
  complete: true
}
Sending DELETE request to https://petstore.swagger.io/v2/store/order/12345
Sending DELETE request to https://petstore.swagger.io/v2/store/order/12345
Response from https://petstore.swagger.io/v2/store/order: {
  id: 54321,
  petId: 123456,
  quantity: 2,
  shipDate: '2025-12-10T20:34:35.642+0000',
  status: 'placed',
  complete: true
}
Response from https://petstore.swagger.io/v2/store/order: {
  id: 54321,
  petId: 123456,
  quantity: 2,
  shipDate: '2025-12-10T20:34:35.642+0000',
  status: 'placed',
  complete: true
}
Response from https://petstore.swagger.io/v2/store/order/12345: { code: 200, type: 'unknown', message: '12345' }
Response from https://petstore.swagger.io/v2/store/order/12345: { code: 200, type: 'unknown', message: '12345' }

  4 passed (5.3s)

To open last HTML report run:

  npx playwright show-report


D:\reto\playwright-api-petstore-main>npx playwright show-report

  Serving HTML report at http://localhost:9323. Press Ctrl+C to quit.