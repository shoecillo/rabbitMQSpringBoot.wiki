## RabbitMQ SpringBoot Example

Example of how to create reader and writer SpringBoot applications implementing rabbitMQ.  

Dependencies:


```xml 

<dependencies>
     <dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
     </dependency>
     <dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web-services</artifactId>
     </dependency>
     <dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-amqp</artifactId>
     </dependency>
     <dependency>
	<groupId>com.sh</groupId>
	<artifactId>rabbitBeanMessages</artifactId>
	<version>0.0.1</version>
     </dependency>
</dependencies>

```

We have 3 modules:
* rabbitPublisher - write in rabbit queues
* rabbitReader  - read the rabbit queues
* rabbitBeanMessages - Common Beans shared  between both modules

## rabbitBeanMessages

This module have 2 POJO Beans,for customers and for shops.SpringBoot send and receive this type of objects.  
Look shop bean:

```java

package com.sh.messages;

public class ShopMsg {
	
	private String shopName;
	
	private String city;
	
	private int sales;
	
	
	
	public ShopMsg() {
		super();
		
	}
	public ShopMsg(String shopName, String city, int sales) {
		super();
		this.shopName = shopName;
		this.city = city;
		this.sales = sales;
		
	}
	public String getShopName() {
		return shopName;
	}
	public void setShopName(String shopName) {
		this.shopName = shopName;
	}
	public String getCity() {
		return city;
	}
	public void setCity(String city) {
		this.city = city;
	}
	public int getSales() {
		return sales;
	}
	public void setSales(int sales) {
		this.sales = sales;
	}
}
```
## rabbitPublisher 

This module have the functionality of publish messages on rabbitMQ.  
Also have REST controllers for publish messages with HTTP calls.

Look the configuration.

With this we declare a queue,a topic exchange and a binder of both:

```java

/**
	 * 
	 * @return Queue
	 */
	@Bean(name ="queueCustomer")
	Queue queueCustomer() {
		return new Queue(qCustomer, true);
	}
	
	/**
	 * 
	 * @return TopicExchange
	 */
	@Bean(name="exchangeCustomer")
	TopicExchange exchangeCustomer() {
		return new TopicExchange(topicName);
	}
	
	/**
	 * 
	 * @param queueCustomer
	 * @param exchangeCustomer
	 * @return Binding
	 */
	@Bean(name="bindingCustomer")
	Binding bindingCustomer(Queue queueCustomer, TopicExchange exchangeCustomer) {
		return BindingBuilder.bind(queueCustomer).to(exchangeCustomer).with(qCustomer);
	}

```

***

Thanks to :  
[RabbitMQ](https://www.rabbitmq.com/)  
[SpringBoot](https://projects.spring.io/spring-boot/)
