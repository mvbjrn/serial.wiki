# DCB structure

* [DCB structure](https://msdn.microsoft.com/en-us/library/windows/desktop/aa363214(v=vs.85).aspx) - Defines the control setting for a serial communications device.

# kernel32.dll

* [SetCommState](https://msdn.microsoft.com/en-us/library/windows/desktop/aa363436(v=vs.85).aspx) - Configures a communications device according to the specifications in a device-control block (a DCB structure). The function reinitializes all hardware and control settings, but it does not empty output or input queues.
* [SetCommTimeouts] (https://msdn.microsoft.com/en-us/library/windows/desktop/aa363437(v=vs.85).aspx) - Sets the time-out parameters for all read and write operations on a specified communications device.
* [SetCommMask] (https://msdn.microsoft.com/en-us/library/windows/desktop/aa363435(v=vs.85).aspx) - Specifies a set of events to be monitored for a communications device.
* [SetupComm] (https://msdn.microsoft.com/en-us/library/windows/desktop/aa363439(v=vs.85).aspx) - Initializes the communications parameters for a specified communications device.
* [GetOverlappedResult] (https://msdn.microsoft.com/en-us/library/windows/desktop/ms683209(v=vs.85).aspx) - Retrieves the results of an overlapped operation on the specified file, named pipe, or communications device. 
* [CreateEventW] (https://msdn.microsoft.com/en-us/library/windows/desktop/ms682396(v=vs.85).aspx) - Creates or opens a named or unnamed event object.
* [ResetEvent] (https://msdn.microsoft.com/en-us/library/windows/desktop/ms685081(v=vs.85).aspx) - Sets the specified event object to the nonsignaled state
* [PurgeComm] (https://msdn.microsoft.com/en-us/library/windows/desktop/aa363428(v=vs.85).aspx) - Discards all characters from the output or input buffer of a specified communications resource. It can also terminate pending read or write operations on the resource.
* [FlushFileBuffers] (https://msdn.microsoft.com/en-us/library/windows/desktop/aa364439(v=vs.85).aspx) - Flushes the buffers of a specified file and causes all buffered data to be written to a file.