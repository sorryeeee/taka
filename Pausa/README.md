# Pausa 2.1

Utilitário portátil para revisar aplicativos em segundo plano no Windows 10 e 11 x64. Mostra o uso de CPU e memória e explica a classificação. Pausa temporária e fechamento exigem confirmação.

[Baixar o ZIP do Pausa 2.1](https://raw.githubusercontent.com/sorryeeee/taka/main/Pausa/Pausa-2.1-Windows-x64.zip)

## Baixar pelo PowerShell

Abra o PowerShell com sua conta normal, copie o bloco inteiro e aperte Enter. Ele baixa o ZIP, compara o SHA-256 e só extrai se o arquivo for idêntico ao pacote publicado. A pasta **Pausa-2.1** será aberta na área de trabalho. O comando não inicia o executável.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $destino = Join-Path ([Environment]::GetFolderPath('DesktopDirectory')) 'Pausa-2.1'
    if (Test-Path -LiteralPath $destino) { throw 'A pasta Pausa-2.1 ja existe. Escolha outro nome.' }
    $zip = Join-Path $env:TEMP ("Pausa-" + [guid]::NewGuid() + ".zip")
    Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/sorryeeee/taka/main/Pausa/Pausa-2.1-Windows-x64.zip' -OutFile $zip
    if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne '37d3966a9942aa8d3648f48e8c7da20823ff09009d79b12bd79e0d84eecc3fbf') {
        throw 'Arquivo diferente do original. Download nao extraido.'
    }
    Expand-Archive -LiteralPath $zip -DestinationPath $destino
    Invoke-Item -LiteralPath $destino
}
```

Se já existir uma pasta com esse nome, o comando para antes de baixar. Para manter a cópia anterior, escolha outro nome para a nova pasta na linha que começa com `$destino`.

## Usar o programa

1. Leia `LEIA-ME.txt` antes de abrir `Pausa.exe`. Não requer instalação nem execução como administrador.
2. Confira os grupos **Opcionais**, **Em uso**, **Manter** e **Incertos**. Escolha um app e clique em **Detalhes**.
3. Verifique chamadas, downloads e edições antes de decidir. A leitura é uma amostra e pode perder atividades. Pressione **F5** para atualizar.
4. **Pausar por 5 min** funciona também com aplicativos sem janela e de função incerta quando o processo e a conta passam nas verificações. Confira o caminho e o PID antes de confirmar. Se houver vários processos, somente o indicado entra em pausa.
5. **Retomar** fica disponível em qualquer aba. A retomada também é solicitada após cinco minutos ou ao sair do Pausa.
6. **Revisar e fechar** pede confirmação. **Ver como sair** mostra apenas instruções. O Pausa não força o encerramento de processos.

**A pausa não libera RAM.** O aplicativo pode ficar sem responder, interromper gravações ou perder uma conexão. Para liberar memória, prefira sair pelo menu do próprio app. Salve seu trabalho antes de confirmar.

A pausa usa funções nativas cuja disponibilidade varia. O programa verifica conta, sessão, arquivo, serviços ativos e proteções do processo. Os itens do sistema e de segurança reconhecidos permanecem bloqueados. A assinatura do app não é exigida para pausar. Em sistemas sem objeto de estado, como o Windows 10, uma segunda instância temporária de Pausa.exe tenta assegurar a retomada se a primeira fechar de forma inesperada. Não finalize essas instâncias à força.

O executável não tem assinatura digital. Mantenha as proteções do Windows ligadas. O pacote inclui o código-fonte, os testes e as licenças dos componentes usados. A classificação passou por testes automatizados e simulações. O programa ainda não foi testado em um Windows real.

## Conferir o arquivo

- ZIP de 271.580 bytes
- SHA-256 do ZIP `37d3966a9942aa8d3648f48e8c7da20823ff09009d79b12bd79e0d84eecc3fbf`
- SHA-256 do executável `7cf7a79084ebce21fb042aa4ad1460f279a9ce8edd43827baea182bf51f9c657`

O hash confere a integridade da cópia. Ele não certifica a identidade do publicador.

[Versão anterior 2.0, sem pausa temporária](./Pausa-2.0-Windows-x64.zip)
