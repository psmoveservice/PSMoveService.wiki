## Overview

PSMoveService is an application that runs on the computer connected to the PSMove controller and the camera (e.g., PSEye). This application handles management of the devices, and it serves data from the devices via UDP to any registered clients. It also accepts commands from registered clients via TCP (e.g., pair controller, change controller LED colour, rumble).

## PSMoveService

The only thing in the EntryPoint's main is the instantiation of a `PSMoveService app` object and a call to `app.exec()`. `app.exec()` handles the command-line arguments and then instantiates and "launches" a `PSMoveServiceImpl` object. "Launching" happens through `PSMoveServiceImpl`'s '()' operator, which starts with a call to `startup()`, then in the application loop it calls `update()`, and finally `shutdown()`. Let's look at each step from initialization to shutdown.

### Initialize `PSMoveServiceImpl` object.

`PSMoveServiceImpl` has relevant member variables (initialized in this order):

    * `DeviceManager` `m_device_manager()`
    * `ServerRequestHandler` `m_request_handler(&m_device_manager)`
    * `ServerNetworkManager` `m_network_manager(&m_io_service, PSMOVE_SERVER_PORT, &m_request_handler)`

#### `m_device_manager` via `DeviceManager::DeviceManager()`

Relevant DeviceManager member variables, instantiated by constructor:

    * `ControllerManager m_controller_manager`
    * `TrackerManager m_tracker_manager`
    * `HMDManager m_hmd_manager`

Each of these device-type managers is a child of `DeviceTypeManager`. Their constructors allocate an array of `Server<device>ViewPtr`s in `m_devices`. See the descriptions of `ServerControllerView`, `ServerTrackerView`, and `ServerHMDView` below.

#### `m_request_handler` via `ServerRequestHandler::ServerRequestHandler(DeviceManager *m_device_manager)`

`ServerRequestHandler` uses the PImpl idiom. `ServerRequestHandlerImpl::ServerRequestHandlerImpl` retains a reference to the device manager and initializes a `t_connection_state_map m_connection_state_map`. The `m_connection_state_map` maintains a list of connection states, one for each registered client. The connection state `RequestConnectionState` includes which device streams the client is tracking, and the stream info for those streams.  **TODO:** `TrackerStreamInfo` and `HMDStreamInfo`

#### `m_network_manager` via `ServerNetworkManager::ServerNetworkManager(boost::asio::io_service *io_service, unsigned port, ServerRequestHandler *request_handler)`

`ServerNetworkManager` also uses the PImpl idiom and has singleton access. `ServerNetworkManagerImpl::ServerNetworkManagerImpl([...])` maintains a reference to the request_handler, m_io_service, tcp and udp connection information, and a `t_client_connection_map` named `m_connections`. `m_connections` maps ints to an instance of `ClientConnection`, one for each connected client. `ClientConnection` maintains TCP and UDP connection state to a single client, handles async socket callbacks on the connection, and routes requests through the request handler. **TODO:** `ClientConnection` needs tracker and hmd data_frames.

### `PSMoveServiceImpl::startup()`

    * `m_network_manager.startup()`
    * `m_device_manager.startup()`
    * `m_request_handler.startup()`

#### `m_network_manager.startup()`

`ServerNetworkManagerImpl::start_connection_accept()`
`ClientConnection::create` then add the id-connection mapping to `m_connections`. Then use `m_tcp_acceptor` to async get new tcp client with handler `ServerNetworkManagerImpl::handle_tcp_accept`. Call `start_udp_receive_connection_id()` which uses `m_udp_socket` to start an async read with handler `ServerNetworkManagerImpl::handle_udp_read_connection_id`.

`ServerNetworkManagerImpl::handle_tcp_accept(ClientConnectionPtr connection, const boost::system::error_code& error)` should always be called before `handle_udp_read_connection_id` because the client should always make a tcp connection before a udp connection. This tells the tcp `connection->start()` and `start_connection_accept()` again to accept another client.

`ServerNetworkManagerImpl::handle_udp_read_connection_id(...)` binds the remote endpoint to the UDP connection map. Then this sends an async result to the remote endpoint with handler `ServerNetworkManagerImpl::handle_udp_write_connection_result`, which eventually calls `start_udp_receive_connection_id()` to look for the next UDP client.

#### `m_device_manager.startup()`

`DeviceManager::startup()` calls each specific manager's `.startup()`. This should initialize any hardware communication services required. **TODO:** Implement `TrackerManager::startup` and `HMDManager::startup()` if needed.

#### `ServerRequestHandler` `m_request_handler.startup()`

This doesn't appear to do much.

### `PSMoveServiceImpl::update()` in application loop:

    * `m_request_handler.update()`
    * `m_device_manager.update()`
    * `m_network_manager.update()`

#### `m_request_handler.update()`

Update an async requests still waiting to complete. Iterate through `m_connection_state_map`. If the connection state has a pending bluetooth request then update that. **TODO:** As pending bluetooth requests are unique to the controller, we may need to add functionality here for tracker and HMD.

