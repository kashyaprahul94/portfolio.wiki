# SAP Hybris Loyalty IoT Mobile App
> #JavaScript, #Angular JS, #ionic, #Cordova, #Apple Wallet, #Google Wallet, #CloudFoundry, #YaaS

SAP Hybris Loyalty being a Cloud solution was very easy to integrate with edge devices, such as POS devices, Mobile, etc. It offered various public APIs for different business objects. GeoMarketing was one of the eye candy feature the product had. It abstracted all the convoluted processes into simple MicroServices such as Offers, iBeacon, Geofences, to name a few.

The business use case was to demonstrate an end to end story where, a Marketer would setup some iBeacon & Geofence related Master Data, create some offers & attach those iBeacons and/or iBeacons to it. Then on the end user side, there would be a mobile application, which would be polling one of the Microservice to get the offers based on the current geo vicinity, the person in. That would contain current lat & long of the location, iBeacons in range. The API would return all the offers relevant to those inputs.

> So let's say, a person enters a shop, and as soon as she/he enters, they receive a push notification saying that they got a 10% discount coupon as a welcome gift ^_^

To realize this use case, as a `Mobile Developer` i was responsible for - 
* Overall **architecture** of the end to end use case.
* Building a Mobile Application, using **Cordova & ionic Framework** leveraging **Angular JS**.
* **Consume Micro-Services** from cloud.
* Integrating with **iBeacon & GeoFencing** native APIs.
* Integrating with **Apple & Google wallet** to save those offers or user's Loyalty membership card into Mobile Wallet.



