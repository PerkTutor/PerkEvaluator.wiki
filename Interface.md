![Perk Evaluator GUI](https://f.cloud.github.com/assets/3238050/1724928/21dab6d8-6278-11e3-86ec-36e7a70570d3.jpg)

### Display:

* Buffer: Select buffer and import/export from file.
  * Import: Import a buffer from file, overwriting the current buffer.
  * Export: Export the current buffer to file.

* Playback: Start/stop playback of the currently selected buffer.
  * |<<: Return to the beginning of the current buffer.
  * <<: Move one frame backwards in the current buffer.
  * Play: Play the current buffer (not in real-time).
  * Stop: Stop the current buffer from playing.
  * >>: Move one frame forwards in the current buffer.
  * >>|: Proceed to the end of the current buffer.
  * Repeat: Whether or not to return to the beginning of the buffer when the end is reached.
  * Slider: Slide to a specific time in the current buffer.  

* Messages: Add messages to the currently selected buffer.
  * Add Message: Add a message (at the time that the slider indicates) to the current buffer.
  * Removed Message: Remove the currently selected message from the current buffer.
  * Clear Messages: Remove all messages from the current buffer.
    
### Analysis:

* Measurement Parameters: Parameters to be set before analyzing the buffer and computing metrics.
  * Body Surface Node: A model node representing the tissue of the phantom. Used for computing tissue damage metrics.
  * Needle Reference Frame: The transform which is applied to the needle to displace it into the phantom's coordinate system (all parent transforms are applied in the analysis).
  * Needle Orientation: The direction in which the shaft of the needle is pointed.
  * Measurement Range: The range of times over which the metrics are computed.
  * Metrics Directory: Directory storing python scripts for user-configurable metrics.    

* Results: Produces the results of the analysis and metric computation.
  * Analyze: Analyze the buffer and compute the available metrics.
  * Copy: Copy the metrics from the metrics table to the operating system's clipboard.
  * Trace Trajectories: Whether curves tracing out the tools' trajectories should be drawn.