#### `m_device_manager.update()`

`DeviceManager::update()` calls each specific manager's `.poll()`, `.updateStateAndPredict()`, and `.publish()` in a specific order. These methods are described in more detail in the sections below about the `Device<Type>Manager`s.

#### `m_network_manager.update()`

Process incoming/outgoing networking requests.
`ServerNetworkManagerImpl::poll()` calls `start_udp_queued_data_frame_write()` (see below) and `m_io_service.poll()` to handle the callbacks. This continues as long as `has_queued_controller_data_frames_ready_to_start()`. **TODO:** Keep polling as long as there are ANY data frames ready to start, not just controller.

`start_udp_queued_data_frame_write()` iterates through `m_connections`, calling `start_udp_write_queued_controller_data_frame()` on each one. **TODO:** start ALL device data frames.

### `PSMoveServiceImpl::shutdown()`

This is not very interesting. Skip this for now.

### DeviceTypeManagers

During the application loop we call `m_device_manager.update()`. We glossed over this above but we will go into more detail here. This function has the following contents.

```C++
    m_controller_manager.poll(); // Update controller counts and poll button/IMU state
    m_tracker_manager.poll(); // Update tracker count and poll video frames
    m_hmd_manager.poll(); // Update HMD count and poll position/orientation state

    m_tracker_manager.updateStateAndPredict(); // Get controller colors and update tracking blob positions/predictions
    m_controller_manager.updateStateAndPredict(); // Compute pose/prediction of tracking blob+IMU state
    m_hmd_manager.updateStateAndPredict(); // Get the pose + prediction for HMD

    m_controller_manager.publish(); // publish controller state to any listening clients  (common case)
    m_tracker_manager.publish(); // publish tracker state to any listening clients (probably only used by ConfigTool)
    m_hmd_manager.publish(); // publish hmd state to any listening clients (probably only used by ConfigTool)
```

Each m_<type>_manager is an instance of the respective Device<Type>Manager, which is a child of `DeviceTypeManager`.

##### `DeviceTypeManager::poll()`

Each m_<type>_manager.poll() is handled by the parent class method.

This calls `poll_devices()` and `update_connected_devices()` if sufficient time has elapsed (`poll_interval` and `reconnect_interval`). `update_connected_devices()` adds/removes devices to the `m_devices` list; this is device-type-specific. `poll_devices()` simply iterates through each device in `m_devices` and calls its `poll()`. Each m_device is a pointer to a ServerDeviceView (see below).

`DeviceTypeManager::updateStateAndPredict()` will derive a state from the data and update a model that allows prediction. This is purely virtual and must be implemented by each type's Manager. See below.

`DeviceTypeManager::publish()` simply iterates through each device in `m_devices` and calls its `publish()`.

Let's look at the `update_connected_devices()` and `updateStateAndPredict()` methods for each specific device manager.

#### ControllerManager

This is mostly done but I need to fill in the docs.

#### TrackerManager

**TODO:** `TrackerManager::update_connected_devices()` to update the list of trackers in m_devices, adding and removing as necessary.

**TODO:** `TrackerManager::updateStateAndPredict()` to update the state model from the data.

#### HMDManager

Lots to do.

### ServerDeviceView

`DeviceTypeManager::poll_devices()` iterates through each device in `m_devices` and calls its `poll()`. Each device in `m_devices` is a pointer to a `Server<Type>View : public ServerDeviceView`, but they are upcast to a ServerDeviceView when being called in `DeviceTypeManager::poll_devices()`, so we need to look at `ServerDeviceView::poll()` next.

#### `ServerDeviceView::poll()`

Gets the (upcast) `*IDeviceInterface` with `getDevice()` then calls its `->poll()` method. If polling was successful, then we mark the device as having an unpublished state.

`IDeviceInterface::poll()` is virtual and must be implemented by each specific <DeviceType>Interface. 
**TODO:** Implement PSMoveTracker in PSMoveTracker.cpp, including `poll()`.

`ServerDeviceView::publish()` is a wrapper around `ServerDeviceView::publish_device_data_frame()`. This is device specific and is implemented by the child class. It will tell the instance of the `ServerRequestHandler` to `publish_<type>_data_frame` with a type-specific callback that is called for each listening connection.

**TODO:** implement `ServerTrackerView::publish_device_data_frame()`.

**TODO:** Implement the callback `generate_tracker_data_frame_for_stream`. This fills out the data frame passed in by reference.



### ServerNetworkManager

**TODO:** Implement `ServerNetworkManager::send_controller_data_frame`. Adds the frame to the write queue and starts the UDP write. Does this have to be device-type-specific? What about just overloading using the data_frame argument type?

### Other

**TODO:** Create tracker-specific entries in PSMoveProtocol.




**TODO:** Create Tracker-specific `publish_tracker_data_frame()` and callback type. This will call `ServerNetworkManager::get_instance()->send_tracker_data_frame(connection_id, data_frame);`