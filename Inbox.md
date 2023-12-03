* rpc General Info

| Title               | Value           |
| ---                 | ---             |
| Broker Name         | gRPC proto3     |
| Broker Server Name  | localhost: 5000 |
| Project Version     | 1.0.15          |
| Service Name        | Inbox           |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | Cartable_Input |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {google.protobuf.Int64Value PageNumber = 1;google.protobuf.Int64Value PageSize  = 2;google.protobuf.Int64Value TotalItems  = 3;GRPC_BaseClass Assignee = 4;GRPC_BaseClass CaseState = 5;GRPC_BaseClass Process = 6;google.protobuf.Int64Value CaseId  = 7;google.protobuf.Int64Value WorkItemId  = 8;} |
| Response Message Class Name | Cartable_Output |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Response Message            | {google.protobuf.Int64Value PageNumber = 1;google.protobuf.Int64Value PageSize  = 2;google.protobuf.Int64Value TotalItems  = 3;GRPC_BaseClass Assignee = 4;GRPC_BaseClass CaseState = 5;GRPC_BaseClass Process = 6;repeated RecordCartable RecordCartables = 7;GRPC_BaseClass OutputState = 8;} |

* Grpc Custom Messages:

| Message Name   | Message Implementation |
| ---            | ---                    |
| GRPC_BaseClass | {google.protobuf.Int64Value Id = 1;google.protobuf.Int64Value ERPCode = 2;google.protobuf.StringValue Name = 3;google.protobuf.StringValue DisplayName = 4;google.protobuf.Timestamp CreateTimeRecord = 5; google.protobuf.Timestamp LastUpdatedRecord = 6;} |
| RecordCartable | { GRPC_BaseClass D_Tag = 1; GRPC_BaseClass Requestor  = 2; google.protobuf.Int64Value CaseId  = 3; google.protobuf.Int64Value WorkItemId  = 4; google.protobuf.Timestamp CreateDate  = 5; google.protobuf.Timestamp RecieveDate = 6; GRPC_BaseClass Process = 7; GRPC_BaseClass Task = 8; GRPC_BaseClass CaseState = 9; repeated GRPC_BaseClass ValidUserActions = 10; google.protobuf.StringValue Summary = 11; google.protobuf.Int64Value ERPCode = 12; GRPC_BaseClass WorkItem  = 13; } |