LoggerFactory:
 - Replaces the slf4j LoggerFactory, but adds some more factory methods.
 - Intends to ease maintaining a hierarchy of logger without resorting to string constants.
 - One logger is defined as child of another known logger.
  - one main logger per module
  - sub/child loggers per feature of module.
  - sub/child logger for important output data

LoggedOutputStream:
 - Serialize important structured data to dedicated logger for deeper debug. Better than creating complex logging messages.
 - PRovides PRintStream, Enhanced PRintStream with automatic column alignment

Ideas: serializer for xml, using xstream?

Why slf4j-toys?
Better logger factory, slight improvements, identical to original logger factory
 - logged outputstream, logging of important output data

slf4j chronometer: no so poor man profiler
 - profiler measures execution tiom of code boundaries
 - each task as an id
- profiling data is logged, no overhead of statistics oreports during execution
 - helps to identify code sections that are tasks
 - freedom to summarize data for your nead after execution by analysing the log.
 - task hierarchy, task labels
 - tasks may have results, parameters and result status
 - pre-formatted standart messages that define task boundaries during execution
- profiling of stask hiearchy is configured (turned on off) using logger configuration
 - the task meter is a logger, configured through your favorit logging framework, task measures are log messages.
- identity failures, configure actions like alerts
- import log results into memory database and pull any remport using SQL.