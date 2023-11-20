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
| Request Message Class Name  | Brief_Request |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {google.protobuf.Int64Value CaseId = 1;google.protobuf.Int64Value  ERPCode = 2;GRPC_BaseClass Process = 3;GRPC_BaseClass CaseState = 4;GRPC_BaseClass OutputState = 5;} |
| Response Message Class Name | DetailOutput_Requests |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Response Message            | {repeated DetailOutput_Request DetailOutput_Request = 1;GRPC_BaseClass OutputState = 2;} |

* Grpc Custom Services:

| Message Name   | Message Implementation |
| ---            | ---                    |
| GRPC_BaseClass | {google.protobuf.Int64Value Id = 1;google.protobuf.Int64Value ERPCode = 2;google.protobuf.StringValue Name = 3;google.protobuf.StringValue DisplayName = 4;google.protobuf.Timestamp CreateTimeRecord = 5; google.protobuf.Timestamp LastUpdatedRecord = 6;} |
| DetailOutput_Request | { google.protobuf.Int64Value  Id = 1; google.protobuf.Int64Value  ERPCode = 2; GRPC_BaseClass Process = 3; GRPC_BaseClass CaseState = 4; repeated GRPC_Assignment Assignments = 5; } |
| GRPC_Assignment | { GRPC_BaseClass Endorsement = 1; repeated GRPC_UserAssignment UserAssignments = 2;} |
| GRPC_UserAssignment | {google.protobuf.Int64Value WorkItemId = 1;google.protobuf.Timestamp LastUpdatedRecord = 2;GRPC_BaseClass User = 3;GRPC_BaseClass Tag = 4;GRPC_BaseClass WorkItemState = 5;} |