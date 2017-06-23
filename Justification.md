# Justification
-----

Justification will affect all following commands added to the buffer, excluding barcodes, which will always be centered.

-----

### SetLeftJustify()
Aligns all following text and image commands to the left.

### SetCenterJustify()
Aligns all following text and image commands to the center.

### SetRightJustify()
Aligns all following text and image commands to the right.

## Justification example C#/.NET 4.6
    using e3kdrv;
    using System.Drawing;

    public void Main()
    {
        Epic3000.InitializePrinter("USB001");
        Epic3000.SetCenterJustify();
        //Everything following will be aligned center
        //Commands
        Epic3000.SetRightJustify();
        //This overwrites the previous justify command and will make all following commands aligned to the right.
    }