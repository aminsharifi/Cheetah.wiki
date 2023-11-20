* rpc General Info

| Title               | Value           |
| ---                 |      ---        |
| Broker Name         | gRPC proto3     |
| Brocker Server Name | localhost:5000  |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Service Name  | GetAllByName |
| Request Message Class Name  | TableInfo |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {GRPC_BaseClass TableInput = 1;repeated GRPC_BaseClass TableOutput = 2;GRPC_BaseClass OutputState = 3;} |
| Response Message Class Name | TableInfo |
| Response Message            | {GRPC_BaseClass TableInput = 1;repeated GRPC_BaseClass TableOutput = 2;GRPC_BaseClass OutputState = 3;} |