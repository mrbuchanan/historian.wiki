# Historian

Welcome to Historian, this is intended to be a remote logging tool, to allow multiple applications, and application instances to log to a common repository and to allow that to be searchable, and _eventually_ to apply filters to get reports and notifications of what is going on.

## Genesis

Historian started from a statement by a presenter at [codemania](http://codemania.io/), where he stated that you have absolutely no idea what is going on in your application once it gets off your development box.

He was quite right of course, but this got me thinking about whether or not it would be possible to do logging remotely and to allow you to interact with it in smart ways.

In short, the aim of Historian is as follows:

1. To provide remote logging to a common repository
2. To provide seamless integration with as many existing tools as possible
3. To allow logs to be searchable and filterable
4. To allow developers and maintenance staff to set alerts on a pattern

## [Documentation](./Documentation)
Click the link above to visit the documentation home page.

## Current Status

At the moment, Historian is a work in progress and I am slowly working towards a stable alpha release.

Below is the current feature set:
- Logging
  - Timestamps
  - Choice of logging backends on service side:
    - MemoryLogger
    - MemoryWBackupLogger
    - SqlLogger (*Note, that this should only be used with the HangFire logging option turned on*)
  - log4net Appender (Historian.Log4Net), using Historian.Remote to provide logging to Historian from log4net
- Remote logging (*Historian.Remote*)
- Simple Message format (handles HTML)
- Simple Dashboard allowing you to view messages
  - Overview page, showing an overview of messages logged
  - Graphs showing proportion of messages by kind/severity
  - Throughput graphs for each channel. *Note that this is for the last twelve hours, and shows one line for each category of message received.*
  - View messages for the last day by kind (Debug, Information, Warning, Error and WTF)
  - Reload of selected Channel if page is refreshed.

## Future Plans
- Dashboard:
 - Search all messages received on a channel (inputs present, but functionality not)
 - Pattern Filters:
  - Email Notifications
  - Match number of requests in timeframe and notify
  - Match severity over time and notify