# BurzeDzisNet

Notification on weather hazards such as: lightnings, tornadoes, strong winds, heavy precipitation and low and high air temperatures.

The website [burze.dzis.net](https://burze.dzis.net/?page=home) is created for users who seek for a solution, which can enable them to receive notification on weather hazards such as: lightnings, tornadoes, strong winds, heavy precipitation and low and high air temperatures. The website also offers location storm function.

[Documentation](https://github.com/krzysiekpiasecki/BurzeDzisNet/wiki)
| [Packagist.org](https://packagist.org/packages/krzysiekpiasecki/burzedzisnet)
| [Travis-ci.org](https://travis-ci.org/krzysiekpiasecki/BurzeDzisNet)
| [Scrutinizer-ci.com](https://scrutinizer-ci.com/g/krzysiekpiasecki/BurzeDzisNet)


# Use case

```php


    namespace Component\Remote\BurzeDzisNet
    {

        $burzeDzisNet = new BurzeDzisNet(
            new Endpoint(API_KEY)
        );

        $point = $burzeDzisNet->locate('Wien');
        $storm = $burzeDzisNet->getStorm($point, 100);
        $wheaterAlert = $burzeDzisNet->getWeatherAlert($point);

        $frost = $wheaterAlert->getAlert('frost');
        $heat = $wheaterAlert->getAlert('heat');
        $wind = $wheaterAlert->getAlert('wind');
        $storm = $wheaterAlert->getAlert('storm');
        $tornado = $wheaterAlert->getAlert('tornado');
        $precipitation = $wheaterAlert->getAlert('precipitation');

    }


```
# Remote client

Represents remote calls based on endpoint

[BurzeDzisNetInterface](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/BurzeDzisNetInterface.php)

[EndpointInterface.php](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/EndpointInterface.php)
[Endpoint](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/Endpoint.php)


# Local entities

### Point
Represents the coordinates for the specified locality. According to the list of village on the site.

[PointInterface](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/PointInterface.php)

### Storm
Represents the result of checking if a given point with a specified radius of monitoring registered lightnings. 

[StormInterface](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/StormInterface.php)

### WheaterAlert

Represents the result of checking if a given point, issued weather warnings. __Only the Polish area__. 

[WheaterAlertInterface]
(https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/WeatherAlertInterface.php)

### Alert
Represents the single wheather alert

[AlertInterface](https://github.com/krzysiekpiasecki/BurzeDzisNet/blob/master/src/Component/Remote/BurzeDzisNet/AlertInterface.php)