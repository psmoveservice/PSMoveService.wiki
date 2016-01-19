## Overview

PSMoveService is an application that runs on the computer connected to the PSMove and the camera (e.g., PSEye). This application handles management of the devices, and it serves data from the devices via UDP to any registered clients. It also accepts commands from registered clients via TCP (e.g., pair controller, change controller LED colour, rumble).

## PSMoveService

The only thing in the EntryPoint's main is the instantiation of a `PSMoveService app` object and a call to `app.exec()`. `app.exec()` handles the command-line arguments and then instantiates and "launches" a `PSMoveServiceImpl` object.

`PSMoveServiceImpl` has relevant member variables (initialized in this order):

    * `DeviceManager` `m_device_manager()`
    * `ServerRequestHandler` `m_request_handler(&m_device_manager)`
    * `ServerNetworkManager` `m_network_manager(&m_io_service, PSMOVE_SERVER_PORT, &m_request_handler)`

The service is launched through `PSMoveServiceImpl`'s '()' operator. One of the first things that happens is `startup()`:

    * `m_network_manager.startup()`
    * `m_device_manager.startup()`
    * `m_request_handler.startup()`

During application `update()` in application loop:

    * `m_request_handler.update()`
    * `m_device_manager.update()`
    * `m_network_manager.update()`

During application `shutdown()`, `.shutdown()` on each manager/handler is called in reverse order to startup.

Let's look at the initialization of member variables.

### DeviceManager

Relevant DeviceManager member variables, instantiated by constructor:

    * `ControllerManager m_controller_manager`
    * `TrackerManager m_tracker_manager`
    * `HMDManager m_hmd_manager`

`DeviceManager::startup()` calls each specific manager's `.startup()`. This should initialize any hardware communication services required.

`DeviceManager::update()` calls each specific manager's `.poll()`, `.updateStateAndPredict()`, and `.publish()` in a specific order. These methods are described in more detail in the next section.

`DeviceManager::shutdown()` calls each specific manager's `.shutdown()`. This will `close()` any devices that may be open.

### DeviceTypeManager

`DeviceTypeManager::poll()`

Calls `poll_devices()` and `update_connected_devices()` if sufficient time has elapsed (`poll_interval` and `reconnect_interval`). `update_connected_devices()` adds/removes devices to the `m_devices` list; this is device-type-specific. `poll_devices()` simply iterates through each device in `m_devices` and calls its `poll()`. Each m_device is a pointer to a ServerDeviceView.

`DeviceTypeManager::updateStateAndPredict()` will derive a state from the data and update a model that allows prediction. This is purely virtual and must be implemented by each type's Manager. See below.

`DeviceTypeManager::publish()` simply iterates through each device in `m_devices` and calls its `publish()`.

#### TrackerManager

**TODO:** `TrackerManager::update_connected_devices()` to update the list of trackers in m_devices, adding and removing as necessary.

**TODO:** `TrackerManager::updateStateAndPredict()` to update the state model from the data.

### ServerDeviceView

`DeviceTypeManager::poll_devices()` iterates through each device in `m_devices` and calls its `poll()`. Each device in `m_devices` is a pointer to a `Server<Type>View : public ServerDeviceView`, but they are upcast to a ServerDeviceView when being called in `DeviceTypeManager::poll_devices()`, so we need to look at `ServerDeviceView::poll()` next.

`ServerDeviceView::poll()` gets the (upcast) `*IDeviceInterface` with `getDevice()` then calls its `->poll()` method. If polling was successful, then we mark the device as having an unpublished state.

`IDeviceInterface::poll()` is virtual and must be implemented by each specific <DeviceType>Interface. 
**TODO:** Define `ITrackerInterface` in DeviceInterface.h and implement in PSMoveTracker.cpp, including `poll()`.

`ServerDeviceView::publish()` is a wrapper around `ServerDeviceView::publish_device_data_frame()`. This is device specific and is implemented by the child class. It will tell the instance of the `ServerRequestHandler` to `publish_<type>_data_frame` with a type-specific callback that is called for each listening connection.

**TODO:** implement `ServerTrackerView::publish_device_data_frame()`.

**TODO:** Implement the callback `generate_tracker_data_frame_for_stream`. This fills out the data frame passed in by reference.

### ServerRequestHandler

**TODO:** Create Tracker-specific `publish_tracker_data_frame()` and callback type. This will call `ServerNetworkManager::get_instance()->send_tracker_data_frame(connection_id, data_frame);`

### ServerNetworkManager

**TODO:** Implement `ServerNetworkManager::send_controller_data_frame`. Adds the frame to the write queue and starts the UDP write. Does this have to be device-type-specific? What about just overloading using the data_frame argument type?

### Other

**TODO:** Create tracker-specific entries in PSMoveProtocol.