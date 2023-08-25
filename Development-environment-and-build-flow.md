This page describes the development environment and build flow. It is recommended to use a Linux or Windows PC and install the following packages: `nodejs`, `Ionic`, `Angular` and `http-server`:
 
```
npm i -g @ionic/cli
npm i -g @angular/cli
npm i -g http-server
```

Clone this repository:
```
git clone https://github.com/nufke/LoxBerry-Plugin-LoxBuddy.git
```

## Build and test

You can build and test the LoxBuddy application as follows:
```
cd LoxBerry-Plugin-LoxBuddy/bin/
npm i
ionic build --prod
http-server -p 8080 www
```

The LoxBuddy App is now accessible for testing via a web-browser at `http://localhost:8080`.

## Configure the App and load a Loxone Miniserver structure over MQTT

First, the MQTT server settings should be configured. Open the menu `Settings` and specify the MQTT server IP address (most probably your LoxBerry IP address), the MQTT server websocket port, username and password. If necessary, check the MQTT widget settings on your LoxBerry. In addition, you need to subscribe to a topic (e.g. `loxone`) to receive the Loxone Miniserver structure and control state changes.

After the MQTT configuration, the App will listen to the subscribed MQTT topic. To receive control updates, room and category information, a Loxone Miniserver JSON structure (e.g. `LoxAPP3.json`) should be sent as string to MQTT topic `loxone/structure`:

```
loxone/structure '{ "msInfo": { ... }, "controls": { ... }, "cats": { ... }, "rooms": { ... } }'
```

After sending the structure, you should see all the specified control elements in the App, listed under favorites, rooms and categories. 

**TIP 1**: The LoxBerry plugin [Lox2MQTT](https://github.com/nufke/LoxBerry-Plugin-Lox2MQTT) is available to send the Loxone Miniserver structure over MQTT. In this case, you do not have to create your own JSON structure.

**TIP 2**: If you like to (re)use the Loxone App icons, it is essential to grab them from your local Loxone Miniserver. The Loxone App icons are located in `<miniserver IP>/web/images.zip` (version 13.0 and below) or `<miniserver IP>/sys/IconLibrary.zip` (from version 13.1 onwards). Copy them to the directory `LoxBerry-Plugin-Lox2MQTT/bin/src/assets/icons/svg`.

