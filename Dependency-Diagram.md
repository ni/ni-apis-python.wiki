```mermaid
graph RL
    ni.protobuf.types --> nitypes
    ni-grpc-extensions
    ni.grpcdevice.v1.proto
    ni.datamonikers.v1.proto
    ni.datamonikers.v1.client --> ni.datamonikers.v1.proto
    ni.measurementlink.proto
    ni.measurementlink.discovery.v1.proto
    ni.measurementlink.discovery.v1.client --> ni-grpc-extensions
    ni.measurementlink.discovery.v1.client --> ni.measurementlink.discovery.v1.proto
    ni.measurementlink.measurement.v1.proto --> ni.measurementlink.proto
    ni.measurementlink.measurement.v2.proto --> ni.measurementlink.proto
    ni.measurementlink.pinmap.v1.proto
    ni.measurementlink.pinmap.v1.client --> ni.measurementlink.pinmap.v1.proto
    ni.measurementlink.pinmap.v1.client --> ni-grpc-extensions
    ni.measurementlink.pinmap.v1.client --> ni.measurementlink.discovery.v1.client
    ni.measurementlink.pinmap.v1.client --> ni.measurementlink.measurement.v1.proto
    ni.measurementlink.pinmap.v1.client --> ni.measurementlink.measurement.v2.proto
    ni.measurementlink.pinmap.v1.client --> ni.measurementlink.sessionmanagement.v1.client
    ni.measurementlink.sessionmanagement.v1.proto --> nitypes
    ni.measurementlink.sessionmanagement.v1.client --> ni.measurementlink.sessionmanagement.v1.proto
    ni.measurementlink.sessionmanagement.v1.client --> ni.measurementlink.proto
    ni.measurementlink.sessionmanagement.v1.client --> ni.grpcdevice.v1.proto
    ni.measurementlink.sessionmanagement.v1.client --> ni-grpc-extensions
    ni.measurementlink.sessionmanagement.v1.client --> ni.measurementlink.discovery.v1.client
    ni.measurements.data.v1.proto --> ni.datamonikers.v1.proto
    ni.measurements.data.v1.proto --> ni.measurements.metadata.v1.proto
    ni.measurements.data.v1.proto --> ni.protobuf.types
    ni.measurements.data.v1.client --> ni.measurementlink.discovery.v1.client
    ni.measurements.data.v1.client --> ni.datamonikers.v1.proto
    ni.measurements.data.v1.client --> ni.measurements.metadata.v1.proto
    ni.measurements.data.v1.client --> ni.measurements.data.v1.proto
    ni.measurements.metadata.v1.proto
    ni.measurements.metadata.v1.client --> ni.measurements.metadata.v1.proto
    ni.measurements.metadata.v1.client --> ni.measurementlink.discovery.v1.client
    ni.panels.v1.proto
```