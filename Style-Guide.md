## White space and Line Endings

Please try not to commit anything that only changes white space or line endings. To check if that's going to happen, run `git diff --check` before you stage your files. Git will warn you about obnoxious changes.

## Include Order

Include files at the top of your file in the following order:

1. Standard library (e.g. `stdint.h`)
2. Files from external libraries included in the project (e.g. `breezystm32.h`, `mavlink/v1.0/common/mavlink.h`)
3. Other header files from this project (e.g. `param.h`)
4. The header file for this specific source file

Group the includes according to the following list with an empty line between each group (for external libraries, you may subdivide group 2 into a group for each library). The first two groups should use angle brackets (`<>`), and the last two groups should use quotation marks (`""`).

Alphabetize the files within each group . Don't change the include order to fix build errors; if you have to do that it means you aren't including a file that you should. Please fix it by including the right file.

For example, in `sensors.c` I might have:

    #include <stdbool.h>
    #include <stdint.h>

    #include <breezystm32.h>
    #include <drv_mpu6050.h>

    #include "param.h"

    #include "sensors.h"
