# Denis Nikishin · Industrial Automation Engineer

[Русский](https://github.com/Dennis15305) · [Contact](mailto:kin15305@gmail.com)

I build production tracking systems for corrugated board lines. My work spans encoder wiring, PLC programming, operator interfaces and SQL reporting.

## [How much paper went into each order?](https://github.com/Dennis15305/CBPL-RMMS)

[![CBPL-RMMS production line demo](https://raw.githubusercontent.com/Dennis15305/CBPL-RMMS/main/media/cover.jpg)](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4)

[Watch the line in operation · 37 s](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4) · [PLC logic](https://github.com/Dennis15305/CBPL-RMMS/tree/main/03_PLC) · [Server code](https://github.com/Dennis15305/CBPL-RMMS/tree/main/06_Server)

A roll can span several orders, and operators can splice in a new roll midway through an order. I designed separate counters for rolls and orders. Five encoders track paper consumption and a sixth measures finished board. When the operator closes an order on the Weintek panel, the M241 queues all six readings. The collector acknowledges the event after the SQL Server transaction commits.

## [Industrial meter tracking modernization](https://github.com/Dennis15305/Industrial-Meter-Tracking-System-Modernization)

Meter readings over RS-485 and Modbus RTU, operator displays, WinCC supervision and SQL Server history.

**Tools** · AutoCAD Electrical · Modicon M241 · Structured Text · Modbus TCP/RTU · EasyBuilder Pro · WinCC · VBScript · C# · .NET · SQLite · SQL Server
