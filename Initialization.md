# Setting up the middleware 
In the beginning, the middleware setups just one service, the runner service. 

These are the necessary properties that each service needs to start.

## Runner service
1. Subscriber
2. ServiceBuilders map (Map<String, ServiceBuilder>)

## Sensor service
1. Subscriber
2. Sensor message class (Class<? extends CommonSensorsMessage<?>>) this class has to override these methods: <br> int getId();<br>double getTime();<br>T getValue();

## Moonlight service
1. Formula
2. Spatial Model
3. Atomic Propositions
4. Distance functions
5. Buffer size

## Thingsboard service
1. Broker
2. Topic
3. Device Access tokens (Map<String, String>) the key must be the ID to identify the sensor and the value is the access token of the device on thingboard