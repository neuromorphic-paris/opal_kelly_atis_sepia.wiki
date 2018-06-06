1. [the parameters role](#the-parameters-role)
2. [change the operating mode](#change-the-operating-mode)
3. [change the biases](#change-the-biases)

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

### the parameters role

The parameters define the camera settings, firmware, bias and operating mode. To read parameters from the file *paramters.json*, the following code can be used:

```cpp
auto camera = opal_kelly_atis_sepia::make_camera(
    [](sepia::atis_event atis_event) {
        // do something with atis_event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    },
    sepia::make_unique<sepia::unvalidated_parameter>(sepia::filename_to_ifstream("parameters.json"))); 
```

If the third argument is not provided, the default values are used. They are equivalent to the JSON file:
```json
{
    "firmware": "/path/to/opal_kelly_atis_sepia/resources/atis.1.1.1.bit",
    "exposure_measurement_trigger": "change_detection",
    "columns_selection": [],
    "select_first_column": true,
    "rows_selection": [],
    "select_first_row": true,
    "apply_selection_to": "changeDetection",
    "selection_is_region_of_interest": false,
    "send_fake_event_periodically": false,
    "change_detection": {
        "reset_switch_bulk_potential": 207,
        "photoreceptor_feedback": 243,
        "refractory_period": 216,
        "follower": 239,
        "event_source_amplifier": 42,
        "on_event_threshold": 51,
        "off_event_threshold": 39,
        "off_event_inverter": 61,
        "cascode_photoreceptor_feedback": 154
    },
    "exposure_measurement": {
        "comparator_tail": 54,
        "comparator_hysteresis": 47,
        "comparator_output_stage": 57,
        "upper_threshold": 243,
        "lower_threshold": 235
    },
    "pullup": {
        "exposure_measurement_abscissa_request": 131,
        "exposure_measurement_ordinate_request": 155,
        "change_detection_abscissa_request": 151,
        "change_detection_ordinate_request": 117,
        "abscissa_acknoledge": 162,
        "abscissa_encoder": 162,
        "ordinate_encoder": 120
    },
    "control": {
        "exposure_measurement_timeout": 49,
        "sequential_exposure_measurement_timeout": 45,
        "abscissa_acknoledge_timeout": 56,
        "latch_cell_scan_pulldown": 134,
        "abscissa_request_pulldown": 87
    }
}
```

The fields have the following meaning:
  - `firmware` (string): the path to the firmware file.
  - `exposure_measurement_trigger` (string), `columns_selection` (array), `select_first_column` (boolean), `rows_selection` (array), `select_first_row` (boolean), `apply_selection_to` (string), `selection_is_region_of_interest` (boolean): used to [change the operating mode](#change-the-operating-mode).
  - `send_fake_event_periodically` (boolean): defines wether a fake event (with coordinates outside the pixels array) is sent every millisecond. It may be used to artificially increase the number of events, decreasing latency when there are very few events, since only full USB packets are sent.
  - `change_detection` (object), `exposure_measurement` (object), `pullup` (object), `control` (object): used to [change the biases](#change-the-biases).

Only the parameters different from their default value need to be specified. As an example, to use high-speed biases, the JSON file must contain:
```json
{
    "change_detection": {
        "photoreceptor_feedback": 227,
        "refractory_period": 224,
        "follower": 227,
        "event_source_amplifier": 46,
        "on_event_threshold": 61,
        "off_event_threshold": 31
    }
}
```

If you are willing to programmatically edit the parameters, use the static method `opal_kelly_atis_sepia::camera::default_parameter` to get a complete copy of the default parameters. Use the load method to modify their values. The following snippets presents a programmatic bias change:

```cpp
auto parameter = opal_kelly_atis_sepia::camera::default_parameter();
auto subset_parameter = sepia::make_unique<sepia::object_parameter>(
    "change_detection", sepia::make_unique<sepia::object_parameter>(
        "photoreceptor_feedback", sepia::make_unique<sepia::char_parameter>(227),
        "refractory_period", sepia::make_unique<sepia::char_parameter>(224),
        "follower", sepia::make_unique<sepia::char_parameter>(227),
        "event_source_amplifier", sepia::make_unique<sepia::char_parameter>(46),
        "on_event_threshold", sepia::make_unique<sepia::char_parameter>(61),
        "off_event_threshold", sepia::make_unique<sepia::char_parameter>(31)));
parameter->load(*subset_parameter);

auto camera = opal_kelly_atis_sepia::make_camera(
    [](sepia::atis_event atis_event) {
        // do something with atis_event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }, 
    sepia::make_unique<sepia::unvalidated_parameter>(std::move(parameter)));
```

## change the operating mode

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
 