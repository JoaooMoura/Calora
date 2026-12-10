# Contexto + Prompt: Site pessoal de calorias, proteína e treino

> Para colar no Claude Code (CLI) numa pasta vazia, ou salvar como `CONTEXTO.md` na raiz do projeto.
> Use junto com o `agents.md` (pipeline de agentes) se quiser. Este arquivo diz **quem eu sou, o que o site precisa fazer e como calcular**.

---

## 1. Quem sou eu (dados do usuário)

| Item | Valor |
|---|---|
| Nome | João |
| Idade | 20 anos |
| Altura | 1,75 m |
| Peso 16/10/2026 | 97 kg (primeira conversa sobre o assunto) |
| Início da dieta com contagem | 02/11/2026 |
| Peso de referência hoje (estimado) | ~93–94 kg em jejum |
| Última pesagem avulsa | 91 kg (02/12, logo depois do treino, suado e em balança diferente; **não é confiável**) |
| Cintura (fita no umbigo) | **ainda não medida**; primeira medição será o ponto de partida |
| Creatina | começou em 01/12/2026 (3–5 g por dia); ela retém 1–2 kg de água, então a balança pode subir sem ser gordura |

**Como pesar (regra do site):** pesagem em jejum, mesma balança, piso duro, depois de ir ao banheiro. O site deve mostrar a **média semanal** de peso e a **cintura**, não só o número do dia.

---

## 2. Meta

- **Objetivo:** ganhar força/massa e **perder gordura da barriga**.
- **Deficit alvo:** **-700 kcal/dia** (**-4.900 kcal por semana**). A semana começa na **segunda-feira**.
- **Limite de segurança:** nunca passar de **-1.000 kcal em um dia**. O site deve avisar em vermelho.
- **Proteína:** **120–130 g por dia** (~1,3–1,4 g por kg de peso).
- **Histórico recente:** semana anterior (seg–dom) ≈ **-5.700** (passou da meta). Semana atual (a partir de seg 30/11): seg ≈ -1.350, ter ≈ -1.100, qua ≈ -1.355.

---

## 3. Rotina

**Treino**
- Academia **todos os dias** (concurso de frequência no trabalho). Treino de força, 8–10 repetições.
- Ciclo aproximado: **Upper → Lower → Pull → Push → Legs** (ordem pode variar).
- Cardio curto no fim (5–16 min), esteira, escada ou bike.
- Às vezes joga **futebol** (às vezes como goleiro) e treina em seguida.
- Treino pesado conta ~300–350 kcal; treino leve ~220 kcal.

**Alimentação (padrão)**
- Café da manhã simples (pão com queijo, café com leite, Nescau/Toddy).
- Almoço caseiro (arroz, feijão, carne ou frango, às vezes creme de milho).
- Lanche **antes do treino** (pão com ovos/queijo, café com leite), esperando ~1 h antes de treinar.
- **Pós-treino:** shake de whey/albumina com leite.
- Janta variável, às vezes na casa da namorada.
- Come refrigerante (Coca) com frequência. **Não come verduras nem frutas** (só maçã de vez em quando; banana não).
- Tem **azia recorrente**: evitar frito, esperar ~1 h depois de comer para treinar, não deitar logo depois do shake.

**Dia a dia**
- Anda bastante (o Google Fit costuma marcar 6–12 km por dia).
- O dia termina de madrugada às vezes: **o dia só vira às 04:00** (voltar de madrugada conta para o dia anterior).

**Pendências do lado dele (fora do site):** pesagem em jejum + fita no umbigo, check-up (glicose, rim/creatinina, contar da azia), nutricionista, endodontista.

---

## 4. O que o coach (Claude) faz hoje nas conversas — o site deve fazer o equivalente **sem IA**

