* rpc General Info

| Title               | Value           |
| ---                 |      ---        |
| Broker Name         | gRPC proto3     |
| Brocker Server Name | localhost:5000  |
| Service Name        | GetAllByName    |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | TableInfo |
| Request Message             | {GRPC_BaseClass TableInput = 1;repeated GRPC_BaseClass TableOutput = 2;GRPC_BaseClass OutputState = 3;} |
| Response Message Class Name | TableInfo |
| Response Message            | {GRPC_BaseClass TableInput = 1;repeated GRPC_BaseClass TableOutput = 2;GRPC_BaseClass OutputState = 3;} |

* Grpc Custom Services:

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Service Name       | Brief_Request |
| Message            | {google.protobuf.Int64Value CaseId = 1;google.protobuf.Int64Value  ERPCode = 2;GRPC_BaseClass Process = 3;GRPC_BaseClass CaseState = 4;GRPC_BaseClass OutputState = 5;} |