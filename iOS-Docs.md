### Supported API's
* [CentralManager](#centralmanager)
* [PeripheralManager](#peripheralmanager)
* [Central](#central)
* [Characteristic](#characteristic)
* [Descriptor](#descriptor)
* [Service](#service)

-
### `CentralManager`

#### Methods
* `isScanning()`
* `startScan()`
* `startScanWithServices([String])`
  * [String]: Required - Array of UUID-Strings
* `stopScan()`
* `connectPeripheral(Peripheral, Object)`
  * Peripheral: Required
  * Object: Optional - `notifyOnConnection`, `notifyOnDisconnection`, `notifyOnNotification` 
* `cancelPeripheralConnection(Peripheral)`
  * Peripheral: Required

#### Properties
* `state` (`MANAGER_STATE_*`)

#### Events
* `didUpdateState`
* `willRestoreState`
* `didDiscoverPeripheral`
* `didConnectPeripheral`
* `didFailToConnectPeripheral`

-

### `PeripheralManager`

#### Methods
(To be documented)

#### Properties
(To be documented)

#### Events
(To be documented)

-

### `Central`

#### Methods
(To be documented)

#### Properties
(To be documented)

#### Events
(To be documented)

-

### `Characteristic`

#### Methods
(To be documented)

#### Properties
(To be documented)

#### Events
(To be documented)

-

### `Descriptor`

#### Methods
(To be documented)

#### Properties
(To be documented)

#### Events
(To be documented)

-

### `Service`

#### Methods
(To be documented)

#### Properties
(To be documented)

#### Events
(To be documented)

--

## Constants
* `MANAGER_STATE_UNKNOWN` _(int)_
* `MANAGER_STATE_UNSUPPORTED` _(int)_
* `MANAGER_STATE_UNAUTHORIZED` _(int)_
* `MANAGER_STATE_POWERED_OFF` _(int)_
* `MANAGER_STATE_POWERED_ON` _(int)_
* `MANAGER_STATE_RESETTING` _(int)_