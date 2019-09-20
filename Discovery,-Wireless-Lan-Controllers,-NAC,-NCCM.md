

| Integration | Description | Support |
| ------------- | ------------- | ------------- |
|[CISCO ISE](https://github.com/bluecatlabs/identity-bridge)| That integration (which we have called Identity Bridge) collects an authentication message from ISE, and depending on the category of the user (for example "senior managers"), we instruct the Palo Alto firewall to allow the ip address of that users end point, (leased by BlueCat DHCP and notified to BAM) to access the internet. Other users are blocked from accessing the internet |Community|
|[Aruba Clearpass](https://github.com/bluecatlabs/gateway-workflows/tree/master/Community/iot_device_registration)| That integration enables build registration of IoT devices, and then coordinates with Aruba Clearpass to alow those devices onto the network, with an appropriate IP Address (from the range reserved for IoT devices), and points those devices at a DNS Service Point that will only resolve them to allowed services for IoT devices |Community|
