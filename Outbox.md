 rpc Outbox (InputCartable) returns (OutputCartable);
* rpc General Info

| Title               | Value           |
| ---                 |      ---        |
| Broker Name         | Outbox          |
| Brocker Server Name | localhost:5000  |

* Grpc Messages

| Title | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
| --- | --- |
| Request Message Class Name  | InputCartable |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
| Request Message             | {string id = 1;string reference_custom_index_id = 2;} |
| Response Message Class Name | OutputCartable |
| Response Message            | {string id = 1;google.protobuf.Timestamp reference_started_at = 2;repeated CustomIndexTicker tickers = 3;float dpix_quantity = 4;float dpix_quantity_change = 5;float dpix_quantity_maximum = 6;float dpix_quantity_minimum = 7;float pix_quantity = 8;float pix_quantity_change = 9;float pix_quantity_maximum = 10;float pix_quantity_minimum = 11;float equi_dpix_quantity = 12;float equi_dpix_quantity_change = 13;float equi_dpix_quantity_maximum = 14;float equi_dpix_quantity_minimum = 15;float equi_pix_quantity = 16;float equi_pix_quantity_change = 17;float equi_pix_quantity_maximum = 18;float equi_pix_quantity_minimum = 19;float dpix_quantity_change_overall = 20;float pix_quantity_change_overall = 21;float equi_dpix_quantity_change_overall = 22;float equi_pix_quantity_change_overall = 23;float reference_custom_index_coefficient = 24;} |