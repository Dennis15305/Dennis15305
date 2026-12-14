# Denis Nikishin · Industrial Automation Engineer

[Русский](https://github.com/Dennis15305/Dennis15305/blob/main/RU.md) · [Contact](mailto:kin15305@gmail.com)

I build production tracking systems for corrugated board lines. My work spans encoder wiring, PLC programming, operator interfaces and SQL reporting.

## [Tracking paper consumption by production order](https://github.com/Dennis15305/CBPL-RMMS)

[![CBPL-RMMS production line demo](https://raw.githubusercontent.com/Dennis15305/CBPL-RMMS/main/media/cover.jpg)](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4)

[Watch the line in operation · 37 s](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4) · [Electrical drawings](https://github.com/Dennis15305/CBPL-RMMS/tree/main/02_Electrical) · [WinCC](https://github.com/Dennis15305/CBPL-RMMS/tree/main/05_SCADA) · [PLC logic](https://github.com/Dennis15305/CBPL-RMMS/tree/main/03_PLC) · [Server code](https://github.com/Dennis15305/CBPL-RMMS/tree/main/06_Server)

A single roll can span several orders, and operators can splice in a new roll midway through an order. I built separate counters for rolls and orders so that each order captures the paper it actually used.

Five encoders track paper consumption and a sixth measures the length of finished board. When the operator closes an order on the Weintek panel, the M241 queues all six readings. The collector acknowledges the event after the SQL Server transaction commits.

## [Modernizing production length tracking](https://github.com/Dennis15305/Industrial-Meter-Tracking-System-Modernization)

The system collects length readings over Modbus RTU on RS-485, displays live values on operator panels and in WinCC, and stores historical data in SQL Server.

**Tools** · AutoCAD Electrical · Modicon M241 · Structured Text · Modbus TCP/RTU · EasyBuilder Pro · WinCC · VBScript · C# · .NET · SQLite · SQL Server
