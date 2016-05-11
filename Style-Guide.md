## White space and Line Endings

Please try not to commit anything that only changes white space or line endings. To check if that's going to happen, run `git diff --check` before you stage your files. Git will warn you about obnoxious changes. Please fix them.

## Include Order

Include files at the top of your file in the following order:

1. Standard library (e.g. `<stdint.h>`)
2. Files from external libraries included in the project (e.g. `<breezystm32/breezystm32.h>`, `<mavlink/v1.0/common/mavlink.h>`)
3. Other header files from this project (e.g. `"param.h"`)
4. The header file for this specific source file

Group the includes according to the following list with an empty line between each group (for external libraries, you may subdivide group 2 into a group for each library). The first two groups should use angle brackets (`<>`), and the last two groups should use quotation marks (`""`). Files from external libraries should be namespaced by the library name (e.g. `<breezystm32/breezystm32.h>`, not `<breezystm32.h>`).

Alphabetize the files within each group . Don't change the include order to fix build errors; if you have to do that it means you aren't including a file somewhere that you should. Please fix it by including the all right files.

For example, in `sensors.c` I might have:

    #include <stdbool.h>
    #include <stdint.h>

    #include <breezystm32/breezystm32.h>
    #include <breezystm32/drv_mpu6050.h>

    #include "param.h"

    #include "sensors.h"

## Typedefs

For clarity, typedef names should end with `_t`, e.g. `param_t`. For structs, use camelCase (e.g. `imuData_t`).

## Global Variables

Global variable names should start with an underscore. They should be *declared* in the header file to which they are most relevant using the `extern` keyword. They should be *defined* (or instantiated) in the corresponding source file.

For example, a global variable for IMU data would be declared in `sensors.h` using `extern imuData_t _imu_data;`. It would be defined in `sensors.c` using `imuData_t _imu_data;`.

## Static Variables and Methods

Variables that are scoped as global for the functions in that file, but not intended for use in other files, should be declared `static` and should only be declared in that source file, not the header file.

Functions that are only for use within a specific file should also be declared `static` and should not be declared in the header file, but instead the source file.