In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Camera` represents an ATIS connected to an Opal Kelly board. It is an abstract class, meant as a generic pointer to a specialized camera. It also holds static functions.

```cpp
namespace opalKellyAtisSepia {
    class Camera {
        public:
            /// availableSerials returns a set of ports in which an Opal Kelly ATIS is connected.
            static std::unordered_set<std::string> availableSerials();

            /// defaultParameter returns the default parameter used by the Opal Kelly ATIS.
            static std::unique_ptr<sepia::Parameter> defaultParameter();

            /// width returns the sensor width.
            static constexpr std::size_t width();

            /// height returns the sensor height.
            static constexpr std::size_t height();

            /// configuration contains the settings for the digital-to-analog converters on the FPGA.
            static std::unordered_map<
                std::string, std::unordered_map<
                    std::string, std::unordered_map<
                        std::string, uint32_t>>> configuration();

            Camera();

            /// trigger sends a trigger signal to the camera.
            /// With default settings, this signal will trigger a change detection on every pixel.
            virtual void trigger() = 0;
    };
}
```

`opalKellyAtisSepia::SpecialisedCamera` represents a template-specialized ATIS connected to an Opal Kelly board. It inherits `sepia::SpecialisedCamera` (see https://github.com/neuromorphic-paris/sepia/wiki/sepia%3A%3ASpecialisedCamera) and `opalKellyAtisSepia::Camera`.

```cpp
namespace opalKellyAtisSepia {
    template <typename HandleEvent, typename HandleException>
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
    [](sepia::Event event) {
        // do something with event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```