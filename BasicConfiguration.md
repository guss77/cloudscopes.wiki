With [[ConfigurationOfMetrics]] it would be possible to spread the metrics config over several files.

To simplify the code I suggest to remove the possibility to specify multiple config files on the command line and also to remove the possibility to configure via `STDIN` as I can see no use case for these.