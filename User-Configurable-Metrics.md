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
* Python metric scripts are not distributed with the PerkTutor - users are responsible for creating/copying scripts on their own (see http://www.github.com/mholden8/PythonMetrics for example python metric scripts)

### Python Metric Script Interface
Each user-configurable metric must be defined in a single python script and follow the template below. 

Note: The class must define all of these methods. See http://www.github.com/mholden8/PythonMetrics for examples.

```python
# Class name must be "PerkEvaluatorMetric" for all metrics
class PerkEvaluatorMetric:

  def __init__( self ):
    # Constructor
    # Any initialization requiring the tissue model should be done in the Initialize method
  
  def GetMetricName( self ):
    # Return the name of the metric (string)
    
  def GetMetricUnit( self ):
    # Return the unit of the metric (string)
    
  def RequiresTissueNode( self ):
    # Return whether the metric requires a tissue node to be defined (boolean)
    # Metric will not be calculated if it requires a tissue node and none is specified
    
  def RequiresNeedle( self ):
    # Return whether the metric should only be calculated for the needle trajectory (boolean)
    # Metric will only be calculated for the needle trajectory if it requires a needle trajectory
    
  def Initialize( self, tissueNode ):
    # Do any initialization for the metric here
    # tissueNode should contain a reference to a vtkMRMLModelNode which is the tissue model (may be null)
    
  def AddTimestamp( self, time, matrix, point ):
    # What to do every time a new time and matrix is added
    # time is the timestamp associated with the matrix
    # matrix is a vtkMatrix4x4 that is the current tool transform
    # point is a four element vector containing the tool position in first three elements (for convenience)
    
  def Finalize( self ):
    # Do any final calculations for the metric here
    # Do any computationally expensive calculations here (since this will be called exactly once)
    
  def GetMetric( self ):
    # Return the metric value (double)
    # Any computationally expensive calculations should be done in the Finalize method
```