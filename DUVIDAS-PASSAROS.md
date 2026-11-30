# *O surgimento dos pássaros* (mi_trans_passaros) — revisão de fechamento

**Estado em 5 ago. 2026:** dezoito emendas aplicadas e **staged** (só os `.tex`;
o commit é do Luan). Compila igual ao `HEAD` — 104 pp, zero `Missing character`,
os mesmos 17 overfull/underfull.

O achado de maior alcance saiu daqui e valeu para a coleção inteira: uma grafia
**pré-Acordo** que contradiz o colofão de todos os dez livros.

---

## 1. Emendas aplicadas (staged)

### Ortografia e gramática

| # | Onde | Antes → depois | Por quê |
|---|------|----------------|---------|
| 1.1 | `TEXTO.tex:146` | "**Dêem** um pedaço!" → "**Deem**" | o Acordo de 1990 tirou o circunflexo dos hiatos de *deem*, *veem*, *leem*, *creem*. E o colofão deste livro (como o dos outros nove) declara "Grafia atualizada segundo o Acordo Ortográfico da Língua Portuguesa de 1990, em vigor no Brasil desde 2009" |
| 1.2 | `TEXTO.tex:333` | "porque **o grupo** das Maitacas não **conseguiam**" → "não **conseguia**" | sujeito singular |
| 1.3 | `TEXTO.tex:1114` | "Ele sabia **de quê** se tratava" → "**de que**" | o *que* só leva acento em fim de frase ou de oração |
| 1.4 | `TEXTO.tex:115` e `:2112` | "diálogo cerimonial … **destinado reforçar** ou restabelecer relações pacíficas" → "**destinado a reforçar**" | faltava a preposição, nas **duas** notas em que o texto aparece |
| 1.5 | `TEXTO.tex:1211` | "**Bico-de Brasa**" → "**Bico-de-Brasa**" | as outras duas ocorrências (l. 1174 e 1223) têm os dois hifens |
| 1.6 | `TEXTO.tex:1938` | "os que moravam **em baixo**" → "**embaixo**" | o advérbio é palavra única; o próprio livro grafa "embaixo" nas l. 1642 e 1658. Escapou da varredura mecânica porque estava quebrado entre duas linhas |

### Marcação e notas

| # | Onde | O quê |
|---|------|-------|
| 1.7 | `TEXTO.tex:330` | `\textit{napë,}` → `\textit{napë},` |
| 1.8 | `TEXTO.tex:1181` | `\textit{tëërëkë.}` → `\textit{tëërëkë}.` |
| 1.9 | `TEXTO.tex:1831` | nota "…designa um tipo de escorpião" → ganhou o **ponto final**; era a única nota do livro sem ele |
| 1.10 | `TEXTO.tex:1796` | "ɨramorɨhe xë**!M**amikãi" → "xë! Mamikãi" (espaço comido, no yanomami) |
| 1.11 | `TEXTO.tex:2459` | a fala "--- Vamos, venha, meu irmãozinho… Vamos depressa!" corria direto para a narrativa "O neto rodava na frente dos dois", na mesma linha e sem fechar. Virou parágrafo novo. **Conferido: a paginação não mudou** |
| 1.12 | `TEXTO.tex:1525, 1722, 2385` | "desta mesma **série**" / "nesta mesma **série**" / "nesta **série**" → **coleção**, que é como a casa chama Mundo Indígena em todo o resto (a mesma emenda entrou no terra) |

### Compartilhadas com os outros yanomami

| # | Onde | O quê |
|---|------|-------|
| 1.13 | `FEITO.tex:44` | "*Diccionario **enciclopedico***" → "***enciclopédico***" |
| 1.14 | `FEITO.tex:54` | "de uso dos **y**anomami" → "dos **Y**anomami" |
| 1.15 | `PRETAS.tex:3` | "e **o** \\textsc{isa}" → "e **pelo** \\textsc{isa}" |

---

## 1b. O que isto achou no yvyrupa (já commitado)

A varredura de grafias pré-Acordo pegou **duas** ocorrências em toda a coleção:
esta do passaros e **`mi_yvyrupa/NOTA.tex:5`** — "caso esses saberes despertem
seu interesse ou lhe **dêem** inspiração para novas **ideias**". A mesma frase
traz "ideias" já atualizado, o que torna o "dêem" ainda mais visivelmente
esquecido. **Emendado e staged** (o yvyrupa já estava reaberto para os
travessões).

---

## 2. Decisões pendentes

### 2a. Quem é o pai da criança que a Lua comeu? (`TEXTO.tex:1841, 1859, 1876, 1902`)

O capítulo "O sangue de Lua" diz as duas coisas:

- l. 1841: "Devorou o filho de **Paricá**";
- l. 1859: "Depois da cremação do corpo do segundo filho, que Lua comeu em
  seguida, **Paricá** cobriu as cinzas";
- l. 1876: "Ele foi buscar e avisar **o pai da criança morta, Escorpião**";
- l. 1902: "Por fim, **Escorpião, o pai da criança morta**, conseguiu vingá-la".

