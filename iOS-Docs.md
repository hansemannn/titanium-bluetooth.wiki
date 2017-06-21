### API's
* [CentralManager](#centralmanager)
* [PeripheralManager](#peripheralmanager)
* [Central](#central)
* [Characteristic](#characteristic)
* [Descriptor](#descriptor)
* [Peripheral](#peripheral)
* [Service](#service)
* [Constants](#constants)

---
### `CentralManager`

#### Createable
* `createCentralManager(args)`
  * `showPowerAlert` (Boolean)
  * `restoreIdentifier`(String)

#### Methods
* `isScanning()`
* `startScan()`
* `startScanWithServices(services)`
  * services ([String]): Required - Array of Service-UUID
* `stopScan()`
* `connectPeripheral(peripheral, options)`
  * peripheral (Peripheral): Required
  * options (Object): Optional
    * `notifyOnConnection` (Boolean)
    * `notifyOnDisconnection` (Boolean) 
    * `notifyOnNotification` (Boolean) 
* `cancelPeripheralConnection(peripheral)`
  * peripheral (Peripheral): Required
* `retrievePeripheralsWithIdentifiers(identifiers)`
  * identifiers ([String]): Optional
* `retrieveConnectedPeripheralsWithServices(serviceUUIDs)`
  * serviceUUIDs ([String]): Optional

#### Properties
* `state` (`MANAGER_STATE_*`)

#### Events
* `didUpdateState`
* `willRestoreState`
* `didDiscoverPeripheral`
* `didConnectPeripheral`
* `didFailToConnectPeripheral`

---

### `PeripheralManager`

#### Createable
* `createPeripheralManager(args)`
  * `showPowerAlert` (Boolean)
  * `restoreIdentifier`(String)

#### Methods
* `isAdvertising`
* `startAdvertising(args) (Object)
  * localName (String): Optional
  * serviceUUIDs ([String]): String
* `stopAdvertising`
* `setDesiredConnectionLatencyForCentral(latency, central)`
  * latency (Number): Required
  * central (Central): Required
* `addService(service)`
  * service (Service): Required
* `removeService(service)`
  * service (Service): Required
* `removeAllServices`
* `updateValueForCharacteristicOnSubscribedCentrals(value, characteristic, subscribedCentrals)`
  * value (Ti.Blob): Required
  * characteristic (Characteristic): Required
  * subscribedCentrals ([String]): Required - Array of Central-UUID's

#### Properties
* `state` (`MANAGER_STATE_*`)

#### Events
* `didUpdateState`
* `willRestoreState`
* `didStartAdvertising`
* `didAddService`
* `didSubscribeToCharacteristic`
* `didUnsubscribeFromCharacteristic`
* `didReceiveReadRequest`
* `didReceiveWriteRequests`
* `readyToUpdateSubscribers`

---

### `Central`

#### Properties
* `maximumUpdateValueLength` (Number)
* `identifier` (String)

---

### `Characteristic`

#### Createable
* `createCharacteristic(args)`
  * `uuid` (String)
  * `properties`(`CHARACTERISTIC_PROPERTY_*`)
  * `value`(Ti.Blob)
  * `permissions`(`ATTRIBUTE_PERMISSIONS_*`)

#### Properties
* `service` (Service)
* `properties` (`CHARACTERISTIC_PROPERTY_*`)
* `isNotifying` (Boolean)
* `descriptors` ([Descriptor])
* `value` (Ti.Blob)
* `uuid` (String)

---

### `Descriptor`

#### Properties
* `characteristic` (Characteristic)
* `value` (Mixed)

### `Peripheral`

#### Methods
* `readRSSI()`
* `discoverServices(uuids)`
  * uuids ([String])
* `discoverIncludedServicesForService(includedServices, service`)
  * includedServices ([Service])
  * service (Service)
* `discoverCharacteristicsForService(args)`
  * characteristics ([Characteristic])
  * service (Service)
* `readValueForCharacteristic(characteristic)`
  * characteristic (Characteristic)
* `maximumWriteValueLengthForType(type)`
  * type (`CHARACTERISTIC_WRITE_*`)
* `writeValueForCharacteristicWithType(value, characteristic, type)`
  * value (Ti.Blob)
  * characteristic (Characteristic)
  * type (`CHARACTERISTIC_WRITE_*`)
* `setNotifyValueForCharacteristic(enabled, characteristic)`
  * enabled (Boolean)
  * characteristic (Characteristic)
* `discoverDescriptorsForCharacteristic`
  * characteristic (Characteristic)
* `readValueForDescriptor(descriptor)`
  * descriptor (Descriptor)
* `writeValueForDescriptor(value, descriptor)`
  * value (Ti.Blob)
  * descriptor (Descriptor)

#### Properties
* `name`
* `rssi`
* `state`
* `services`

#### Events
* `didDiscoverServices`
* `didDiscoverCharacteristicsForService`
* `didUpdateValueForCharacteristic`
* `didWriteValueForCharacteristic `

---

### `Service`

#### Properties
* `isPrimary` (Boolean)
* `peripheral` (Peripheral)
* `includedServices` ([String])
* `characteristics` ([Characteristic])
* `uuid` (String)

---

## Constants
* `MANAGER_STATE_UNKNOWN` _(int)_
* `MANAGER_STATE_UNSUPPORTED` _(int)_
* `MANAGER_STATE_UNAUTHORIZED` _(int)_
* `MANAGER_STATE_POWERED_OFF` _(int)_
* `MANAGER_STATE_POWERED_ON` _(int)_
* `MANAGER_STATE_RESETTING` _(int)_
* `PERIPHERAL_STATE_DISCONNECTED` _(int)_
* `PERIPHERAL_STATE_CONNECTING` _(int)_
* `PERIPHERAL_STATE_CONNECTED` _(int)_
* `PERIPHERAL_STATE_DISCONNECTING` _(int)_
* `PERIPHERAL_MANAGER_CONNECTION_LATENCY_LOW` _(int)_
* `PERIPHERAL_MANAGER_CONNECTION_LATENCY_MEDIUM` _(int)_
* `PERIPHERAL_MANAGER_CONNECTION_LATENCY_HIGH` _(int)_
* `ATT_ERROR_SUCCESS` _(int)_
* `ATT_ERROR_INVALID_HANDLE` _(int)_
* `ATT_ERROR_READ_NOT_PERMITTED` _(int)_
* `ATT_ERROR_NOT_PERMITTED` _(int)_
* `ATT_ERROR_INVALID_PDU` _(int)_
* `ATT_ERROR_INSUFFICIENT_AUTHENTICATION` _(int)_
* `ATT_ERROR_NOT_SUPPORTED` _(int)_
* `ATT_ERROR_INVALID_OFFSET` _(int)_
* `ATT_ERROR_INSUFFICIENT_AUTHORIZATION` _(int)_
* `ATT_ERROR_PREPARE_QUEUE_FULL` _(int)_
* `ATT_ERROR_ATTRIBUTE_NOT_FOUND` _(int)_
* `ATT_ERROR_ATTRIBUTE_NOT_LONG` _(int)_
* `ATT_ERROR_INSUFFICIENT_ENCRYPTION_KEY_SITE` _(int)_
* `ATT_ERROR_INVALID_ATTRIBUTE_VALUE_LENGTH` _(int)_
* `ATT_ERROR_UNLIKELY_ERROR` _(int)_
* `ATT_ERROR_INSUFFICIENT_ENCRYPTION` _(int)_
* `ATT_ERROR_UNSUPPORTED_GROUP_TYPE` _(int)_
* `ATT_ERROR_INSUFFICIENT_RESOURCES` _(int)_
* `CHARACTERISTIC_PROPERTY_BROADCAST` _(int)_
* `CHARACTERISTIC_PROPERTY_READ` _(int)_
* `CHARACTERISTIC_PROPERTY_WRITE_WITH_RESPONSE` _(int)_
* `CHARACTERISTIC_PROPERTY_WRITE_WITH_NO_RESPONSE` _(int)_
* `CHARACTERISTIC_PROPERTY_WRITE` _(int)_
* `CHARACTERISTIC_PROPERTY_NOTIFY` _(int)_
* `CHARACTERISTIC_PROPERTY_INDICATE` _(int)_
* `CHARACTERISTIC_PROPERTY_AUTHENTICATED_SIGNED_WRITES` _(int)_
* `CHARACTERISTIC_PROPERTY_EXTENDED_PROPERTIES` _(int)_
* `CHARACTERISTIC_PROPERTY_NOTIFY_ENCRYPTION_REQUIRED` _(int)_
* `CHARACTERISTIC_PROPERTY_INDICATE_ENCRYPTION_REQUIRED` _(int)_
* `CHARACTERISTIC_WRITE_WITH_RESPONSE` _(int)_
* `CHARACTERISTIC_WRITE_WITHOUT_RESPONSE` _(int)_
* `ATTRIBUTE_PERMISSIONS_READABLE` _(int)_
* `ATTRIBUTE_PERMISSIONS_WRITEABLE` _(int)_
* `ATTRIBUTE_PERMISSIONS_READ_ENCRYPTION_REQUIRED` _(int)_
* `ATTRIBUTE_PERMISSIONS_WRITE_ENCRYPTION_REQUIRED` _(int)_
