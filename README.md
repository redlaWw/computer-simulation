This is a simple simulation of a 16-bit computer in Excel.  Each bit is represented by a cell containing `TRUE` or `FALSE`, and logic is implemented using cell formulae.

The spreadsheet uses iterative calculations for statefulness, so you will need to enable iterative calculation to run it.  You shouldn't need to set the iteration count high, since iterations are strictly bounded.  I haven't tested whether 1 or 2 work, but 10 should be more than enough.

The sheet is macro enabled because it uses some macros to make running the computer more convenient.  It still works without macros (that was part of the point - no logic is implemented using macros), but you'll need to toggle the clock on and off manually by changing its cell in order to run programs.
