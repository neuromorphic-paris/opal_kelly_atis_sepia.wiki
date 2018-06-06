1. [the parameters role](#the-parameters-role)
2. [change the operating mode](#change-the-operating-mode)
3. [change the biases](#change-the-biases)

---

## the parameters role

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
- `exposure_measurement_trigger` (string), `columns_selection` (array), `select_first_column` (boolean), `rows_selection` (array), `select_first_row` (boolean), `apply_selection_to` (string) and `selection_is_region_of_interest` (boolean): used to [change the operating mode](#change-the-operating-mode).
- `send_fake_event_periodically` (boolean): defines wether a fake event (with coordinates outside the pixels array) is sent every millisecond. It may be used to artificially increase the number of events, decreasing latency when there are very few events, since only full USB packets are sent.
- `change_detection` (object), `exposure_measurement` (object), `pullup` (object) and `control` (object): used to [change the biases](#change-the-biases).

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
- `exposure_measurement_trigger` (string): one of {`"changeDetection"`, `"sequential"`, `"manual"`}. Determines how exposure measurements are triggered:
    - `"changeDetection"`: a change detection on a pixel triggers the exposure measurement for that pixel.
    - `"sequential"`: the exposure measurement's end for a pixel triggers the exposure measurement for the next pixel in the same column.
    - `"manual"`: exposure measurements are triggered at once for all the pixel when requested using `opal_kelly_atis_camera::trigger`.
- `columns_selection` (array): must contain integers in the range [1, 304]. It describes which pixel columns are activated. Each value in the list defines the number of adjacent columns that should have the same relationship towards the selection (inside or outside). This property is inverted at each number, and starts with the value given by `select_first_column`. If the sum of all the numbers in the list is smaller than 304, the pattern is repeated (or inverse-repeated if it contains an odd number of values).
- `select_first_column` (boolean): determines wether the first column (left) is in the selection. Used if `columns_selection` is not empty.
- `rows_selection` (array): must contain integers in the range [1, 240]. It describes which pixel rows are activated. Each value in the list defines the number of adjacent columns that should have the same relationship towards the selection (inside or outside). This property is inverted at each number, and starts with the value given by `select_first_column`. If the sum of all the numbers in the list is smaller than 240, the pattern is repeated (or inverse-repeated if it contains an odd number of values).
- `select_first_row` (boolean): determines wether the first row (bottom) is in the selection. Used if `rows_selection` is not empty.
- `apply_selection_to` (string): one of {`"change_detection"`, `"exposure_measurement"`, `"change_detection_and_exposure_measurement"`}. Used if either `columns_selection` or `rowsSelection` is not empty. Determines which part of the pixels is filtered by the region of interest:
    - `"change_detection"`: the region of interest filters change detections only.
    - `"exposure_measurement"`: the region of interest filters exposure measurements only.
    - `"change_detection_and_exposure_measurement"`: the region of interest filters change detections and exposure measurements.
- `selection_is_region_of_interest` (boolean): defines wether the pixels inside the selection form the region of interest, or wether the ones outside do. Used if either `columns_selection` or `rowsSelection` is not empty.

The different combinations of `(exposure_measurement_trigger, apply_selection_to)` yield the following operating modes:

#### `("change_detection", "change_detection")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by a change detection or the user | change detection disabled, exposure measurement triggered by the user |

#### `("change_detection", "exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by a change detection or the user | change detection enabled, exposure measurement triggered by a change detection |

#### `("change_detection", "change_detection_and_exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by a change detection or the user | Exposure measurement disabled, change detection disabled |

#### `("sequential", "change_detection")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by a change detection, the end of the pixel below's exposure measurement or the user | change detection disabled, exposure measurement triggered by the end of the pixel below's exposure measurement or the user |

#### `("sequential", "exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by the end of the pixel below's exposure measurement or the user | change detection enabled, exposure measurement triggered the end of the pixel below's exposure measurement |

#### `("sequential", "change_detection_and_exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by a change detection, the end of the pixel below's exposure measurement or the user | change detection disabled, exposure measurement triggered by the end of the pixel below's exposure measurement |

#### `("manual", "change_detection")` 

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by the user | change detection disabled, exposure measurement triggered by the user |

#### `("manual", "exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by the user | change detection enabled, exposure measurement disabled |

#### `("manual", "change_detection_and_exposure_measurement")`

| inside the region of interest | outside the region of interest |
|:-----------------------------:|:------------------------------:|
| change detection enabled, exposure measurement triggered by the user | change detection disabled, exposure measurement disabled |

## change the biases

`change_detection` (object), `exposure_measurement` (object), `pullup` (object) and `control` (object) represent biases categories. Each element in these objects must be an integer in the range [0, 255].

The biases naming convention used by the Opal Kelly ATIS Sepia library differs from the ATIS User Manual, and groups them in categories. This is meant to increase user-friendliness. The correspondence tables with the ATIS User Manual are given below. ⌊x⌋ is the floor function.

### change_detection

| name used by the Sepia library | name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:------------------------------:|:---------------------------------:|:------------------------------------------------------:|
| reset_switch_bulk_potential    | TDbiasBulk                        | g = ⌊a / 3300 * 255⌋                                   |
| photoreceptor_feedback         | TDbiasPR                          | g = ⌊a / 3300 * 255⌋                                   |
| refractory_period              | TDbiasRefr                        | g = ⌊a / 3300 * 255⌋                                   |
| follower                       | TDbiasFo                          | g = ⌊a / 3300 * 255⌋                                   |
| event_source_amplifier         | TDbiasDiff                        | g = ⌊a / 3300 * 255⌋                                   |
| on_event_threshold             | TDbiasDiffOn                      | g = ⌊a / 3300 * 255⌋                                   |
| off_event_threshold            | TDbiasDiffOff                     | g = ⌊a / 3300 * 255⌋                                   |
| off_event_inverter             | TDbiasInv                         | g = ⌊a / 3300 * 255⌋                                   |
| cascode_photoreceptor_feedback | TDbiasCas                         | g = ⌊a / 3300 * 255⌋                                   |

### exposure_measurement

| name used by the Sepia library | name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:------------------------------:|:---------------------------------:|:------------------------------------------------------:|
| comparator_tail                | APSbiasTail                       | g = ⌊a / 3300 * 255⌋                                   |
| comparator_hysteresis          | APSbiasHyst                       | g = ⌊a / 3300 * 255⌋                                   |
| comparator_output_stage        | APSbiasOut                        | g = ⌊a / 3300 * 255⌋                                   |
| upper_threshold                | APSvrefH                          | g = ⌊a / 3300 * 255⌋                                   |
| lower_threshold                | APSvrefL                          | g = ⌊a / 3300 * 255⌋                                   |

### pullup

| name used by the Sepia library        | name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:-------------------------------------:|:---------------------------------:|:------------------------------------------------------:|
| exposure_measurement_abscissa_request | APSbiasReqPuX                     | g = ⌊a / 1800 * 255⌋                                   |
| exposure_measurement_ordinate_request | APSbiasReqPuY                     | g = ⌊a / 1800 * 255⌋                                   |
| change_detection_abscissa_request     | TDbiasReqPuX                      | g = ⌊a / 1800 * 255⌋                                   |
| change_detection_ordinate_request     | TDbiasReqPuY                      | g = ⌊a / 1800 * 255⌋                                   |
| abscissa_acknoledge                   | CtrlbiasGB                        | g = ⌊a / 1800 * 255⌋                                   |
| abscissa_encoder                      | biasSendReqPdX                    | g = ⌊a / 1800 * 255⌋                                   |
| ordinate_encoder                      | biasSendReqPdY                    | g = ⌊a / 1800 * 255⌋                                   |

### control

| name used by the Sepia library          | name used by the ATIS User Manual | ATIS User Manual (a) to Sepia library (g) relationship |
|:---------------------------------------:|:---------------------------------:|:------------------------------------------------------:|
| exposure_measurement_timeout            | CtrlbiasDelAPS                    | g = ⌊a / 1800 * 255⌋                                   |
| sequential_exposure_measurement_timeout | CtrlbiasseqDelAPS                 | g = ⌊a / 1800 * 255⌋                                   |
| abscissa_acknoledge_timeout             | CtrlbiasDelTD                     | g = ⌊a / 1800 * 255⌋                                   |
| latch_cell_scan_pulldown                | CtrlbiasLBBuff                    | g = ⌊a / 1800 * 255⌋                                   |
| abscissa_request_pulldown               | CtrlbiasLP                        | g = ⌊a / 1800 * 255⌋                                   |