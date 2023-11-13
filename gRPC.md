
# Cheetah gRPC!

**Cheetah** use gRPC with proto3 for API
you can use this API for communication between Cheetah and your application.

## Installation
You can Install Cheetah gRPC via:

> `docker pull ghcr.io/aminsharifi/cheetah.grpc:latest`

or via the links provided below:

https://github.com/aminsharifi/Cheetah/pkgs/container/cheetah.grpc


## Request.proto

    syntax = "proto3";
    
    import "google/protobuf/timestamp.proto";
    import "google/protobuf/wrappers.proto";
    
    option csharp_namespace = "Cheetah_GrpcService";
    
    package greet;
    
    
    // The greeting service definition.
    service Request {
      // Sends a greeting
      rpc CreateRequest (Create_Input_Request) returns (Brief_Request);
      rpc PerformRequest (Perform_Input_Request) returns (Brief_Request);
      rpc GetCase (Brief_Request) returns (DetailOutput_Requests);
      rpc Inbox (InputCartable) returns (OutputCartable);
      rpc Outbox (InputCartable) returns (OutputCartable);
      rpc GetAllByName (TableInfo) returns (TableInfo);
      rpc Sync(TableInfo) returns (TableInfo);
    }
    
    message TableInfo
    {
        GRPC_BaseClass TableInput = 1;
        repeated GRPC_BaseClass TableOutput = 2;
        GRPC_BaseClass OutputState = 3;
    }
    message InputCartable
    {
        google.protobuf.Int64Value PageNumber = 1;
        google.protobuf.Int64Value PageSize  = 2;
        google.protobuf.Int64Value TotalItems  = 3;
        GRPC_BaseClass Assignee = 4;
        GRPC_BaseClass CaseState = 5;
        GRPC_BaseClass Process = 6;
    }
    message OutputCartable
    {
        google.protobuf.Int64Value PageNumber = 1;
        google.protobuf.Int64Value PageSize  = 2;
        google.protobuf.Int64Value TotalItems  = 3;
        GRPC_BaseClass Assignee = 4;
        GRPC_BaseClass CaseState = 5;
        GRPC_BaseClass Process = 6;
        repeated RecordCartable RecordCartables = 7;
        GRPC_BaseClass OutputState = 8;
    }
    
    message RecordCartable
    {    
        GRPC_BaseClass D_Tag = 1;
        GRPC_BaseClass Requestor  = 2;
        google.protobuf.Int64Value CaseId  = 3;
        google.protobuf.Int64Value WorkItemId  = 4;
        google.protobuf.Timestamp CreateDate  = 5;
        google.protobuf.Timestamp RecieveDate = 6;
        GRPC_BaseClass Process = 7;
        GRPC_BaseClass Task = 8;
        GRPC_BaseClass CaseState = 9;
        repeated GRPC_BaseClass ValidUserActions = 10;
        google.protobuf.StringValue Summary = 11;
        google.protobuf.Int64Value ERPCode = 12;
    }
    
    message Brief_Request
    {
        google.protobuf.Int64Value CaseId = 1;
        google.protobuf.Int64Value  ERPCode = 2;
        GRPC_BaseClass Process = 3;
        GRPC_BaseClass CaseState = 4;
        GRPC_BaseClass OutputState = 5;
    }
    
    message Create_Input_Request
    {     
         google.protobuf.Int64Value  ERPCode = 1;
         GRPC_BaseClass Creator = 2;
         GRPC_BaseClass Requestor = 3;
         GRPC_BaseClass Process = 4;
         repeated Condition Conditions = 5;
    }
    
    message Condition
    {   
        GRPC_BaseClass Tag = 1;
        GRPC_BaseClass Operand = 2;
        google.protobuf.StringValue Value = 3;
        GRPC_BaseClass User = 4;
        GRPC_BaseClass Base = 5;
    }
    
    message Perform_Input_Request
    {
         google.protobuf.Int64Value WorkItemId = 1;
         repeated Condition Conditions = 2;
    }
    
    message DetailOutput_Requests
    {
        repeated DetailOutput_Request DetailOutput_Request = 1;
        GRPC_BaseClass OutputState = 2;
    }
    message DetailOutput_Request
    {
        google.protobuf.Int64Value  Id = 1;
        google.protobuf.Int64Value  ERPCode = 2;
        GRPC_BaseClass Process = 3;
        GRPC_BaseClass CaseState = 4;
        repeated GRPC_Assignment Assignments = 5;
    }
    
    message GRPC_Assignment
    {
        GRPC_BaseClass Endorsement = 1;
        repeated GRPC_UserAssignment UserAssignments = 2;
    }
    
    message GRPC_UserAssignment
    {
        google.protobuf.Int64Value WorkItemId = 1;
        google.protobuf.Timestamp LastUpdatedRecord = 2;
        GRPC_BaseClass User = 3;
        GRPC_BaseClass Tag = 4;
        GRPC_BaseClass WorkItemState = 5;
    }
    
    message GRPC_BaseClass
    {
        google.protobuf.Int64Value Id = 1;
        google.protobuf.Int64Value ERPCode = 2;
        google.protobuf.StringValue Name = 3;
        google.protobuf.StringValue DisplayName = 4;
    }

