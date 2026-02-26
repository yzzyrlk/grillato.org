# 📊 Configuração para Google Ads e Meta Ads

## ✅ O que já está pronto:

### Meta Ads (Facebook/Instagram)
- ✅ **Meta Pixel instalado** (ID: 1564291404796582)
- ✅ **Rastreamento de PageView** automático
- ✅ **Evento de conversão "Lead"** ao clicar em "PEDIR AGORA"
- ✅ **Eventos customizados** para cliques em redes sociais

### Estrutura do Site
- ✅ Design mobile-first otimizado
- ✅ Botão de CTA claro e destacado
- ✅ Carregamento rápido
- ✅ Meta tags Open Graph completas
- ✅ Schema.org para melhor indexação
- ✅ Twitter Cards configurados

---

## ⚙️ O que você precisa configurar:

### 1. Google Tag Manager (GTM)

**Passo a passo:**
1. Acesse: https://tagmanager.google.com
2. Crie uma conta (se não tiver)
3. Crie um container para seu site
4. Copie o ID do container (formato: `GTM-XXXXXXX`)
5. No arquivo `index.html`, linha ~42, substitua `GTM-XXXXXXX` pelo seu ID real
6. Faça o mesmo na linha ~45 (parte noscript)

**Exemplo:**
```html
<!-- Trocar isso: -->
'https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX'

<!-- Por isso (seu ID real): -->
'https://www.googletagmanager.com/gtm.js?id=GTM-ABC1234'
```

---

### 2. Google Analytics (Opcional, mas recomendado)

**Passo a passo:**
1. Acesse: https://analytics.google.com
2. Crie uma propriedade para seu site
3. Copie o ID de medição (formato: `G-XXXXXXXXXX`)
4. No arquivo `index.html`, linha ~47, descomente o código do Google Analytics
5. Substitua `G-XXXXXXXXXX` pelo seu ID real

**Exemplo:**
```html
<!-- Descomentar e trocar: -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

### 3. Meta Tags - URLs e Imagens

**No arquivo `index.html`, atualize:**

1. **Linha ~16** - URL do site:
```html
<meta property="og:url" content="https://SEU-DOMINIO.com">
```

2. **Linha ~17** - Imagem para compartilhamento:
```html
<meta property="og:image" content="https://SEU-DOMINIO.com/imagem-do-burger.jpg">
```

**Dica:** A imagem deve ter pelo menos **1200x630px** para ficar bonita quando compartilhada.

---

### 4. Schema.org - URL do site

**No arquivo `index.html`, linha ~35**, atualize:
```json
"url": "https://SEU-DOMINIO.com"
```

---

## 🎯 Eventos de Conversão Configurados

### Meta Ads
- **PageView**: Rastreado automaticamente
- **Lead**: Disparado ao clicar em "PEDIR AGORA"
- **Custom Events**: 
  - `pedido_agora` (clique no botão principal)
  - `social_click_instagram` (clique no Instagram)
  - `social_click_whatsapp` (clique no WhatsApp)

### Google Ads
- **Conversão**: Evento `conversion` ao clicar em "PEDIR AGORA"
- **Social Clicks**: Eventos de clique em redes sociais

---

## 📱 Como testar se está funcionando:

### Meta Pixel Helper
1. Instale a extensão **Meta Pixel Helper** no Chrome
2. Acesse seu site
3. A extensão deve mostrar:
   - ✅ Pixel detectado
   - ✅ PageView disparado
   - ✅ Eventos customizados disponíveis

### Google Tag Assistant
1. Instale a extensão **Tag Assistant Legacy** no Chrome
2. Acesse seu site
3. Clique no botão "PEDIR AGORA"
4. Verifique se os eventos estão sendo disparados

---

## 🚀 Próximos Passos para Campanhas:

### Meta Ads
1. No **Meta Business Suite**, vá em **Eventos**
2. Configure eventos de conversão:
   - **Lead** (já configurado no código)
   - **Purchase** (se quiser rastrear vendas completas)
3. Crie campanhas com objetivo **Conversões**
4. Use o evento **Lead** como objetivo

### Google Ads
1. No **Google Ads**, vá em **Ferramentas** → **Conversões**
2. Crie uma nova ação de conversão:
   - Tipo: **Site**
   - Categoria: **Fazer pedido**
   - Método: **Google Tag Manager** ou **Google Analytics**
3. Configure a campanha para otimizar por essa conversão

---

## 💡 Dicas de Otimização:

1. **Teste A/B**: Crie variações do botão e teste qual converte mais
2. **Landing Page**: Esta página já está otimizada para conversão
3. **Velocidade**: O site é leve e rápido (ótimo para anúncios)
4. **Mobile**: 90%+ dos acessos serão mobile - já está otimizado
5. **CTA Claro**: O botão "PEDIR AGORA" está bem destacado

---

## ⚠️ Importante:

- **Não esqueça** de substituir `GTM-XXXXXXX` pelo seu ID real do Google Tag Manager
- **Atualize as URLs** nas meta tags quando publicar o site
- **Adicione uma imagem** de 1200x630px para compartilhamento social
- **Teste os eventos** antes de iniciar as campanhas pagas

---

**Pronto!** Seu site está otimizado para Google Ads e Meta Ads. 🎉
