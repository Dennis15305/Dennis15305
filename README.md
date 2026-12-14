# Денис Никишин · Инженер АСУ ТП

**Industrial Automation Engineer** &nbsp; / &nbsp; [English](https://github.com/Dennis15305/Dennis15305/blob/main/EN.md) &nbsp; / &nbsp; [Связаться](mailto:kin15305@gmail.com)

Работаю на производстве гофрокартона. Разрабатываю системы учёта от подключения энкодеров и программирования ПЛК до экранов оператора и отчётов в SQL Server.

## [Сколько бумаги ушло на заказ?](https://github.com/Dennis15305/CBPL-RMMS/blob/main/README_RU.md)

[![Демонстрация системы учёта расхода бумаги](https://raw.githubusercontent.com/Dennis15305/CBPL-RMMS/main/media/cover.jpg)](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4)

**[▶ Видео с линии · 37 с](https://github.com/Dennis15305/CBPL-RMMS/blob/main/media/demo.mp4)** &nbsp; · &nbsp; [Электросхемы](https://github.com/Dennis15305/CBPL-RMMS/tree/main/02_Electrical) &nbsp; · &nbsp; [Код ПЛК](https://github.com/Dennis15305/CBPL-RMMS/blob/main/03_PLC/Blocks/FB_OrderAccounting.st) &nbsp; · &nbsp; [WinCC](https://github.com/Dennis15305/CBPL-RMMS/tree/main/05_SCADA) &nbsp; · &nbsp; [Сервер](https://github.com/Dennis15305/CBPL-RMMS/tree/main/06_Server)

Один рулон может пройти через несколько заказов. И наоборот, бумага на раскате может закончиться посреди заказа. Поэтому в **CBPL-RMMS** я разделил учёт рулонов и заказов.

Пять энкодеров измеряют расход бумаги, шестой — длину готового картона. Когда оператор закрывает заказ на панели Weintek, контроллер сохраняет все шесть показаний. Сервер подтверждает получение только после записи в SQL Server.

## [Модернизация системы учёта метража](https://github.com/Dennis15305/Industrial-Meter-Tracking-System-Modernization)

Сбор показаний по RS-485 и Modbus RTU, отображение на панели оператора и в WinCC, хранение истории в SQL Server.

## С чем работаю

| Уровень | Инструменты |
| --- | --- |
| Датчики и схемы | Энкодеры, фотоэлектрические датчики, AutoCAD Electrical |
| ПЛК и связь | Schneider Electric Modicon M241, Structured Text, Modbus TCP и RTU |
| Панели и диспетчеризация | Weintek, EasyBuilder Pro, Siemens WinCC, VBScript |
| Сервер и данные | C# · .NET · SQLite · SQL Server |
