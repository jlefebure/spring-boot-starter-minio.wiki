You can find here all properties that are available into Spring Boot Starter Minio.

```properties
spring.minio.url
```
Set the Minio instance URL. Must be a full URL with scheme. For example, https://play.min.io.

```properties
spring.minio.access-key
```
Set the access key which for authentication on the Minio instance. Equivalent to a login. 

```properties
spring.minio.secret-key
```
Set the secret key which for authentication on the Minio instance. Equivalent to a password. 

```properties
spring.minio.bucket
```

Set the bucket for the application. Default is the application name as defined in `spring.application.name` property.

```properties
spring.minio.secure
```

Set the secure parameter on Minio connection, when the MinioClient will be instanciate. 

```properties
spring.minio.metric-name
```

Set the metric name on Actuator. 

```properties
spring.minio.connect-timeout
```

Set the connect timeout duration. This is a duration, so the value can be configured as "4s", "4000ms", "1m", ...

```properties
spring.minio.read-timeout
```

Set the read timeout duration. This is a duration, so the value can be configured as "4s", "4000ms", "1m", ...

```properties
spring.minio.write-timeout
```

Set the write timeout duration. This is a duration, so the value can be configured as "4s", "4000ms", "1m", ...
