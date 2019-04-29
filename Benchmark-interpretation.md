Each test has a set of benchmarks that run to test (currently):

```
-------------------------------------------------------------------------------------------- benchmark: 8 tests -------------------------------------------------------------------------------------------
Name (time in ms)                            Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_python_spawn_time                   22.5026 (1.0)       26.6075 (1.0)       23.6341 (1.0)      0.9056 (1.23)      23.4540 (1.0)      0.9451 (1.0)          13;2  42.3118 (1.0)          41           1
test_quicken_import_time                 30.0474 (1.34)      33.3560 (1.25)      31.7271 (1.34)     0.9108 (1.24)      31.7906 (1.36)     1.2866 (1.36)         11;0  31.5188 (0.74)         32           1
test_quicken_cli_import_time             76.8206 (3.41)      91.8327 (3.45)      80.8407 (3.42)     4.1186 (5.60)      79.5217 (3.39)     4.0786 (4.32)          1;1  12.3700 (0.29)         13           1
test_quicken_start_after_first_time      91.9068 (4.08)      97.5889 (3.67)      94.6406 (4.00)     1.8686 (2.54)      94.3564 (4.02)     3.3767 (3.57)          3;0  10.5663 (0.25)         11           1
test_quicken_server_import_time         111.3917 (4.95)     123.5180 (4.64)     116.7871 (4.94)     4.0391 (5.49)     116.5343 (4.97)     6.5458 (6.93)          3;0   8.5626 (0.20)          9           1
test_python_program_time                124.7456 (5.54)     127.2747 (4.78)     126.0716 (5.33)     0.8272 (1.13)     125.9872 (5.37)     1.4379 (1.52)          3;0   7.9320 (0.19)          9           1
test_quicken_bypass_run_time            132.9951 (5.91)     134.9862 (5.07)     133.9587 (5.67)     0.7352 (1.0)      133.9301 (5.71)     1.3182 (1.39)          3;0   7.4650 (0.18)          8           1
test_quicken_start_first_time           244.0552 (10.85)    260.8309 (9.80)     248.3246 (10.51)    7.0306 (9.56)     245.7756 (10.48)    4.8733 (5.16)          1;1   4.0270 (0.10)          5           1
```

These test:

* test_python_spawn_time - how long does it take to spawn a Python process that runs nothing and imports the default `site`?
* test_quicken_import_time - how long to run `from quicken import quicken` and nothing else
* test_quicken_cli_import_time - how long to import our actual handler
* test_quicken_start_after_first_time - how long does it take to start and finish a basic program after the server is started
* test_quicken_server_import_time - import server
* test_python_program_time - the basic program under test
* test_quicken_bypass_run_time - run 
* test_quicken_start_first_time

From which we can extrapolate:

User questions:

How fast can a Python program run (without `-S`)? `min(test_python_spawn_time)`

What is the most time that importing `quicken` will add to my app? `max(test_quicken_import_time) - min(test_python_spawn_time)`

What is the most time that using `quicken` will add to my app on incompatible platforms? `max(test_quicken_bypass_time) - min(test_python_program_time)`

What is the expected time-to-user-code when using `quicken` on a compatible platform? `avg(test_quicken_start_after_first_time)` - this is expected to be the same regardless of setup or number of modules

What is the expected overhead of using `quicken` for process start the first time? `avg(test_quicken_start_first_time) - avg(test_python_program_time)`

Possible areas of improvement:

1. `test_quicken_server_import_time - test_quicken_cli_import_time` - time we spend importing things not used in client

Benchmark shortcomings:

1. `quicken-` - Assumes an application with a static 100ms import time with no overlap with required `quicken` imports
1. `quicken+` - Some amount of time for an application's imports will be taken by filesystem access, which would be less on re-invocation due to OS-level caching
1. Not clear