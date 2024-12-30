# Welcome to the python_raft wiki!

**python_raft** is a Python-based engineering testing framework for validating embedded devices. It simplifies test development with modules for device control, remote control interaction, and more.

## Key Features

* **Modular Design:** Easily integrate and extend functionalities.
* **Remote Control Abstraction:** Standardized interaction with various remote control devices.
* **Device Management:**  Control and communicate with devices under test.
* **Logging and Reporting:** Track test execution and results.
* **Webpage Interaction:**  Interact with web pages and applications.
* **Extensible Framework:**  Enhance capabilities with plug-ins and extensions.

## Getting Started

- **[Setting up new projects](https://github.com/rdkcentral/python_raft/wiki/Starting-a-new-testing-project)**

## Raft Modules

* **[Command Modules](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/command_modules.md):** Execute shell commands and interact with the device's OS.
* **[Common Remote](https://github.com/rdkcentral/python_raft/wiki/Core-Framework:-Common-Remote):** Control various remote control devices with key mapping and configuration.
* **[Config Parser](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/config_parser.md):** Parse configuration files.
* **[Device Manager](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/device_manager.md):** Manage connections and communication with devices.
* **[Log Module](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/log_module.md):** Flexible logging framework for test activities.
* **[Outbound Client](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/outbound_client.md):** Communicate with external services.
* **[Power Control](https://github.com/rdkcentral/python_raft/wiki/Core-Framework:-Power-Control):** Manage device power states.
* **[Rack Controller](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/rack_controller.md):** Interact with hardware racks and test equipment.
* **[Test Controller](https://github.com/rdkcentral/python_raft/blob/master/docs/modules/test_control.md):** Core framework for organizing and executing tests.
* **[Webpage Controller](https://github.com/rdkcentral/python_raft/blob/master/docs/design/webpage_controller_design.md):** Interact with web pages through a browser.
* **[HDMI-CEC-Controller-Extension](https://github.com/rdkcentral/python_raft/wiki/Core-Framework:-HDMI-CEC-Controller-Extension):**  Support HDMI-CEC control.

## Framework Plugins

* **[ut-raft](https://github.com/rdkcentral/ut-raft/wiki):** Integrate python_raft with unit testing frameworks.