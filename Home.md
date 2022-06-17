# Artdaq-pcp-mmv-plugin

## Description

This plugin sends metric data to Performance Co-Pilot using the MMV PCP
daemon. Performance Co-Pilot is included in the main Scientific Linux
repositories, and is a more modern replacement for Ganglia.

## Usage

Example FhiCL configuration code is provided at
$ARTDAQ_PCP_MMV_PLUGIN_DIR/fcl/pcpmmv.fcl:

    daq.metrics.pcpmmv: { # Can be named anything.
                           # If you're using multiple instances of the PCP-MMV plugin, they must have unique names
      #
      # Metric Plugin Configuration (Common to all ARTDAQ Metric Plugins)
      #
      level: 0 # Integer, verbosity level of metrics that will be recorded by this plugin. 
               # 0 is minimum amount, maximum is implementation-defined.
      metricPluginType: "pcpmmv" # Must be "pcpmmv" for the plugin to be loaded
      reporting_interval: 15.0 # Double value, the frequency in seconds that the plugin sends out metrics
    }

## Release Notes

-   Release Notes 1.02.02 (16-May-2022) \[artdaq_utilities v1_07_02\] —
    product_deps change, s116 added
-   Release Notes 1.02.01 (15-Feb-2022) \[artdaq_utilities v1_07_01\] —
    product_deps change, s114 added
-   Release Notes 1.02.00 (20-Sep-2021) \[artdaq_utilities v1_07_00\] —
    Support for Feature \#22938
-   Release Notes 1.01.03 (11-Aug-2021) \[artdaq_utilities v1_06_03\] —
    product_deps change, support for cetmodules v2
-   Release Notes 1.00.09 (01-Mar-2021) \[artdaq_utilities v1_05_11\] —
    product_deps change, s105 and s106 added
-   Release Notes 1.00.08 (08-Jan-2021) \[artdaq_utilities v1_05_10\] —
    product_deps change, s104 added, GCOV CMake changes
-   Release Notes 1.00.07 (30-Nov-2020) \[artdaq_utilities v1_05_09\] —
    product_deps change, s103 added
-   Release Notes 1.00.06 (23-Oct-2020) \[artdaq_utilities v1_05_08\] —
    product_deps change, s97 and s102 added
-   Release Notes 1.00.05a (14-Aug-2020) \[artdaq_utilities v1_05_07\] —
    product_deps change, s100 and e20 added
-   Release Notes 1.00.05 (24-Jul-2020) \[artdaq_utilities v1_05_06\] —
    product_deps change, clang-tidy improvements
-   Release Notes 1.00.04 (23-Mar-2020) \[artdaq_utilities v1_05_05\] —
    product_deps change
-   Release Notes 1.00.03 (07-Feb-2020) \[artdaq_utilities v1_05_04\] —
    product_deps change
-   Release Notes 1.00.02 (21-Nov-2019) \[artdaq_utilities v1_05_03\] —
    product_deps change
-   Release Notes 1.00.01 (08-Oct-2019) \[artdaq_utilities v1_05_02\] —
    product_deps change
-   Release Notes 1.00.00b (24-Sep-2019) \[artdaq_utilities v1_05_01\] —
    product_deps change
-   Release Notes 1.00.00a (25-Jul-2019) \[artdaq_utilities v1_05_00\] —
    product_deps change
-   [[artdaq_pcp_mmv_plugin Release Notes 1.00.00\|Release Notes
    1.00.00]] (30-Apr-2019) \[artdaq_utilities v1_04_11\]
