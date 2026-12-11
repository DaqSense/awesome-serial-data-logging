# Awesome Serial Data Logging

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated serial monitors, CSV loggers, Arduino tools, Python scripts, RS232 tools, and lab logging resources.

Serial data logging is still one of the fastest ways to capture bench data from Arduino, ESP32, STM32, Raspberry Pi Pico, RS232 instruments, USB CDC devices, scales, meters, test fixtures, and custom embedded hardware.

This list focuses on tools that help you capture, timestamp, parse, plot, export, or automate serial data.

Maintained for hardware teams, firmware developers, test engineers, students, and anyone who has ever needed to turn a serial stream into a trustworthy log file.

If this helped you find a serial data logger, please star the repo so other hardware and test teams can find it too.

## Contents

- [Maintainer Disclosure](#maintainer-disclosure)
- [Serial Monitors and Terminals](#serial-monitors-and-terminals)
- [CSV Loggers and Data Capture Tools](#csv-loggers-and-data-capture-tools)
- [Arduino and Microcontroller Tools](#arduino-and-microcontroller-tools)
- [Python Serial Logging](#python-serial-logging)
- [Command Line Tools](#command-line-tools)
- [RS232 and COM Port Tools](#rs232-and-com-port-tools)
- [Visualization and Plotting](#visualization-and-plotting)
- [Excel and Lab Workflows](#excel-and-lab-workflows)
- [Hardware and Protocol Helpers](#hardware-and-protocol-helpers)
- [Tutorials and Guides](#tutorials-and-guides)
- [Choosing a Tool](#choosing-a-tool)
- [Submit a Tool](#submit-a-tool)
- [Contributing](#contributing)

## Maintainer Disclosure

This list is maintained by the team behind [DaqSense](https://www.daqsense.com/) and [Serial Logging CLI](https://github.com/DaqSense/serial-logging-cli). Those projects are included in the relevant categories below and should be evaluated by the same practical criteria as every other listed tool. Commercial, community, and open-source alternatives are included to keep the directory useful beyond the maintainer's own projects.

## Serial Monitors and Terminals

- [CoolTerm](https://freeware.the-meiers.org/) - Simple cross-platform serial terminal for hobbyists and professionals. Useful for saving received data from microcontrollers, instruments, and USB serial devices.
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) - Classic terminal client for Windows and Unix with serial support and session logging.
- [Tera Term](https://teratermproject.github.io/index-en.html) - Open-source Windows terminal emulator with serial connections, logging, and macro automation.
- [RealTerm](https://realterm.sourceforge.io/) - Engineering-focused serial and TCP terminal for capturing, controlling, and debugging binary or difficult serial streams.
- [SerialTT](https://github.com/train7-chw/SerialTT) - Free, portable Windows serial monitor and debugging suite with timestamp logging, 24-bit ANSI, 24 macros with auto-CRC, Modbus RTU, record/replay, 4-channel live CSV/Regex plotting, CRC analyzer, and 4-port logic/timing analyzer.
- [tio](https://github.com/tio/tio) - Simple TTY terminal I/O tool for serial devices.
- [picocom](https://github.com/npat-efault/picocom) - Minimal dumb-terminal program for serial ports.
- [minicom](https://salsa.debian.org/minicom-team/minicom) - Menu-driven serial communication program commonly used on Linux.
- [GNU Screen](https://www.gnu.org/software/screen/) - Terminal multiplexer that can also connect to serial devices and log output.
- [moserial](https://wiki.gnome.org/Apps/Moserial) - GTK serial terminal for the GNOME desktop.

## CSV Loggers and Data Capture Tools

- [DaqSense Download](https://www.daqsense.com/download/) - Preview release for USB serial logging, raw capture, parser rules, parsed CSV exports, and saved profiles.
- [just_another_serial_logger](https://github.com/aleksandrbazhin/just_another_serial_logger) - Serial monitor for plotting and logging data to CSV.
- [StreamLog](https://github.com/Abhijeetbyte/StreamLog) - Arduino library for formatting serial output as CSV-style logs with labels and timestamps.
- [Data Logger Suite](https://www.dataloggersuite.com/) - Commercial Windows logging suite for serial and other data sources.
- [Advanced Serial Data Logger](https://www.aggsoft.com/serial-data-logger.htm) - Commercial serial data logger with parsing, plugins, and export workflows.
- [Serial Port Logger](https://www.com-port-monitoring.com/rs232-data-logger/) - Free Windows COM port logger for saving serial communication to text files.

## Arduino and Microcontroller Tools

- [Arduino IDE Serial Monitor](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-monitor/) - Built-in monitor for reading and sending serial data during firmware development.
- [Arduino IDE Serial Plotter](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-plotter/) - Built-in plotting view for simple numeric serial output.
- [Arduino CLI Monitor](https://arduino.github.io/arduino-cli/latest/commands/arduino-cli_monitor/) - Command line serial monitor from Arduino CLI.
- [PlatformIO Device Monitor](https://docs.platformio.org/en/latest/core/userguide/device/cmd_monitor.html) - Serial monitor with filters, configurable baud rates, and project integration.
- [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) - Browser API for connecting web apps to serial devices.

## Python Serial Logging

- [pySerial](https://github.com/pyserial/pyserial) - The standard Python package for serial port access.
- [pySerial Documentation](https://pyserial.readthedocs.io/) - API reference and examples for Python serial communication.
- [pyserial-asyncio](https://github.com/pyserial/pyserial-asyncio) - Asyncio support for pySerial-based applications.
- [Pandas](https://pandas.pydata.org/) - Data analysis library often used after logging serial output to CSV.
- [openpyxl](https://openpyxl.readthedocs.io/) - Python library for writing Excel files from serial data.
- [Matplotlib](https://matplotlib.org/) - Plot logged serial data from Python scripts.
- [Plotly](https://plotly.com/python/) - Interactive plots for CSV files and logged serial telemetry.

## Command Line Tools

- [Serial Logging CLI](https://github.com/DaqSense/serial-logging-cli) - Open-source cross-platform CLI for capturing raw serial output to timestamped text or simple line-based CSV logs.
- [serialport-cli](https://github.com/serialport/node-serialport/tree/main/packages/serialport) - Node SerialPort command line tools for listing ports and interacting with serial devices.
- [Node SerialPort](https://serialport.io/) - JavaScript serial port package for Node.js.
- [socat](http://www.dest-unreach.org/socat/) - Multipurpose relay tool that can connect serial devices, PTYs, TCP sockets, and files.
- [stty](https://www.gnu.org/software/coreutils/manual/html_node/stty-invocation.html) - Configure serial terminal line settings on Unix-like systems.
- [cu](https://man.openbsd.org/cu) - Unix command for connecting to serial lines.

## RS232 and COM Port Tools

- [HHD Free Serial Port Monitor](https://www.hhdsoftware.com/free-serial-port-monitor) - Windows serial monitoring and protocol analysis tool.
- [Eltima Serial Port Monitor](https://www.eltima.com/products/serial-port-monitor/) - Commercial Windows tool for monitoring, filtering, and analyzing serial port activity.
- [Portmon for Windows](https://learn.microsoft.com/en-us/sysinternals/downloads/portmon) - Sysinternals tool for monitoring serial and parallel port activity on older Windows systems.
- [Docklight](https://docklight.de/) - Serial communication testing, scripting, and simulation tool.
- [232Analyzer](https://www.commfront.com/pages/232analyzer-serial-port-protocol-analyzer) - RS232, RS485, and TTL serial protocol analyzer software.

## Visualization and Plotting

- [Serial Studio](https://github.com/Serial-Studio/Serial-Studio) - Open-source telemetry dashboard for visualizing, recording, replaying, and exporting embedded device data.
- [PlotJuggler](https://github.com/facontidavide/PlotJuggler) - Time-series visualization tool often used for robotics and telemetry logs.
- [Teleplot](https://github.com/nesnes/teleplot) - Real-time plotting tool for telemetry sent over serial or UDP-style workflows.
- [Grafana](https://grafana.com/) - Dashboards for time-series data once serial logs are pushed into a database.
- [InfluxDB](https://www.influxdata.com/) - Time-series database commonly paired with serial logging pipelines.
- [LabPlot](https://labplot.kde.org/) - Open-source data visualization and analysis application.

## Excel and Lab Workflows

- [Microsoft Data Streamer for Excel](https://support.microsoft.com/en-us/office/what-is-data-streamer-1d52ffce-261c-4d7b-8017-89e8ee2b806f) - Excel add-in for streaming data from microcontrollers and other sources.
- [NI LabVIEW](https://www.ni.com/en/shop/labview.html) - Graphical test, measurement, and automation environment with serial and instrument support.
- [MATLAB Serial Communication](https://www.mathworks.com/help/matlab/serial-port-devices.html) - MATLAB tools for reading and writing serial port data.
- [Octave Instrument Control](https://octave.sourceforge.io/instrument-control/) - GNU Octave package for serial, TCP, UDP, and instrument control.
- [Node-RED](https://nodered.org/) - Flow-based tool that can collect serial data and route it to files, dashboards, databases, or APIs.

## Hardware and Protocol Helpers

- [FTDI USB-Serial Bridges](https://ftdichip.com/products/) - USB-to-serial chips and cables commonly used for UART, RS232, and RS485 workflows.
- [SparkFun Serial Basic](https://www.sparkfun.com/sparkfun-serial-basic-breakout-ch340c-and-usb-c.html) - USB-to-serial breakout for embedded development.
- [Adafruit USB to TTL Serial Cable](https://www.adafruit.com/product/954) - USB TTL serial cable for microcontrollers and debug ports.
- [Saleae Logic Analyzers](https://www.saleae.com/) - Logic analyzers with serial protocol decoding for debugging UART and other buses.
- [sigrok](https://sigrok.org/) - Open-source signal analysis suite with protocol decoding support.
- [PulseView](https://sigrok.org/wiki/PulseView) - GUI for sigrok-supported logic analyzers.
- [RS485 Design Guide](https://www.ti.com/lit/an/slla272d/slla272d.pdf) - Texas Instruments guide for RS485 design considerations.

## Tutorials and Guides

- [Serial Terminal Basics](https://learn.sparkfun.com/tutorials/terminal-basics/all) - SparkFun guide covering serial terminals and common setup tasks.
- [Arduino Data Logger Options](https://www.baldengineer.com/arduino-data-logger-options.html) - Practical overview of serial monitor alternatives, SD cards, PuTTY, screen, MQTT, and Python.
- [Capture Data From Arduino to CSV File Using PySerial](https://www.instructables.com/Capture-Data-From-Arduino-to-CSV-File-Using-PySeri/) - Beginner project for logging Arduino serial output to CSV with Python.
- [Serial Port Datalogging to a CSV file on Linux using Arduino Uno and Python](https://www.xanthium.in/serial-port-data-acquisition-system-logs-csv-file-linux-arduino-and-python) - Linux-focused Arduino and Python CSV logging tutorial.
- [Using Serial Logs Effectively](https://dev.blues.io/blog/blues-university-using-serial-logs-effectively/) - Embedded serial logging concepts and debugging practices.
- [Arduino Forum: Export Serial Monitor Data to CSV or TXT](https://forum.arduino.cc/t/how-to-export-data-from-arduino-serial-monitor-to-a-csv-or-txt-file/354651) - Community discussion with practical alternatives.

## Choosing a Tool

| Need | Good starting points |
| --- | --- |
| Quick Arduino output capture | CoolTerm, PuTTY, Tera Term, Arduino CLI Monitor |
| CSV export with parsing | DaqSense, Serial Studio, pySerial scripts |
| Binary serial debugging | RealTerm, Saleae, PulseView, sigrok |
| Long unattended logs | DaqSense, Tera Term logging, Data Logger Suite, Python scripts |
| Real-time plots | Serial Studio, Arduino Serial Plotter, PlotJuggler, Teleplot |
| Excel handoff | DaqSense CSV exports, Microsoft Data Streamer, openpyxl |
| Linux terminal workflow | tio, picocom, minicom, screen, socat |
| RS232/RS485 troubleshooting | RealTerm, Docklight, Eltima Serial Port Monitor, 232Analyzer |

## Submit a Tool

Missing a serial monitor, CSV logger, RS232 utility, pySerial script, Arduino tool, or lab logging resource?

- Open an issue with the resource name, link, platform, and what it logs.
- Open a pull request if you already know which section it belongs in.
- Keep descriptions neutral and useful so the list stays easy to trust.

## Contributing

Suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Good additions usually include:

- A working project or product page.
- A short description of what the tool does.
- Supported platforms when relevant.
- Whether it logs raw text, parsed CSV, binary data, charts, or full sessions.

## Related Search Terms

serial data logger, USB serial data logger, Arduino CSV logger, Arduino serial monitor to CSV, RS232 data logger, COM port logger, serial monitor with timestamp, pySerial CSV logging, serial plotter, UART logger, embedded telemetry logger, lab data logging software.
