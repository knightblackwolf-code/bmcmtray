# BMCM Tray Launcher

Aplicativo Windows Forms residente na bandeja para iniciar e monitorar o backend Python/Waitress.

## 🚀 Instalação

### Opção 1: Instalador MSI (Recomendado)

Para usuários finais, use o instalador MSI que instala automaticamente todas as dependências:

1. **Crie o instalador:**
   ```bash
   .\build-installer.bat
   ```

2. **Instale o aplicativo:**
   - Execute `Installer\BMCMTrayLauncher.msi` como administrador
   - O instalador verifica e instala o .NET 8 Desktop Runtime se necessário

3. **Configure e use:**
   - Edite o `appsettings.json` na pasta de instalação
   - Execute pelo menu Iniciar ou atalho na área de trabalho

📖 **Documentação completa do instalador:** Veja `INSTALLER-README.md`

### Opção 2: Instalação Manual (Desenvolvimento)

Para desenvolvimento ou instalação manual:

1. Instale o .NET 8 SDK se ainda não tiver.
2. Ajuste `appsettings.json`:
   - `PythonExePath`: caminho para o `python.exe` do seu ambiente virtual, por exemplo `C:\\sistemaBMCM\\venv\\Scripts\\python.exe`.
   - `WorkingDirectory`: pasta onde está o backend Flask e o módulo `wsgi:app`, por exemplo `C:\\sistemaBMCM`.
   - `WaitressArguments`: argumentos para iniciar o servidor, por exemplo `-m waitress --listen=0.0.0.0:8080 wsgi:app`.
   - `ApplicationUrl`: URL que o navegador deve abrir.
   - `AutoStartWithWindows`: define se o app deve iniciar automaticamente com o Windows (true/false).
3. No PowerShell, execute:

```powershell
cd c:\Users\Usuario\Documents\BMCMTray\BMCMTrayLauncher
dotnet build
dotnet run
```

4. O aplicativo será iniciado e ficará oculto na bandeja do sistema.

## Inicialização Automática com Windows

Para configurar o aplicativo para iniciar automaticamente quando o Windows iniciar:

1. Clique com o botão direito no ícone da bandeja do sistema
2. Selecione "Configurar"
3. Marque a opção "Iniciar automaticamente com o Windows"
4. Clique em "Salvar"

O aplicativo criará um atalho na pasta de inicialização do Windows. Para desabilitar, basta desmarcar a opção e salvar novamente.

## Versão e atualização automática

O BMCM Tray Launcher agora inclui uma versão interna e pode verificar atualizações em um arquivo hospedado no GitHub Raw.

No `appsettings.json`, ajuste as propriedades:

- `EnableAutoUpdateCheck`: true para ativar a checagem automática
- `GitHubRawVersionUrl`: URL do arquivo raw com a versão mais recente (por exemplo `https://raw.githubusercontent.com/usuario/repositorio/main/version.txt`)
- `GitHubRawInstallerUrl`: URL raw do instalador `.msi` ou `.exe` para download automático

A aplicação compara a versão remota com a versão atual do aplicativo e oferece baixar o instalador quando houver atualização disponível.

## Funcionalidades

- inicia o servidor Waitress em segundo plano
- oculta a janela do terminal
- monitorar o processo e reiniciar automaticamente em falhas
- exibe ícone na bandeja com menu rápido
- abre o sistema no navegador
- edita `appsettings.json` diretamente pelo menu "Configurar"
- **inicialização automática com o Windows** (configurável)
- encerra o servidor de forma controlada

## Logs

O arquivo `backend-launcher.log` será gerado na mesma pasta do executável.
Use esse arquivo para verificar falhas de inicialização, saída do servidor e erros do backend.
