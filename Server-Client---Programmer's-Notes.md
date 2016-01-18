# Introduction

This document provides an overview of how the PSMoveService works and how communication with it via the PSMoveClientAPI works.

## PSMoveService

The application implementation has relevant member variables (initialized in this order):

    * `DeviceManager` `m_device_manager()`
    * `ServerRequestHandler` `m_request_handler(&m_device_manager)`
    * `ServerNetworkManager` `m_network_manager(&m_io_service, PSMOVE_SERVER_PORT, &m_request_handler)`

During application `startup()`:

    * `m_network_manager.startup()`
    * `m_device_manager.startup()`
    * `m_request_handler.startup()`

During application `update()` in application loop:

    * `m_request_handler.update()`
    * `m_device_manager.update()`
    * `m_network_manager.update()`

During application `shutdown()`, `.shutdown()` on each manager/handler is called in reverse order to startup.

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

## ClientPSMoveAPI

### Startup

The client application starts by calling `ClientPSMoveAPI::startup()` passing a host address, a port, a callback, and callback userdata. `ClientPSMoveAPI` uses the "PImpl Idiom" and its `m_implementation_ptr` is instantiated during `::startup()`, passing the arguments along.

Importantly, `ClientPSMoveAPIImpl` inherits from `IDataFrameListener`, `INotificationListener`, and `IClientNetworkEventListener`. During its instantiation, it initializes its `m_request_manager`, `m_network_manager`, `m_event_callback`, `m_event_callback_userdata`, and `m_controller_view_map`.

During initialization of `m_network_manager` (an instance of `ClientNetworkManager`) it passes in itself as the `IDataFrameListener`, `INotificationListener`, and `IClientNetworkEventListener`. `m_request_manager` is passed in as the `IResonseListener`.

`ClientNetworkManager` also uses the PImpl Idiom. During instantiation of `ClientNetworkManagerImpl`, we initialize `m_data_frame_listener`, `m_notification_listener`, `m_response_listener`, and `m_netEventListener`, among many others.

Then `ClientPSMoveAPIImpl::startup()` is called which in turn calls `ClientNetworkManager::startup()` which calls `ClientNetworkManagerImpl::start()`. This resolves the host&port and calls `start_tcp_connect` on the endpoint. `start_tcp_connect` creates a tcp connection and passes in `ClientNetworkManagerImpl::handle_tcp_connect` as the connection handler which is called when the connect operation completes.

Assuming everything goes smoothly, we get the corresponding `m_udp_server_endpoint` then we call `start_tcp_read_response_header()`. This does an async tcp read into `m_response_read_buffer` and handles the response with the `handle_tcp_read_response_header` handler, which calls `start_tcp_read_response_body()`.

`start_tcp_read_response_body` does an async read and handles the response with `handle_tcp_read_response_body`. This calls `handle_tcp_response_received()` and then restarts the cycle over by calling `start_tcp_read_response_header()`.

`handle_tcp_response_received()` will call either `m_response_listener->handle_response(response)` if the response has a request id, else `handle_tcp_connection_info_notification` (if `Response_ResponseType_CONNECTION_INFO`) or `m_notification_listener->handle_notification(response)`.

`ClientRequestManagerImpl::handle_response` gets the context then calls the context.callback.

`ClientPSMoveAPIImpl::handle_notification` calls `m_event_callback`. The first argument to `m_event_callback` is the `ClientPSMoveAPI::eClientPSMoveAPIEvent` eventType. Currently the only specific eventTypes handled is `Response_ResponseType_CONTROLLER_LIST_UPDATED`. **TODO:** Different event types for different devices. Here, `m_event_callback` is the one defined by the app (e.g., this might trigger a `request_controller_list()`).

`handle_tcp_connection_info_notification` calls `send_udp_connection_id()`, which does an async send over `m_udp_socket` with handler `ClientNetworkManagerImpl::handle_udp_write_connection_id`. This handler reads the buffer with handler `ClientNetworkManagerImpl::handle_udp_read_connection_result`. This calls `start_udp_read_data_frame()`, `start_tcp_write_request()`, and `m_netEventListener->handle_server_connection_opened()`.

`start_udp_read_data_frame()` does an async receive from UDP with handler `ClientNetworkManagerImpl::handle_udp_read_data_frame`. This handler calls `handle_udp_data_frame_received()` then goes back to `start_udp_read_data_frame()` to read the next frame. `handle_udp_data_frame_received()` gets the data frame then passes it off to `ClientPSMoveAPIPImpl::handle_data_frame`. Currently this assumes the return of the data `.get_msg()` is `ControllerDataFramePtr`. **TODO:** Check for data frame type, get the correct type, then call overloaded `handle_data_frame`.

### Update

On each loop of the client application, it calls `ClientPSMoveAPI::update()` and maybe `controller_view->GetDataFrameFPS()`.
`ClientPSMoveAPI::update()` calls `m_network_manager.update()`, and that's it.

`m_network_manager` is an instance of `ClientNetworkManager`. Its `.update()` calls `m_io_service.poll()`, where `m_io_service` is an instance of `boost::asio::io_service` and `poll()` runs all the handlers that are waiting to run. But where do we tell it about handlers?
