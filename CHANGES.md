# HAP-Java 2.0.10
* Expose asynchronous HomeKit startup failures through `HomekitRoot.startAsync()` and clean up failed starts
  * Synchronous startup exceptions are also reported through the returned future; duplicate starts fail without stopping an existing startup or listener
  * Failed startup stops the HTTP listener even when only mDNS registration failed, including when using the existing `start()` method; already-paired controllers can no longer use that listener
  * Recovery is not automatic: integrations must create a new server and root for another attempt because the default HTTP handler cannot be restarted
* Add constructors with custom min/max to the window covering tilt angle characteristics [#162](https://github.com/hap-java/HAP-Java/issues/162)
* Add optional Mute characteristic to Doorbell service
* Add pluggable `HomekitAdvertiser` SPI plus JmDNS and optional native DNS-SD / Bonjour (`DnssdHomekitAdvertiser`) backends so embeds can share host mDNS or avoid a second multicast stack [#212](https://github.com/hap-java/HAP-Java/issues/212) (see [docs/NATIVE_DNSSD.md](docs/NATIVE_DNSSD.md))
* Extract shared HAP TXT helpers (`HapDnsTxt`) with stable key order; all advertisers publish the same property set
* JNA (`net.java.dev.jna:jna`) is **optional** for `nativeDnssd()`; JmDNS-only consumers do not need it. Applications choose `jmdns(...)` or `nativeDnssd(...)` explicitly (`auto(...)` is deprecated)
* `nativeDnssd(InetAddress)` scopes by interface index only and keeps SRV `host` null (system hostname). An IP literal as host broke pairing (SRV target with no A record)
* Fix leak of mDNS instances and shutdown hooks when stopping `HomekitRoot`
* Updated netty to 4.1.139.Final
* Updated bouncy castle to 1.86

# HAP-Java 2.0.9
* Fix Set Duration and Remaining Duration characteristics to advertise format `uint32` instead of `int` [#202](https://github.com/hap-java/HAP-Java/issues/202)
* Stop logging the SRP shared secret, derived key and M5 message data during pairing at DEBUG level
* Fix splitting of encrypted frames when several frames of different length arrive in one read, or when a read ends after the first length byte

# HAP-Java 2.0.8
* Updated bouncy castle to 1.83
* Updated netty to 4.1.126.Final

# HAP-Java 2.0.7
* Add overloads to characteristics so that the username can be passed through.

# HAP-Java 2.0.6
* Several methods allowing library users to manipulate characteristics themselves
* Allow library users to provider their own implementation of AccessoryInformationService
* Fix ProgrammableSwitchEventEnum that has an incorrect value

# HAP-Java 2.0.5
* Implement List-Pairings method. Compatibility with new Home infrastructure from iOS 16.2?

# HAP-Java 2.0.3
* Avoid unnecessary forced disconnects. Library users should be updating the configuration index anyway.

# HAP-Java 2.0.2
 * Various minor stability issues for after an accessory has been removed.

# HAP-Java 2.0.1
## Fixes
* Log accessory names instead of futures. [#150](https://github.com/hap-java/HAP-Java/issues/150)
* Fix rotation speed data type (BREAKING API CHANGE). According to HAP specification it must be float
* Close JsonWriters [#149](https://github.com/hap-java/HAP-Java/issues/149)
* Fix UUID of HAP Version characteristic
* Add Mute characteristic to Doorbell service

## New  
* New characteristics:
  * Identifier
  * Input Device Type 
  * Input Source Type 
  * Configured Name 
  * Current Visibility State 
  * Target Visibility State 
  * Sleep Discovery Mode 
  * Active Identifier 
  * Closed Captions 
  * Current Media State 
  * Target Media State 
  * Picture Mode
  * Power Mode  
  * Remote Key
  * Volume Control Type
  * Volume Selector
  * AirPlay Enable
  
* New services
  * Input Source
  * Television
  * Television Speaker
  * Smart Speaker

# HAP-Java 2.0.0
* major refactoring to support optional characteristics
* structure and names adapted to HAP spec structure and naming.
* structure is following
    * `accessory` package include basis accessory as the listed in HAP spec, plus interfaces for optional characteristics. clients should extend the accessory classes. e.g. `WindowCoveringAccessory` or `AccessoryWithBrightness`
    * `characteristics` package consists of all characteristics, optional and mandatory. e.g. `TargetHorizontalTiltAngleCharacteristic`. The naming is done in accordance to HAP spec.
    * `services` package consists of services, which grouping characteristics. e.g. `WindowCoveringService` defines mandatory and optional characteristics for a window covering service as it is defined in HAP spec.
    * `server` package consists classes to run HomeKit server and handle communication
* the process is following: client, e.g. openHAB bindings, extends accessory classes, e.g. `WindowCoveringAccessory` and implements all required methods. WindowCoveringAccessory is linked already to WindowCoveringService, that in turn is link to single characteristics. 
* linked service support

## New and improved

* Valid values are supported for enum characteristics instead of min and max values
* Supported valid states for Thermostat, SecuritySystem, HeaterCooler and HumidifierDehumidifier [#108] [#120](https://github.com/hap-java/HAP-Java/pull/120)
* Support for FilterMaintenance. Can be used as a linked service for an Air Purifier  [#124](https://github.com/hap-java/HAP-Java/pull/124)

## Fixes

* Fix for re-advertising service when using alternative jMDNS implementations.

# HAP-Java 1.1.5

## Fixes

* `null` values are now allowed, since Homekit allows them.
* `SecuritySystemAlarmType` and `TargetSecuritySystemState` now match the Homekit documentation [#44](https://github.com/hap-java/HAP-Java/pull/44) [#45](https://github.com/hap-java/HAP-Java/pull/45)
* Null pointer exception no longer thrown if a characteristic is not implemented [#32](https://github.com/hap-java/HAP-Java/issues/32)
* Fixed incorrect support for BatteryLevel in battery-powered accessories. Appropriate characteristic is battery status. [#50](https://github.com/hap-java/HAP-Java/pull/50)
* Clear all connections in SessionManager during HomekitRoot.stop() [#54](https://github.com/hap-java/HAP-Java/issues/54)
* Fix issue in which communications would drop when encrypted frames didn't line up with network frames [#64](https://github.com/hap-java/HAP-Java/pull/64)
* Fix various spec violations and optimize communications to improve performance [#65](https://github.com/hap-java/HAP-Java/pull/65)
* Fix a pairing issue in which HAP-Java could listen on a different interface than that which it advertises [#67](https://github.com/hap-java/HAP-Java/pull/67)
* Allow window covering to be used without optional characteristics. The inclusion of `HoldPositionCharacteristic` did terrible things, and we're still not sure why. Addressed [#56](https://github.com/hap-java/HAP-Java/pull/56)
* Air Purifier didn't support rotation speed characteristics. [#124](https://github.com/hap-java/HAP-Java/pull/124)

## New and improved

* Occupancy sensor support [#59](https://github.com/hap-java/HAP-Java/pull/59)
* Leak sensors and valve support added [#52](https://github.com/hap-java/HAP-Java/pull/52)
* Notifications are batched now, when possible [#66](https://github.com/hap-java/HAP-Java/pull/66)
