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

    template <typename HandleEvent, typename HandleException>
        public:
        specialized_camera<HandleEvent, HandleException>(
            HandleEvent handle_event,
            HandleException handle_exception,
            std::unique_ptr<sepia::unvalidated_parameter> unvalidated_parameter,
            std::size_t fifo_size,
            std::string serial,
            std::chrono::milliseconds sleep_duration);


    class SpecialisedCamera : public Camera, public sepia::SpecialisedCamera<sepia::Event, HandleEvent, HandleException>
        public:
            SpecialisedCamera<HandleEvent, HandleException>(
                HandleEvent handleEvent,
                HandleException handleException,
                std::unique_ptr<sepia::UnvalidatedParameter> unvalidatedParameter = sepia::make_unique<sepia::UnvalidatedParameter>(std::string()),
                std::size_t fifoSize = 1 << 24,
                std::string serial = std::string(),
                std::chrono::milliseconds sleepDuration = std::chrono::milliseconds(10)
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, is exception a `std::exception_ptr`, must be valid.
- `unvalidatedParameter` defines parameters to override default values. See [[Advanced ATIS setup]] for details.
- `fifoSize` is the size of the circular FIFO held by the camera.
- `serial` is a target serial to connect to.
- `sleepDuration` is the idle time after an unsuccessful ATIS polling.

`opalKellyAtisSepia::make_camera` can be used to create an `opalKellyAtisSepia::Camera` from functors:

```cpp
auto camera = opalKellyAtisSepia::make_camera(
    [](sepia::AtisEvent atisEvent) {
        // do something with atisEvent
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```