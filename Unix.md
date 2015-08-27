# Termios

* structure for executing input/output operations
* change the baud rate:
  * modify `Cflag` attribute
  * assign the rate to `Ispeed` and `Ospeed` attributes
* stopbit, databit and parity are applied by modifying the `Cflag` attribute

# IOCTL

* actually applies the changes to the file
* requires an open file descriptor, a request code number and a pointer to data as parameters
* request code for applying the changes is `syscall.TCSETS`
     * this sets the current serial port settings
* the data arguments is the actual termios structure
     * it holds all parameter for the serial port communication

* `IOCTL` can also be used to flush the IO
* therefore the request code ist `syscall.TCIOFLUSH`
     * this causes the I/O to discard not transmitted and unread data
* data in this case would be 0