1. **Registrar o que comi:** o João manda o alimento (descrição, foto de rótulo, quantidade) e o coach estima **kcal e proteína**.
2. **Registrar atividade:** km do Google Fit, treino (leve/pesado), cardio (tipo e minutos), futebol (minutos).
3. **Somar o dia:** total comido, proteína total, gasto total.
4. **Dizer quanto ainda cabe:** quantas kcal ainda posso comer para chegar no deficit alvo (e quantas no mínimo para **não passar de -1.000**).
5. **Fechar o dia:** mostrar o deficit real do dia.
6. **Acompanhar a semana:** soma do deficit seg–dom, quanto falta para -4.900 e a média necessária por dia nos dias restantes.
7. **Avisar:** deficit acima de -1.000, proteína abaixo da meta, dia sem registro.
8. **Explicar em português simples e sempre terminar com o próximo passo.**
9. **Arredondar estimativas de comida para múltiplos de 5.**

*(Não precisa do site: recomendação de suplementos, compras, dicas de marca. Isso fica fora.)*

---

## 5. Fórmulas (fonte da verdade)

```text
gasto_sem_digestao = 1900            # base (metabolismo)
                   + 250             # dia a dia
                   + km_fit * 48     # só km do Google Fit; ignorar kcal do Fit
                   + kcal_treino     # musculação
                   + kcal_cardio     # cardio/esporte por minutos

kcal_absorvidas = comido * 0.9       # 10% se perde na digestão
deficit = gasto_sem_digestao - kcal_absorvidas      # positivo = deficit

# Quanto comer para ter um deficit D (ex.: 700 ou 1000):
pode_comer = (gasto_sem_digestao - D) / 0.9
```

**Tabela de atividade**

| Atividade | Gasto |
|---|---|
| Caminhada (km do Fit) | 48 kcal/km |
| Bike | ~8 kcal/min |
| Corrida a 10 km/h | ~11 kcal/min |
| Futebol (linha) | ~8 kcal/min |
| Futebol (goleiro com agachadas/piques) | ~6 kcal/min |
| Esteira ou escada (cardio) | usar minutos × intensidade (escada leve ~9, intensa ~12 kcal/min) |
| Musculação pesada | 300–350 kcal |
| Musculação leve | ~220 kcal |

**Gasto base editável e com sugestão automática (decisão de 03/12/2026)**
- O `1900` deixa de ser fixo: é um parâmetro **editável** nas Configurações, guardado junto com o **peso de referência** (hoje ~93,5 kg).
- Quando a **média semanal** do peso se afastar do peso de referência em **3 kg ou mais**, o site **sugere** um novo valor: `novo_base = base_atual + 10 × (peso_médio − peso_referência)`. O João **confirma** (ou recusa); ao confirmar, o peso de referência é atualizado.
- Nunca muda sozinho. Referência: Mifflin-St Jeor dá ~10 kcal por kg e ~1.940 kcal para o João hoje, coerente com o 1900.
- Atenção: a creatina (iniciada em 01/12) pode subir a balança 1–2 kg por água, e não por gordura.

**Regras**
- Se contar o jogo por **minutos**, o Fit **não** pode contar o mesmo jogo (evitar contagem dupla). Usar minutos **ou** km do Fit para a mesma atividade.
- Esteira e escada são **cardio** (minutos), não km.
- Proteína por refeição: somar por alimento e mostrar o total do dia contra 120–130 g.
- Semana: deficit acumulado seg–dom e média restante = (-4.900 − acumulado) ÷ dias que faltam.

---

## 6. Alimentos de referência (para começar a base própria)

Valores aproximados por porção ou por 100 g.

