# JPing

JPing is a lightweight Windows desktop application for checking the reachability and response time of an IP address or host. It can send ICMP echo requests or measure TCP connection time, making it useful for quick connectivity checks and simple availability monitoring.

![JPing application interface](Images/JPing.JPG)

## Features

- Probe an IP address or host using **ICMP** or **TCP**.
- Use standard ICMP settings or configure a custom timeout and packet size.
- Specify the target port for TCP connectivity checks.
- Run checks continuously, for a fixed number of attempts, or for a specified number of minutes.
- Run probes at roughly one-second intervals.
- Display minimum, maximum, and average response times for successful probes.
- Write run events and failed probes to a `JPingLog.txt` file in a folder you choose.

## How it works

### ICMP mode

JPing sends an ICMP echo request to the target. With custom settings enabled, you can enter the timeout in milliseconds and the packet size in bytes. Successful replies are included in the response-time statistics; unsuccessful replies are written to the log.

### TCP mode

JPing attempts to open a TCP connection to the target and port. The time required to establish a successful connection is used for the response-time statistics. Connection errors, such as a refused connection or an unreachable host, are recorded in the log.

### Run modes

| Mode | Behavior |
| --- | --- |
| **Do not stop** | Continues until you select **Stop**. |
| **Number of pings** | Stops after the requested number of probe attempts. |
| **Minutes** | Stops after the requested duration. |

## Requirements

- Windows
- [.NET Framework 4.6.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net461) or later compatible runtime
- Visual Studio with the **.NET desktop development** workload, if building from source

## Build and run

1. Open [JPing.sln](JPing/JPing.sln) in Visual Studio.
2. Restore any required Visual Studio components if prompted.
3. Select **Build > Build Solution**.
4. Start the application with **Debug > Start Without Debugging** or run the generated executable from `JPing/JPing/bin/<Configuration>/`.

## Usage

1. Enter the target IP address or host name.
2. Choose **ICMP** or **TCP**.
   - For ICMP, choose the default settings or enter a custom timeout and packet size.
   - For TCP, enter the target port.
3. Choose how long the check should run: continuously, by number of attempts, or by minutes.
4. Select a log folder. JPing creates `JPingLog.txt` in that folder.
5. Select **Start**. Use **Stop** to end a continuous run early.
6. Review the successful-response statistics in the application and failures in the log file.

## Logging

At the start of each run, JPing replaces any existing `JPingLog.txt` in the selected folder. The log uses UTC timestamps and includes start/stop entries as well as errors and unsuccessful probe results. Keep this in mind if you need to preserve a previous run's log.

Example entries:

```text
11/27/2026 6:30:00 PM | Started
11/27/2026 6:30:05 PM | Ping example.com returned: TimedOut
11/27/2026 6:31:00 PM | Stoped
```

## Project structure

- [JPing/](JPing/) - Visual Studio solution and Windows Forms project.
- [Form.cs](JPing/JPing/Form.cs) - Probe execution, logging, validation, and statistics.
- [Form.Designer.cs](JPing/JPing/Form.Designer.cs) - Windows Forms interface layout.
- [Images/JPing.JPG](Images/JPing.JPG) - Application screenshot used above.

## Notes

- This tool is intended for systems and network endpoints you are authorized to test.
- TCP mode measures connection-establishment time; it does not send application-level data after connecting.
- Statistics include successful probes only.
