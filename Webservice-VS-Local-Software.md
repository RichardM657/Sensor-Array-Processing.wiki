To answer the research questions on how to create an adaptable system that can handle any number of sensors and run multiple independent tests simultaneously, we must consider two different approaches: web services and local software.

## 1. Data Volume and Processing Needs:

### Local Software: 
Best suited for smaller data volumes since local processing units, such as the Raspberry Pi, are limited in computing power.
### Webservice: 
Best suited for large data volumes since webservices offer more computing power through scalable cloud services.

## 2. Network Reliability and Latency:

### Local Software: 
Would be best for environments with unreliable internet connection.
### Webservice: 
Requires a stable and reliable internet connection.


## 3. Accessibility and Remote Monitoring:

### Local Software: 
Only allows to access the information of the system on site.
### Webservice: 
Allows to acces the data remotely and real time acces from any location.

## 4. Scalability:

### Local Software: 
Not the best choice when it comes to scaling since it might require additional hardware in order to be able to scale the system.
### Webservice: 
Can easily scale up resources whenever needed.

## 5. Parallel processing:

### Local Software: 
Allows parallel processing but is limited to the processing power which might cause problems when running multiple expensive operations.
### Webservice: 
Designed for parallel processing and can easily handle multiple tasks at once but it is dependend on the network.

## 6. Security and Compliance:

### Local Software: 
Offers more security because it runs only local which doesn´t provide a lot of vulnerability.
### Webservice: 
Can cause some security problems but modern web and cloud services offer strong security measurements.

## 7. Update and Maintenance Requirements:

### Local Software: 
If there are no frequent updates it might be easier to maintain with local software.
### Webservice: 
Allows centralized updates also useful if used in multiple locations.

## Conclusion:

The volume of the data which will be processed is not defined yet but it is likely that we have to deal with large volumes of data because we are planning to run test over several weeks and therefore there will be lots of sensor data for only one test. 
