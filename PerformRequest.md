* rpc General Info

| Title               | Value           |
| ---                 | ---             |
| Broker Name         | gRPC proto3     |
| Broker Server Name  | localhost: 5000 |
| Project Version     | 1.0.15          |
| Service Name        | PerformRequest  |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | PerformRequest_Input |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {GRPC_BaseClass WorkItem = 1;repeated Condition Conditions = 2;} |
| Response Message Class Name | PerformRequest_Output |
| Response Message            | {GRPC_BaseClass Case = 1;GRPC_BaseClass Process = 2;GRPC_BaseClass CaseState = 3;GRPC_BaseClassWithName OutputState = 4;} |

* Grpc Custom Messages:

| Message Name   | Message Implementation |
| ---            | ---                    |
| GRPC_BaseClass | {google.protobuf.Int64Value Id = 1;google.protobuf.Int64Value ERPCode = 2;google.protobuf.StringValue Name = 3;google.protobuf.StringValue DisplayName = 4;google.protobuf.Timestamp CreateTimeRecord = 5; google.protobuf.Timestamp LastUpdatedRecord = 6;} |
| Condition      | { GRPC_BaseClass Tag = 1; GRPC_BaseClass Operand = 2; google.protobuf.StringValue Value = 3; GRPC_BaseClass User = 4; GRPC_BaseClass Base = 5;} |