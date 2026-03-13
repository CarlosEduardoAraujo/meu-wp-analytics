📊 Meu WP Analytics
> Plugin WordPress de analytics próprio — leve, sem dependências externas e com total controle dos seus dados.
![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-blue?logo=wordpress)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple?logo=php)
![Versão](https://img.shields.io/badge/Versão-4.1-green)
![Licença](https://img.shields.io/badge/Licença-GPLv2-orange)
---
📋 Sobre o Plugin
O Meu WP Analytics é uma solução de analytics auto-hospedada para WordPress. Ao contrário do Google Analytics ou outras ferramentas externas, todos os dados de visita ficam armazenados diretamente no banco de dados do seu próprio site — sem envio de informações para servidores de terceiros, sem cookies de rastreamento e sem impacto na performance de carregamento da página.
Ideal para blogs, sites institucionais e lojas WooCommerce que precisam de métricas básicas de acesso com simplicidade e privacidade.
---
✨ Funcionalidades
Rastreamento automático de pageviews via script leve no frontend (sem jQuery)
Widget no Painel (Dashboard) com resumo do dia: pageviews e dispositivos únicos
Coluna de visitas na listagem de Posts e Páginas do admin
Relatório completo com:
Cards de estatísticas (hoje e total)
Gráfico de tendência dos últimos 30 dias (Pageviews × Dispositivos Únicos)
Top 10 páginas mais acessadas
Top 10 origens de tráfego (referrers)
Filtragem de bots e crawlers automática por User-Agent
Visitas de administradores não são registradas, mantendo as métricas limpas
---
🔒 Segurança
Esta versão (4.1) foi revisada com foco em segurança:
Validação de nonce do WordPress REST API em todas as requisições de rastreamento — impede flood e spam no banco de dados
Proteção contra IP Spoofing: o header `X-Forwarded-For` só é aceito se contiver um IP público válido
Todas as URLs são validadas com `FILTER_VALIDATE_URL` antes de serem salvas
Dados do painel usam `wp_json_encode()` para escape seguro no contexto JavaScript
A coluna de visitas na listagem só é exibida para usuários com permissão `manage_options`
Página de relatório protegida com `wp_die()` para acessos não autorizados
---
⚡ Performance
Zero queries N+1 na listagem de posts: uma única query carrega todas as contagens de visitas e as armazena em cache por requisição
Índice composto `(ip_visitante, user_agent)` no banco de dados para acelerar o cálculo de dispositivos únicos
Script de rastreamento no frontend executa apenas após o evento `load`, sem bloquear a renderização da página
---
📦 Instalação
Opção 1 — Upload manual (recomendado)
Faça o download do arquivo `meu-wp-analytics.php` deste repositório
Acesse o painel do seu WordPress: Plugins → Adicionar Novo → Fazer Upload do Plugin
Selecione o arquivo `.php` e clique em Instalar Agora
Após a instalação, clique em Ativar Plugin
> ⚠️ **Atenção:** Este plugin é distribuído como um único arquivo `.php`. Ao fazer o upload, o WordPress pode exigir que o arquivo esteja dentro de uma pasta compactada em `.zip`. Nesse caso, coloque o arquivo `meu-wp-analytics.php` dentro de uma pasta chamada `meu-wp-analytics` e compacte-a em `.zip` antes do upload.
Opção 2 — Via FTP/SFTP
Copie o arquivo `meu-wp-analytics.php` para a pasta:
```
   /wp-content/plugins/meu-wp-analytics/meu-wp-analytics.php
   ```
Acesse Plugins no painel do WordPress e ative o Meu WP Analytics
Opção 3 — Via WP-CLI
```bash
wp plugin install https://github.com/CarlosEduardoAraujo/meu-wp-analytics/archive/refs/heads/main.zip --activate
```
---
🚀 Como Usar
Após a ativação
A criação da tabela no banco de dados ocorre automaticamente na ativação do plugin. Nenhuma configuração adicional é necessária.
Widget no Dashboard
Ao acessar Painel → Início, um widget chamado 📊 Resumo Analytics (Hoje) será exibido automaticamente com o total de pageviews e dispositivos únicos do dia atual.
Coluna de Visitas nos Posts
Na listagem de Posts ou Páginas (`/wp-admin/edit.php`), uma coluna Visitas é adicionada automaticamente, exibindo o total de acessos de cada URL.
Relatório Completo
Acesse o item Analytics no menu lateral do painel para visualizar o relatório completo com gráficos, top páginas e top origens de tráfego.
---
🗄️ Estrutura do Banco de Dados
O plugin cria automaticamente a tabela `{prefix}_meu_analytics` com a seguinte estrutura:
Coluna	Tipo	Descrição
`id`	mediumint	Chave primária auto-incremento
`data_hora`	datetime	Data e hora da visita
`url_visitada`	varchar(500)	URL completa acessada
`ip_visitante`	varchar(100)	IP do visitante
`user_agent`	varchar(255)	User-Agent do navegador
`referrer`	varchar(500)	URL de origem do acesso
---
⚙️ Requisitos
Requisito	Versão mínima
WordPress	5.8+
PHP	7.4+
MySQL / MariaDB	5.6+
---
🔄 Atualizando de Versões Anteriores
Ao atualizar da v3.x para a v4.1, nenhuma migração de dados é necessária. A tabela existente é mantida intacta. Basta substituir o arquivo do plugin e reativar.
> Se você estava usando a v4.0, a estrutura da tabela será atualizada automaticamente via `dbDelta()` para adicionar os novos índices de performance.
---
❓ Perguntas Frequentes
O plugin funciona com cache (WP Rocket, W3 Total Cache)?
Sim. O rastreamento é feito via requisição fetch no JavaScript após o carregamento da página, o que é compatível com páginas em cache.
As visitas do administrador são registradas?
Não. A partir da v4.1, visitas de usuários com permissão `manage_options` são ignoradas tanto no frontend (o script não é renderizado) quanto na API REST.
O plugin é compatível com WooCommerce?
Sim, rastreia qualquer URL do WordPress, incluindo páginas de produto e checkout. A coluna de visitas também aparece na listagem de produtos do WooCommerce.
Como remover todos os dados coletados?
Desative e delete o plugin pelo painel do WordPress. A tabela do banco de dados não é removida automaticamente — para apagá-la, execute manualmente via phpMyAdmin ou WP-CLI:
```sql
DROP TABLE wp_meu_analytics;
```
---
📄 Licença
Distribuído sob a licença GPLv2 or later, em conformidade com os requisitos do ecossistema WordPress.
---
🤝 Contribuindo
Contribuições são bem-vindas! Sinta-se à vontade para abrir uma issue com sugestões, relatar bugs ou enviar um pull request.
