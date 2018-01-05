## Table of contents

1. [opalKellyAtisSepia::make_camera arguments](#opalkellyatissepia-make-camera-arguments)
2. [Manipulate the parameters](#manipulate-the-parameters)
  1. [The parameters role](#the-parameters-role)
  2. [Change the operating mode](#change-the-operating-mode)
  3. [Change the biases](#change-the-biases)

---

## opalKellyAtisSepia::make_camera arguments

`opalKellyAtisSepia::make_camera` has the following signature:

```cpp
std::unique_ptr<opalKellyAtisSepia::Camera> opalKellyAtisSepia::make_camera(
    HandleEvent handleEvent,
    HandleException handleException,
    std::unique_ptr<sepia::UnvalidatedParameter> unvalidatedParameter = sepia::make_unique<sepia::UnvalidatedParameter>(std::string()),
    std::size_t fifoSize = 1 << 24,
    std::string serial = std::string(),
    std::chrono::milliseconds sleepDuration = std::chrono::milliseconds(10)
);

```

- `handleEvent` is any object for which the expression `handleEvent(atisEvent)`, where atisEvent is a sepia::AtisEvent, is correct.
- `handleException` is any object for which the expression `handleException(std::exception_ptr exception)` is correct.
- `unvalidatedParameter` represents the camera settings. See [Manipulate the parameters](#manipulate-the-parameters) for details.
- `fifoSize` is the number of `sepia::AtisEvent` objects that can be stored in Sepia's buffer. Unlike the FIFO on the ATIS, this buffer is stored on the computer. It makes it possible to poll the ATIS to avoid a FIFO overflow even if the handling algorithm is not real-time. `1 << 24` equals 16 MiB (roughly 16.7 MB).
- `serial` is the target ATIS serial number. If the provided serial is an empty string, a camera is randomly chosen among the available ones. Use the static method `opalKellyAtisSepia::Camera::availableSerials()` to list the available cameras.
- `sleepDuration` is the sleep time between two empty camera polls. It is a trade-off between little latency (short sleep duration) and little processor usage (long sleep duration).

In c++, you need to specify every argument listed before the one you want to modify. As an example, if you want to use the camera with serial *141100086C*, but are willing to keep the default `unvalidatedParameter` and `fifoSize`, you need to write:

```cpp
auto camera = opalKellyAtisSepia::make_camera(
    handleEvent,
    handleException,
    sepia::make_unique<sepia::UnvalidatedParameter>(std::string()),
    1 << 24,
    "141100086C"
);
```

## Manipulate the parameters

### The parameters role

The parameters define the camera settings: firmware, bias, operating mode... Only the parameters different from their default value need to be specified.

To specify the parameters, one must write a JSON file. It consists in a text file with the following content:

```json
{
    "firmware":                    "/usr/local/share/sepia/atis.1.1.1.bit",
    "exposureMeasurementTrigger":  "changeDetection",
    "columnsSelection":            [],
    "selectFirstColumn":           true,
    "rowsSelection":               [],
    "selectFirstRow":              true,
    "applySelectionTo":            "changeDetection",
    "selectionIsRegionOfInterest": false,
    "sendFakeEventPeriodically":   false,
    "changeDetection": {
        "resetSwitchBulkPotential":     207,
        "photoreceptorFeedback":        243,
        "refractoryPeriod":             216,
        "follower":                     239,
        "eventSourceAmplifier":          42,
        "onEventThreshold":              51,
        "offEventThreshold":             39,
        "offEventInverter":              61,
        "cascodePhotoreceptorFeedback": 154
    },
    "exposureMeasurement": {
        "comparatorTail":         54,
        "comparatorHysteresis":   47,
        "comparatorOutputStage":  57,
        "upperThreshold":        243,
        "lowerThreshold":        235
    },
    "pullup": {
        "exposureMeasurementAbscissaRequest": 131,
        "exposureMeasurementOrdinateRequest": 155,
        "changeDetectionAbscissaRequest":     151,
        "changeDetectionOrdinateRequest":     117,
        "abscissaAcknoledge":                 162,
        "abscissaEncoder":                    162,
        "ordinateEncoder":                    120
    },
    "control": {
        "exposureMeasurementTimeout":            49,
        "sequentialExposureMeasurementTimeout":  45,
        "abscissaAcknoledgeTimeout":             56,
        "latchCellScanPulldown":                134,
        "abscissaRequestPulldown":               87
    }
}
```

These field have the following meaning:
  - __firmware__: string value, the path to the firmware file.
  - __exposureMeasurementTrigger__, __exposureMeasurementTrigger__, __columnsSelection__, __selectFirstColumn__, __rowsSelection__, __selectFirstRow__, __applySelectionTo__, __selectionIsRegionOfInterest: described in [Change the operating mode](#change-the-operating-mode).
  - __sendFakeEventPeriodically__: boolean value, defines wether a fake event (with coordinates outside the pixels array) is sent every millisecond. It may be used to artificially increase the number of events and speed up the USB connection when there are very few events (only filled packets are sent), or for low-level debug.
  - __changeDetection__, __exposureMeasurement__, __pullup__, __control__: described in [Change the biases](#change-the-biases).

As an example, to use high-speed biases, the JSON file provided must contain:
```json
{
    "changeDetection": {
        "photoreceptorFeedback": 227,
        "refractoryPeriod":      224,
        "follower":              227,
        "eventSourceAmplifier":   46,
        "onEventThreshold":       61,
        "offEventThreshold":      31
    }
}
```

Only the fields different from their default value are specified. The file is loaded at runtime, therefore you can modify it without recompiling your code.

In order to load these settings, one must load the file as a `sepia::UnvalidatedParameter` and pass it to `make_camera`. As an example, with a JSON file with absolute path */Users/Bob/Desktop/highSpeedBias.json* (a path relative to the executable can be used as well), the following snippet loads and validates the parameters:

```cpp
auto camera = opalKellyAtisSepia::make_camera(
    handleEvent, 
    handleException, 
    sepia::make_unique<sepia::UnvalidatedParameter>("/Users/Bob/Desktop/highSpeedBias.json")
);
```

If you are willing to programmatically edit the parameters, use `opalKellyAtisSepia::Camera::defaultParameter()` to get a complete copy of the default parameters. Use the load method to modify their values. The following snippets presents a programmatic bias change:

```cpp
auto parameter = opalKellyAtisSepia::Camera::defaultParameter();
auto subsetParameter = sepia::make_unique<sepia::ObjectParameter>(
    "changeDetection", sepia::make_unique<sepia::ObjectParameter>(
        "photoreceptorFeedback", sepia::make_unique<sepia::CharParameter>(227),
        "refractoryPeriod", sepia::make_unique<sepia::CharParameter>(224),
        "follower", sepia::make_unique<sepia::CharParameter>(227),
        "eventSourceAmplifier", sepia::make_unique<sepia::CharParameter>(46),
        "onEventThreshold", sepia::make_unique<sepia::CharParameter>(61),
        "offEventThreshold", sepia::make_unique<sepia::CharParameter>(31)
    )
);
parameter->load(*subsetParameter);

auto camera = opalKellyAtisSepia::make_camera(
    handleEvent, 
    handleException, 
    sepia::make_unique<sepia::UnvalidatedParameter>(std::move(parameter))
);
```

The complete parameter definition for the Opal Kelly Atis can be found in [opalKellyAtisSepia.hpp](../blob/master/source/opalKellyAtisSepia.hpp).

### Change the operating mode

The fields associated with the operating mode have the following meaning:
  - __exposureMeasurementTrigger__: enum value, one of {`"changeDetection"`, `"sequential"`, `"manual"`}. Determines how exposure measurements are triggered:
    - `"changeDetection"`: a change detection on a pixel triggers the exposure measurement for that pixel.
    - `"sequential"`: the exposure measurement's end for a pixel triggers the exposure measurement for the next pixel in the same column.
    - `"manual"`: exposure measurements are triggered at once for all the pixel when requested (see `Sepia::OpalKellyAtisCamera::trigger`).
  - __selectFirstColumn__: boolean value, determines wether the first column is in the selection. Relevant under the condition that columnsSelection is not empty.
  - __columnsSelection__: list value of number values within the range [1, 304], describes how the columns are selected. Each value in the list defines the number of adjacent columns that should have the same relationship towards the selection (inside or outside). This property is inverted at each number, and starts with the value given by selectFirstColumn. If the sum of all the numbers in the list is smaller than 304, the pattern is repeated (or inverse-repeated if it contains an odd number of values).
  - __selectFirstRow__: boolean value, determines wether the first column is in the selection. Relevant under the condition that rowsSelection is not empty.
  - __rowsSelection__: list value of number values within the range [1, 240], describes how the rows are selected. Each value in the list defines the number of adjacent rows that should have the same relationship towards the selection (inside or outside). This property is inverted at each number, and starts with the value given by selectFirstRow. If the sum of all the numbers in the list is smaller than 240, the pattern is repeated (or inverse-repeated if it contains an odd number of values).
  - __applySelectionTo__: enum value, one of {`"changeDetection"`, `"exposureMeasurement"`, `"changeDetectionAndExposureMeasurement"`}. Determines which part of the pixels is filtered by the region of interest:
    - `"changeDetection"`: the region of interest filters change detections only.
    - `"exposureMeasurement"`: the region of interest filters exposure measurements only.
    - `"changeDetectionAndExposureMeasurement"`: the region of interest filters change detections and exposure measurements.

    Relevant under the condition that columnsSelection or rowsSelection is not empty.
  - __selectionIsRegionOfInterest__: boolean value, defines wether the pixels inside the selection form the region of interest, or wether the ones outside do. Relevant under the condition that columnsSelection or rowsSelection is not empty.

The following table gives an overview of the operating modes for the different parameters combinations:

| __exposureMeasurementTrigger__, __applySelectionTo__           | Within the region of interest | Outside the region of interest |
|:--------------------------------------------------------------:|:-----------------------------:|:------------------------------:|
| `"changeDetection"`, `"changeDetection"`                       | Change detection enabled, exposure measurement triggered by a change detection or the user | Change detection disabled, exposure measurement triggered by the user |
| `"changeDetection"`, `"exposureMeasurement"`                   | Change detection enabled, exposure measurement triggered by a change detection or the user | Change detection enabled, exposure measurement triggered by a change detection |
| `"changeDetection"`, `"changeDetectionAndExposureMeasurement"` | Change detection enabled, exposure measurement triggered by a change detection or the user | Exposure measurement disabled, change detection disabled |
| `"sequential"`, `"changeDetection"`                            | Change detection enabled, exposure measurement triggered by a change detection, the end of the pixel below's exposure measurement or the user | Change detection disabled, exposure measurement triggered by the end of the pixel below's exposure measurement or the user |
| `"sequential"`, `"exposureMeasurement"`                        | Change detection enabled, exposure measurement triggered by the end of the pixel below's exposure measurement or the user | Change detection enabled, exposure measurement triggered the end of the pixel below's exposure measurement |
| `"sequential"`, `"changeDetectionAndExposureMeasurement"`      | Change detection enabled, exposure measurement triggered by a change detection, the end of the pixel below's exposure measurement or the user | Change detection disabled, exposure measurement triggered by the end of the pixel below's exposure measurement |
| `"manual"`, `"changeDetection"`                                | Change detection enabled, exposure measurement triggered by the user | Change detection disabled, exposure measurement triggered by the user |
| `"manual"`, `"exposureMeasurement"`                            | Change detection enabled, exposure measurement triggered by the user | Change detection enabled, exposure measurement disabled |
| `"manual"`, `"changeDetectionAndExposureMeasurement"`          | Change detection enabled, exposure measurement triggered by the user | Change detection disabled, exposure measurement disabled |

### Change the biases

 __changeDetection__, __exposureMeasurement__, __pullup__, __control__ are object parameters, which represent biases categories. Each element within these objects is a number value within the range [0, 255].

The Sepia library uses a different naming convention for the biases compared to the ATIS User Manual, and groups them in categories. This is meant to increase user-friendliness. The correspondence tables with the ATIS User Manual are given below. ⌊x⌋ is the floor function.

#### changeDetection

| Name used by the Sepia library | Name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:-----------------------------:|:---------------------------------:|:-----------------------------------------------------:|
| resetSwitchBulkPotential      | TDbiasBulk                        | g = ⌊a / 3300 * 255⌋                                  |
| photoreceptorFeedback         | TDbiasPR                          | g = ⌊a / 3300 * 255⌋                                  |
| refractoryPeriod              | TDbiasRefr                        | g = ⌊a / 3300 * 255⌋                                  |
| follower                      | TDbiasFo                          | g = ⌊a / 3300 * 255⌋                                  |
| eventSourceAmplifier          | TDbiasDiff                        | g = ⌊a / 3300 * 255⌋                                  |
| onEventThreshold              | TDbiasDiffOn                      | g = ⌊a / 3300 * 255⌋                                  |
| offEventThreshold             | TDbiasDiffOff                     | g = ⌊a / 3300 * 255⌋                                  |
| offEventInverter              | TDbiasInv                         | g = ⌊a / 3300 * 255⌋                                  |
| cascodePhotoreceptorFeedback  | TDbiasCas                         | g = ⌊a / 3300 * 255⌋                                  |

#### exposureMeasurement

| Name used by the Sepia library | Name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:-----------------------------:|:---------------------------------:|:-----------------------------------------------------:|
| comparatorTail                | APSbiasTail                       | g = ⌊a / 3300 * 255⌋                                  |
| comparatorHysteresis          | APSbiasHyst                       | g = ⌊a / 3300 * 255⌋                                  |
| comparatorOutputStage         | APSbiasOut                        | g = ⌊a / 3300 * 255⌋                                  |
| upperThreshold                | APSvrefH                          | g = ⌊a / 3300 * 255⌋                                  |
| lowerThreshold                | APSvrefL                          | g = ⌊a / 3300 * 255⌋                                  |

#### pullup

| Name used by the Sepia library      | Name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:----------------------------------:|:---------------------------------:|:-----------------------------------------------------:|
| exposureMeasurementAbscissaRequest | APSbiasReqPuX                     | g = ⌊a / 1800 * 255⌋                                  |
| exposureMeasurementOrdinateRequest | APSbiasReqPuY                     | g = ⌊a / 1800 * 255⌋                                  |
| changeDetectionAbscissaRequest     | TDbiasReqPuX                      | g = ⌊a / 1800 * 255⌋                                  |
| changeDetectionOrdinateRequest     | TDbiasReqPuY                      | g = ⌊a / 1800 * 255⌋                                  |
| abscissaAcknoledge                 | CtrlbiasGB                        | g = ⌊a / 1800 * 255⌋                                  |
| abscissaEncoder                    | biasSendReqPdX                    | g = ⌊a / 1800 * 255⌋                                  |
| ordinateEncoder                    | biasSendReqPdY                    | g = ⌊a / 1800 * 255⌋                                  |

#### control

| Name used by the Sepia library        | Name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:------------------------------------:|:---------------------------------:|:-----------------------------------------------------:|
| exposureMeasurementTimeout           | CtrlbiasDelAPS                    | g = ⌊a / 1800 * 255⌋                                  |
| sequentialExposureMeasurementTimeout | CtrlbiasseqDelAPS                 | g = ⌊a / 1800 * 255⌋                                  |
| abscissaAcknoledgeTimeout            | CtrlbiasDelTD                     | g = ⌊a / 1800 * 255⌋                                  |
| latchCellScanPulldown                | CtrlbiasLBBuff                    | g = ⌊a / 1800 * 255⌋                                  |
| abscissaRequestPulldown              | CtrlbiasLP                        | g = ⌊a / 1800 * 255⌋                                  |
 