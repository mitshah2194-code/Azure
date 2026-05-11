# Azure
# **Complete Azure & Azure Components - In-Depth Guide**

## **Table of Contents**

1. [Azure Fundamentals](#fundamentals)
2. [Azure Core Services](#core-services)
3. [Compute Services](#compute)
4. [Storage Services](#storage)
5. [Database Services](#databases)
6. [Networking](#networking)
7. [Web Apps & API Management](#web-apps)
8. [Containers & Kubernetes](#containers)
9. [AI & Machine Learning](#ai-ml)
10. [DevOps & Monitoring](#devops)
11. [Security & Compliance](#security)
12. [Real-World Architecture](#architecture)

---

## **1. Azure Fundamentals** {#fundamentals}

### **1.1 What is Azure?**

**Microsoft Azure** is a cloud computing platform providing:
- Computing, storage, networking, databases
- AI, machine learning, analytics
- DevOps and development tools
- Security and compliance services
- Global infrastructure (60+ regions)

### **1.2 Azure Architecture Layers**

```
┌─────────────────────────────────────────────┐
│     Applications & Services                 │
│  (Web Apps, APIs, Functions, Logic Apps)   │
├─────────────────────────────────────────────┤
│  Platform & Middleware                      │
│  (App Services, Containers, Kubernetes)    │
├─────────────────────────────────────────────┤
│  Infrastructure & Storage                   │
│  (VMs, Storage, Databases, Cache)          │
├─────────────────────────────────────────────┤
│  Networking & Security                      │
│  (Virtual Networks, Firewalls, DDoS)       │
├─────────────────────────────────────────────┤
│  Global Data Centers (60+ regions)         │
└─────────────────────────────────────────────┘
```

### **1.3 Key Concepts**

```csharp
// Subscription Model
/*
Azure Organization:
├─ Subscription (Billing boundary)
│  ├─ Resource Group (Logical container)
│  │  ├─ Virtual Network
│  │  ├─ App Service
│  │  ├─ Storage Account
│  │  └─ SQL Database
│  └─ Resource Group
│     └─ ...
└─ Subscription
   └─ ...
*/

// Pricing Models
- Pay-As-You-Go: Pay for what you use
- Reserved Instances: Commit for 1-3 years (30-72% savings)
- Spot Instances: Discounted compute (up to 90% off)
- Hybrid Benefit: Use existing licenses
```

### **1.4 Setting Up Azure Account**

```bash
# Install Azure CLI
# macOS
brew install azure-cli

# Windows (PowerShell)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'

# Linux
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Verify installation
az --version

# Login to Azure
az login

# Check current account
az account show

# List subscriptions
az account list

# Set subscription
az account set --subscription "subscription-id"
```

### **1.5 Azure Portal & Cloud Shell**

```bash
# Azure Cloud Shell (Browser-based)
# Access from: https://portal.azure.com

# Create resource group
az group create \
  --name myResourceGroup \
  --location eastus

# List resources
az resource list --resource-group myResourceGroup

# Delete resource group
az group delete --name myResourceGroup --yes
```

### **1.6 Azure CLI Commands**

```bash
# Resource Management
az group create --name myRG --location eastus
az group delete --name myRG
az group list

# Resource creation
az resource create \
  --resource-group myRG \
  --resource-type Microsoft.Storage/storageAccounts \
  --name mystorageaccount \
  --api-version 2021-06-01

# Tags (for organization)
az resource tag --ids /subscriptions/{subId}/resourceGroups/myRG \
  --tags Environment=Production CostCenter=IT

# Query resources
az resource list --query "[].{name:name, type:type}"

# Export template
az group export --name myRG --output json > template.json
```

---

## **2. Azure Core Services** {#core-services}

### **2.1 Azure Service Categories**

```
┌─────────────────────────────────────────────────┐
│           Azure Service Ecosystem               │
├─────────────────────────────────────────────────┤
│                                                 │
│  COMPUTE          STORAGE        NETWORKING    │
│  - VMs            - Blob         - Virtual     │
│  - App Services   - Disk         - ExpressRoute│
│  - Functions      - File Share   - Load        │
│  - Containers     - Queue        - Firewall    │
│  - Kubernetes     - Table        - Gateway     │
│                                                 │
│  DATABASES        AI/ML          ANALYTICS     │
│  - SQL            - Cognitive    - Synapse     │
│  - MySQL          - Machine      - HDInsight   │
│  - PostgreSQL     - Learning     - Data Lake   │
│  - MongoDB        - Bot Service  - Power BI    │
│  - CosmosDB       - Search       - Databricks  │
│                                                 │
│  DEVOPS           SECURITY       INTEGRATION   │
│  - DevOps         - Key Vault    - Service Bus │
│  - Repos          - AD            - Logic Apps │
│  - Pipelines      - Firewall     - API Mgmt    │
│  - Artifacts      - Security Ctr  - Event Grid │
│                                                 │
└─────────────────────────────────────────────────┘
```

### **2.2 Azure Service Tiers**

```csharp
// Service Levels (SLA - Service Level Agreement)
public class AzureServiceTiers
{
    // Free Tier - Learning & Development
    public class FreeServices
    {
        public string AppService { get; } = "1 free web app";
        public string Storage { get; } = "5GB storage";
        public string Database { get; } = "1 free SQL database (20GB)";
        public string FunctionApps { get; } = "1 million requests/month";
        public string VirtualMachines { get; } = "750 hours/month";
    }
    
    // Standard Tier - Production
    public class StandardServices
    {
        // Scale up resources as needed
        // Multiple instances for high availability
        // SLA 99.95%
    }
    
    // Premium Tier - Enterprise
    public class PremiumServices
    {
        // Maximum resources and performance
        // SLA 99.99% (Four Nines)
        // Dedicated capacity
    }
}
```

---

## **3. Compute Services** {#compute}

### **3.1 Virtual Machines (VMs)**

**Theory:**
- Infrastructure-as-a-Service (IaaS)
- Full control over OS and software
- Highest flexibility
- Requires manual management
- Best for: Lift-and-shift, custom apps

```bash
# Create Resource Group
az group create --name vmRG --location eastus

# Create Virtual Machine
az vm create \
  --resource-group vmRG \
  --name myVM \
  --image UbuntuLTS \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --size Standard_B2s

# List VMs
az vm list --resource-group vmRG --output table

# Start/Stop VM
az vm start --resource-group vmRG --name myVM
az vm stop --resource-group vmRG --name myVM
az vm deallocate --resource-group vmRG --name myVM  # Stop + free compute

# Connect to VM
az vm show --resource-group vmRG --name myVM --query publicIpAddress
ssh azureuser@<IP>

# Delete VM
az vm delete --resource-group vmRG --name myVM --yes

# Get VM details
az vm show --resource-group vmRG --name myVM

# Add disk
az vm disk attach \
  --resource-group vmRG \
  --vm-name myVM \
  --name myDataDisk \
  --new \
  --size-gb 128
```

**C# SDK Example:**

```csharp
using Azure.Identity;
using Azure.ResourceManager;
using Azure.ResourceManager.Compute;
using Azure.ResourceManager.Compute.Models;

public class AzureVMManager
{
    private readonly ArmClient _armClient;
    
    public AzureVMManager()
    {
        // Authenticate using DefaultAzureCredential
        _armClient = new ArmClient(new DefaultAzureCredential());
    }
    
    // Create VM
    public async Task<string> CreateVMAsync(string resourceGroupName, string vmName)
    {
        // Get resource group
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        
        // VM data
        var vmData = new VirtualMachineData(new AzureLocation("eastus"))
        {
            HardwareProfile = new HardwareProfile { VmSize = "Standard_B2s" },
            OSProfile = new OSProfile
            {
                ComputerName = vmName,
                AdminUsername = "azureuser",
                LinuxConfiguration = new LinuxConfiguration { DisablePasswordAuthentication = false }
            },
            NetworkProfile = new NetworkProfile { NetworkInterfaces = { } },
            StorageProfile = new StorageProfile
            {
                ImageReference = new ImageReference
                {
                    Publisher = "Canonical",
                    Offer = "0001-com-ubuntu-server-jammy",
                    Sku = "22_04-lts-gen2",
                    Version = "latest"
                },
                OSDisk = new OSDisk
                {
                    Name = $"{vmName}_OSDisk",
                    CreateOption = DiskCreateOptionTypes.FromImage,
                    ManagedDisk = new ManagedDiskParameters
                    {
                        StorageAccountType = StorageAccountTypes.StandardSSDLRS
                    }
                }
            }
        };
        
        var collection = resourceGroupResource.GetVirtualMachines();
        var operation = await collection.CreateOrUpdateAsync(WaitUntil.Completed, vmName, vmData);
        
        return operation.Value.Id;
    }
    
    // Delete VM
    public async Task DeleteVMAsync(string resourceGroupName, string vmName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var vmResource = await resourceGroupResource.GetVirtualMachineAsync(vmName);
        
        await vmResource.Value.DeleteAsync(WaitUntil.Completed);
    }
    
    // Start VM
    public async Task StartVMAsync(string resourceGroupName, string vmName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var vmResource = await resourceGroupResource.GetVirtualMachineAsync(vmName);
        
        await vmResource.Value.PowerOnAsync(WaitUntil.Completed);
    }
    
    // Stop VM
    public async Task StopVMAsync(string resourceGroupName, string vmName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var vmResource = await resourceGroupResource.GetVirtualMachineAsync(vmName);
        
        await vmResource.Value.PowerOffAsync(WaitUntil.Completed);
    }
    
    // Deallocate VM (stop + free compute)
    public async Task DeallocateVMAsync(string resourceGroupName, string vmName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var vmResource = await resourceGroupResource.GetVirtualMachineAsync(vmName);
        
        await vmResource.Value.DeallocateAsync(WaitUntil.Completed);
    }
    
    // List VMs
    public async Task<IEnumerable<string>> ListVMsAsync(string resourceGroupName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        
        var vmNames = new List<string>();
        await foreach (var vm in resourceGroupResource.GetVirtualMachines().GetAllAsync())
        {
            vmNames.Add(vm.Data.Name);
        }
        
        return vmNames;
    }
}
```

### **3.2 App Service (Web Apps & APIs)**

**Theory:**
- Platform-as-a-Service (PaaS)
- Fully managed web hosting
- Auto-scaling and load balancing
- Built-in CI/CD support
- Best for: Web apps, REST APIs, Mobile backends

```bash
# Create App Service Plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group myRG \
  --sku B1 \
  --is-linux

# Create Web App
az webapp create \
  --resource-group myRG \
  --plan myAppServicePlan \
  --name myWebApp \
  --runtime "DOTNETCORE|7.0"

# Deploy code from GitHub
az webapp deployment source config \
  --resource-group myRG \
  --name myWebApp \
  --repo-url https://github.com/username/repo.git \
  --branch main \
  --manual-integration

# Deploy from ZIP
az webapp deployment source config-zip \
  --resource-group myRG \
  --name myWebApp \
  --src myapp.zip

# Configure app settings
az webapp config appsettings set \
  --resource-group myRG \
  --name myWebApp \
  --settings \
    ASPNETCORE_ENVIRONMENT=Production \
    ConnectionString="Server=myserver;Database=mydb"

# Enable logging
az webapp log config \
  --resource-group myRG \
  --name myWebApp \
  --application-logging filesystem \
  --detailed-error-messages true

# Stream logs
az webapp log tail \
  --resource-group myRG \
  --name myWebApp

# Scale up
az appservice plan update \
  --name myAppServicePlan \
  --resource-group myRG \
  --sku S1

# Add scale rule
az monitor autoscale-settings create \
  --resource-group myRG \
  --resource myWebApp \
  --resource-type "Microsoft.Web/sites" \
  --name myWebAppScaling \
  --min-count 1 \
  --max-count 10 \
  --count 2
```

**C# Integration Example:**

```csharp
using Azure.Identity;
using Azure.ResourceManager;
using Azure.ResourceManager.AppService;
using Azure.ResourceManager.AppService.Models;

public class AzureWebAppManager
{
    private readonly ArmClient _armClient;
    
    public AzureWebAppManager()
    {
        _armClient = new ArmClient(new DefaultAzureCredential());
    }
    
    // Create Web App
    public async Task<string> CreateWebAppAsync(
        string resourceGroupName,
        string appServicePlanName,
        string webAppName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        
        // Get App Service Plan
        var appServicePlanResource = await resourceGroupResource
            .GetAppServicePlanAsync(appServicePlanName);
        
        // Create Web App data
        var webAppData = new WebSiteData(new AzureLocation("eastus"))
        {
            AppServicePlanId = appServicePlanResource.Value.Id,
            SiteConfig = new SiteConfigProperties
            {
                NumberOfWorkers = 1,
                DefaultDocuments = { "index.html", "index.htm" }
            }
        };
        
        var collection = resourceGroupResource.GetWebSites();
        var operation = await collection.CreateOrUpdateAsync(WaitUntil.Completed, webAppName, webAppData);
        
        return operation.Value.Data.DefaultHostName;
    }
    
    // Set Application Settings
    public async Task SetAppSettingsAsync(
        string resourceGroupName,
        string webAppName,
        Dictionary<string, string> settings)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var webAppResource = await resourceGroupResource.GetWebSiteAsync(webAppName);
        
        var siteConfigResource = await webAppResource.Value.GetWebSiteConfigAsync();
        var config = siteConfigResource.Value;
        
        // Add settings
        foreach (var setting in settings)
        {
            if (config.AppSettings == null)
                config.AppSettings = new List<NameValuePair>();
            
            config.AppSettings.Add(new NameValuePair { Name = setting.Key, Value = setting.Value });
        }
        
        await webAppResource.Value.UpdateAsync(new WebSitePatch { SiteConfig = config });
    }
    
    // Deploy ZIP
    public async Task DeployZipAsync(
        string resourceGroupName,
        string webAppName,
        string zipPath)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var webAppResource = await resourceGroupResource.GetWebSiteAsync(webAppName);
        
        using (var fileStream = File.OpenRead(zipPath))
        {
            await webAppResource.Value.PushDeployAsync(fileStream);
        }
    }
    
    // Restart Web App
    public async Task RestartWebAppAsync(string resourceGroupName, string webAppName)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        var webAppResource = await resourceGroupResource.GetWebSiteAsync(webAppName);
        
        await webAppResource.Value.RestartAsync();
    }
}
```

### **3.3 Azure Functions**

**Theory:**
- Serverless computing
- Event-driven execution
- Pay-per-execution model
- Auto-scales to zero
- Best for: Events, webhooks, scheduled jobs

```bash
# Install Azure Functions CLI
npm install -g azure-functions-core-tools@4 --unsafe-perm true

# Create Function App
az functionapp create \
  --resource-group myRG \
  --consumption-plan-location eastus \
  --runtime dotnet \
  --functions-version 4 \
  --name myFunctionApp \
  --storage-account mystorageaccount

# Create function locally
func new --name myHttpFunction --template "HTTP trigger"

# Deploy function
func azure functionapp publish myFunctionApp

# Monitor function
az monitor metrics list \
  --resource-group myRG \
  --resource-type "Microsoft.Web/sites" \
  --resource-id "/subscriptions/{subId}/resourceGroups/myRG/providers/Microsoft.Web/sites/myFunctionApp"
```

**C# Function Example:**

```csharp
using System.IO;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

public static class HttpTriggerFunction
{
    [FunctionName("HttpTrigger")]
    public static async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Function, "get", "post", Route = null)]
        HttpRequest req,
        ILogger log)
    {
        log.LogInformation("C# HTTP trigger function processed a request.");
        
        string name = req.Query["name"];
        
        string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
        dynamic data = JsonConvert.DeserializeObject(requestBody);
        name = name ?? data?.name;
        
        string responseMessage = string.IsNullOrEmpty(name)
            ? "This HTTP triggered function executed successfully."
            : $"Hello, {name}. This HTTP triggered function executed successfully.";
        
        return new OkObjectResult(responseMessage);
    }
}

// Timer Trigger (Scheduled)
public static class TimerTriggerFunction
{
    [FunctionName("TimerTrigger")]
    public static void Run(
        [TimerTrigger("0 */5 * * * *")] TimerInfo myTimer,  // Every 5 minutes
        ILogger log)
    {
        log.LogInformation($"C# Timer trigger function executed at: {DateTime.Now}");
        
        if (myTimer.IsPastDue)
        {
            log.LogInformation("Timer is running late!");
        }
    }
}

// Queue Trigger
public static class QueueTriggerFunction
{
    [FunctionName("QueueTrigger")]
    public static void Run(
        [QueueTrigger("myqueue-items")] string myQueueItem,
        ILogger log)
    {
        log.LogInformation($"C# Queue trigger function processed: {myQueueItem}");
    }
}

// Blob Trigger
public static class BlobTriggerFunction
{
    [FunctionName("BlobTrigger")]
    public static void Run(
        [BlobTrigger("samples-workitems/{name}")] Stream myBlob,
        string name,
        ILogger log)
    {
        log.LogInformation($"C# Blob trigger function processed blob\n Name:{name} \n Size: {myBlob.Length} Bytes");
    }
}

// Durable Function (Long-running orchestration)
public static class DurableFunctionOrchestrator
{
    [FunctionName("DurableOrchestrator")]
    public static async Task RunOrchestrator(
        [OrchestrationTrigger] IDurableOrchestrationContext context,
        ILogger log)
    {
        var input = context.GetInput<string>();
        
        // Call activity function
        var result1 = await context.CallActivityAsync("Activity1", input);
        var result2 = await context.CallActivityAsync("Activity2", result1);
        
        return result2;
    }
    
    [FunctionName("Activity1")]
    public static string Activity1([ActivityTrigger] string input, ILogger log)
    {
        log.LogInformation($"Activity1 processing: {input}");
        return input.ToUpper();
    }
    
    [FunctionName("Activity2")]
    public static string Activity2([ActivityTrigger] string input, ILogger log)
    {
        log.LogInformation($"Activity2 processing: {input}");
        return $"Result: {input}";
    }
}

// Function with dependency injection
public class FunctionWithDI
{
    private readonly IHttpClientFactory _httpClientFactory;
    
    public FunctionWithDI(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }
    
    [FunctionName("HttpTriggerWithDI")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Function, "get", Route = null)]
        HttpRequest req,
        ILogger log)
    {
        var client = _httpClientFactory.CreateClient();
        var response = await client.GetAsync("https://api.github.com/repos/Azure/azure-sdk-for-net");
        
        if (response.IsSuccessStatusCode)
        {
            var content = await response.Content.ReadAsStringAsync();
            return new OkObjectResult(content);
        }
        
        return new BadRequestObjectResult("Failed to fetch data");
    }
}

// Startup configuration
using Azure.Functions.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;

[assembly: FunctionsStartup(typeof(MyFunctionApp.Startup))]

namespace MyFunctionApp
{
    public class Startup : FunctionsStartup
    {
        public override void Configure(IFunctionsHostBuilder builder)
        {
            builder.Services.AddHttpClient();
            builder.Services.AddScoped<IMyService, MyService>();
        }
    }
    
    public interface IMyService
    {
        Task<string> ProcessAsync(string input);
    }
    
    public class MyService : IMyService
    {
        public async Task<string> ProcessAsync(string input)
        {
            return await Task.FromResult(input.ToUpper());
        }
    }
}
```

### **3.4 Container Instances & App Container**

```bash
# Create Container Instances
az container create \
  --resource-group myRG \
  --name myContainer \
  --image myregistry.azurecr.io/myimage:latest \
  --environment-variables KEY=VALUE \
  --cpu 1 \
  --memory 1.5 \
  --restart-policy Always \
  --ports 80 443

# View container logs
az container logs --resource-group myRG --name myContainer

# Delete container
az container delete --resource-group myRG --name myContainer --yes
```

---

## **4. Storage Services** {#storage}

### **4.1 Azure Blob Storage**

**Theory:**
- Object storage for unstructured data
- Scalable to exabytes
- Cost-effective
- Best for: Documents, images, videos, backups

```bash
# Create Storage Account
az storage account create \
  --resource-group myRG \
  --name mystorageaccount \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2 \
  --access-tier Hot

# Get Storage Account Key
az storage account keys list \
  --resource-group myRG \
  --account-name mystorageaccount

# Create Blob Container
az storage container create \
  --account-name mystorageaccount \
  --name mycontainer

# Upload Blob
az storage blob upload \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --name myfile.txt \
  --file /path/to/myfile.txt

# Download Blob
az storage blob download \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --name myfile.txt \
  --file /path/to/download.txt

# List Blobs
az storage blob list \
  --account-name mystorageaccount \
  --container-name mycontainer
```

**C# SDK Example:**

```csharp
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using System.IO;
using System.Threading.Tasks;

public class AzureBlobStorageManager
{
    private readonly BlobContainerClient _containerClient;
    
    public AzureBlobStorageManager(string connectionString, string containerName)
    {
        var blobServiceClient = new BlobServiceClient(connectionString);
        _containerClient = blobServiceClient.GetBlobContainerClient(containerName);
    }
    
    // Upload Blob
    public async Task<string> UploadBlobAsync(string blobName, Stream content)
    {
        var blobClient = _containerClient.GetBlobClient(blobName);
        await blobClient.UploadAsync(content, overwrite: true);
        return blobClient.Uri.ToString();
    }
    
    // Download Blob
    public async Task<Stream> DownloadBlobAsync(string blobName)
    {
        var blobClient = _containerClient.GetBlobClient(blobName);
        BlobDownloadInfo download = await blobClient.DownloadAsync();
        return download.Content;
    }
    
    // Delete Blob
    public async Task DeleteBlobAsync(string blobName)
    {
        var blobClient = _containerClient.GetBlobClient(blobName);
        await blobClient.DeleteAsync();
    }
    
    // List Blobs
    public async Task<List<string>> ListBlobsAsync()
    {
        var blobs = new List<string>();
        await foreach (BlobItem blobItem in _containerClient.GetBlobsAsync())
        {
            blobs.Add(blobItem.Name);
        }
        return blobs;
    }
    
    // Get Blob Properties
    public async Task<BlobProperties> GetBlobPropertiesAsync(string blobName)
    {
        var blobClient = _containerClient.GetBlobClient(blobName);
        return await blobClient.GetPropertiesAsync();
    }
    
    // Generate SAS URL
    public string GenerateSasUrl(string blobName, int expirationHours = 24)
    {
        var blobClient = _containerClient.GetBlobClient(blobName);
        var sasUri = blobClient.GenerateSasUri(
            Azure.Storage.Sas.BlobSasPermissions.All,
            DateTimeOffset.UtcNow.AddHours(expirationHours));
        return sasUri.ToString();
    }
    
    // Upload from File
    public async Task UploadFileAsync(string localFilePath, string blobName)
    {
        using (FileStream fileStream = File.OpenRead(localFilePath))
        {
            await UploadBlobAsync(blobName, fileStream);
        }
    }
    
    // Download to File
    public async Task DownloadFileAsync(string blobName, string localFilePath)
    {
        using (FileStream fileStream = File.Create(localFilePath))
        {
            var stream = await DownloadBlobAsync(blobName);
            await stream.CopyToAsync(fileStream);
        }
    }
}
```

### **4.2 Azure File Share**

```bash
# Create File Share
az storage share create \
  --account-name mystorageaccount \
  --name myfileshare \
  --quota 100

# Upload File
az storage file upload \
  --account-name mystorageaccount \
  --share-name myfileshare \
  --source /path/to/file.txt

# Mount on Linux
sudo mount -t cifs \
  //mystorageaccount.file.core.windows.net/myfileshare \
  /mnt/sharepath \
  -o vers=3.0,username=Azure\mystorageaccount,password=accountkey
```

### **4.3 Azure Queue Storage**

```bash
# Create Queue
az storage queue create \
  --account-name mystorageaccount \
  --name myqueue

# Send Message
az storage message put \
  --account-name mystorageaccount \
  --queue-name myqueue \
  --content "Hello, Queue!"

# Receive Message
az storage message get \
  --account-name mystorageaccount \
  --queue-name myqueue
```

**C# Queue Example:**

```csharp
using Azure.Storage.Queues;
using Azure.Storage.Queues.Models;
using System.Threading.Tasks;

public class AzureQueueStorageManager
{
    private readonly QueueClient _queueClient;
    
    public AzureQueueStorageManager(string connectionString, string queueName)
    {
        _queueClient = new QueueClient(new Uri(connectionString), queueName);
        _queueClient.CreateIfNotExistsAsync().Wait();
    }
    
    // Send Message
    public async Task SendMessageAsync(string message)
    {
        await _queueClient.SendMessageAsync(message);
    }
    
    // Receive Message
    public async Task<QueueMessage> ReceiveMessageAsync()
    {
        QueueMessage[] retrievedMessage = await _queueClient.ReceiveMessagesAsync(maxMessages: 1);
        if (retrievedMessage.Length > 0)
        {
            return retrievedMessage[0];
        }
        return null;
    }
    
    // Delete Message
    public async Task DeleteMessageAsync(string messageId, string popReceipt)
    {
        await _queueClient.DeleteMessageAsync(messageId, popReceipt);
    }
    
    // Get Queue Properties
    public async Task<QueueProperties> GetQueuePropertiesAsync()
    {
        return await _queueClient.GetPropertiesAsync();
    }
}
```

---

## **5. Database Services** {#databases}

### **5.1 Azure SQL Database**

**Theory:**
- Fully managed relational database
- Auto-scaling and backups
- Advanced security features
- High availability (99.99% SLA)

```bash
# Create SQL Server
az sql server create \
  --resource-group myRG \
  --name mysqlserver \
  --admin-user sqladmin \
  --admin-password ComplexPassword123!

# Create SQL Database
az sql db create \
  --resource-group myRG \
  --server mysqlserver \
  --name mydatabase \
  --service-objective S0

# Configure Firewall
az sql server firewall-rule create \
  --resource-group myRG \
  --server mysqlserver \
  --name AllowMyIP \
  --start-ip-address 203.0.113.0 \
  --end-ip-address 203.0.113.255

# Allow Azure Services
az sql server firewall-rule create \
  --resource-group myRG \
  --server mysqlserver \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0

# Get Connection String
az sql db show-connection-string \
  --server mysqlserver \
  --name mydatabase \
  --client ado.net
```

**C# Integration Example:**

```csharp
using System.Data;
using Microsoft.Data.SqlClient;
using System.Threading.Tasks;

public class AzureSQLDatabaseManager
{
    private readonly string _connectionString;
    
    public AzureSQLDatabaseManager(string connectionString)
    {
        _connectionString = connectionString;
    }
    
    // Execute Query
    public async Task<List<Dictionary<string, object>>> ExecuteQueryAsync(string query)
    {
        var results = new List<Dictionary<string, object>>();
        
        using (SqlConnection connection = new SqlConnection(_connectionString))
        {
            await connection.OpenAsync();
            
            using (SqlCommand command = new SqlCommand(query, connection))
            {
                using (SqlDataReader reader = await command.ExecuteReaderAsync())
                {
                    while (await reader.ReadAsync())
                    {
                        var row = new Dictionary<string, object>();
                        for (int i = 0; i < reader.FieldCount; i++)
                        {
                            row[reader.GetName(i)] = reader.GetValue(i);
                        }
                        results.Add(row);
                    }
                }
            }
        }
        
        return results;
    }
    
    // Create Table
    public async Task CreateTableAsync()
    {
        string createTableQuery = @"
            CREATE TABLE Users (
                Id INT PRIMARY KEY IDENTITY(1,1),
                Name NVARCHAR(100) NOT NULL,
                Email NVARCHAR(100) NOT NULL,
                CreatedAt DATETIME DEFAULT GETUTCDATE()
            )";
        
        using (SqlConnection connection = new SqlConnection(_connectionString))
        {
            await connection.OpenAsync();
            
            using (SqlCommand command = new SqlCommand(createTableQuery, connection))
            {
                await command.ExecuteNonQueryAsync();
            }
        }
    }
    
    // Insert Data
    public async Task<int> InsertUserAsync(string name, string email)
    {
        string insertQuery = @"
            INSERT INTO Users (Name, Email)
            VALUES (@Name, @Email);
            SELECT SCOPE_IDENTITY();";
        
        using (SqlConnection connection = new SqlConnection(_connectionString))
        {
            await connection.OpenAsync();
            
            using (SqlCommand command = new SqlCommand(insertQuery, connection))
            {
                command.Parameters.AddWithValue("@Name", name);
                command.Parameters.AddWithValue("@Email", email);
                
                return (int)(decimal)(await command.ExecuteScalarAsync());
            }
        }
    }
}

// Usage in ASP.NET Core
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        var connectionString = Configuration.GetConnectionString("AzureSQLDB");
        services.AddScoped(_ => new AzureSQLDatabaseManager(connectionString));
    }
}
```

### **5.2 Azure Cosmos DB**

**Theory:**
- NoSQL database (document-oriented)
- Global distribution
- Multi-model support (Documents, Key-Value, Graph)
- Automatic indexing
- 99.999% availability

```bash
# Create Cosmos DB Account
az cosmosdb create \
  --resource-group myRG \
  --name mycosmosdb \
  --kind GlobalDocumentDB \
  --locations regionName=eastus failoverPriority=0

# Create Database
az cosmosdb database create \
  --resource-group myRG \
  --account-name mycosmosdb \
  --name mydatabase

# Create Container
az cosmosdb collection create \
  --resource-group myRG \
  --account-name mycosmosdb \
  --database-name mydatabase \
  --collection-name mycollection \
  --partition-key-path /partitionKey \
  --throughput 400

# Get Connection String
az cosmosdb show-connection-string \
  --resource-group myRG \
  --name mycosmosdb
```

**C# SDK Example:**

```csharp
using Microsoft.Azure.Cosmos;
using System.Collections.Generic;
using System.Threading.Tasks;

public class AzureCosmosDBManager
{
    private readonly Container _container;
    private readonly Database _database;
    
    public AzureCosmosDBManager(string connectionString, string databaseName, string containerName)
    {
        var client = new CosmosClient(connectionString);
        _database = client.GetDatabase(databaseName);
        _container = _database.GetContainer(containerName);
    }
    
    // Create Document
    public async Task<string> CreateDocumentAsync(dynamic document)
    {
        ItemResponse<dynamic> response = await _container.CreateItemAsync(
            document,
            new PartitionKey(document.partitionKey));
        
        return response.Resource.id;
    }
    
    // Read Document
    public async Task<T> ReadDocumentAsync<T>(string id, string partitionKey)
    {
        ItemResponse<T> response = await _container.ReadItemAsync<T>(
            id,
            new PartitionKey(partitionKey));
        
        return response.Resource;
    }
    
    // Query Documents
    public async Task<List<T>> QueryDocumentsAsync<T>(string query)
    {
        var queryDefinition = new QueryDefinition(query);
        var results = new List<T>();
        
        using (FeedIterator<T> feedIterator = _container.GetItemQueryIterator<T>(queryDefinition))
        {
            while (feedIterator.HasMoreResults)
            {
                FeedResponse<T> response = await feedIterator.ReadNextAsync();
                foreach (T item in response)
                {
                    results.Add(item);
                }
            }
        }
        
        return results;
    }
    
    // Update Document
    public async Task UpdateDocumentAsync(string id, string partitionKey, dynamic updatedDocument)
    {
        await _container.UpsertItemAsync(updatedDocument, new PartitionKey(partitionKey));
    }
    
    // Delete Document
    public async Task DeleteDocumentAsync(string id, string partitionKey)
    {
        await _container.DeleteItemAsync<dynamic>(id, new PartitionKey(partitionKey));
    }
}

// Model
public class User
{
    [JsonProperty("id")]
    public string Id { get; set; }
    
    public string partitionKey { get; set; }
    
    public string Name { get; set; }
    
    public string Email { get; set; }
    
    public DateTime CreatedAt { get; set; }
}

// Usage
public class CosmosDBService
{
    private readonly AzureCosmosDBManager _manager;
    
    public CosmosDBService(AzureCosmosDBManager manager)
    {
        _manager = manager;
    }
    
    public async Task<string> CreateUserAsync(User user)
    {
        user.Id = Guid.NewGuid().ToString();
        user.partitionKey = user.Email;
        user.CreatedAt = DateTime.UtcNow;
        
        return await _manager.CreateDocumentAsync(user);
    }
    
    public async Task<User> GetUserAsync(string id, string email)
    {
        return await _manager.ReadDocumentAsync<User>(id, email);
    }
    
    public async Task<List<User>> SearchUsersByNameAsync(string namePrefix)
    {
        string query = "SELECT * FROM c WHERE STARTSWITH(c.Name, @prefix)";
        var queryDefinition = new QueryDefinition(query)
            .WithParameter("@prefix", namePrefix);
        
        var results = new List<User>();
        using (FeedIterator<User> feedIterator = _manager._container.GetItemQueryIterator<User>(queryDefinition))
        {
            while (feedIterator.HasMoreResults)
            {
                FeedResponse<User> response = await feedIterator.ReadNextAsync();
                results.AddRange(response);
            }
        }
        
        return results;
    }
}
```

### **5.3 Azure MySQL/PostgreSQL**

```bash
# Create MySQL Server
az mysql server create \
  --resource-group myRG \
  --name mymysqlserver \
  --location eastus \
  --admin-user mysqladmin \
  --admin-password ComplexPassword123! \
  --sku-name B_Gen5_1 \
  --storage-size 51200

# Create PostgreSQL Server
az postgres server create \
  --resource-group myRG \
  --name mypostgresserver \
  --location eastus \
  --admin-user postgresadmin \
  --admin-password ComplexPassword123! \
  --sku-name B_Gen5_1 \
  --storage-size 51200

# Create Database
az mysql db create \
  --resource-group myRG \
  --server-name mymysqlserver \
  --name mydatabase
```

---

## **6. Networking** {#networking}

### **6.1 Virtual Network (VNet)**

```bash
# Create Virtual Network
az network vnet create \
  --resource-group myRG \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name mySubnet \
  --subnet-prefix 10.0.1.0/24

# Create Subnet
az network vnet subnet create \
  --resource-group myRG \
  --vnet-name myVNet \
  --name mySubnet2 \
  --address-prefix 10.0.2.0/24

# List VNets
az network vnet list --resource-group myRG

# Delete VNet
az network vnet delete --resource-group myRG --name myVNet
```

**C# Example:**

```csharp
using Azure.Identity;
using Azure.ResourceManager;
using Azure.ResourceManager.Network;
using Azure.ResourceManager.Network.Models;

public class AzureNetworkManager
{
    private readonly ArmClient _armClient;
    
    public AzureNetworkManager()
    {
        _armClient = new ArmClient(new DefaultAzureCredential());
    }
    
    // Create VNet
    public async Task<string> CreateVNetAsync(
        string resourceGroupName,
        string vnetName,
        string addressPrefix)
    {
        var subscription = _armClient.GetDefaultSubscription();
        var resourceGroupResource = await subscription.GetResourceGroupAsync(resourceGroupName);
        
        var vnetData = new VirtualNetworkData
        {
            Location = new AzureLocation("eastus"),
            AddressPrefixes = { addressPrefix },
            Subnets =
            {
                new SubnetData
                {
                    Name = "default",
                    AddressPrefix = addressPrefix.Replace("0/16", "1/24")
                }
            }
        };
        
        var collection = resourceGroupResource.GetVirtualNetworks();
        var operation = await collection.CreateOrUpdateAsync(WaitUntil.Completed, vnetName, vnetData);
        
        return operation.Value.Id;
    }
}
```

### **6.2 Network Security Group (NSG)**

```bash
# Create NSG
az network nsg create \
  --resource-group myRG \
  --name myNSG

# Add Inbound Rule
az network nsg rule create \
  --resource-group myRG \
  --nsg-name myNSG \
  --name AllowHTTP \
  --priority 100 \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 80 \
  --access Allow \
  --protocol Tcp

# Add Outbound Rule
az network nsg rule create \
  --resource-group myRG \
  --nsg-name myNSG \
  --name DenyInternet \
  --priority 100 \
  --source-address-prefixes 'VirtualNetwork' \
  --source-port-ranges '*' \
  --destination-address-prefixes 'Internet' \
  --destination-port-ranges '*' \
  --access Deny \
  --protocol '*' \
  --direction Outbound

# List Rules
az network nsg rule list --resource-group myRG --nsg-name myNSG
```

### **6.3 Load Balancer**

```bash
# Create Public IP
az network public-ip create \
  --resource-group myRG \
  --name myPublicIP \
  --sku Standard

# Create Load Balancer
az network lb create \
  --resource-group myRG \
  --name myLB \
  --sku Standard \
  --public-ip-address myPublicIP \
  --frontend-ip-name myFrontEnd \
  --backend-pool-name myBackEnd

# Create Health Probe
az network lb probe create \
  --resource-group myRG \
  --lb-name myLB \
  --name myHealthProbe \
  --protocol tcp \
  --port 80 \
  --path /health

# Create Load Balancer Rule
az network lb rule create \
  --resource-group myRG \
  --lb-name myLB \
  --name myLBRule \
  --protocol tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name myFrontEnd \
  --backend-pool-name myBackEnd \
  --probe-name myHealthProbe
```

### **6.4 Application Gateway**

```bash
# Create Application Gateway
az network application-gateway create \
  --name myAppGateway \
  --location eastus \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet \
  --capacity 2 \
  --sku Standard_v2 \
  --http-settings-cookie-based-affinity Disabled \
  --frontend-port 80 \
  --http-settings-port 80 \
  --http-settings-protocol Http \
  --public-ip-address myPublicIP \
  --cert-password password

# Add Backend Pool
az network application-gateway address-pool create \
  --gateway-name myAppGateway \
  --resource-group myRG \
  --name myBackendPool \
  --servers 10.0.0.4 10.0.0.5

# Add HTTP Setting
az network application-gateway http-settings create \
  --gateway-name myAppGateway \
  --resource-group myRG \
  --name myHttpSetting \
  --port 80 \
  --protocol Http \
  --cookie-based-affinity Disabled

# Add Routing Rule
az network application-gateway rule create \
  --gateway-name myAppGateway \
  --resource-group myRG \
  --name myRule \
  --rule-type Basic \
  --http-listener myHttpListener \
  --backend-pool myBackendPool \
  --http-settings myHttpSetting
```

---

## **7. Containers & Kubernetes** {#containers}

### **7.1 Azure Container Registry (ACR)**

```bash
# Create Container Registry
az acr create \
  --resource-group myRG \
  --name mycontainerregistry \
  --sku Basic

# Login to ACR
az acr login --name mycontainerregistry

# Build Image
az acr build \
  --registry mycontainerregistry \
  --image myapp:latest \
  --file Dockerfile .

# Push Image
docker push mycontainerregistry.azurecr.io/myapp:latest

# List Images
az acr repository list --name mycontainerregistry

# Delete Image
az acr repository delete \
  --name mycontainerregistry \
  --image myapp:latest
```

### **7.2 Azure Kubernetes Service (AKS)**

**Theory:**
- Managed Kubernetes clusters
- Auto-scaling nodes
- Integrated monitoring
- Simplified operations

```bash
# Create AKS Cluster
az aks create \
  --resource-group myRG \
  --name myAKSCluster \
  --node-count 3 \
  --vm-set-type VirtualMachineScaleSets \
  --load-balancer-sku standard \
  --enable-managed-identity \
  --network-plugin azure \
  --network-policy azure \
  --docker-bridge-address 172.17.0.1/16 \
  --service-cidr 10.0.0.0/16 \
  --dns-service-ip 10.0.0.10

# Get Credentials
az aks get-credentials \
  --resource-group myRG \
  --name myAKSCluster

# Deploy Application
kubectl apply -f deployment.yaml

# Check Deployment
kubectl get deployments
kubectl get pods
kubectl describe pod <pod-name>

# Scale Cluster
az aks scale \
  --resource-group myRG \
  --name myAKSCluster \
  --node-count 5

# Enable Auto-scaling
az aks update \
  --resource-group myRG \
  --name myAKSCluster \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10

# Delete Cluster
az aks delete \
  --resource-group myRG \
  --name myAKSCluster \
  --yes
```

**Kubernetes Deployment YAML:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: mycontainerregistry.azurecr.io/myapp:latest
        ports:
        - containerPort: 80
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "Production"
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**C# Service in AKS:**

```csharp
// Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    // Health checks for Kubernetes
    services.AddHealthChecks()
        .AddDbContextCheck<AppDbContext>();
    
    services.AddControllers();
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseRouting();
    
    app.UseEndpoints(endpoints =>
    {
        // Liveness probe
        endpoints.MapGet("/health", async context =>
        {
            var result = await context.RequestServices
                .GetRequiredService<HealthCheckService>()
                .CheckHealthAsync();
            
            context.Response.StatusCode = result.Status == HealthStatus.Healthy ? 200 : 503;
            await context.Response.WriteAsJsonAsync(result);
        });
        
        // Readiness probe
        endpoints.MapGet("/ready", async context =>
        {
            var db = context.RequestServices.GetRequiredService<AppDbContext>();
            try
            {
                await db.Database.ExecuteSqlRawAsync("SELECT 1");
                context.Response.StatusCode = 200;
                await context.Response.WriteAsync("Ready");
            }
            catch
            {
                context.Response.StatusCode = 503;
                await context.Response.WriteAsync("Not Ready");
            }
        });
        
        endpoints.MapControllers();
    });
}
```

---

## **8. AI & Machine Learning** {#ai-ml}

### **8.1 Azure Cognitive Services**

```bash
# Create Cognitive Services Account
az cognitiveservices account create \
  --name myCognitiveServices \
  --resource-group myRG \
  --kind TextAnalytics \
  --sku S0 \
  --location eastus \
  --yes

# Get Keys
az cognitiveservices account keys list \
  --name myCognitiveServices \
  --resource-group myRG
```

**C# Example - Text Analytics:**

```csharp
using Azure;
using Azure.AI.TextAnalytics;
using System.Threading.Tasks;

public class AzureTextAnalyticsManager
{
    private readonly TextAnalyticsClient _client;
    
    public AzureTextAnalyticsManager(string endpoint, string apiKey)
    {
        _client = new TextAnalyticsClient(
            new Uri(endpoint),
            new AzureKeyCredential(apiKey));
    }
    
    // Sentiment Analysis
    public async Task<DocumentSentiment> AnalyzeSentimentAsync(string text)
    {
        return await _client.AnalyzeSentimentAsync(text, "en");
    }
    
    // Entity Recognition
    public async Task<CategorizedEntityCollection> RecognizeEntitiesAsync(string text)
    {
        return await _client.RecognizeEntitiesAsync(text, "en");
    }
    
    // Key Phrase Extraction
    public async Task<KeyPhraseCollection> ExtractKeyPhrasesAsync(string text)
    {
        return await _client.ExtractKeyPhrasesAsync(text, "en");
    }
    
    // Language Detection
    public async Task<DetectedLanguage> DetectLanguageAsync(string text)
    {
        return await _client.DetectLanguageAsync(text);
    }
}

// Usage in ASP.NET Core
[ApiController]
[Route("api/[controller]")]
public class TextAnalysisController : ControllerBase
{
    private readonly AzureTextAnalyticsManager _manager;
    
    public TextAnalysisController(AzureTextAnalyticsManager manager)
    {
        _manager = manager;
    }
    
    [HttpPost("sentiment")]
    public async Task<IActionResult> AnalyzeSentiment([FromBody] TextRequest request)
    {
        var sentiment = await _manager.AnalyzeSentimentAsync(request.Text);
        
        return Ok(new
        {
            sentiment = sentiment.Sentiment,
            confidence = sentiment.ConfidenceScores
        });
    }
    
    [HttpPost("entities")]
    public async Task<IActionResult> RecognizeEntities([FromBody] TextRequest request)
    {
        var entities = await _manager.RecognizeEntitiesAsync(request.Text);
        
        return Ok(entities.Select(e => new
        {
            text = e.Text,
            category = e.Category,
            confidence = e.ConfidenceScore
        }));
    }
}

public class TextRequest
{
    public string Text { get; set; }
}
```

### **8.2 Azure Machine Learning**

```bash
# Create ML Workspace
az ml workspace create \
  --name myMLWorkspace \
  --resource-group myRG

# Create Compute
az ml compute create \
  --name myCompute \
  --size STANDARD_D2S_V3 \
  --type AmlCompute \
  --workspace-name myMLWorkspace \
  --resource-group myRG
```

---

## **9. DevOps & Monitoring** {#devops}

### **9.1 Azure Monitor**

```bash
# Create Application Insights
az monitor app-insights component create \
  --app myAppInsights \
  --location eastus \
  --resource-group myRG

# Enable Monitoring on App Service
az webapp config appsettings set \
  --resource-group myRG \
  --name myWebApp \
  --settings APPINSIGHTS_INSTRUMENTATIONKEY=<key>

# Create Action Group (for alerts)
az monitor action-group create \
  --name myActionGroup \
  --resource-group myRG

# Create Alert Rule
az monitor metrics alert create \
  --name highCPU \
  --resource-group myRG \
  --scopes /subscriptions/{subId}/resourceGroups/myRG/providers/Microsoft.Web/sites/myWebApp \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action myActionGroup
```

**C# Application Insights Integration:**

```csharp
using Microsoft.ApplicationInsights;
using Microsoft.ApplicationInsights.DataContracts;
using System;

public class ApplicationInsightsService
{
    private readonly TelemetryClient _telemetryClient;
    
    public ApplicationInsightsService(TelemetryClient telemetryClient)
    {
        _telemetryClient = telemetryClient;
    }
    
    // Track Event
    public void TrackEvent(string eventName, Dictionary<string, string> properties = null)
    {
        _telemetryClient.TrackEvent(eventName, properties);
    }
    
    // Track Exception
    public void TrackException(Exception ex)
    {
        _telemetryClient.TrackException(ex);
    }
    
    // Track Metric
    public void TrackMetric(string metricName, double value)
    {
        _telemetryClient.GetMetric(metricName).TrackValue(value);
    }
    
    // Track Request
    public void TrackRequest(string name, DateTimeOffset startTime, TimeSpan duration, string resultCode)
    {
        _telemetryClient.TrackRequest(name, startTime, duration, resultCode, success: true);
    }
}

// Startup Configuration
public void ConfigureServices(IServiceCollection services)
{
    services.AddApplicationInsightsTelemetry();
    services.AddScoped<ApplicationInsightsService>();
}

// Usage in Controller
[ApiController]
[Route("api/[controller]")]
public class DataController : ControllerBase
{
    private readonly ApplicationInsightsService _appInsights;
    
    public DataController(ApplicationInsightsService appInsights)
    {
        _appInsights = appInsights;
    }
    
    [HttpGet]
    public IActionResult GetData()
    {
        try
        {
            _appInsights.TrackEvent("GetData_Called");
            
            // Business logic
            var data = new { message = "Success" };
            
            _appInsights.TrackMetric("GetData_ResponseTime", 100);
            
            return Ok(data);
        }
        catch (Exception ex)
        {
            _appInsights.TrackException(ex);
            return StatusCode(500, "Internal Server Error");
        }
    }
}
```

### **9.2 Azure DevOps (CI/CD)**

```yaml
# azure-pipelines.yml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '7.x'

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        displayName: 'Build'
        steps:
          - task: UseDotNet@2
            inputs:
              version: $(dotnetVersion)
          
          - task: DotNetCoreCLI@2
            displayName: 'Restore'
            inputs:
              command: 'restore'
              projects: '**/*.csproj'
          
          - task: DotNetCoreCLI@2
            displayName: 'Build'
            inputs:
              command: 'build'
              arguments: '--configuration $(buildConfiguration)'
          
          - task: DotNetCoreCLI@2
            displayName: 'Test'
            inputs:
              command: 'test'
              arguments: '--configuration $(buildConfiguration) --no-build'
          
          - task: DotNetCoreCLI@2
            displayName: 'Publish'
            inputs:
              command: 'publish'
              publishWebProjects: true
              arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
          
          - task: PublishBuildArtifacts@1
            displayName: 'Publish Artifacts'
            inputs:
              pathToPublish: '$(Build.ArtifactStagingDirectory)'
              artifactName: 'drop'

  - stage: Deploy
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployJob
        displayName: 'Deploy to App Service'
        environment: 'Production'
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  displayName: 'Deploy Web App'
                  inputs:
                    azureSubscription: 'AzureSubscription'
                    appType: 'webAppLinux'
                    appName: 'myWebApp'
                    package: '$(Pipeline.Workspace)/drop/MyApp.zip'
                    runtimeStack: 'DOTNETCORE|7.0'
```

---

## **10. Security & Compliance** {#security}

### **10.1 Azure Key Vault**

```bash
# Create Key Vault
az keyvault create \
  --name myKeyVault \
  --resource-group myRG \
  --location eastus

# Add Secret
az keyvault secret set \
  --vault-name myKeyVault \
  --name DatabasePassword \
  --value MySecurePassword123!

# Get Secret
az keyvault secret show \
  --vault-name myKeyVault \
  --name DatabasePassword

# Add Key
az keyvault key create \
  --vault-name myKeyVault \
  --name myKey \
  --ops encrypt decrypt
```

**C# Integration:**

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;
using Azure.Security.KeyVault.Keys;
using System.Threading.Tasks;

public class AzureKeyVaultManager
{
    private readonly SecretClient _secretClient;
    private readonly KeyClient _keyClient;
    
    public AzureKeyVaultManager(string keyVaultUrl)
    {
        _secretClient = new SecretClient(new Uri(keyVaultUrl), new DefaultAzureCredential());
        _keyClient = new KeyClient(new Uri(keyVaultUrl), new DefaultAzureCredential());
    }
    
    // Get Secret
    public async Task<string> GetSecretAsync(string secretName)
    {
        KeyVaultSecret secret = await _secretClient.GetSecretAsync(secretName);
        return secret.Value;
    }
    
    // Set Secret
    public async Task SetSecretAsync(string secretName, string secretValue)
    {
        await _secretClient.SetSecretAsync(secretName, secretValue);
    }
    
    // Encrypt Data
    public async Task<byte[]> EncryptAsync(string keyName, byte[] plaintext)
    {
        var key = await _keyClient.GetKeyAsync(keyName);
        var cryptoClient = key.Value.CryptoClient;
        var result = await cryptoClient.EncryptAsync(EncryptionAlgorithm.RsaOaep, plaintext);
        return result.Ciphertext;
    }
    
    // Decrypt Data
    public async Task<byte[]> DecryptAsync(string keyName, byte[] ciphertext)
    {
        var key = await _keyClient.GetKeyAsync(keyName);
        var cryptoClient = key.Value.CryptoClient;
        var result = await cryptoClient.DecryptAsync(EncryptionAlgorithm.RsaOaep, ciphertext);
        return result.Plaintext;
    }
}

// Startup Configuration
public void ConfigureServices(IServiceCollection services)
{
    var keyVaultUrl = Configuration["KeyVault:VaultUrl"];
    services.AddScoped(_ => new AzureKeyVaultManager(keyVaultUrl));
    
    // Configuration from Key Vault
    var credential = new DefaultAzureCredential();
    var client = new SecretClient(new Uri(keyVaultUrl), credential);
    
    var config = Configuration.AddAzureKeyVault(client);
}

// Usage
public class DataController : ControllerBase
{
    private readonly AzureKeyVaultManager _keyVault;
    
    public DataController(AzureKeyVaultManager keyVault)
    {
        _keyVault = keyVault;
    }
    
    [HttpPost("encrypt")]
    public async Task<IActionResult> EncryptData([FromBody] EncryptRequest request)
    {
        var plaintext = System.Text.Encoding.UTF8.GetBytes(request.Data);
        var ciphertext = await _keyVault.EncryptAsync("myKey", plaintext);
        
        return Ok(new { encrypted = Convert.ToBase64String(ciphertext) });
    }
}

public class EncryptRequest
{
    public string Data { get; set; }
}
```

### **10.2 Azure AD (Active Directory)**

```bash
# Create Service Principal
az ad sp create-for-rbac \
  --name myServicePrincipal \
  --role Contributor \
  --scopes /subscriptions/{subscriptionId}

# Create Application
az ad app create \
  --display-name myApp \
  --homepage "https://myapp.com" \
  --identifier-uris "https://myapp.com"

# Assign Role
az role assignment create \
  --assignee {principalId} \
  --role "Contributor" \
  --scope /subscriptions/{subscriptionId}
```

---

## **11. Real-World Architecture** {#architecture}

### **11.1 Complete E-Commerce Solution on Azure**

```
┌─────────────────────────────────────────────────────────┐
│                  Azure E-Commerce Architecture          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  CLIENT LAYER                                           │
│  ├─ Web App (React/Angular)                            │
│  ├─ Mobile App                                          │
│  └─ Admin Portal                                        │
│                                                         │
│  DELIVERY LAYER (Azure Front Door)                     │
│  ├─ CDN for static content                             │
│  └─ Global routing & SSL termination                   │
│                                                         │
│  API GATEWAY LAYER (Azure API Management)             │
│  ├─ Rate limiting                                       │
│  ├─ Authentication                                      │
│  └─ API versioning                                      │
│                                                         │
│  APPLICATION LAYER                                      │
│  ├─ App Service (Web APIs) - Multiple regions         │
│  ├─ Function Apps (Event processing)                  │
│  ├─ Logic Apps (Workflows)                            │
│  └─ Azure Container Instances (Batch jobs)            │
│                                                         │
│  DATA LAYER                                             │
│  ├─ Azure SQL Database (Relational data)              │
│  ├─ Azure Cosmos DB (Product catalog)                 │
│  ├─ Azure Redis Cache (Session/Product cache)         │
│  ├─ Azure Storage (Blobs for images)                  │
│  └─ Azure Data Lake (Analytics data)                  │
│                                                         │
│  MESSAGING LAYER                                        │
│  ├─ Service Bus (Order processing)                    │
│  ├─ Event Grid (Event distribution)                   │
│  ├─ SignalR (Real-time notifications)                │
│  └─ Azure Queue Storage (Job queues)                  │
│                                                         │
│  SECURITY & COMPLIANCE                                 │
│  ├─ Azure AD (Identity & Access)                      │
│  ├─ Azure Key Vault (Secrets management)              │
│  ├─ Azure Security Center (Threat protection)         │
│  ├─ Network Security Groups (Firewall)                │
│  └─ Application Gateway with WAF                      │
│                                                         │
│  MONITORING & LOGGING                                  │
│  ├─ Application Insights (APM)                        │
│  ├─ Log Analytics                                      │
│  ├─ Azure Monitor (Infrastructure)                    │
│  └─ Azure DevOps (CI/CD, Repos)                       │
│                                                         │
│  BACKUP & DISASTER RECOVERY                            │
│  ├─ Geo-replication                                    │
│  ├─ Automated backups                                  │
│  ├─ Site Recovery                                      │
│  └─ Traffic Manager (Multi-region failover)           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### **11.2 Implementation Code Structure**

```csharp
// Project Structure
/*
ECommerceApi/
├── Controllers/
│   ├── ProductsController.cs
│   ├── OrdersController.cs
│   └── UsersController.cs
├── Services/
│   ├── ProductService.cs
│   ├── OrderService.cs
│   └── PaymentService.cs
├── Repositories/
│   ├── ProductRepository.cs
│   └── OrderRepository.cs
├── Models/
│   ├── Product.cs
│   ├── Order.cs
│   └── User.cs
├── Azure/
│   ├── StorageManager.cs
│   ├── ServiceBusManager.cs
│   ├── CosmosDBManager.cs
│   └── KeyVaultManager.cs
├── Middleware/
│   ├── ExceptionHandlingMiddleware.cs
│   ├── AuthenticationMiddleware.cs
│   └── LoggingMiddleware.cs
├── appsettings.json
├── appsettings.Production.json
└── Startup.cs / Program.cs
*/

// Startup Configuration
public class Startup
{
    public IConfiguration Configuration { get; }
    
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }
    
    public void ConfigureServices(IServiceCollection services)
    {
        // Database
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(Configuration.GetConnectionString("AzureSQLDB")));
        
        // Cosmos DB
        services.AddSingleton(sp => new CosmosClient(
            Configuration["CosmosDB:EndpointUri"],
            Configuration["CosmosDB:PrimaryKey"]));
        
        // Azure Storage
        services.AddSingleton(new BlobContainerClient(
            new Uri(Configuration["Storage:ContainerUri"]),
            new DefaultAzureCredential()));
        
        // Redis Cache
        services.AddStackExchangeRedisCache(options =>
        {
            options.Configuration = Configuration.GetConnectionString("RedisCache");
        });
        
        // Service Bus
        services.AddSingleton(new ServiceBusClient(
            Configuration.GetConnectionString("ServiceBus")));
        
        // Key Vault
        var keyVaultUrl = Configuration["KeyVault:VaultUrl"];
        services.AddAzureClients(builder =>
        {
            builder.AddSecretClient(new Uri(keyVaultUrl))
                   .WithName("KeyVault");
        });
        
        // Application Insights
        services.AddApplicationInsightsTelemetry();
        
        // Services
        services.AddScoped<IProductRepository, ProductRepository>();
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IProductService, ProductService>();
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<IPaymentService, PaymentService>();
        
        // Azure Managers
        services.AddScoped<AzureStorageManager>();
        services.AddScoped<AzureServiceBusManager>();
        services.AddScoped<AzureCosmosDBManager>();
        services.AddScoped<AzureKeyVaultManager>();
        
        // Authentication & Authorization
        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.Authority = $"https://login.microsoftonline.com/{Configuration["AzureAD:TenantId"]}";
                options.Audience = Configuration["AzureAD:ClientId"];
            });
        
        // CORS
        services.AddCors(options =>
        {
            options.AddPolicy("AllowAll", builder =>
            {
                builder.AllowAnyOrigin()
                       .AllowAnyMethod()
                       .AllowAnyHeader();
            });
        });
        
        // Swagger
        services.AddSwaggerGen(c =>
        {
            c.SwaggerDoc("v1", new OpenApiInfo { Title = "E-Commerce API", Version = "v1" });
        });
        
        services.AddControllers();
    }
    
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
            app.UseSwagger();
            app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "E-Commerce API v1"));
        }
        else
        {
            app.UseExceptionHandler("/error");
            app.UseHsts();
        }
        
        app.UseMiddleware<ExceptionHandlingMiddleware>();
        app.UseMiddleware<LoggingMiddleware>();
        
        app.UseHttpsRedirection();
        app.UseCors("AllowAll");
        
        app.UseRouting();
        app.UseAuthentication();
        app.UseAuthorization();
        
        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllers();
            
            // Health checks
            endpoints.MapHealthChecks("/health");
        });
    }
}

// Example Service Implementation
public interface IProductService
{
    Task<Product> GetProductAsync(string id);
    Task<IEnumerable<Product>> SearchProductsAsync(string query);
    Task<string> CreateProductAsync(CreateProductRequest request);
    Task UploadProductImageAsync(string productId, Stream imageStream);
}

public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    private readonly AzureCosmosDBManager _cosmosManager;
    private readonly AzureStorageManager _storageManager;
    private readonly IMemoryCache _cache;
    private readonly ILogger<ProductService> _logger;
    
    public ProductService(
        IProductRepository repository,
        AzureCosmosDBManager cosmosManager,
        AzureStorageManager storageManager,
        IMemoryCache cache,
        ILogger<ProductService> logger)
    {
        _repository = repository;
        _cosmosManager = cosmosManager;
        _storageManager = storageManager;
        _cache = cache;
        _logger = logger;
    }
    
    public async Task<Product> GetProductAsync(string id)
    {
        // Try cache first
        string cacheKey = $"product_{id}";
        if (_cache.TryGetValue(cacheKey, out Product cachedProduct))
            return cachedProduct;
        
        // Get from Cosmos DB
        var product = await _cosmosManager.ReadDocumentAsync<Product>(id, id);
        
        if (product != null)
        {
            // Cache for 1 hour
            _cache.Set(cacheKey, product, TimeSpan.FromHours(1));
        }
        
        _logger.LogInformation($"Retrieved product: {id}");
        return product;
    }
    
    public async Task<IEnumerable<Product>> SearchProductsAsync(string query)
    {
        _logger.LogInformation($"Searching products: {query}");
        
        string sqlQuery = $"SELECT * FROM c WHERE CONTAINS(c.Name, '{query}') OR CONTAINS(c.Description, '{query}')";
        return await _cosmosManager.QueryDocumentsAsync<Product>(sqlQuery);
    }
    
    public async Task<string> CreateProductAsync(CreateProductRequest request)
    {
        var product = new Product
        {
            Id = Guid.NewGuid().ToString(),
            Name = request.Name,
            Description = request.Description,
            Price = request.Price,
            Stock = request.Stock,
            CreatedAt = DateTime.UtcNow
        };
        
        await _cosmosManager.CreateDocumentAsync(product);
        _logger.LogInformation($"Product created: {product.Id}");
        
        return product.Id;
    }
    
    public async Task UploadProductImageAsync(string productId, Stream imageStream)
    {
        string blobName = $"products/{productId}/image.jpg";
        await _storageManager.UploadBlobAsync(blobName, imageStream);
        
        _logger.LogInformation($"Image uploaded for product: {productId}");
    }
}

// Controller
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;
    
    public ProductsController(IProductService service)
    {
        _service = service;
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetProduct(string id)
    {
        var product = await _service.GetProductAsync(id);
        if (product == null)
            return NotFound();
        
        return Ok(product);
    }
    
    [HttpGet("search")]
    public async Task<ActionResult<IEnumerable<Product>>> SearchProducts(string query)
    {
        var products = await _service.SearchProductsAsync(query);
        return Ok(products);
    }
    
    [HttpPost]
    public async Task<ActionResult> CreateProduct([FromBody] CreateProductRequest request)
    {
        string productId = await _service.CreateProductAsync(request);
        return CreatedAtAction(nameof(GetProduct), new { id = productId }, null);
    }
    
    [HttpPost("{id}/image")]
    public async Task<IActionResult> UploadImage(string id, IFormFile file)
    {
        using (var stream = file.OpenReadStream())
        {
            await _service.UploadProductImageAsync(id, stream);
        }
        
        return NoContent();
    }
}
```

---

## **Summary Table**

| Service | Purpose | Use Case | Pricing |
|---------|---------|----------|---------|
| **App Service** | Web hosting | Web apps, APIs | Per compute hour |
| **Functions** | Serverless | Events, scheduled tasks | Per execution |
| **Container Instances** | Container hosting | Docker images | Per second |
| **AKS** | Kubernetes | Microservices | Per VM node |
| **SQL Database** | Relational DB | Structured data | Per DTU/vCore |
| **Cosmos DB** | NoSQL | Global distribution | Per RU/second |
| **Blob Storage** | Object storage | Files, backups | Per GB stored |
| **Service Bus** | Messaging | Async communication | Per operation |
| **Functions** | Serverless computing | Event-driven | Per execution |
| **Key Vault** | Secrets management | Credentials | Per operation |

---

## **Key Takeaways**

✅ **Azure is a comprehensive cloud platform** with 200+ services
✅ **Choose services based on requirements:** IaaS (VMs), PaaS (App Services), SaaS (O365)
✅ **Leverage managed services** to reduce operational overhead
✅ **Use regional redundancy** for high availability
✅ **Implement proper security** with Azure AD, Key Vault, and NSGs
✅ **Monitor and log everything** with Application Insights and Log Analytics
✅ **Use CI/CD pipelines** for automated deployments
✅ **Scale automatically** with auto-scaling rules
✅ **Cost-optimize** using reserved instances and spot VMs
✅ **Disaster recovery** is critical - implement geo-replication

This comprehensive guide covers Azure fundamentals through production-ready architectures! 🚀
