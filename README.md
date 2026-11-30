# montagem-rizzo-versoes

Versões do programa Montagem Rizzo. O programa instalado lê `versao.json` da última release
e baixa sozinho o pacote quando há versão nova.

Cada release traz só o programa (`MontagemRizzo-<versão>.zip`) e o `versao.json` com o SHA-256 do pacote.
Nenhuma foto ou dado de paciente fica aqui.

Para publicar uma versão nova, coloque o pacote e o `versao.json` (gerados por `pacote.py`) em
`pacotes/<versão>/` e envie para a `main`: o fluxo `Publicar versão` cria a release sozinho.
Pastas de versões antigas podem ser apagadas depois de publicadas.
