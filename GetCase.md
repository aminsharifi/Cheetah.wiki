* rpc General Info

| Title               | Value           |
| ---                 | ---             |
| Broker Name         | gRPC proto3     |
| Broker Server Name  | localhost: 5000 |
| Project Version     | 1.0.15          |
| Service Name        | GetCase         |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | GetCase_Input |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {GRPC_BaseClass Case = 1;} |
| Response Message Class Name | GetCase_Output |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Response Message            | {GRPC_BaseClass Case = 1;GRPC_BaseClassWithName CaseState = 2;GRPC_BaseClassWithName Process = 3;repeated GRPC_Endorsement Endorsements = 4;GRPC_BaseClassWithName OutputState = 5;} |

* Grpc Custom Messages:

| Message Name   | Message Implementation |
| ---            | ---                    |
| GRPC_BaseClass | message GRPC_BaseClass{google.protobuf.Int64Value Id = 1;google.protobuf.Int64Value ERPCode = 2;google.protobuf.Int64Value SortIndex = 3;} |
| GRPC_BaseClassWithName | {google.protobuf.Int64Value Id = 1;google.protobuf.Int64Value ERPCode = 2;google.protobuf.Int64Value SortIndex = 3;google.protobuf.StringValue Name = 4;google.protobuf.StringValue DisplayName = 5;} |
| GRPC_Endorsement | {GRPC_BaseClassWithName Endorsement = 1;repeated GRPC_WorkItem WorkItems = 2;} |
| GRPC_WorkItem | {GRPC_BaseClassWithDate WorkItem = 1;GRPC_BaseClassWithName User = 2;GRPC_BaseClassWithName Tag = 3;GRPC_BaseClassWithName WorkItemState = 4;} |