To improve the flexibility of the Perk Evaluator, it would be nice if there were a way to allow users to define their own metrics, without needing to modify the Perk Evaluator source code.

### Initial Discussion
@ungi, @mholden8 on Sep 30, 2013
* Could use a plugin mechanism where the user creates a python script to compute metric: get transform buffer from the Perk Evaluator logic, calculate metric, return result to Perk Evaluator logic (which can output to the metrics table)
* This mechanism is possibly slower than current metric calculation
* Using the Matlab Bridge extension, these scripts could also be written in Matlab
* Short-term: Copy and paste script in python interactor, and produce result there
* Medium-term: Let user select a folder from which scripts for metric calculation can be read
* Long-term: Move "core" metrics to python scripts and include them with the Perk Tutor by default

### Pre-Commit Discussion
@ungi, @mholden8 on Dec 10, 2013
* User configurable metrics written in python scripts can now be added (user must select folder storing python script files)
* Default metrics are calculated on their own
* Python metric scripts are not distributed with the PerkTutor - users are responsible for creating/copying scripts on their own (see http://www.github.com/mholden8/PythonMetrics for examples)
