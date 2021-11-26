This page describes in detail the external Python module dependencies required by the starlink-grpc-tools scripts. It is not necessary to know this information to run the scripts, as you can just run the install command listed in the README file.

# Required Python modules

The "grpc" scripts require the `grpcio` Python package at runtime and the optional step of generating the gRPC protocol module code requires the `grpcio-tools` package. Information about how to install both can be found at https://grpc.io/docs/languages/python/quickstart/. If you skip generation of the gRPC protocol modules, the scripts will instead require the `yagrc` Python package. Information about how to install that is at https://github.com/sparky8512/yagrc.

The `protobuf` Python package should already be installed as a dependency of one of either `grpcio-tools` or `yagrc`, but if you care about the performance of the running scripts, you should try to install a version of the `protobuf` package that has a native-compiled package for your OS and Python version. Notably, the latest versions of the `protobuf` package are often missing Windows binaries for the latest versions of Python, which will result in a much much slower pure Python implementation being installed. It requires a little digging to find which OS and Python versions support native builds, but you can find this info by checking the project's [release history in the PyPI repository](https://pypi.org/project/protobuf/#history), clicking on a specific release, clicking on "Download files", then looking for a `.whl` file that matches your OS, architecture, and Python version. You can then install that specific version via pip, for example:
```schell script
pip install protobuf==3.19.1
```

The scripts that use [MQTT](https://mqtt.org/) for output require the `paho-mqtt` Python package. Information about how to install that can be found at https://www.eclipse.org/paho/index.php?page=clients/python/index.php

The scripts that use [InfluxDB](https://www.influxdata.com/products/influxdb/) for output require either the `influxdb` Python package for InfluxDB 1.x server or the `influxdb_client` Python package for InfluxDB 2.x server. Information about how to install those can be found at https://github.com/influxdata/influxdb-python#installation and https://github.com/influxdata/influxdb-client-python#installation, respectively.

The `dish_obstruction_map.py` script requires the `pypng` Python package. Information about how to install that can be found at https://pypng.readthedocs.io/en/latest/png.html#installation-and-overview

Note that the Python package versions available from various Linux distributions (ie: installed via `apt-get` or similar) tend to run a bit behind those available to install via `pip`. While the distro packages should work OK as long as they aren't extremely old, they may not work as well as the later versions.