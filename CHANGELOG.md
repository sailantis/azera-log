# Changelog

All notable changes to `sailantis/azera-log` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.2] - 2026-11-16

First tagged release. Version numbers follow `sailantis/azera-framework`.

### Added

- Monolog-based logging with Azera-specific extensions: composite file rotation
  (`RollingFileHandler`) and console colouring (`ConsoleFormatter`, `AnsiColorProcessor`).
- Ready-made PSR-14 listeners: `AuthLoggerListener`, `QueueWorkerListener`, `SlowQueryHandler`.
