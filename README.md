# Confeitaria Confeitos

Site MVC em ASP.NET Core 9 (C#), com layout básico e conteúdo em português (pt-BR).

## Requisitos
- .NET SDK 9 instalado (`dotnet --version` deve responder)

## Como rodar
```powershell
# Dentro da pasta do workspace
Push-Location "C:\Users\Gustavo Rodrigues\Documents\GitHub\siteConfeitaria";
# Restaurar e compilar
dotnet restore;
dotnet build;
# Executar o site
Push-Location .\ConfeitariaSite.Web;
dotnet run;
# O aplicativo inicia em https://localhost:7048 ou porta similar
# Pressione Ctrl+C para parar
Pop-Location; Pop-Location
```

## Estrutura
- `ConfeitariaSite.sln`: solução .NET
- `ConfeitariaSite.Web`: projeto ASP.NET Core MVC
- `ConfeitariaSite.Tests`: testes xUnit (referenciam o projeto Web)

## Personalização
- Layout: `Views/Shared/_Layout.cshtml`
- Página inicial: `Views/Home/Index.cshtml`
- Estilos: `wwwroot/css/site.css`
- Localização: configurada em `Program.cs` com cultura padrão `pt-BR`

## Próximos passos
- Adicionar páginas de catálogo e contato
- Integrar formulário de pedidos
- Publicar em Azure ou outro provedor

## Publicar no GitHub Pages (Blazor WASM)
O projeto `ConfeitariaSite.Blazor` foi preparado para o GitHub Pages.

1) Habilite o Pages no repositório: Settings → Pages → Source: GitHub Actions
2) Faça push para `main`. O workflow `Deploy Blazor to GitHub Pages` gera e publica o site.
3) O endereço será `https://<seu-usuario>.github.io/<nome-do-repo>/`.

Detalhes técnicos:
- `StaticWebAssetBasePath` é definido para `/<nome-do-repo>` durante o publish.
- O `index.html` é copiado para `404.html` para suportar rotas SPA.
- Um arquivo `.nojekyll` é criado para evitar processamento pelo Jekyll.
