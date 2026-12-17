# cicd2-FastAPI

1. What is the difference between a producer, a queue and a consumer?
The producer (app/main.py) accepts an order through FastAPI and publishes it to RabbitMQ. The queue (orders_queue) holds the order until a consumer (app/worker.py) receives it. The consumer processes the order and sends an acknowledgement (ACK) when it finishes successfully.

2. Why did the Ready count increase while the worker was stopped?
FastAPI could still publish orders while the worker was stopped. With no consumer available, each new order stayed in the queue and increased the Ready count by one.

3. What changes in RabbitMQ Management while the worker processes an order?
When RabbitMQ delivers an order, Ready decreases by one and Unacknowledged increases by one. The order stays unacknowledged during the 12-second delay. Once the worker sends an ACK, RabbitMQ removes the order from the queue.

4. What does HTTP 202 Accepted tell the client?
In this API, a 202 response means the order has been queued for processing. It does not guarantee that a worker has received the order or that processing will succeed.

5. Why is await useful when FastAPI communicates with RabbitMQ?
While FastAPI waits for RabbitMQ to open a connection or confirm a publication, await lets the event loop work on other requests. This keeps the API responsive during network delays.

6. Does prefetch_count=2 let one worker process two orders at once?
No. With prefetch_count=2, Unacknowledged can reach 2 because RabbitMQ can deliver a second order before the first is acknowledged. The worker still finishes one iteration of its async for loop before starting the next order.

7. What do the counters show with two workers using prefetch_count=1?
With both workers subscribed, Consumers shows 2. Unacknowledged can reach 2 when both workers are busy, since each worker can hold one unacknowledged order. Once both finish and the queue is empty, Unacknowledged returns to 0 while Consumers stays at 2.

8. Why can an order be delivered twice if a worker stops before sending an ACK?
If Worker A loses its connection while an order is still unacknowledged, RabbitMQ requeues it and Worker B can receive it. Worker A may already have completed the work before the connection closed. Without the ACK, RabbitMQ has no way to know that the work was done.

9. What does the event loop do while an async function waits for a network operation?
The event loop pauses the waiting task and runs other tasks that are ready. When the network operation finishes, the event loop can resume the paused task where it left off.