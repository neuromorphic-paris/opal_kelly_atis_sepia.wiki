In header ["../third_party/opal_kelly_atis_sepia/source/opal_kelly_atis_sepia.hpp"](../blob/master/source/opal_kelly_atis_sepia.hpp)

`opal_kelly_atis_sepia::camera` represents an ATIS connected to an Opal Kelly board.

```cpp
namespace opal_kelly_atis_sepia {
    class camera {
        public:
            /// available_serials returns the connected Opal Kelly ATIS cameras' serials.
            static std::unordered_set<std::string> available_serials();

            /// default_parameter returns the default parameter used by the Opal Kelly ATIS.
            static std::unique_ptr<sepia::parameter> default_parameter();

            /// width returns the sensor width.
            static constexpr uint16_t width();

            /// height returns the sensor height.
            static constexpr uint16_t height();

            /// configuration contains the settings for the digital-to-analog converters on the FPGA.
            static std::
                unordered_map<std::string, std::unordered_map<std::string, std::unordered_map<std::string, uint32_t>>>
                configuration();

            camera();

            /// trigger sends a trigger signal to the camera.
            /// With default settings, this signal will trigger a change detection on every pixel.
            virtual void trigger() = 0;
    };
}
```

`opal_kelly_atis_sepia::specialized_camera` represents a template-specialized ATIS connected to an Opal Kelly board.

```cpp
namespace opal_kelly_atis_sepia {
    template <typename HandleEvent, typename HandleException>
    class specialized_camera : public camera,
                               public sepia::specialized_camera<sepia::atis_event, HandleEvent, HandleException> {
        public:
        specialized_camera<HandleEvent, HandleException>(
            HandleEvent handle_event,
            HandleException handle_exception,
            std::unique_ptr<sepia::unvalidated_parameter> unvalidated_parameter,
            std::size_t fifo_size,
            std::string serial,
            std::chrono::milliseconds sleep_duration);
    };
}
```

- The expression `handle_event(event)`, where `event` is a `sepia::atis_event` object, must be valid.
- The statement `handle_exception(exception)`, where exception is a `std::exception_ptr` object, must be valid.
- `unvalidated_parameter` defines parameters to override default values. See [[advanced ATIS setup]] for details.
- `fifo_size` is the size of the computer-hosted circular FIFO. Unlike the FIFO on the ATIS, this buffer is stored on the computer. It decouples ATIS polling and event handling.
- `serial` is a target serial to connect to. Use the static method `opal_kelly_atis_sepia::camera::available_serials()` to list the available serials. If an empty string is provided, the first camera available (as listed by the Opal Kelly library) is used.
- `sleep_duration` is the idle time after an unsuccessful ATIS polling. It is a trade-off between latency (decreases with a decreasing sleep duration) and computation power (decreases with an increasing sleep duration). 
- `serial` is the target ATIS serial number. If the provided serial is an empty string, a camera is randomly chosen among the available ones. 
- `sleepDuration` is the sleep time between two empty camera polls. 

`opal_kelly_atis_sepia::make_camera` can be used to create an `opal_kelly_atis_sepia::camera` from functors:

```cpp
namespace opal_kelly_atis_sepia {
    template <typename HandleEvent, typename HandleException>
    std::unique_ptr<specialized_camera<HandleEvent, HandleException>> make_camera(
        HandleEvent handle_event,
        HandleException handle_exception,
        std::unique_ptr<sepia::unvalidated_parameter> unvalidated_parameter =
            std::unique_ptr<sepia::unvalidated_parameter>(),
        std::size_t fifo_size = 1 << 24,
        std::string serial = std::string(),
        std::chrono::milliseconds sleep_duration = std::chrono::milliseconds(10));
}
```