## Program.cs

    var builder = WebApplication.CreateBuilder(args);
    
    if (builder.Environment.IsProduction())
    {
        builder.WebHost.ConfigureKestrel(serverOptions =>
        {
            serverOptions.ListenAnyIP(1989, cfg => { cfg.Protocols = HttpProtocols.Http2; });
            serverOptions.ListenAnyIP(1990, cfg => { cfg.Protocols = HttpProtocols.Http1; });
        });
        builder.Host.ConfigureAppConfiguration((_, config) => { config.Sources.Clear(); });
        builder.Configuration.AddConsul(Environment.GetEnvironmentVariable("Key_Consul") ?? string.Empty,
            options =>
            {
                options.ConsulConfigurationOptions =
                    cco =>
                    {
                        cco.Address =
                            new Uri(Environment.GetEnvironmentVariable("Address_Consul") ?? string.Empty);
                        cco.Token = Environment.GetEnvironmentVariable("Token_Consul");
                    };
                options.Optional = true;
                options.PollWaitTime = TimeSpan.FromSeconds(5);
                options.ReloadOnChange = true;
            });
    }
    
    #region Serilog
    builder.Host.UseSerilog((context, configuration) =>
        configuration.ReadFrom.Configuration(context.Configuration));
    #endregion
    
    
    var provider = builder.Configuration.GetValue("Provider", "Npgsql");
    
    if (provider is "Npgsql")
    {
        AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);
    
        builder.Services.AddDbContext<ApplicationDbContext>(
            b => b.UseLazyLoadingProxies()
            .UseNpgsql(builder.Configuration.GetConnectionString("Npgsql")
            , x => x.MigrationsAssembly("Cheetah.Infrastructure.Persistence.Providers.Npgsql")
            ),
            ServiceLifetime.Transient
            );
    }
    else
    {
        builder.Services.AddDbContext<ApplicationDbContext>(
            b => b.UseLazyLoadingProxies()
            .UseSqlServer(builder.Configuration.GetConnectionString("SQLServer"),
            x => x.MigrationsAssembly("Cheetah.Infrastructure.Persistence.Providers.SqlServer")),
            ServiceLifetime.Transient
            );
    }
    
    builder.Services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies());
    builder.Services.AddScoped(typeof(ITableCRUD), typeof(TableCRUD));
    builder.Services.AddScoped(typeof(IWorkItem), typeof(WorkItem));
    builder.Services.AddScoped(typeof(ISync), typeof(Sync));
    builder.Services.AddScoped(typeof(ICartable), typeof(Cartable));
    builder.Services.AddScoped(typeof(ICopyClass), typeof(CopyClass));
    
    //builder.Services.AddGrpc();
    
    builder.Services.AddGrpc(options =>
    {
        {
            options.Interceptors.Add<ServerLoggerInterceptor>();
            options.EnableDetailedErrors = true;
        }
    });
    
    
    
    builder.Services.AddTransient<ExceptionMiddleware>();
    var app = builder.Build();
    
    // Configure the HTTP request pipeline.
    app.MapGrpcService<GreeterService>();
    app.MapGrpcService<RequestService>();
    app.UseSerilogRequestLogging();
    app.UseMiddleware<ExceptionMiddleware>();
    app.MapGet("/health", () => Results.Ok());
    app.Run();
