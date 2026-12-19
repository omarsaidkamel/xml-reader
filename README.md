# XML Reader — Windows Forms Experiment

An early C# file-processing experiment originally intended to convert XML-like input into plain text. The current source is incomplete and should be explored as a learning project.

## Project layout

- [XML Reader.sln](XML%20Reader.sln): Visual Studio solution.
- [Form1.cs](XML%20Reader/Form1.cs): file-processing and menu handlers.
- [XML Reader.csproj](XML%20Reader/XML%20Reader.csproj): Windows Forms project targeting **.NET Framework 4.0 Client Profile**.

## Open the project

1. Use Windows and Visual Studio with C# desktop support.
2. Open the solution and provide compatible .NET Framework targeting support, or retarget a separate working copy.
3. Review the file-processing handler before running it. It contains an absolute developer-machine path and opens a writer against the same file.
4. Replace the path with a disposable test file only after correcting the handler's read/write loop.

## Current behavior and usage

The form contains clear/exit handlers and an unfinished file operation. The processing loop does not advance `line`, and the code does not yet implement a reliable XML parser or conversion workflow. There is therefore no verified conversion command or output example to promise.

A useful first exploration is opening the form designer and following each menu event back to `Form1.cs`. Do not point the unfinished file handler at valuable input: the writer can truncate the file.

No application screenshot is included. A complete conversion example can be documented after the input handling and parser are implemented.
