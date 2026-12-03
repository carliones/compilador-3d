# Compilador 3D

Executável portátil do Compilador 3D para Windows. A versão portátil roda sem instalação.

## Como baixar e executar

1. Entre no GitHub com uma conta que tenha acesso a este repositório privado.
2. Abra a [release v0.1.0](https://github.com/carliones/compilador-3d/releases/tag/v0.1.0) e baixe `Compilador.3D.0.1.0.exe` na seção **Assets**.
3. Abra a pasta de downloads e dê dois cliques no arquivo `.exe`.

## Alertas do Windows e do antivírus

O executável não tem assinatura digital. O Windows pode exibir um alerta de editor desconhecido, e o antivírus pode bloquear o arquivo. Mantenha o antivírus ativado. Desativá-lo ou removê-lo, mesmo temporariamente, reduz a proteção do computador.

Se houver um alerta, confira se o arquivo veio da release acima. Para verificar a integridade do download, abra o PowerShell na pasta do arquivo e execute:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Compilador.3D.0.1.0.exe'
```

Compare o resultado com o SHA-256 da versão `v0.1.0`.

```text
a971ff637c2f1e0621b6c706aa1e3f374357a7a008a359cbe2276737d5933a6e
```

Se o valor for diferente ou o bloqueio persistir, consulte o responsável pelo projeto antes de executar o arquivo.

## Licença

O Compilador 3D não possui uma licença publicada neste repositório. Consulte o responsável pelo projeto antes de redistribuir o executável.
