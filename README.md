<h1 align="center">📂 FTP Data Extractor</h1>

<p align="center">
  Biblioteca .NET que se conecta a um servidor FTP e retorna os metadados dos arquivos de um diretório.
</p>

<p align="center">
  <img alt=".NET 6" src="https://img.shields.io/badge/.NET-6-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-10-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img alt="NUnit" src="https://img.shields.io/badge/testes-NUnit-22C55E?style=for-the-badge"/>
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16A34A?style=for-the-badge"/>
</p>

---

## 📖 Sobre

Plugin criado para rotinas de integração que precisam saber **quais arquivos existem em um diretório FTP** antes de processá-los. A biblioteca abre a conexão, lista o diretório e devolve um modelo simples com os arquivos encontrados.

O acesso ao FTP fica atrás de uma interface de repositório, o que permite substituir a implementação em testes ou trocar o protocolo sem alterar quem consome o plugin.

## ✨ Funcionalidades

- 🔌 **Conexão com servidor FTP** a partir de URL, usuário e senha
- 📄 **Listagem de arquivos** com nome e extensão separados
- 🔢 **Contagem de arquivos** e indicação de diretório vazio
- 🧩 **Contrato por interface** (`IPluginFTP`), pronto para injeção de dependência

## 📦 Retorno

| Campo | Tipo | Descrição |
|---|---|---|
| `Files` | `FilesModel[]` | Lista com `FileName` e `FileExtension` de cada arquivo |
| `AmountFiles` | `string` | Quantidade de arquivos encontrados |
| `FolderIsEmpty` | `bool` | Indica se o diretório está vazio |

## 💻 Uso

```csharp
using PluginFTP.Repository;

var plugin = new PluginFTP.PluginFTP(new SearchArchiveRepository());

var resultado = plugin.Execute(
    url: "ftp://servidor/diretorio/",
    user: Environment.GetEnvironmentVariable("FTP_USER")!,
    pass: Environment.GetEnvironmentVariable("FTP_PASS")!);

if (resultado.FolderIsEmpty == true)
{
    Console.WriteLine("Diretório vazio.");
    return;
}

foreach (var arquivo in resultado.Files!)
    Console.WriteLine($"{arquivo.FileName}{arquivo.FileExtension}");
```

> 🔒 Não versione credenciais. Leia usuário e senha de variáveis de ambiente ou de um cofre de segredos.

## 🏗️ Estrutura

```text
PluginFTP/
├── IPluginFTP.cs        Contrato público do plugin
├── PluginFTP.cs         Implementação
├── Models/              FilesModel e PluginFtpModel
└── Repository/          Acesso ao servidor FTP
Tests/                   Testes com NUnit
```

## 🛠️ Tecnologias

| Item | Tecnologia |
|---|---|
| Linguagem e runtime | C# · .NET 6 |
| Acesso FTP | `FtpWebRequest` (`System.Net`) |
| Testes | NUnit |

## 🚀 Como executar

```bash
git clone https://github.com/tallesvini/ftp-data-extractor.git
cd ftp-data-extractor
dotnet build
```

## 🧪 Testes

```bash
dotnet test
```

O teste existente é de integração e precisa de um servidor FTP acessível, com URL e credenciais configuradas.

## 🗺️ Próximos passos

- [ ] Publicar como pacote NuGet
- [ ] Suporte a FTPS e SFTP
- [ ] API assíncrona com `CancellationToken`
- [ ] Testes unitários com o repositório simulado

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE.txt).

## 👤 Autor

**Talles Vinicius** · [GitHub](https://github.com/tallesvini) · [LinkedIn](https://www.linkedin.com/in/tallesvinicius/)