| Alimento | kcal | Proteína |
|---|---|---|
| Arroz cozido (100 g) | 130 | 2,5 g |
| Feijão cozido (100 g) | 76 | 5 g |
| Pão francês (50 g) | 150 | 4,5 g |
| Leite integral (100 ml) | 62 | 3,3 g |
| Leite desnatado (100 ml) | 35 | 3,4 g |
| Frango cozido (100 g) | 165 | 31 g |
| Carne moída cozida (100 g) | 250 | 26 g |
| Ovo | 75 | 6 g |
| Mussarela (fatia ~20 g) | 60 | 4,5 g |
| Requeijão cremoso (colher de sopa ~20 g) | 50 | 1,5 g |
| Nescau (20 g) | 75 | 1 g |
| Toddy (300 ml) | 260 | 8 g |
| Coca-Cola (100 ml) | 42 | 0 |
| Coca zero | 0 | 0 |
| Pizza (fatia) | 270–340 | 12 g |
| Nutella (54 g) | 290 | 3 g |
| Amendoim (100 g) | 580 | 26 g |
| Bolo de fubá (por g) | 3,4 | — |
| Farofa de soja (16 g) | 75 | 3 g |
| Whey Shark Pro (40 g) | 154 | 26 g |
| Uevo sachê (28 g) | 93 | 20 g |
| Albumina Naturovos (28 g) | 97 | 22 g |
| Creatina (5 g) | 0 | 0 |

O usuário também deve poder **criar alimentos próprios** (nome, kcal e proteína por porção ou por 100 g, apelidos). O que não existir na TACO vai para essa base própria, guardada no mesmo banco (PouchDB/CouchDB) e sincronizada entre os aparelhos.

---

## 7. O que o site precisa ter

**Stack (decisão atualizada em 03/12/2026):** React + TypeScript + Vite no front-end, publicado de graça (Vercel ou GitHub Pages). Uso no **celular e no PC**.

- **Local primeiro (offline-first):** cada aparelho guarda tudo no próprio navegador com **PouchDB** (que usa IndexedDB por baixo). O site funciona 100% sem internet e sem o PC ligado.
- **Backend próprio:** um **CouchDB** (banco NoSQL, documentos JSON) rodando no **PC do João**. O PouchDB do celular/PC sincroniza com ele quando estiver acessível. A sincronização e a resolução de conflitos vêm prontas no par PouchDB/CouchDB.
- **Acesso do celular ao PC:** pela rede privada **Tailscale** (gratuita), com endereço **HTTPS** (necessário porque o site em Vercel/GitHub Pages é HTTPS e o navegador bloqueia chamadas para HTTP). Nada exposto na internet pública.
- **Backup:** continua existindo **exportar/importar JSON** como segunda proteção.
- Sem login no site (o CouchDB tem usuário e senha só para o sincronizador), sem analytics, **sem custo recorrente**.
- **Futuro (não agora):** mover o CouchDB para uma VM gratuita na nuvem (ex.: Oracle Always Free), para ficar sempre ligado.

**Telas**
1. **Hoje:** comido, proteína, gasto, deficit do dia, "ainda cabe X kcal", avisos.
2. **Registrar comida:** busca na base, quantidade em g ou medida caseira (colher, concha, fatia, copo), refeições salvas ("pão + 2 ovos + queijo").
3. **Registrar atividade:** km do Fit, treino (leve/pesado), cardio (tipo + minutos), futebol (minutos, linha ou goleiro).
4. **Semana:** deficit por dia, soma, meta de -4.900 e média restante.
5. **Peso e cintura:** registro em jejum, gráfico da média semanal.
6. **Copiar resumo do dia** (texto para colar onde quiser).
7. **Configurações:** perfil, metas, base de alimentos, backup.

**Regras técnicas**
- Dia começa às **04:00**. Evitar `toISOString()` para decidir o dia (usar fuso local).
- Camadas: Tela → Hook/ViewModel → Domínio (funções puras em `calculos.ts`, com testes) → Dados (repositório sobre PouchDB + sincronização com o CouchDB).
- Todo registro tem **ID único** e data de atualização; apagar é "marcar como apagado". Em conflito de sincronização, vale o mais recente (uso por uma pessoa só).
- Os dados só saem do aparelho para o **meu** CouchDB (via Tailscale). Nenhum terceiro recebe dado de saúde.
- Testes com Vitest + React Testing Library nas fórmulas.
- Tabela TACO (Unicamp) como JSON local (conferir licença). Open Food Facts é opcional, com cache local.

