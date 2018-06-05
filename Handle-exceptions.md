See https://github.com/neuromorphic-paris/sepia/wiki/handle-exceptions for details on the exceptions' role.

The following exceptions can be throw by `opal_kelly_atis_sepia::make_camera`:
  - `sepia::parse_error` (inherits `std::runtime_error`): parsing and validating the configuration failed.
  - `sepia::no_device_connected` (inherits `std::runtime_error`): there are no cameras connected, or no camera with the given serial were found.
  - `std::runtime_error`: something went wrong during the ATIS setup. The associated message will give details on what caused the error.
  - `sepia::parameter_error` (inherits `std::logic_error`): a parameter used during the camera setup does not exist.

The following exceptions can be given as `std::exception_ptr` to the function `handle_exception`:
  - `sepia::device_disconnected` (inherits `std::runtime_error`): the camera was disconnected.
  - `std::runtime_error`: the camera's FIFO or the computer's FIFO overflew. The associated message gives details on which caused the error.