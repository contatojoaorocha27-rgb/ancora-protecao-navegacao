# Âncora instalável — protótipo PWA

Este é um site estático que pode ser adicionado à tela inicial como atalho. O site não tem backend, não cria contas e não envia dados de uso a um servidor Âncora.

## O que a versão faz

- Mostra uma tela responsiva de status, ativação e desativação.
- No Android, explica e tenta abrir a configuração **DNS Privado** do sistema; a pessoa informa `family-filter-dns.cleanbrowsing.org`.
- No iPhone/iPad, oferece um perfil `.mobileconfig` com DNS-over-HTTPS do CleanBrowsing Family.
- No Windows, oferece o pacote Windows existente.
- Pode ser instalada como atalho (PWA) e mantém a interface disponível offline.

## O que a versão não faz

- O atalho web, sozinho, não filtra tráfego nem fica trabalhando em background. O filtro real é a configuração DNS nativa do Android/iOS.
- O estado “confirmado” é marcado pela própria pessoa: o site não pode ler as Configurações do sistema e verificar o filtro.
- A senha do responsável protege somente o botão dentro deste site. Quem controla o aparelho pode remover o perfil DNS ou trocar o DNS pelas Configurações.
- DNS filtra domínios conhecidos, não cada imagem/postagem dentro de redes sociais. O resolver CleanBrowsing recebe as consultas DNS encaminhadas.
- Não há uma senha central ou recuperação remota, pois não há backend.

O payload tradicional `com.apple.dnsSettings.managed` é aceito para instalação manual, mas a Apple o marca como deprecated a partir do iOS/iPadOS 27. Em versões futuras, o perfil deve ser atualizado para o formato de declaração mais recente da Apple. A Apple informa que perfil DNS instalado manualmente aplica-se a redes Wi-Fi e celular, e pode ser removido em Ajustes. [Referência Apple DNSSettings](https://developer.apple.com/documentation/devicemanagement/dnssettings) · [CleanBrowsing Apple DNS](https://cleanbrowsing.org/apple-dns).

## Publicar sem custo

Use GitHub Pages com este diretório como raiz do site (plano gratuito para repositórios públicos). Um usuário GitHub precisa conectar/autorizar a conta e selecionar o repositório; não há credencial GitHub disponível neste ambiente neste momento.