---

## 8. O "chat" de entrada rápida (a ideia nova)

Em vez de preencher formulário, o João **digita uma frase** e o site entende. **Sem IA no início** (não custa nada e funciona offline).

**Exemplos de frases:**
- "comi 2 ovos, um pão francês e uma fatia de mussarela"
- "100g de arroz, 120g de feijão e 270g de coxa"
- "tomei whey com 200ml de leite"
- "andei 7,2 km hoje"
- "joguei 1h no gol"
- "treino de push pesado e 11 min de escada"

**Como funciona (parser local):**
1. Separar a frase por vírgulas e "e".
2. Achar **quantidade** (número, "um", "uma", "meia"), **unidade** (g, ml, colher, concha, fatia, copo, unidade) e **alimento** (comparando com nome e apelidos da base, tolerando acento e erro de digitação simples).
3. Detectar atividade por palavras: "andei/caminhei", "km", "treino", "cardio", "joguei", "min", "h".
4. **Mostrar uma tela de confirmação** com o que foi entendido (itens, kcal, proteína, atividade), onde o João corrige e confirma antes de salvar.
5. Item não reconhecido → perguntar "quer criar esse alimento?".

**Etapa futura opcional (só se um dia valer a pena):** trocar o parser local por um modelo de IA para entender frases mais livres. Isso exigiria uma **chave de API guardada só em um backend** (nunca no navegador) e teria custo. **Não fazer agora.**

---

## 9. Etapas sugeridas

1. Projeto Vite + TypeScript + testes, `calculos.ts` com as fórmulas e testes.
2. Modelo de dados + persistência local (PouchDB) + backup JSON.
3. Base de alimentos (TACO + próprios + alimentos de referência) e medidas caseiras.
4. Tela **Hoje** e **Registrar** (formulários).
5. **Semana** e **Peso/cintura**.
6. **Chat de entrada rápida** (parser local + confirmação).
7. **Sincronização:** CouchDB no PC + Tailscale + sync do PouchDB entre celular e PC (testar com o PC desligado e religado).
8. PWA, polimento e revisão final.
9. *(Futuro)* CouchDB numa VM gratuita.

---

## 10. Regras de trabalho com o Claude Code

- Explicar tudo em **português simples** e sempre terminar com o **próximo passo**.
- Pode apontar bugs, risco, desempenho e organização mesmo fora do que foi pedido.
- Código limpo, bem indentado, com comentários úteis onde ajudarem.
- **Commits: nunca incluir Claude como coautor** (sem `Co-Authored-By`). Eu mesmo faço `git add` e `git commit`.
- Sem IA e sem custo recorrente. Servidor só o **CouchDB próprio no meu PC** (via Tailscale); VM na nuvem fica como feature futura.
- Privacidade: dados só nos meus aparelhos e no meu CouchDB. Nenhum terceiro.
- Treinos: eu escolho; o site registra só o **gasto** (sem histórico de exercícios, cargas ou séries).
- Alerta em vermelho do déficit: os níveis (ex.: amarelo entre -700 e -1.000, vermelho acima) e se olha o dia ou a semana serão discutidos quando chegarmos nas telas Hoje e Semana.
- Estou aprendendo PouchDB/CouchDB: explicar bem esse trecho.

---

## 11. Primeiro pedido ao Claude Code

> Leia este arquivo inteiro. Antes de escrever código, me devolva: (1) um plano em etapas, (2) a estrutura de pastas, (3) o modelo de dados, (4) as dúvidas que você tem. Depois eu aprovo e começamos pela etapa 1 (fórmulas em `calculos.ts` com testes).
