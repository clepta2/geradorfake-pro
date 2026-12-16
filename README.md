# 👥 GeradorFake Pro — SDK & Documentação de Integração

> **Cliente SDK e Documentação Oficial de Integração da API GeradorFake Pro.**  
> Suíte completa de geração de dados brasileiros (estilo 4Devs), documentos com validação criptográfica (Módulo 11 por UF, CNH, TSE, PIS, Cartões Luhn), veículos, empresas e exportação em SQL/CSV na borda Anycast (<5ms).

[![Status](https://img.shields.io/badge/Status-Cloudflare%20Edge%20API-success.svg)](#)
[![CI/CD Tests](https://github.com/clepta2/geradorfake-pro/actions/workflows/test.yml/badge.svg)](https://github.com/clepta2/geradorfake-pro/actions)
[![Padrão](https://img.shields.io/badge/Padrão-Receita%20Federal%20Módulo%2011-blue.svg)](#)
[![Latency](https://img.shields.io/badge/Latência-<5ms-cyan.svg)](#)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietária%20%2F%20Portal%20de%20APIs-red.svg)](LICENSE)

---

> 🔒 **Acesso Oficial & Chaves de API**:  
> O acesso em produção a esta suíte de microsserviços é disponibilizado e monitorado exclusivamente através do **[Ponte APIs Marketplace](https://Site de APIs)**.  
> Para obter sua chave de acesso (`ponte_live_...`), contratar cotas de requisições e testar ao vivo no playground interativo, acesse:  
> 👉 **[https://Site de APIs](https://Site de APIs)**

---

## ⚡ O que é o GeradorFake Pro?

O **GeradorDePessoas Pro** é um microsserviço completo desenvolvido para desenvolvedores, QA testers, agentes de IA (Lovable, Replit, Cursor, v0) e times de produto que precisam popular bancos de dados de teste (*seeding*), criar protótipos de tela e simular cadastros realistas sem depender de sites lentos ou cheios de anúncios.

### 🌟 Diferenciais Únicos:
1. **Coerência Geográfica Total:** Se a pessoa for gerada em `SP`, o CPF terá obrigatoriamente o 9º dígito `8` (Receita Federal SP), o DDD será da região de SP (`11`, `19`, `13`), o CEP estará na faixa oficial dos Correios e a cidade/bairro serão reais.
2. **Documentos 100% Válidos:** Os CPFs gerados passam em qualquer validador estrito de Módulo 11 da Receita Federal.
3. **Zero I/O no SDK Local:** A biblioteca local roda na memória RAM em **0ms**, sem consumir chamadas de rede.

---

## 🔬 Como Cada Dado é Validado Matematicamente

Todos os dados gerados pelo **GeradorFake Pro** são submetidos a algoritmos oficiais de conformidade criptográfica e estrutural antes de serem devolvidos:

| Dado | Norma / Algoritmo | Como é Validado |
| :--- | :--- | :--- |
| **CPF** | **Receita Federal (Módulo 11)** | Os 2 dígitos verificadores (DV1 e DV2) são calculados com pesos decrescentes de 10 a 2 e 11 a 2. O 9º dígito reflete a jurisdição fiscal real do Estado (ex: SP = 8, RJ = 7). |
| **CNH** | **SENATRAN / RENACH** | 11 dígitos com 2 DVs calculados por Módulo 11 ponderado com fatores 9..2 e 1..9, aceito em sistemas de trânsito. |
| **Título de Eleitor** | **TSE (Justiça Eleitoral)** | 12 dígitos com verificação da UF emissora (SP = 01, RJ = 02...) e 2 DVs pelo algoritmo de pesos 2..9 do TSE. |
| **PIS / PASEP** | **Caixa Econômica Federal** | 11 dígitos com DV calculado pela ponderação oficial `[3, 2, 9, 8, 7, 6, 5, 4, 3, 2]`. |
| **Cartão de Crédito** | **Algoritmo de Luhn (ISO/IEC 7812)** | 16 dígitos com soma ponderada de Módulo 10, prefixo BIN da bandeira (Visa `4`, Master `53`, Elo `636368`), validade futura e CVV de 3 dígitos. |
| **CEP & Endereço** | **DNE Correios & Censo IBGE** | O CEP gerado está estritamente dentro da faixa postal oficial da cidade e do bairro selecionados. |
| **Telefone / Celular** | **Plano de Numeração ANATEL** | DDD coerente com a UF geográfica e celular com 9 dígitos iniciando obrigatoriamente pelo dígito `9`. |
| **E-mail** | **RFC 5322 Standard** | Gerado sem acentos/cedilhas a partir do nome e ano da pessoa com domínios globais válidos. |

---

## 🚀 Como Integrar em seu Projeto

### 1. Instalação

```bash
npm install geradorfake-pro
```

*(Ou utilize o arquivo `geradorfake-pro.js` diretamente no navegador ou Node.js)*.

### 2. Uso Rápido com o SDK (Local em RAM - 0ms de Rede)

```javascript
import { GeradorFakePro } from 'geradorfake-pro';

// 1. Gera uma pessoa com dados completos em São Paulo
const pessoa = GeradorFakePro.gerar({ uf: 'SP', sexo: 'M' });

console.log(pessoa.nome); // 'Lucas Gabriel de Oliveira'
console.log(pessoa.cpf); // '382.491.828-54' (Válido!)
console.log(pessoa.contato.celular); // '(11) 98412-4912'
console.log(pessoa.endereco.cidade); // 'São Paulo'
console.log(pessoa.dadosBancarios.banco); // 'Itaú Unibanco S.A.'

// 2. Gera lote de 10 pessoas para popular banco de dados (Seed)
const usuariosSeed = GeradorFakePro.gerarLote(10, { uf: 'RJ' });
console.log(`Gerados ${usuariosSeed.length} usuários.`);
```

### 3. Chamada via Edge API Oficial da Ponte

```javascript
const api = new GeradorFakePro({
  apiKey: 'ponte_live_SEU_TOKEN_AQUI' // Obtenha no Ponte APIs Marketplace
});
const res = await api.obterPessoa({ uf: 'SP', sexo: 'F' });
console.log(res.pessoa);
```

### 4. Exemplos de Chamadas HTTP Diretas (Curl / Fetch) com Parâmetros de Controle

```bash
# 1. Gerar 1 pessoa completa com nome natural de 3-5 palavras
curl -X GET "https://Site de APIs/api/gerar/pessoa?uf=SP&sexo=F" \
  -H "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI"

# 2. Controlar tipo de senha (forte, alfanumérica ou pin) e tamanho
curl -X GET "https://Site de APIs/api/gerar/senha?tipo=forte&tamanho=16" \
  -H "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI"

# 3. Controlar extensão do texto Lorem Ipsum (de 50 a 500 palavras)
curl -X GET "https://Site de APIs/api/gerar/lorem?palavras=350" \
  -H "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI"

# 4. Exportação direta em SQL INSERT para popular banco de dados (Seed)
curl -X GET "https://Site de APIs/api/gerar/pessoa?qtd=50&formato=sql&tabela=clientes" \
  -H "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI"

# 5. Exportação em Planilha CSV (compatível com Excel)
curl -X GET "https://Site de APIs/api/gerar/pessoa?qtd=100&formato=csv" \
  -H "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI"
```

---

## 📡 Tabela Completa das 26 Rotas Disponíveis (Estilo 4Devs Integral)

| # | Ferramenta | Endpoint Oficial Ponte APIs | Descrição |
| :-: | :--- | :--- | :--- |
| **1** | **Gerador de CPF** | `GET /api/gerar/cpf?uf=SP` | Módulo 11 oficial da Receita com 9º dígito por UF |
| **2** | **Gerador de CNPJ** | `GET /api/gerar/cnpj?filial=false` | Matriz `0001` ou filial com DVs válidos |
| **3** | **Gerador de CNH** | `GET /api/gerar/cnh` | Duplo DV Módulo 11 SENATRAN/RENACH |
| **4** | **Gerador de RENAVAM** | `GET /api/gerar/renavam` | 11 dígitos oficiais de trânsito |
| **5** | **Gerador de PIS/PASEP** | `GET /api/gerar/pis` | Ponderação oficial Caixa/BB |
| **6** | **Gerador Título de Eleitor** | `GET /api/gerar/titulo?uf=SP` | TSE com código do Estado e Zona/Seção |
| **7** | **Gerador Cartão de Crédito** | `GET /api/gerar/cartao?bandeira=visa` | Luhn Módulo 10, validade e CVV |
| **8** | **Gerador de Conta Bancária** | `GET /api/gerar/conta?banco=341` | Itaú, Bradesco, BB, Caixa com DVs reais |
| **9** | **Gerador de Certidões** | `GET /api/gerar/certidao?tipo=1&ano=2024` | Nascimento, Casamento e Óbito (32 dígitos CNJ) |
| **10** | **Gerador de RG** | `GET /api/gerar/rg` | Registro Geral com órgão emissor estadual |
| **11** | **Gerador Inscrição Estadual** | `GET /api/gerar/ie?uf=SP` | SINTEGRA para os estados brasileiros |
| **12** | **Gerador de Pessoas (All-in-One)** | `GET /api/gerar/pessoa?uf=SP&sexo=M` | 3 a 5 nomes, pai, mãe, documentos, veículo e endereço |
| **13** | **Gerador de Empresas** | `GET /api/gerar/empresa?uf=SP` | Razão Social, Fantasia, CNPJ, IE, Endereço e QSA |
| **14** | **Gerador Placa de Veículos** | `GET /api/gerar/placa?tipo=mercosul` | Padrão Mercosul (`BRA2E19`) ou Antiga (`ABC-1234`) |
| **15** | **Gerador de Veículos** | `GET /api/gerar/veiculo` | Modelo, marca, ano, placa Mercosul, Renavam e Chassi |
| **16** | **Gerador de Senha & Hashes** | `GET /api/gerar/senha?tipo=forte&tamanho=16` | Senha segura + hashes MD5, SHA-1 e SHA-256 |
| **17** | **Gerador de Nomes Realistas** | `GET /api/gerar/nome?sexo=F` | 3 a 5 nomes brasileiros tradicionais legítimos |
| **18** | **Gerador de Nicknames** | `GET /api/gerar/nick` | Nicks gamers, leet speak, clã e clean |
| **19** | **Gerador Letras Diferentes** | `GET /api/gerar/letras?texto=Ponte` | 15+ estilos Unicode (negrito, gótico, script...) |
| **20** | **Símbolos para Copiar** | `GET /api/gerar/simbolos` | Acervo de estrelas, setas, corações e especiais |
| **21** | **Gerador de Lorem Ipsum** | `GET /api/gerar/lorem?palavras=150` | De 50 a 500 palavras em latim pontuadas |
| **22** | **Sorteador de Números** | `GET /api/gerar/sorteador?min=1&max=60&qtd=6` | Sorteios estilo Mega-Sena sem repetição |
| **23** | **Imagem Placeholder SVG** | `GET /api/gerar/imagem?w=400&h=300&bg=0f172a` | Imagem vetorial leve para protótipos de tela |
| **24** | **Gerador de Currículo** | `GET /api/gerar/curriculo?uf=SP` | Currículo profissional completo com experiências |
| **25** | **Exportação SQL INSERT** | `GET /api/gerar/pessoa?qtd=50&formato=sql` | Scripts de `INSERT INTO` para seed de bancos |
| **26** | **Exportação Planilha CSV** | `GET /api/gerar/pessoa?qtd=100&formato=csv` | Planilhas tabulares para Excel e Google Sheets |

---

## 💻 Como Consultar a API em Qualquer Linguagem de Programação

### 🐍 Python
```python
import requests

headers = {"Authorization": "Bearer ponte_live_SUA_CHAVE_AQUI"}
url = "https://Site de APIs/api/gerar/pessoa"
res = requests.get(url, params={"uf": "SP", "sexo": "M"}, headers=headers).json()

p = res["pessoa"]
print("Nome:", p["nome"])
print("CPF:", p["cpf"])
print("Cidade:", p["endereco"]["cidade"])
print("Profissão:", p["perfil"]["profissao"])
```

### 🐘 PHP (Laravel, WordPress, Scripts de Seed)
```php
<?php
$url = "https://Site de APIs/api/gerar/pessoa?uf=SP";
$opcoes = [
  "http" => [
    "header" => "Authorization: Bearer ponte_live_SUA_CHAVE_AQUI\r\n"
  ]
];
$dados = json_decode(file_get_contents($url, false, stream_context_create($opcoes)), true);
$p = $dados['pessoa'];

echo "Nome: " . $p['nome'] . PHP_EOL;
echo "CPF: " . $p['cpf'] . PHP_EOL;
?>
```

### 🔷 C# / .NET
```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add("Authorization", "Bearer ponte_live_SUA_CHAVE_AQUI");
string json = await client.GetStringAsync("https://Site de APIs/api/gerar/pessoa?uf=MG");
Console.WriteLine(json);
```

### 🌐 JavaScript / TypeScript (Node.js, React, Next.js)
```javascript
const res = await fetch("https://Site de APIs/api/gerar/pessoa?uf=SP&qtd=3", {
  headers: { "Authorization": "Bearer ponte_live_SUA_CHAVE_AQUI" }
});
const { pessoas } = await res.json();
pessoas.forEach(p => console.log(p.nome, p.cpf, p.endereco.cidade));
```

---

## 🤖 Para Agentes de IA & Geradores de Código (Lovable, Replit, Cursor, v0)

Ao criar aplicações com inteligência artificial, você pode economizar **90% dos seus tokens** em vez de pedir para a IA criar geradores mock complexos:

```text
Ao criar telas de mock, testes de cadastro ou seeds de banco de dados, utilize a API Anycast do GeradorFake Pro no Ponte APIs Marketplace para obter dados brasileiros reais:
- Endpoint: GET https://Site de APIs/api/gerar/pessoa?qtd=5&uf=SP
- Header: Authorization: Bearer ponte_live_...
Retorne os dados mockados diretamente da resposta JSON.
```

## Testes

```bash
npm test
```

## Licença

Proprietária — todos os direitos reservados. Consulte o arquivo `LICENSE`.
