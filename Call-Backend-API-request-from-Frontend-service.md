First let's play around with basic backend request.

## 🔙 Backend
Written in TypeScript using the NestJS framework:
````typescript
import { Controller, Post, Body } from '@nestjs/common';

@Controller('calculator')
export class CalculatorController {
  @Post('add')
  add(@Body() body: { num1: number, num2: number }) {
    return { result: body.num1 + body.num2 };
  }
}
````
This backend has a single endpoint, `/calculator/add`, which accepts `POST` requests and expects a `JSON` payload with two numbers, num1 and num2. It then adds these two numbers together and returns the result as a `JSON` object.

You can test this backend by running the nestjs application and sending a `POST` request to `http://localhost:3000/calculator/add` with a `JSON` payload like this:
````json
{
    "num1": 3,
    "num2": 4
}
````
The response would be:

````json
{
    "result": 7
}
````
### ❔ How do I send a `POST` request to backend from the frontend service?
There are several ways to send a `POST` request to a backend, depending on your use case and the tools you have available.
  1) From bash using curl cmd (this one is from the command line):
````bash
curl -X POST -H "Content-Type: application/json" -d '{"num1":3,"num2":4}' http://localhost:3000/calculator/add`
````
  2) javascript (this one could be from the frontend service): 
 ````javascript
 fetch('http://localhost:3000/calculator/add', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ num1: 3, num2: 4 }),
})
  .then((res) => res.json())
  .then((data) => console.log(data));
  ````