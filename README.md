# Livro de Ponto Android V06
Projeto para tablet ou celular Android 8 ou superior, com Android System WebView atualizado. Funciona localmente, sem login e sem sincronização. Mantenha o bloqueio de tela do tablet ativo. O app não controla perfis de acesso.

## Gerar no GitHub
1. Na conta Bala366, crie um repositório privado chamado LivroPontoAndroid. Use a branch main.
2. Extraia o ZIP e envie o conteúdo da pasta, com app, settings.gradle, build.gradle e teste.cjs na raiz. Não envie o ZIP fechado. Não publique backups JSON, senhas ou chaves.
3. Confira se existe .github/workflows/android.yml. Se o envio pelo navegador omitir a pasta oculta, use Add file > Create new file, digite .github/workflows/android.yml e cole o YAML fornecido na conversa. Salve em main.
4. Em Actions, escolha Livro de Ponto Android V06. Se necessário, clique Run workflow. Abra a execução concluída e baixe LivroPonto-Android-V06 em Artifacts. Extraia o ZIP e instale o APK no tablet. Se o Android pedir autorização, permita apenas ao aplicativo usado para abrir o APK e retire essa permissão depois.
5. Para teste, sem segredos, é gerado um APK de depuração. A chave pode mudar na próxima compilação. Use uma assinatura permanente antes de iniciar uso contínuo. Desinstalar ou limpar os dados apaga a base local.

## Assinatura permanente para futuras atualizações
Em um computador com JDK 17 instalado, no PowerShell, fora do repositório, use:
```
keytool -genkeypair -keystore ponto.jks -storetype PKCS12 -alias ponto -keyalg RSA -keysize 3072 -validity 10000
[Convert]::ToBase64String([IO.File]::ReadAllBytes((Resolve-Path .\\ponto.jks).Path)) | Set-Clipboard
```
Crie uma senha forte e guarde o arquivo e a senha em local seguro. Não envie a chave para o repositório. Em Settings > Secrets and variables > Actions > New repository secret, cole o conteúdo da área de transferência em PONTO_KEYSTORE e crie PONTO_PASSWORD com a senha. Limpe a área de transferência. Rode o workflow de novo. Guarde a mesma chave, mantenha o applicationId e aumente versionCode nas próximas versões. Se já instalou o APK de teste, exporte e confira o backup antes de trocar de assinatura.

## Dados
No PC, use Backup. Transfira o JSON com segurança para o tablet. Abra Configurações > Restaurar backup. Confira o total de funcionários e batidas. A importação substitui a base inteira. Recuperar base anterior alterna para a última cópia local anterior à importação. Faça backups externos periódicos e antes de atualizar. Não registre simultaneamente em duas bases se pretende juntar os dados. Não há mesclagem.
Novo cadastro em Funcionários. Selecione o funcionário no painel antes de marcar. Em Registros, use Completar dia para uma saída esquecida e Editar para corrigir o horário. Em Relatórios, escolha Imprimir / Salvar PDF e selecione Salvar como PDF no Android. A jornada segue o cálculo do desktop, com um intervalo de almoço no mesmo dia. O horário usa o relógio do aparelho. Controle interno sem certificação de ponto eletrônico.
