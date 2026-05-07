# EDIFACT to XML Converter

Java application to convert EDIFACT BAPLIE messages to XML using DFDL schema and Apache Daffodil.

## Features

- Parse EDIFACT messages with DFDL schema
- Convert to well-formed XML
- Support for all key BAPLIE segments
- Error handling and logging
- CLI and programmatic interfaces

## Quick Start

```bash
mvn clean install
java -jar target/edifact-to-xml-converter-1.0.0-jar-with-dependencies.jar \
  --input pasted2.txt \
  --output pasted2.xml
```

## License

MIT
