# Documentation

## Project Structure
Historian is broken up into a simple set of projects:
- `Historian` - The Core Historian objects and some basic loggers
- `Historian.Api` - The Historian Api (how log messages are delivered)
- `Historian.Dashboard` - The Dashboard that allows you to view logs and some simple statistics for the last twelve hours
- `Historian.Loggers.SqlLogger` - A SQL Server logger which uses the Entity Framework
- `Historian.Remote` - Remote Logging, can be used in conjunction with an existing logging framework e.g. log4net
- `Historian.Log4Net` - A log4net wrapper which makes use of `Historian.Remote` to send log messages to an instance of the Historian Api.
- `Historian.Host` - This is a simple Console Application which uses OWIN to self host, both the Api and the Dashboard for testing purposes.

## Documentation
- Getting Started
 - Setting up the Api
 - Setting up the Dashboard
 - Examples
- Sending a Log Message
- Using `Historian.Remote`