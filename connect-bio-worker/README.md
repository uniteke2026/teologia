# Kerigma Connect — domínio exclusivo da Business Bio

O Worker em worker.js foi preparado para servir **HTML real**, com Open Graph por empresa, e usar o mesmo Supabase e catálogo da Connect. Nenhum domínio novo foi ativado. O endereço atual continua funcionando.

## Configuração
1. Registre um domínio curto de sua preferência (disponibilidade e propriedade devem ser confirmadas). Use uma zona separada no Cloudflare; não substitua o domínio principal.
2. Crie um Cloudflare Worker, copie worker.js para o editor e publique. Opcionalmente, defina a variável BIO_HOST como o hostname exato escolhido, sem https.
3. Em Settings > Domains & Routes > Add > Custom Domain, vincule o domínio à zona controlada. Aguarde DNS e HTTPS estarem ativos.
4. Abra https://SEU-DOMINIO/__connect_bio_health; confirme a identificação do projeto.
5. Teste https://SEU-DOMINIO/SLUG de uma empresa ativa e /og/SLUG, inclusive em dispositivo móvel. Inspecione o HTML original e os metadados og:title, og:description, og:url e og:image. Teste compartilhar no WhatsApp (o cache do aplicativo pode demorar a atualizar).
6. No admin Connect, em Domínio da Business Bio, use Testar e ativar domínio. Os próximos links compartilhados usarão o domínio novo. O botão Usar endereço atual restaura a preferência.
7. Mantenha o Worker e o domínio anterior disponíveis caso mude de domínio no futuro. URLs antigas por ID e por handle no domínio principal permanecem válidas.

## Limitações
- O Worker foi preparado e validado sintaticamente, não implantado em Cloudflare; requer acesso ao domínio e conta.
- O preview usa a arte personalizada salva em Divulgação, foto da Bio, primeira imagem de produto, imagem social da marca ou fallback. A rota /og/SLUG serve a imagem e o parâmetro de versão altera a URL da imagem após a edição.
- O checkout continua externo ou WhatsApp. Não há processamento de pagamentos pelo Connect.
- URLs de catálogo no Worker apontam à homologação até a troca definitiva; atualizar MAIN no lançamento oficial.
- Não use service_role nem secrets no Worker. A API pública só retorna empresas ativas.
## Central de divulgação V8
- Painéis de empresário e especialista: aba Divulgação, título, descrição, mensagem, cartão PNG 1200 × 630, cópia, WhatsApp e QR Code SVG.
- API independente `connect-share` e tabela privada `connect_share_preferences`; gravação exige sessão e conta habilitada. A consulta pública verifica aprovação/atividade antes de retornar os dados.
- Rotas do Worker: `/SLUG`, `/vitrine/SLUG`, `/especialista/UUID`, e suas correspondentes `/og/...`. O catálogo e perfil profissional usam uma página de entrada com link para a página completa em homologação.
- Antes de ativar o domínio no admin, implante a versão atual do Worker, verifique `shareVersion: 2` em `/__connect_bio_health`, e teste os três tipos de rota, incluindo a imagem e a autorização de acesso. O domínio é armazenado sem `https://`.
- O painel oferece links existentes enquanto o domínio está vazio. Sem Worker implantado, os metadados personalizados ainda não são entregues aos aplicativos externos.
- Teste autenticado e compartilhamento real no WhatsApp são necessários antes de promover para `/connect/`.
