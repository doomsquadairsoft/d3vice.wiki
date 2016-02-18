config.json is a configuration file in the root of your device folder which uses standard JSON formatting. One config.json file is required per each Device.

This config file is meant to be created when the actual hardware is created. config.json is the law; it is not editable during a game through the webUI.


#### Example config.json

In this example, our device hardware is a raspberry pi with two attached pushbuttons, a soundcard, and a neopixel strip.

This config file defines the services that this device will provide, as well as defining the available hardware and how to access them.

```
{
  "services": {
    "redis": true,
    "app": { "masterPassword": "rosebud" }
  },
  "hardware": [
    "button": {
      "name": "Red Button",
      "pin": 13
    },
    "button": {
      "name": "Green Button",
      "pin": 15
    },
    "soundcard": {
      "name": "PA Speaker",
      "dev": "default"
    },
    "neopixel": {
      "name": "Neopixel LED Strip",
      "pin": 12
    }
  ]
}
```