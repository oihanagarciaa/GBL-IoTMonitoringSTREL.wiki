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