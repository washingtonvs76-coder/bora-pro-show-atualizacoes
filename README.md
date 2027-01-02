# Bora pro Show — fonte de atualização automática

Repositório público: `washingtonvs76-coder/bora-pro-show-atualizacoes`
(branch `main`, arquivos na raiz: `versao.json`, `cliente.apk.b64`,
`README.md`).

**Administrador NUNCA entra nesta fonte pública** (prova do dono
dentro do aplicativo). Entrega do Administrador é privada, direto
ao Washington. Não existe `admin.apk.b64` aqui; se aparecer, apagar
antes de publicar. Por isso `admin` e `sha256.admin` ficam vazios e
`versaoCodigoAdmin` fica 10: número maior sem endereço público
acenderia o botão vermelho sem download e travaria a atualização
do Cliente nos Administradores antigos. O Administrador v13 em
diante ignora versão sem endereço público.

Estado 2027-01-02: Cliente v14 nesta fonte (sha256 no
`versao.json`); Administrador v14 privado, um botão só
verde/vermelho com linha amarela, sem botão repetido do painel.
Regra Washington 2027-01-02: Cliente e Administrador sempre na
mesma versão; subir um, subir o outro junto.

Cliente lê `versao.json` a cada 60 segundos e ao reabrir, sem
botão/barra visível; atualização por dentro. Administrador tem um
botão grande sempre visível: verde ✔ ATUALIZADO / vermelho
⬆ TEM ATUALIZAÇÃO, com as duas versões; um toque também
sincroniza a página do painel. Limite do Android fora da Play
Store: toque final **Instalar** e **Permitir desta fonte** uma vez.

## Publicar uma versão nova do Cliente
1. Subir `versionCode`/`versionName` do Cliente (+1), mesma
   assinatura, compilar.
2. Gerar o `cliente.apk.b64` novo (base64 do APK final) e o
   sha256 do APK.
3. Atualizar `versao.json`: `versaoCodigoCliente` e o sha256 do
   cliente. Nunca rebaixar número. Não mexer no Administrador
   nesta fonte.
4. Subir `versao.json` + `cliente.apk.b64` (+ este README se
   mudou) para a raiz do repositório (`main`) e conferir o raw
   público 3x (versão, tamanho e sha256 do APK decodificado).
5. Só depois atualizar o servidor `/baixar` para a mesma versão
   (ele busca o APK desta fonte e confere tamanho/sha256; fora de
   ordem, o download responde erro).
