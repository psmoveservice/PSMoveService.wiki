# Introduction

## PSMoveService

## ClientPSMoveAPI

The client application starts by calling `ClientPSMoveAPI::startup()` passing a host address, a port, a callback, and callback userdata.
The `ClientPSMoveAPIImpl` has a `m_request_manager`, `m_network_manager` that uses the host and port, `m_event_callback` that registers the callback, `m_event_callback_userdata` that keeps a reference to the callback userdata, and `m_controller_view_map`.

On each loop of the client application, it calls `ClientPSMoveAPI::update()` and maybe `controller_view->GetDataFrameFPS()`.
`ClientPSMoveAPI::update()` calls `m_network_manager.update()`, and that's it.

`m_network_manager` is an instance of `ClientNetworkManager`. Its `.update()` calls `m_io_service.poll()`, where `m_io_service` is an instance of `boost::asio::io_service` and `poll()` runs all the handlers that are waiting to run. But where do we tell it about handlers?
