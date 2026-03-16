# TestRepo
Used to test Github automation

using AgentD.Core.Execution;
using AgentD.Core.Repositories;
using AgentD.Core.Secrets;
using AgentD.Core.Tools;
using AgentD.Functions.Triggers;
using AgentD.Plugins;
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;
using Microsoft.Azure.Cosmos;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using System.Text.Json;

var builder = FunctionsApplication.CreateBuilder(args);

builder.ConfigureFunctionsWebApplication();

builder.Services
    .AddApplicationInsightsTelemetryWorkerService()
    .ConfigureFunctionsApplicationInsights();

// Cosmos DB
builder.Services.AddSingleton<CosmosClient>(sp =>
{
    var connectionString = Environment.GetEnvironmentVariable("CosmosDb__ConnectionString")
        ?? throw new InvalidOperationException("CosmosDb__ConnectionString is not configured.");
    var options = new CosmosClientOptions
    {
        UseSystemTextJsonSerializerWithOptions = new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        }
    };
    return new CosmosClient(connectionString, options);
});

builder.Services.AddSingleton<IRegistrationRepository>(sp =>
{
    var client = sp.GetRequiredService<CosmosClient>();
    var databaseName = Environment.GetEnvironmentVariable("CosmosDb__DatabaseName") ?? "agentd";
    var container = client.GetContainer(databaseName, "registrations");
    return new CosmosRegistrationRepository(container);
});

builder.Services.AddSingleton<IAgentStateRepository>(sp =>
{
    var client = sp.GetRequiredService<CosmosClient>();
    var databaseName = Environment.GetEnvironmentVariable("CosmosDb__DatabaseName") ?? "agentd";
    var container = client.GetContainer(databaseName, "agent-state");
    return new CosmosAgentStateRepository(container);
});

// Key Vault SecretClient (nullable for local dev)
builder.Services.AddSingleton<SecretClient?>(sp =>
{
    var uri = Environment.GetEnvironmentVariable("KeyVault__Uri");
    if (string.IsNullOrWhiteSpace(uri))
        return null;
    return new SecretClient(new Uri(uri), new DefaultAzureCredential());
});

// Secret resolver
builder.Services.AddSingleton<ISecretResolver, KeyVaultSecretResolver>();

// MCP tool resolver
builder.Services.AddSingleton<McpToolResolver>();

// Native tool providers
builder.Services.AddSingleton<IAgentToolProvider, TeamsNotifyToolProvider>();
builder.Services.AddSingleton<IAgentToolProvider, HttpToolProvider>();

// Tool resolver service
builder.Services.AddSingleton<ToolResolverService>();

// Agent execution services (Phase 6)
builder.Services.AddSingleton<IChatClientFactory, ChatClientFactory>();
builder.Services.AddSingleton<IAgentExecutionService, AgentExecutionService>();

// HTTP clients - IHttpClientFactory used by tool providers via CreateClient() per-request
builder.Services.AddHttpClient();

builder.Build().Run();
