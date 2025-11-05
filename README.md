# 🔐 Lerix License Generator - Sistema Web

Sistema profissional para geração de licenças de software com criptografia RSA 4096 bits.

## 📦 Arquivos Incluídos

- `index.html` - Aplicação completa (standalone, sem dependências externas)
- `README.md` - Este arquivo com instruções

## 🚀 Deploy no GitHub Pages

### Opção 1: Interface Web (Recomendado)

1. **Criar repositório no GitHub**
    - Acesse [github.com/new](https://github.com/new)
    - Nome: `lerix-license-generator` (ou qualquer nome)
    - Marque como **Public**
    - Clique em **Create repository**

2. **Fazer upload dos arquivos**
    - Clique em **uploading an existing file**
    - Arraste `index.html` e `README.md`
    - Clique em **Commit changes**

3. **Ativar GitHub Pages**
    - Vá em **Settings** → **Pages**
    - Em **Source**, selecione: `main` branch
    - Clique em **Save**
    - Aguarde ~1 minuto

4. **Acessar sua aplicação**
    - URL: `https://seu-usuario.github.io/lerix-license-generator/`

### Opção 2: Linha de Comando (Git)

```bash
# 1. Criar pasta e entrar nela
mkdir lerix-license-generator
cd lerix-license-generator

# 2. Copiar os arquivos index.html e README.md para esta pasta

# 3. Inicializar Git
git init
git add .
git commit -m "Initial commit - Lerix License Generator"

# 4. Criar repositório no GitHub e fazer push
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/lerix-license-generator.git
git push -u origin main

# 5. Ativar GitHub Pages (via interface web)
# Settings → Pages → Source: main branch → Save
```

## 💻 Uso Local (Sem Deploy)

Você pode usar diretamente no seu computador:

1. Baixe `index.html`
2. Abra no navegador (duplo clique)
3. Pronto! Funciona offline

## 📖 Como Usar

### 1️⃣ Gerar Par de Chaves (Primeira Vez)

1. Clique na aba **"Gerenciar Chaves"**
2. Clique em **"Gerar Chaves RSA 4096"**
3. Aguarde ~5 segundos (geração de chave forte)
4. Baixe **private.key** → Guardar em local SEGURO
5. Baixe **public.key** → Copiar para `resources/` do projeto Java

⚠️ **IMPORTANTE**:
- A chave privada NUNCA deve ser compartilhada
- Faça backup seguro da chave privada
- A chave pública vai no JAR da aplicação

### 2️⃣ Gerar Licença

1. Aba **"Gerar Licença"**
2. Se não tiver chave carregada, importe a `private.key`
3. Preencha:
    - **Cliente**: Nome da empresa/instituição
    - **Data Expiração**: Quando a licença expira
    - **Nº Dispositivos**: Quantos computadores
    - **Hardware IDs**: Cole os IDs (um por linha)
4. Clique em **"Gerar Ficheiro de Licença"**
5. Baixe o arquivo `.key` gerado
6. Envie para o cliente

### 3️⃣ Cliente Instala Licença

O cliente deve:
1. Colocar o arquivo `.key` no mesmo diretório do executável
2. Renomear para `license.key` (exatamente este nome)
3. Executar a aplicação

## 🔧 Integração com Java

### Arquivo de Chave Pública no Java

Coloque `public.key` em:
```
src/main/resources/public.key
```

O `LicenseManager.java` já está configurado para ler deste local.

### Formato da Licença Gerada

```
[Base64 dos dados]##[Base64 da assinatura]
```

Dados incluem:
```
licensee=Nome do Cliente
expiry=2025-12-31
hardwareId=ABC123...,XYZ789...
```

## 🛡️ Segurança

✅ **Implementado:**
- RSA 4096 bits (padrão industrial)
- SHA-256 para hash
- Assinatura digital (RSASSA-PKCS1-v1_5)
- Validação de Hardware ID
- Verificação de data de expiração
- Web Crypto API (nativa do navegador)

✅ **Boas Práticas:**
- Chave privada nunca vai para o cliente
- Apenas chave pública no JAR
- Assinatura impossível de falsificar sem chave privada
- Hardware binding (vinculado ao computador)

## 📊 Especificações Técnicas

| Item | Especificação |
|------|--------------|
| Algoritmo | RSA |
| Tamanho da Chave | 4096 bits |
| Função Hash | SHA-256 |
| Esquema de Assinatura | RSASSA-PKCS1-v1_5 |
| Formato de Chave | PKCS#8 (privada) / SPKI (pública) |
| Codificação | Base64 |
| Compatibilidade | 100% com LicenseManager.java |

## 🆘 Troubleshooting

### "Erro ao gerar par de chaves"
- Use um navegador moderno (Chrome, Firefox, Edge)
- Alguns navegadores antigos não suportam Web Crypto API

### "Hardware ID mismatch"
- Verifique se o Hardware ID foi copiado corretamente
- Não pode ter espaços extras no início/fim
- Deve ter no mínimo 10 caracteres

### "Digital signature verification failed"
- A chave pública no Java deve ser a mesma que gerou a licença
- Arquivo `public.key` deve estar em `resources/`
- Não edite manualmente o arquivo de licença

### GitHub Pages não funciona
- Aguarde 1-2 minutos após ativar
- Verifique se o repositório é público
- URL deve ser `https://usuario.github.io/nome-repo/`

## 📝 Estrutura de Arquivos no GitHub

```
lerix-license-generator/
├── index.html       ← Aplicação completa
└── README.md        ← Documentação
```

## 🎯 Próximos Passos

1. ✅ Deploy no GitHub Pages
2. ✅ Gerar par de chaves
3. ✅ Integrar `public.key` no Java
4. ✅ Gerar primeira licença
5. ✅ Testar no software

## 📞 Suporte

Para dúvidas ou problemas:
- Verifique este README
- Teste localmente primeiro (abra `index.html` no navegador)
- Verifique logs do navegador (F12 → Console)

---

**Versão:** 4.5  
**Compatível com:** LicenseManager.java v4.4+  
**Última atualização:** 2024

🔒 **Desenvolvido para o Sistema Lerix**