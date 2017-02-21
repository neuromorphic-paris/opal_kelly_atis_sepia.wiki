See https://github.com/neuromorphic-paris/sepia/wiki/Handle-exceptions for details on the exceptions' role.

## Camera exceptions

### Constructor exceptions

The following exceptions can be throw by `opalKellyAtisSepia::make_camera`:
  - `ParseError` (inherits `std::runtime_error`): the given JSON file contains errors (either a syntax error, an unknown field or a bad type).
  - `NoDeviceConnected` (inherits `std::runtime_error`): there are no cameras connected.
  - `std::range_error` (inherits `std::runtime_error`): the camera with the given serial is not connected.
  - `std::runtime_error`: something went wrong during the ATIS setup. The associated message will give details on what caused the error.
  - `ParameterError` (inherits `std::logic_error`): a parameter used during the camera setup does not exist.

### Runtime exceptions

The following exceptions can be given as `std::exception_ptr` to the function `handleException` of `opalKellyAtisSepia::make_camera`:
  - `DeviceDisconnected` (inherits `std::runtime_error`): the camera was disconnected.
  - `std::runtime_error`: the camera's FIFO or the computer's FIFO overflew. The associated message gives details on which caused the error.
