Implement TLS on the broker. Why let everyone see the data if TLS is easy and free (as in beer)?
Payload Encryption - Since the Raspberry Pi should be able to easily handle it, we should implement it.

## Remote Device Access

In order to prevent outsiders from publishing messages to the broker that may be received by devices owned by someone else, channels that the devices subscribe to will have publishing restrictions. The restrictions will only allow the server to publish.

User --(message)-> Server --(publish)-> Broker --(notifies)-> Device
