## Como usar
### Adicionar o pacote
`dotnet add package rmdev.sefaz`

### Código
```csharp 
using var sefaz = new Sefaz.Core.Sefaz(caminhoCertificado, senhaCertificado);
await sefaz.DownloadNFe(codigoUF, cnpj, chaveNFe, localArquivo);
```
