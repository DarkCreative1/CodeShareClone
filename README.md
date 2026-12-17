# CodeShareClone

![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-Real--Time-blue)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/github/license/DarkCreative1/CodeShareClone)
![GitHub Stars](https://img.shields.io/github/stars/DarkCreative1/CodeShareClone)
![GitHub Issues](https://img.shields.io/github/issues/DarkCreative1/CodeShareClone)
![Last Commit](https://img.shields.io/github/last-commit/DarkCreative1/CodeShareClone)

A lightweight, open-source, real-time collaborative code sharing application built with ASP.NET Core MVC, SignalR, and SQLite.

CodeShareClone enables developers to create, share, and collaboratively edit code snippets through unique URLs, with real-time synchronization and automatic persistence.

---

## Features

- **Real-time collaboration** — Synchronize code changes across connected clients using SignalR.
- **Automatic saving** — Persist code changes to a SQLite database with debounced writes.
- **Shareable URLs** — Create unique GUID-based links for individual code snippets.
- **Collaborative editing** — Edit the same code snippet from multiple browsers or devices.
- **Code management** — View, manage, and delete saved code snippets.
- **Dark interface** — A minimal, developer-friendly dark theme.
- **Editor utilities** — Line numbering and tab indentation support.
- **Optimized synchronization** — Throttled broadcasts and debounced database operations.
- **Self-hosted architecture** — Run the application locally or on your own server.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | ASP.NET Core 6.0 MVC |
| Programming Language | C# |
| Real-Time Communication | SignalR |
| Database | SQLite |
| ORM | Entity Framework Core 6.0 |
| Frontend | Razor Views |
| UI Framework | Bootstrap 5 |
| Client-Side Scripting | JavaScript, jQuery |

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- [Git](https://git-scm.com/)
- Entity Framework Core CLI tools

> **Important:** This project currently targets .NET 6, which has reached end of support. Migration to a supported .NET LTS release is recommended before production deployment.

Install the compatible Entity Framework Core CLI:

```bash
dotnet tool install --global dotnet-ef --version "6.*"
```

### Installation

Clone the repository:

```bash
git clone https://github.com/DarkCreative1/CodeShareClone.git
cd CodeShareClone
```

Restore project dependencies:

```bash
dotnet restore
```

Navigate to the application directory:

```bash
cd CodeShareClone
```

Initialize the database:

```bash
dotnet ef database update
```

Start the application:

```bash
dotnet run
```

### Access the Application

Open your browser and navigate to one of the configured local development URLs:

- HTTPS: https://localhost:7209
- HTTP: http://localhost:5192

The actual URLs may vary depending on your launch configuration. Check the terminal output after starting the application.

If you encounter HTTPS development certificate issues, run:

```bash
dotnet dev-certs https --trust
```

## Usage

1. Open the application in your browser.
2. Click **Share code now!** to create a new code snippet.
3. Enter or paste your code into the editor.
4. Copy the generated URL and share it with another developer.
5. Open the same URL in another browser to collaborate in real time.
6. Use the **List of codes** page to manage saved snippets.

Code changes are automatically synchronized between connected clients and persisted to the database.

## Architecture

CodeShareClone uses an ASP.NET Core MVC architecture with SignalR for real-time communication and Entity Framework Core for database persistence.

```mermaid
flowchart TD
    A[Browser Client A] <-->|SignalR| C[ASP.NET Core Application]
    B[Browser Client B] <-->|SignalR| C
    C --> D[SignalR Hub]
    C --> E[MVC Controllers]
    D --> F[Entity Framework Core]
    E --> F
    F --> G[(SQLite Database)]
```

### Real-Time Synchronization

The application uses two mechanisms to manage synchronization and persistence:

| Mechanism | Interval | Purpose |
|---|---|---|
| Throttled Broadcast | 60 ms | Limit the frequency of real-time updates |
| Debounced Persistence | 800 ms | Reduce unnecessary database writes |

```mermaid
flowchart LR
    A[Code Changes] --> B[Throttled Broadcast]
    A --> C[Debounced Persistence]
    B --> D[Connected Clients]
    C --> E[(SQLite Database)]
```

Each code snippet has a unique identifier. Clients viewing the same snippet join the corresponding SignalR group, allowing updates to be distributed to connected participants.

## Project Structure

```text
CodeShareClone/
├── CodeShareClone.sln
├── README.md
└── CodeShareClone/
    ├── Program.cs
    ├── CodeShareClone.csproj
    ├── appsettings.json
    ├── Hubs/
    │   └── CodeHub.cs
    ├── Controllers/
    │   ├── HomeController.cs
    │   └── ShareController.cs
    ├── Models/
    │   ├── Code.cs
    │   └── AppDbContext.cs
    ├── Migrations/
    └── Views/
        ├── Home/
        ├── Share/
        └── Shared/
```

## Database

Code snippets are stored in a local SQLite database named `codes.db`.

Entity Framework Core manages database access and schema migrations.

To apply pending migrations:

```bash
dotnet ef database update
```

> Deleting the database file permanently removes stored code snippets. Back up the database before performing destructive operations.

## Troubleshooting

| Issue | Suggested Solution |
|---|---|
| .NET SDK not found | Install the .NET 6 SDK |
| Entity Framework CLI not found | Install `dotnet-ef` version 6.x |
| HTTPS certificate error | Run `dotnet dev-certs https --trust` |
| SignalR connection fails | Check browser developer tools and network connectivity |
| Database initialization fails | Verify the database configuration and apply migrations |
| Application URL differs | Check the terminal output and launch settings |

## Security and Deployment

CodeShareClone is currently intended for local development, experimentation, and educational use.

Before exposing the application to the public internet, review and implement appropriate security controls, including:

- Authentication and authorization
- Access control for code snippets
- Input validation
- Request rate limiting
- Secure database configuration
- HTTPS configuration
- Dependency updates

Do not store passwords, API keys, access tokens, or other sensitive information in publicly accessible code snippets.

## Roadmap

The following items represent potential future improvements:

- [ ] Migrate to a supported .NET LTS release
- [ ] Add syntax highlighting
- [ ] Add programming language selection
- [ ] Introduce user authentication
- [ ] Implement private and public code snippets
- [ ] Add granular access permissions
- [ ] Introduce code revision history
- [ ] Add Docker support
- [ ] Implement automated unit and integration tests
- [ ] Configure continuous integration with GitHub Actions
- [ ] Improve accessibility and responsive design
- [ ] Expand developer documentation

## Contributing

Contributions from the open-source community are welcome.

You can contribute by:

- Reporting bugs
- Suggesting new features
- Improving documentation
- Writing tests
- Reviewing code
- Submitting pull requests

### Contribution Workflow

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature
```

3. Implement your changes.
4. Build and test the application.
5. Commit your changes.

```bash
git commit -m "feat: describe your changes"
```

6. Push your branch.

```bash
git push origin feature/your-feature
```

7. Open a pull request.

Please keep contributions focused, clearly documented, and consistent with the existing project architecture.

## Issues and Feedback

- [Report a Bug](https://github.com/DarkCreative1/CodeShareClone/issues/new)
- [Request a Feature](https://github.com/DarkCreative1/CodeShareClone/issues/new)
- [View Existing Issues](https://github.com/DarkCreative1/CodeShareClone/issues)
- [View Pull Requests](https://github.com/DarkCreative1/CodeShareClone/pulls)

When reporting a bug, include reproduction steps, expected behavior, actual behavior, and relevant environment information.

## License

This project is described as being distributed under the MIT License. See the repository's [LICENSE](LICENSE) file for the applicable license terms.

## Author and Maintainer

**DarkCreative**

Open Source Developer & Maintainer

- GitHub: [@DarkCreative1](https://github.com/DarkCreative1)
- Website: [darkcreative.xyz](https://darkcreative.xyz)

---

If you find this project useful, consider giving it a star on GitHub or contributing to its development.

**Built with C#, ASP.NET Core, and SignalR.**
