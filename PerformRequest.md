* rpc General Info

| Title               | Value           |
| ---                 |      ---        |
| Broker Name         | gRPC proto3     |
| Brocker Server Name | localhost:5000  |
| Service Name        | PerformRequest  |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | Perform_Input_Request |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | { google.protobuf.Int64Value WorkItemId = 1; repeated Condition Conditions = 2; } |
| Response Message Class Name | Brief_Request |
| Response Message            | {google.protobuf.Int64Value CaseId = 1;google.protobuf.Int64Value  ERPCode = 2;GRPC_BaseClass Process = 3;GRPC_BaseClass CaseState = 4;GRPC_BaseClass OutputState = 5;} |

* Grpc Custom Services:

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Service Name       | Brief_Request |
| Message            | {google.protobuf.Int64Value CaseId = 1;google.protobuf.Int64Value  ERPCode = 2;GRPC_BaseClass Process = 3;GRPC_BaseClass CaseState = 4;GRPC_BaseClass OutputState = 5;} |