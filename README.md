# Âncora — site instalável (PWA)

**Site:** https://contatojoaorocha27-rgb.github.io/ancora-protecao-navegacao/  
**Código e arquivos:** https://github.com/contatojoaorocha27-rgb/ancora-protecao-navegacao

No celular, abra o site no navegador e use **Adicionar à Tela de Início** (iPhone/iPad: Safari → Compartilhar; Android: Chrome → menu ⋮ → Instalar app/Adicionar à tela inicial).

## Ativação do filtro

- **Android:** o site encaminha para DNS Privado. Informe `family-filter-dns.cleanbrowsing.org` nas configurações de rede e volte para confirmar.
- **iPhone/iPad:** baixe `ancora-family.mobileconfig`, abra-o e conclua a instalação em Ajustes → Perfil baixado. O perfil usa DNS-over-HTTPS do CleanBrowsing Family.
- **Windows:** use o pacote `ancora-windows-mvp.zip`.

## Limites importantes

Este PWA é uma tela de orientação e controle local; ele não filtra a rede sozinho. O filtro depende da configuração DNS instalada no sistema. A senha configurada no site protege somente o botão **Desativar** dentro da página e não impede que alguém remova o perfil ou troque o DNS nas configurações do aparelho. O estado ativado é confirmado manualmente pelo usuário, pois o site não consegue verificar as configurações do sistema.

DNS bloqueia domínios adultos conhecidos e pode ativar filtros de busca compatíveis, mas não analisa cada imagem ou publicação dentro de redes sociais. As consultas DNS configuradas são encaminhadas ao serviço CleanBrowsing. Não existe conta Âncora, backend, sincronização, senha central ou recuperação remota.

O perfil iOS usa o payload tradicional `com.apple.dnsSettings.managed`; consulte a [documentação da Apple](https://developer.apple.com/documentation/devicemanagement/dnssettings) e o [guia do CleanBrowsing](https://cleanbrowsing.org/apple-dns).