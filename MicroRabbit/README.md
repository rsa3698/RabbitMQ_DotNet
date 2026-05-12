# MicroRabbit - Microservices Architecture with RabbitMQ

A comprehensive microservices application built with .NET 8.0, demonstrating asynchronous communication between services using RabbitMQ as a message broker.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Technologies](#technologies)
- [Setup & Installation](#setup--installation)
- [Running the Application](#running-the-application)
- [Debugging](#debugging)
- [API Documentation](#api-documentation)
- [Workflow](#workflow)
- [RabbitMQ Integration](#rabbitmq-integration)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)

---

## 🎯 Project Overview

**MicroRabbit** is a distributed microservices system that demonstrates:

- **Microservices Architecture**: Separated concerns across multiple services
- **Asynchronous Communication**: Event-driven architecture using RabbitMQ
- **CQRS Pattern**: Command Query Responsibility Segregation
- **MediatR**: In-process messaging for commands and queries
- **Entity Framework Core 9.0**: Database access with migrations
- **ASP.NET Core 8.0**: Modern web framework

### Key Features
- Account management (Banking Service)
- Money transfers between accounts (Transfer Service)
- Event-driven asynchronous processing
- Web UI for transfer operations
- RESTful APIs with Swagger documentation
- Durable message queues with RabbitMQ

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    MicroRabbit System                        │
└─────────────────────────────────────────────────────────────┘

┌──────────────────┐
│   MVC Web App    │──────────┐
│  (UI - Port 3268)│          │
└──────────────────┘          │
                              ▼
                    ┌─────────────────────┐
                    │   Banking API       │
                    │  (Port 3266/3272)   │
                    │                     │
                    │  - Create Account   │
                    │  - Get Accounts     │
                    │  - Initiate Transfer│
                    └─────────────────────┘
                              │
                              │ (Publishes Event)
                              ▼
                    ┌─────────────────────┐
                    │   RabbitMQ Broker   │
                    │  (Message Queue)    │
                    │  Queue: Event Name  │
                    └─────────────────────┘
                              │
                              │ (Subscribes to Event)
                              ▼
                    ┌─────────────────────┐
                    │   Transfer API      │
                    │  (Port 3269/3275)   │
                    │                     │
                    │  - Process Transfer │
                    │  - Log Transfer     │
                    │  - Update Status    │
                    └─────────────────────┘

Database Layer:
┌──────────────────────┐  ┌──────────────────────┐
│    BankingDB         │  │    TransferDB        │
│  (LocalDB)           │  │  (LocalDB)           │
│  - Accounts          │  │  - TransferLogs      │
└──────────────────────┘  └──────────────────────┘
```

### Service Communication Flow

1. **User Interface** → Submits transfer request via MVC Web App
2. **Banking API** → Receives request, validates, creates command
3. **MediatR** → Routes command to handler (in-process)
4. **Domain Events** → Creates TransferCreatedEvent
5. **RabbitMQ Bus** → Publishes event to queue
6. **Transfer API** → Subscribes and receives event
7. **Event Handler** → Processes transfer, logs to database
8. **Response** → Returns success/error to user

---

## 📋 Prerequisites

### Required Software

- **.NET 8.0 SDK** - [Download](https://dotnet.microsoft.com/download/dotnet/8.0)
- **SQL Server LocalDB** - [Download](https://www.microsoft.com/en-us/sql-server/sql-server-express) (comes with Visual Studio)
- **RabbitMQ Server** - [Download](https://www.rabbitmq.com/download.html) or use Docker
- **Git** - Version control

### Optional Tools

- **Visual Studio 2022** or **VS Code** - Code editor
- **SQL Server Management Studio** - Database management
- **Postman** - API testing
- **Docker** - Container platform

### System Requirements

- Windows 10/11 or Linux/macOS
- Minimum 4GB RAM
- 2GB free disk space

---

## 📁 Project Structure

```
MicroRabbit/
│
├── MicroRabbit.Banking.Api/              # Banking API Service
│   ├── Controllers/                      # API endpoints
│   ├── Startup.cs                        # Service configuration
│   ├── Program.cs                        # Application entry point
│   ├── Properties/
│   │   └── launchSettings.json           # Port configuration
│   └── appsettings.json
│
├── MicroRabbit.Banking.Data/             # Banking Data Access Layer
│   ├── Context/
│   │   ├── BankingDbContext.cs           # EF Core DbContext
│   │   └── BankingDbContextFactory.cs    # Design-time factory
│   ├── Migrations/                       # Database migrations
│   └── Repository/
│
├── MicroRabbit.Banking.Domain/           # Banking Business Logic
│   ├── Commands/                         # CQRS commands
│   ├── CommandHandlers/                  # Command handlers
│   ├── Events/                           # Domain events
│   ├── Models/                           # Domain models
│   └── Interfaces/
│
├── MicroRabbit.Banking.Application/      # Banking Application Services
│   ├── Services/                         # Application logic
│   └── Interfaces/
│
├── MicroRabbit.Transfer.Api/             # Transfer API Service
│   ├── Controllers/                      # API endpoints
│   ├── Startup.cs
│   ├── Program.cs
│   └── appsettings.json
│
├── MicroRabbit.Transfer.Data/            # Transfer Data Access Layer
│   ├── Context/
│   │   ├── TransferDbContext.cs
│   │   └── TransferDbContextFactory.cs
│   ├── Migrations/
│   └── Repository/
│
├── MicroRabbit.Transfer.Domain/          # Transfer Business Logic
│   ├── Commands/
│   ├── CommandHandlers/
│   ├── Events/
│   ├── EventHandlers/                    # Event handlers (RabbitMQ)
│   ├── Models/
│   └── Interfaces/
│
├── MicroRabbit.Transfer.Application/     # Transfer Application Services
│   ├── Services/
│   └── Interfaces/
│
├── MicroRabbit.Infra.Bus/                # Message Bus Infrastructure
│   └── RabbitMQBus.cs                    # RabbitMQ implementation
│
├── MicroRabbit.Infra.IoC/                # Dependency Injection Container
│   └── DependencyContainer.cs            # IoC registration
│
├── MicroRabbit.Domain.Core/              # Shared Core Domain
│   ├── Bus/                              # Event bus interface
│   ├── Commands/                         # Base command class
│   ├── Events/                           # Base event class
│   └── CommandHandlers/
│
├── MicroRabbit.MVC/                      # Web UI (ASP.NET Core MVC)
│   ├── Controllers/
│   │   └── HomeController.cs             # Transfer controller
│   ├── Services/
│   │   └── TransferService.cs            # HTTP client service
│   ├── Models/
│   │   └── ViewModels/
│   ├── Views/
│   └── appsettings.json
│
├── MicroRabbit.sln                       # Solution file
└── README.md                             # This file
```

**Note:** `.Upgrade` project variants contain upgraded versions for reference.

---

## 💻 Technologies

| Technology | Version | Purpose |
|-----------|---------|---------|
| .NET Core | 8.0 | Runtime framework |
| ASP.NET Core | 8.0 | Web framework |
| Entity Framework Core | 9.0 | ORM & migrations |
| RabbitMQ | 3+ | Message broker |
| MediatR | 11.1.0 | In-process messaging |
| Newtonsoft.Json | 13.0.3 | JSON serialization |
| RabbitMQ.Client | 6.8.1 | RabbitMQ .NET client |
| SQL Server | LocalDB | Database |
| Swagger/Swashbuckle | 6.8.0 | API documentation |

---

## 🔧 Setup & Installation

### Step 1: Clone Repository
```bash
git clone <repository-url>
cd MicroRabbit
```

### Step 2: Install .NET 8.0
```bash
# Verify installation
dotnet --version  # Should show 8.0.x
```

### Step 3: Set Up RabbitMQ

**Option A: Install Locally**
- Download from [RabbitMQ Website](https://www.rabbitmq.com/download.html)
- Follow installation instructions for your OS
- Start RabbitMQ service

**Option B: Use Docker**
```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

Verify RabbitMQ is running:
- Management UI: `http://localhost:15672`
- Username: `guest`
- Password: `guest`

### Step 4: Create Databases

The databases are created automatically during the first run via migrations. Ensure SQL Server LocalDB is running.

**Verify LocalDB is installed:**
```bash
sqllocaldb info mssqllocaldb
```

### Step 5: Restore NuGet Packages
```bash
cd MicroRabbit
dotnet restore
```

### Step 6: Build Solution
```bash
dotnet build
```

---

## 🚀 Running the Application

### Prerequisites Check
- ✅ RabbitMQ is running (test: `http://localhost:15672`)
- ✅ SQL Server LocalDB is running
- ✅ All packages are restored

### Option 1: Run All Services (Recommended)

**Terminal 1 - Banking API:**
```bash
cd MicroRabbit
dotnet run --project MicroRabbit.Banking.Api
```
- Runs on: `https://localhost:3266` (HTTPS) / `http://localhost:3272` (HTTP)
- Swagger: `https://localhost:3266/swagger`

**Terminal 2 - Transfer API:**
```bash
cd MicroRabbit
dotnet run --project MicroRabbit.Transfer.Api
```
- Runs on: `https://localhost:3269` (HTTPS) / `http://localhost:3275` (HTTP)
- Swagger: `https://localhost:3269/swagger`

**Terminal 3 - MVC Web App:**
```bash
cd MicroRabbit
dotnet run --project MicroRabbit.MVC
```
- Runs on: `https://localhost:3268` (HTTPS) / `http://localhost:5003` (HTTP)
- Web UI: `https://localhost:3268`

### Option 2: Run Individual Service
```bash
# Replace PROJECT_NAME with desired project
dotnet run --project MicroRabbit.Banking.Api
dotnet run --project MicroRabbit.Transfer.Api
dotnet run --project MicroRabbit.MVC
```

### Option 3: Run in Visual Studio
1. Open `MicroRabbit.sln` in Visual Studio
2. Right-click Solution → **Set Startup Projects**
3. Select **Multiple startup projects**
4. Set all three main projects to **Start**
5. Press `F5` to run

---

## 🐛 Debugging

### VS Code Debugging Setup

**1. Create `.vscode/launch.json`:**

Create file at workspace root with this configuration:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Banking API",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/MicroRabbit.Banking.Api/bin/Debug/net8.0/MicroRabbit.Banking.Api.dll",
            "args": [],
            "cwd": "${workspaceFolder}",
            "stopAtEntry": false,
            "console": "internalConsole"
        },
        {
            "name": "Transfer API",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/MicroRabbit.Transfer.Api/bin/Debug/net8.0/MicroRabbit.Transfer.Api.dll",
            "args": [],
            "cwd": "${workspaceFolder}",
            "stopAtEntry": false,
            "console": "internalConsole"
        },
        {
            "name": "MVC Web App",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/MicroRabbit.MVC/bin/Debug/net8.0/MicroRabbit.MVC.dll",
            "args": [],
            "cwd": "${workspaceFolder}",
            "stopAtEntry": false,
            "console": "internalConsole"
        }
    ]
}
```

**2. Create `.vscode/tasks.json`:**

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "command": "dotnet",
            "type": "shell",
            "args": ["build", "${workspaceFolder}/MicroRabbit.sln"],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

**3. Set Breakpoints & Debug:**

- Click on line number to set breakpoint (red dot)
- Press `Ctrl+Shift+D` to open Debug panel
- Select service to debug from dropdown
- Press `F5` to start debugging

### Visual Studio Debugging

1. Open `MicroRabbit.sln` in Visual Studio
2. Set breakpoints (click on line number)
3. Debug → Start Debugging (`F5`)
4. Debugger will pause at breakpoints

### Debug Tips

- Use **Debug Console** to inspect variables
- Use **Watch** window to monitor values
- Use **Call Stack** to trace execution
- Use **Locals** window to see local variables

---

## 📚 API Documentation

### Banking API

**Base URL:** `https://localhost:3266` or `http://localhost:3272`

#### Endpoints

**GET /api/Banking** - Get all accounts
```bash
curl -X GET "https://localhost:3266/api/Banking"
```

**POST /api/Banking** - Create account transfer
```bash
curl -X POST "https://localhost:3266/api/Banking" \
  -H "Content-Type: application/json" \
  -d '{
    "fromAccountId": 1,
    "toAccountId": 2,
    "amount": 100.00
  }'
```

**Swagger UI:** `https://localhost:3266/swagger`

### Transfer API

**Base URL:** `https://localhost:3269` or `http://localhost:3275`

#### Endpoints

**GET /api/Transfer** - Get all transfers
```bash
curl -X GET "https://localhost:3269/api/Transfer"
```

**Swagger UI:** `https://localhost:3269/swagger`

### MVC Web App

**Base URL:** `https://localhost:3268` or `http://localhost:5003`

Access the web UI to initiate transfers through the user interface.

---

## 🔄 Workflow

### End-to-End Transfer Flow

```
1. User Access Web App
   └─ Opens https://localhost:3268

2. User Submits Transfer
   └─ Enters: From Account, To Account, Amount
   └─ Clicks "Submit" button

3. MVC Calls Banking API
   └─ POST https://localhost:3266/api/Banking
   └─ Sends TransferDto

4. Banking API Processing
   └─ Receives transfer request
   └─ Validates data
   └─ Creates TransferCommand via MediatR
   └─ CommandHandler processes command
   └─ Creates TransferCreatedEvent

5. Event Published to RabbitMQ
   └─ Publishes event to queue
   └─ Queue name = Event type name (TransferCreatedEvent)
   └─ Message = JSON serialized event

6. Transfer API Subscribes
   └─ Receives event from RabbitMQ
   └─ Deserializes message
   └─ Invokes event handler

7. Transfer Event Handler Processes
   └─ Updates transfer status
   └─ Logs transfer in database
   └─ Records timestamp

8. Response to User
   └─ Success message displayed
   └─ Transfer logged in database
   └─ Event captured in RabbitMQ

9. Database State Updated
   └─ BankingDB: Account records
   └─ TransferDB: Transfer logs
```

### Step-by-Step User Guide

**1. Start All Services (see Running the Application)**

**2. Open Web Browser**
```
Navigate to: https://localhost:3268
```

**3. View Transfer Form**
```
You'll see:
- From Account: 1
- To Account: 2
- Amount: 0
```

**4. Enter Transfer Details**
```
From Account: 1
To Account: 2
Amount: 100.00
```

**5. Click Submit**
```
System will:
- Validate input
- Create transfer command
- Publish to RabbitMQ
- Process asynchronously
- Display confirmation
```

**6. Verify in RabbitMQ Dashboard**
```
Go to: http://localhost:15672
- Username: guest
- Password: guest
- View Queues tab
- See "TransferCreatedEvent" queue
```

**7. Check Databases**
```
SQL Server LocalDB:
- BankingDB: Accounts table
- TransferDB: TransferLogs table
```

---

## 🐰 RabbitMQ Integration

### Queue Details

| Queue Name | Purpose | Exchange | Type |
|-----------|---------|----------|------|
| TransferCreatedEvent | Transfer events | (empty) | Durable |

### Queue Declaration

Queues are declared as **durable** to comply with modern RabbitMQ versions:

```csharp
channel.QueueDeclare(
    eventName,           // Queue name
    durable: true,       // Persist to disk
    exclusive: false,    // Not exclusive to connection
    autoDelete: false,   // Don't auto-delete
    null                 // No arguments
);
```

### Publishing Events

**RabbitMQBus.cs - Publish Method:**
```csharp
public void Publish<T>(T @event) where T : Event
{
    // Create connection to RabbitMQ (localhost:5672)
    var factory = new ConnectionFactory() { HostName = "localhost" };
    using (var connection = factory.CreateConnection())
    using (var channel = connection.CreateModel())
    {
        var eventName = @event.GetType().Name;
        
        // Declare durable queue
        channel.QueueDeclare(eventName, true, false, false, null);
        
        // Serialize event to JSON
        var message = JsonConvert.SerializeObject(@event);
        var body = Encoding.UTF8.GetBytes(message);
        
        // Publish to queue
        channel.BasicPublish("", eventName, null, body);
    }
}
```

### Subscribing to Events

**RabbitMQBus.cs - Subscribe Method:**
```csharp
public void Subscribe<T, TH>()
    where T : Event
    where TH : IEventHandler<T>
{
    // Register handler
    var eventName = typeof(T).Name;
    _handlers[eventName].Add(typeof(TH));
    
    // Start consuming from queue
    StartBasicConsume<T>();
}
```

### Event Handler Example

**TransferEventHandler.cs:**
```csharp
public class TransferEventHandler : IEventHandler<TransferCreatedEvent>
{
    public async Task Handle(TransferCreatedEvent @event)
    {
        // Process transfer event
        // Update database
        // Log transfer
        await _repository.LogTransfer(@event);
    }
}
```

### Monitoring RabbitMQ

**Management Console:**
- URL: `http://localhost:15672`
- Username: `guest`
- Password: `guest`

**Useful Metrics:**
- Messages Ready: Unprocessed messages
- Messages Unacknowledged: Being processed
- Message Rates: Publishing/consuming rates

---

## ❌ Troubleshooting

### Issue 1: Port Already in Use

**Error:**
```
Address already in use
listen tcp 127.0.0.1:3266
```

**Solution:**
```bash
# Find process using port
netstat -ano | findstr :3266

# Kill process (replace PID)
taskkill /PID <PID> /F
```

### Issue 2: RabbitMQ Connection Refused

**Error:**
```
No connection could be made to localhost:5672
```

**Solution:**
```bash
# Check if RabbitMQ is running
rabbitmq-service status

# Or check via Docker
docker ps | grep rabbitmq

# Start RabbitMQ
rabbitmq-service start
# or
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

### Issue 3: Database Connection Failed

**Error:**
```
Cannot connect to (localdb)\MSSQLLocalDB
```

**Solution:**
```bash
# Check LocalDB status
sqllocaldb info mssqllocaldb

# Start LocalDB instance
sqllocaldb start mssqllocaldb

# Or use SQL Server Management Studio
```

### Issue 4: Migration Error

**Error:**
```
Database model has pending changes
```

**Solution:**
```bash
# Add new migration
dotnet ef migrations add <MigrationName> -p MicroRabbit.Banking.Data

# Apply migration
dotnet ef database update -p MicroRabbit.Banking.Data
```

### Issue 5: "Feature transient_nonexcl_queues is deprecated"

**Error:**
```
INTERNAL_ERROR - Feature `transient_nonexcl_queues` is deprecated
```

**Solution:** Already fixed in this version. Queues are declared as **durable=true**.

### Issue 6: Debugger Not Hitting Breakpoints

**Solution:**
1. Ensure you're running in **Debug** configuration
2. Install **C# DevKit** extension in VS Code
3. Use proper launch.json configuration (see Debugging section)
4. Verify breakpoint is in executed code path
5. Check Debug Console for errors

---

## 🔐 Security Notes

### For Production

1. **Change RabbitMQ Credentials**
   - Update default guest/guest credentials
   - Use strong passwords

2. **Enable SSL/TLS**
   - Use HTTPS only
   - Configure certificate binding
   - Update launchSettings.json

3. **SQL Server Security**
   - Don't use LocalDB in production
   - Use SQL Server Standard/Enterprise
   - Enable SQL Server authentication
   - Restrict database access

4. **API Security**
   - Implement authentication (JWT/OAuth)
   - Add authorization policies
   - Rate limiting
   - CORS configuration

5. **Logging & Monitoring**
   - Implement structured logging
   - Monitor API performance
   - Track RabbitMQ queue depth

---

## 📊 Database Schema

### BankingDB

**Accounts Table:**
```sql
CREATE TABLE Accounts (
    Id INT PRIMARY KEY IDENTITY(1,1),
    AccountType NVARCHAR(MAX),
    Balance DECIMAL(18,2),
    CreatedDate DATETIME DEFAULT GETDATE()
);
```

### TransferDB

**TransferLogs Table:**
```sql
CREATE TABLE TransferLogs (
    Id INT PRIMARY KEY IDENTITY(1,1),
    FromAccount INT,
    ToAccount INT,
    TransferAmount DECIMAL(18,2),
    TransferDate DATETIME DEFAULT GETDATE(),
    Status NVARCHAR(50)
);
```

---

## 🎓 Learning Resources

### CQRS Pattern
- [Microsoft CQRS Documentation](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs)

### RabbitMQ
- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)
- [RabbitMQ .NET Client](https://www.rabbitmq.com/dotnet-api-guide.html)

### Entity Framework Core
- [EF Core Documentation](https://docs.microsoft.com/en-us/ef/core/)
- [Migrations Guide](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)

### ASP.NET Core
- [ASP.NET Core Docs](https://docs.microsoft.com/en-us/aspnet/core/)
- [Dependency Injection](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)

### MediatR
- [MediatR GitHub](https://github.com/jbogard/MediatR)
- [MediatR Patterns](https://github.com/jbogard/MediatR/wiki)

---

## 🚀 Future Enhancements

- [ ] Add authentication & authorization (JWT)
- [ ] Implement centralized logging (Serilog)
- [ ] Add distributed tracing (OpenTelemetry)
- [ ] Docker containerization
- [ ] Kubernetes deployment manifests
- [ ] API versioning
- [ ] Caching layer (Redis)
- [ ] Unit & integration tests
- [ ] API rate limiting
- [ ] Advanced error handling & retry logic
- [ ] Saga pattern for complex workflows
- [ ] Circuit breaker pattern for resilience

---

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | May 2026 | Initial release - Upgraded to .NET 8.0, RabbitMQ queue durability fixes |

---

## 📧 Support

For issues, questions, or contributions:

1. Check the [Troubleshooting](#troubleshooting) section
2. Review logs in console output
3. Check RabbitMQ Management Console
4. Verify database connections

---

## 📄 License

This project is provided as-is for educational purposes.

---

**Last Updated:** May 12, 2026  
**.NET Version:** 8.0  
**RabbitMQ:** 3.x+  
**SQL Server:** LocalDB or Server
