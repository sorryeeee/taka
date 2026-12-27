# Pausa 2.0

Utilitário portátil para revisar aplicativos em segundo plano no Windows 10 e 11 x64. Mostra o uso de CPU e memória e explica a classificação. Nenhum pedido de fechamento é enviado sem confirmação.

[Baixar o ZIP do Pausa 2.0](https://raw.githubusercontent.com/sorryeeee/taka/main/Pausa/Pausa-2.0-Windows-x64.zip)

## Baixar pelo PowerShell

Abra o PowerShell com sua conta normal, copie o bloco inteiro e aperte Enter. Ele baixa o ZIP, compara o SHA-256 e só extrai se o arquivo for idêntico ao pacote publicado. A pasta **Pausa-2.0** será aberta na área de trabalho. O comando não inicia o executável.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $destino = Join-Path ([Environment]::GetFolderPath('DesktopDirectory')) 'Pausa-2.0'
    if (Test-Path -LiteralPath $destino) { throw 'A pasta Pausa-2.0 ja existe. Escolha outro nome.' }
    $zip = Join-Path $env:TEMP ("Pausa-" + [guid]::NewGuid() + ".zip")
    Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/sorryeeee/taka/main/Pausa/Pausa-2.0-Windows-x64.zip' -OutFile $zip
    if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne 'e67c46bc413d6ade0962bf953349bf32ff045b94fe4dc08164b8bf603f9bb243') {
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
4. **Revisar e fechar** pede confirmação. **Ver como sair** mostra apenas instruções. O Pausa não força o encerramento de processos.

O executável não tem assinatura digital. Mantenha as proteções do Windows ligadas. O pacote inclui o código-fonte, os testes e as licenças dos componentes usados. A classificação passou por testes automatizados e simulações. A interface não foi testada em um Windows real.

## Conferir o arquivo

- ZIP de 243.770 bytes
- SHA-256 do ZIP `e67c46bc413d6ade0962bf953349bf32ff045b94fe4dc08164b8bf603f9bb243`
- SHA-256 do executável `96895cda30987a8f8c3961390a1884a07dfe5d64b0d52e14004a1b319404ce16`

O hash confere a integridade da cópia. Ele não certifica a identidade do publicador.