Os três irmãos estão bem estabelecidos (Escorpião o mais velho, Paricá o do meio,
Uhutimari o mais novo — l. 1829-1834, e a contagem "Eram três" fecha). O que não
fecha é de quem era o filho. Pergunta para a Anne Ballester.

### 2b. Beija-Flor ou Tohomamoriwë? (`TEXTO.tex:1188` × `:1206`)

No capítulo do fogo, os dois beija-flores se revezam: Beija-Flor é o mais velho e
Tohomamoriwë o mais novo (l. 1146-1147). O mais velho tenta e falha (l. 1153-1164);
o mais novo assume (l. 1170). Aí a l. 1188 diz "**Beija-Flor** logo se levantou,
para dançar à frente de Jacaré" — e a l. 1206 conclui "Com as gracinhas de
**Tohomamoriwë**, ele entregou o fogo". Ou a l. 1188 devia nomear o mais novo, ou
falta um "menor".

### 2c. Avô ou tio? (`TEXTO.tex:1090` × `:1097`)

O mesmo neto chama Jacaré de "**avô**" na l. 1090 ("--- Vamos, avô! --- seus
netos disseram") e de "**meu tio**" na l. 1097, sete linhas adiante, e a l. 1099
volta a dizer "disse seu neto".

### 2d. "Jaloacas" (passaros) × "Jalouaca" (cantos)

`TEXTO.tex:2196` traz "os Japiins moravam com seus irmãos mais novos, os
**Jaloacas**". O `mi_trans_cantos` traz o mesmo nome como "**Jalouaca**" (l. 447,
448, 455, 468, 499, 507) — e lá o yanomami correspondente é **Ixarowëteri**. Duas
grafias entre livros, e nenhuma delas parecida com o yanomami. É a mesma pergunta
que abri no `DUVIDAS-CANTOS.md` (em `mi_trans_cantos`); agora com um livro a mais de evidência.

### 2e. "avós" × "avôs" (`TEXTO.tex:2435` contra seis outras)

No capítulo do Siikekeatawë os dois personagens são **irmãos** (l. 2393, 2453,
2459) — dois homens. A forma precisa para dois avôs é **"avôs"**, que aparece uma
vez (l. 2435); as outras seis dizem "avós" (l. 2370, 2419, 2469, 2472, 2477).
Uniformizar por "avôs" mexe em seis lugares e é decisão sua; uniformizar por
"avós" contraria a gramática mas é o uso corrente. Não mexi.

### 2f. Yoahiwë × Yoasiwë, de novo (`TEXTO.tex:2374, 2380-2383`)

O mesmo emaranhado do `mi_trans_terra`, aqui num parágrafo só: "Não era
**Yoawë**… **Yoasiwë** era o nome do irmão mais novo" (l. 2374) e "Aquele que
eles chamam **Yoahiwë**… Omawë e **Yoahiwë** se tornarão *napë*. Não foi Omawë…
Nem **Yoasiwë**" (l. 2380-2383). Três formas, aparentemente duas pessoas. Vai
junto com a pergunta do terra.

### 2g. Menores

- `TEXTO.tex:284` e `:291` — `{Resimaritawë}` e `{caçar em grupo}` estão entre
  chaves **sem comando nenhum**. Imprimem normal (a chave só agrupa), mas é
  resíduo: provavelmente perderam um `\textit`. Se eram termos, deviam estar em
  itálico como os outros.
- `TEXTO.tex:1690` × `:1706` — "o filho mais novo e **o cunhado**" pulam; sete
  linhas depois o pai fala "aos **dois filhos**".
- `TEXTO.tex:918` — a nota do par *waika*/*xamatari* é a mesma do
  `mi_trans_cantos:276`, mas aqui diz "ao **norte** e **oeste**" e lá "ao
  **Norte** e **Oeste**"; e aqui a barra leva `\,` e lá não.
- `TEXTO.tex:2160` — a nota sobre nomes próprios acrescenta "o que lhes causa
  constrangimento", que não está na mesma nota do `mi_trans_noite:178`.

---

## 3. Falsos alarmes — não "corrija"

- **`TEXTO.tex:909` — "Havia cinco espécies de animais".** Conferido: são as
  cinco que **sempre** foram animais — caititu (l. 905) mais cuxiú, inambu,
  cutia-vermelha e veado-roxo (l. 907) —, e o yanomami as lista nominalmente na
  l. 957 ("Poxe, wɨxa, hõrama, xĩhɨna, prẽari"). Fecha.
- **`\letra{A}{}história do céu` (l. 1639) e `\letra{O}{}grande` (l. 15)** — a
  capitular sem espaço; renderizei e sai com o respiro certo. Ver a seção 2e do
  `DUVIDAS-CANTOS.md` (em `mi_trans_cantos`) para a medição.
- **Capítulos que abrem em fala sem o travessão de abertura** (l. 1510, 2367) —
  é a convenção da casa: a capitular ocupa o lugar do travessão. As versões
  yanomami fazem igual.
- **Chaves desbalanceadas por linha** no `TEXTO.tex` — varri parágrafo a
  parágrafo: **todas fecham**. São itálicos e `\textls` que atravessam linhas, o
  que é legítimo. (No `mi_trans_cantos` a mesma varredura achou um caso real.)
- **ISBN e edição** — conferidos.
