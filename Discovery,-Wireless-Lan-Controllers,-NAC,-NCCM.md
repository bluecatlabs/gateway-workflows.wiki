

| Integration | Description | Support |
| ------------- | ------------- | ------------- |
|[CISCO ISE](https://github.com/bluecatlabs/identity-bridge)|This integration collects an authentication message from Cisco ISE, and depending on the category of the user (for example "senior managers"), we instruct the Palo Alto firewall to allow the IP address of that users endpoint, (leased by BlueCat DHCP and notified to BAM) to access the internet. Other users are blocked from accessing the internet |Community|
|[Aruba Clearpass](https://github.com/bluecatlabs/gateway-workflows/tree/master/Community/iot_device_registration)| This integration enables build registration of IoT devices, and then coordinates with Aruba Clearpass to allow those devices onto the network, with an appropriate IP address (from the range reserved for IoT devices), and points those devices at a DNS service point that will only resolve them to allowed services for IoT devices|Community|
