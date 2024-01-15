The LoxBuddy App supports reception of local notifications as well as push messages over the internet. 

Local notifications are broadcasted over MQTT when using the [Lox2MQTT](https://github.com/nufke/LoxBerry-Plugin-Lox2MQTT) plugin and these messages are received by the subscribed LoxBuddy Apps. As access to the MQTT server is often only possible within the local (home) network, these notifications only reach local subscribers. Within the LoxBuddy App you can enable or disable the reception of these local notifications.

In addition, notifications are also delivered as push messages over the internet to subscribed LoxBuddy Apps, by using the [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging) (FCM) technology. The LoxBuddy plugin running on your LoxBerry will relay the local notifications as a push message to the registered Apps. Within the LoxBuddy App, you can enable or disable the reception of these push messages.

As local notifications and push messages are associated to a Miniserver control and/or state change (e.g. door bell notifiation), only the App which registered the associated Miniserver will receive the notification or push message.

*NOTE: The LoxBuddy Messaging Service is in development and may cause lost notification or push messages, since it is not production ready at this stage. Therefore no guarantee can be given on the timely delivery of these messages. Use this service at your own risk.*

## Registration

To enable reception of push messages, a subscription to the LoxBuddy Messaging Service is required. After subscription, you will receive the messaging service URL and your personal token to connect to the LoxBuddy Messaging Service. Please contact the developer of the LoxBuddy App for more information how to register for this service.

The messaging service URL and personal token can be filled in on the LoxBuddy plugin configuration page. In order to register each App to this service, you need to reload/restart the App and enable push messages in the Settings menu. If the App is registered successfully, the LoxBuddy plugin configuration page shows the number of registered Apps at the bottom of the page.

