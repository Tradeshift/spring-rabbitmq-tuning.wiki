By default, RabbitMQ does not provide a retry strategy that we can control all the life cycle of the message.

For example, until [RabbitMQ 3.8](https://github.com/rabbitmq/rabbitmq-server/pull/1889), we do not have a property in the header to control the number of retries that Rabbit already did.

RabbitMQ default behavior: 
- If you didn't define the **[time-to-live](https://www.rabbitmq.com/ttl.html)** argument, RabbitMQ will try to requeue your message forever.
- If you defined a ttl but didn't define a **[dlx](https://www.rabbitmq.com/dlx.html)**, after ttl, RabbitMQ will remove your message to the queue and you will lose the message.
- If you defined a ttl and a **[dlx](https://www.rabbitmq.com/dlx.html)**, after the ttl, RabbitMQ will send the message to the [**exchange**](https://medium.com/faun/different-types-of-rabbitmq-exchanges-9fefd740505d) defined in the dlx.
 
![Default RabbitMQ Behavior](https://i.ibb.co/CnY7K4q/Screenshot-2019-05-15-at-10-37-44.png)
 
> So, but if we want to have a growing ttl (in case of instability, for example), and control the number of retries, how can we do this?

#### Default Spring AMQP
With [Spring AMQP default](https://docs.spring.io/spring-boot/docs/2.1.4.RELEASE/reference/htmlsingle/#common-application-properties), you can define retry configurations using the properties below, when `simple` is the default container bean.

But this strategy has a problem. By default, Spring AMQP will lock your queue when it tries to deliver the message in the retry process.

To resolve this has a workaround that is: Define the `concurrency`. But this way we are overload the JVM, and is not the best approach, and we still need to define the beans manually in our `@Configuration` bean for each connection and container.

```properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.initial-interval=2000
spring.rabbitmq.listener.simple.retry.max-attempts=5
spring.rabbitmq.listener.simple.retry.multiplier=2
spring.rabbitmq.listener.simple.max-concurrency=5
spring.rabbitmq.listener.simple.concurrency=5
```

#### Tradeshift Spring AMQP Lib

This library creates a strategy using another queue for retries.
With this, we can control the ttl using the `expiration` message property and we can use the `x-death` message property to control the number of retries.

> *But how?*

We are using the **dlx** concept in the **retry queue** to requeue a message in the **main queue**. Doing this, we have access to the `x-death` property and we can define programmatically the message expiration. 


Note: How this lib is an extension of Spring AMQP, if you want to use the default retry strategy, you can still use this lib only for auto configurations of beans.

![Tradeshift RabbitMQ Behavior](https://i.ibb.co/dLZ5dn4/Screenshot-2019-05-15-at-10-40-13.png)