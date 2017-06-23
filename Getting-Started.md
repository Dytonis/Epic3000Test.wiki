# Setting things up

---------------

e3kdrv.dll requires that you also reference three other libraries: System.Drawing, Interop.POSPrinter.dll and AxInterop.POSPrinter.dll.

Calling `InitializePrinter()` doesn't have to be done first but _must_ be done before sending the command with `SendBuffer()`.

----

### void InitializePrinter(string port = "USB001")
Initializes the POSPrinter object for the Epic3000. The port is the specific USB/Serial port that it is connected to. You can use a program like PJTerminal to figure that out.

### void SendBuffer()
Sends the current command buffer to the printer. This will cause the printer to perform the desired functions.

### void SendBufferAndClear()
Sends the current command buffer to the printer and then clears it.

### void ClearBuffer()
Clears the current command buffer.

### void AppendBufferRaw(byte[] bytes), void AppendBufferRaw(int[] ints)
Appends the current command buffer with the provided ints or bytes.

### void SetBuffer(byte[] bytes)
Overwrites the current command buffer with the provided bytes.

### byte[] GetBuffer()
Returns the current command buffer.


## InitializePrinter() and SendBuffer() example C#/.NET 4.6

    using e3kdrv;
    using System.Drawing;

    public void Main()
    {
        Epic3000.InitializePrinter("USB001");
        //Commands
        Epic3000.SendBuffer();
    }