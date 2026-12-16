# RAG Demo – Grounded Answers with Azure OpenAI

A C# console app that answers questions about a document using Azure OpenAI, and answers
**only** from that document. If the answer isn't in the document, it says so instead of
guessing.

## Why the document is fictional

The app answers questions about *Dan's Basketball League*, a made-up league with real team
names in the wrong sports (the Chicago Bears, the New York Cosmos, the Houston Rockets).
Because these facts don't exist anywhere else, a correct answer proves it came from the
document and not from the model's training data.

The trap question proves the opposite: "Who won the NBA championship the last 10 years?" is something the model
knows, but it isn't in the document, so the app correctly answers "I can't find that in the
document."

## Stack

- C# / .NET 10 console app
- Azure OpenAI (Azure AI Foundry), gpt-4.1-mini
- **Microsoft Entra ID** authentication via `DefaultAzureCredential` – no API keys in code or
  config
- Endpoint and deployment name in `appsettings.json`

## Screenshots

**Answer from the document**

![Answer from the document](answer.png)

**Trap question – not in the document**

![Trap question](trap.png)

**System prompt**

![System prompt](system-prompt.png)

## Next steps

- Chunk and embed documents, then retrieve only the most relevant chunks (SQL Server vector
  search or Azure AI Search) instead of sending the whole document
- Filter retrieved chunks by the user's Entra groups so users only see documents they're
  allowed to see
- Deploy to Azure App Service using a managed identity

*Source code available on request.*
