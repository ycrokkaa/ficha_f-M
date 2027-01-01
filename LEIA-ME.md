# Ficha Feiticeiros & Maldições

Site estático (HTML + JS, sem build) com a ficha automatizada de **Feiticeiros & Maldições** (Livro de Regras v2.5.2).
É um site **separado** da ficha de Caçadores & Demônios: outro repositório, outro projeto Supabase e outras chaves no navegador (`fm-…`), então as fichas dos dois nunca se misturam.

## Arquivos
- `index.html`: o site inteiro.
- `data.js` e `data.json`: habilidades, talentos, aptidões, armas, itens especiais e encantamentos tirados do Livro de Regras.
- `img/`: figuras do Livro de Regras em webp, usadas na página inicial e na criação guiada.
- `config.js`: URL e chave **publicável** do Supabase deste site (projeto `xeatvmntaotcagehwljz`).
- `supabase.js`: supabase-js v2 (licença MIT em `supabase-LICENSE.txt`), incluída para não depender de CDN.
- `supabase.sql`: cria as tabelas `fichas` e `campanhas` com segurança por linha (RLS).

## Passo a passo (uns 15 minutos)

### 1. Netlify (o endereço do site)
1. Abra https://app.netlify.com/start e escolha **GitHub**.
2. Escolha o repositório **ycrokkaa/ficha_f-M**, branch **main**.
3. *Build command*: deixe **vazio**. *Publish directory*: deixe **vazio** (ou `.`).
4. Clique em **Deploy**. Anote o endereço (ex.: `https://ficha-feiticeiros.netlify.app`). Dá para trocar o nome em *Site configuration → Change site name*.

Todo push na `main` atualiza o site sozinho.

### 2. Supabase: banco
1. Abra https://supabase.com/dashboard/project/xeatvmntaotcagehwljz/sql/new
2. Cole todo o conteúdo de `supabase.sql` e clique em **Run**. Pode rodar de novo sem medo.

### 3. Google (login)
Você pode **reaproveitar o mesmo OAuth client** que já usa no site de Demon Slayer: um client aceita vários endereços.
1. Abra https://console.cloud.google.com/apis/credentials e clique no seu OAuth client (tipo *Web application*).
2. Em **Authorized JavaScript origins**, adicione o endereço do Netlify do passo 1.
3. Em **Authorized redirect URIs**, adicione exatamente: `https://xeatvmntaotcagehwljz.supabase.co/auth/v1/callback`
4. Salve e copie o **Client ID** e o **Client secret**.

### 4. Supabase: ligar o Google
1. Abra https://supabase.com/dashboard/project/xeatvmntaotcagehwljz/auth/providers
2. Em **Google**, ative, cole o Client ID e o Client secret e salve.
3. Abra https://supabase.com/dashboard/project/xeatvmntaotcagehwljz/auth/url-configuration
4. Em **Site URL**, coloque o endereço do Netlify. Em **Redirect URLs**, adicione o mesmo endereço.

Pronto. Sem os passos 2 a 4, o site funciona sem login e salva só no navegador.

**Nunca** coloque a *secret key* nem a *service_role* no `config.js` ou no GitHub. A chave publicável é pública por natureza; quem protege os dados é o RLS do passo 2.

## Campanhas e escudo do mestre
- Na aba **Campanhas**, quem cria a campanha vira o mestre e recebe um **link de convite** (`?campanha=…`).
- Quem abre o link entra com o Google e escolhe qual ficha entra.
- Só o mestre vê o **escudo**: vida, PE, Defesa, TRs, alma, exaustão e condições das fichas ao vivo (a cada 10 s), iniciativa com inimigos rápidos, calculadoras (bônus por ND, Desafiando a Morte, estabilizar nas Portas da Morte, Confronto de Domínios) e as regras rápidas.
- O mestre só **lê** as fichas. O banco garante isso (RLS), não só a tela.

## Como o salvamento funciona
- Salva sozinho 0,7 s depois de cada mudança, no navegador e no banco.
- Ao entrar pela primeira vez, as fichas que estavam no navegador vão para a conta.
- Em dois aparelhos, vale a versão editada por último. Excluir também sincroniza.
- Ao sair da conta, as fichas saem do navegador (continuam no banco).

## Condições
- Em **Ficha → Combate**, cada condição tem um **?** com o que faz, como causar (ações normais, armas, itens, habilidades e feitiços) e como sair, com páginas do livro. O mesmo conteúdo fica em **Guia → Condições**.
- Efeitos iguais não acumulam: a ficha usa só o mais severo (p. 317). Condições que trazem outras (Agarrado, Atordoado, Cego, Surpreso…) já aplicam as duas.

## Limites
- O plano Free do Supabase pausa o projeto depois de uma semana sem uso. Os dados não somem: entre no painel e clique em *Resume project*.
- Duas abas editando a mesma ficha ao mesmo tempo: a última a salvar vence.

## Regras que o livro não fecha (e o que a ficha faz)
Combine com o Narrador; tudo isso pode ser ajustado nos campos “outros”.
1. **PE com multiclasse:** o modificador entra uma vez, só se a **primeira** especialização for Especialista em Técnica, Controlador ou Suporte, usando o atributo-chave dela (p. 44).
2. **Atributo da técnica** (CD amaldiçoada e ataque amaldiçoado): o livro não amarra a um atributo. A ficha usa o atributo-chave da primeira especialização de técnica, ou o maior entre INT, SAB e PRE; dá para trocar.
3. **Habilidades com multiclasse:** efeitos que escalam com o nível usam o nível na especialização + metade dos outros (p. 47).
4. **Penalidade da alma:** aplicada em testes, ataques e perícias, não na Defesa.
5. **Assistente de equilíbrio:** o limite de ±(1 + nível) dados conta as trocas e a ação (Completa/Bônus); requisitos e condições ficam fora dessa conta.
6. **Grau do personagem:** a ficha sugere pelo nível (p. 45), mas quem decide é o Narrador.
7. **Corpo Amaldiçoado Mutante:** os núcleos não são automatizados. Sugestão: duplicar a ficha por núcleo.
8. **Restringido:** escolher a origem Restringido já trava a especialização em Restringido e troca a aba Técnica por **Estilo marcial** (fundamento, técnicas marciais, Arsenal Amaldiçoado e Dádivas do Céu). Somem da ficha: aba Invocações, Perfil amaldiçoado, aptidões, CD amaldiçoada, domínio, multiclasse e os treinos que pedem Nível de Aptidão (Barreiras, Compreensão, Controle de Energia, Domínios, Energia Reversa); um treino já marcado continua aparecendo. **Votos de restrição também ficam fora**, porque o livro os descreve como contratos feitos com energia amaldiçoada (p. 350); se a mesa permitir, é o ponto a reabrir. Técnicas passivas tiram 2 × nível da estamina máxima.
9. **Enciclopédia Maldita 2.5.2:** só as 20 fichas de invocação (Garuda, Rika em 5 graus, Dez Sombras e quimeras) estão no catálogo; as técnicas dela vêm prontas (itens 19 e 23). As fichas usam os valores do livro (usuário nível 1, treino +2); as perícias somam o seu treino atual. As outras técnicas continuam sendo montadas por você.
10. **Descanso curto:** a ficha devolve metade do PE; os dados de vida você rola e anota.
11. **Clã Kamo:** a ficha segue o livro (+1 PV a cada nível *subido*, então N−1). A planilha modelo soma N.
12. **Físico Controlado:** a ficha aplica o limite de +4 do livro; a planilha modelo não tem limite.
13. **Treinamentos:** os bônus de etapas diferentes somam (ex.: Compreensão dá +1 e depois +2 em Feitiçaria/Ocultismo, total +3). Só PV, PE/estamina, Defesa, Deslocamento, Iniciativa, Acrobacia, Feitiçaria, Ocultismo, Reflexos e Fortitude entram nas contas.
14. **Importar .xlsx (Modelo de Ficha 2.5):** sobrescreve a ficha aberta (dá para desfazer logo depois). PE da planilha é digitado à mão, então a ficha recalcula pelo livro. Habilidades de base da especialização não são duplicadas. Listas vazias na planilha não apagam as da ficha.
15. **Bônus passivos:** habilidades com bônus fixo (ex.: Atenção Infalível, Invocações Resistentes, Dádivas do Céu) somam sozinhas, com a fonte escrita ao lado do número. As que dependem de situação (ex.: Defesa só sem armadura) entram ligadas; cada uma tem “não somar agora”. Sentidos Aguçados soma só em Percepção. Invocações Móveis usa o nível de personagem. Controle Aprimorado não entra em ataques.
16. **Dez Sombras (versão da Enciclopédia):** PV = valor do livro + k × (nível − 1), com k pelo grau (Mahoraga não escala); Defesa = livro + (treino − 2).
17. **Botões de gasto:** “Usar” em feitiços/técnicas e “Invocar” nas invocações descontam PE (ou estamina) e recusam se não houver o bastante. “Invocar com Autonomia” soma +2 × grau.
18. **Importar técnica homebrew:** lê PDF (até 80 páginas por vez, escolha o intervalo), Word .docx, Excel .xlsx ou texto colado, procurando blocos “Feitiço de Nível N” + Conjuração/Alcance/Alvo/Duração. Documentos fora desse formato (tabelas, imagens, PDF escaneado) não são lidos: confira a prévia. Google Docs: baixe como .docx ou PDF. O leitor de PDF é o pdf.js (Apache-2.0, em `vendor/`).
19. **Dez Sombras em duas versões:** “Dez Sombras · Enciclopédia Maldita” (creditada no livro a Only e Brain Studio) e “Dez Sombras · Brain Studio” (PDF “Versão Definitiva”). Na do Brain Studio, PV e Defesa saem da fórmula do PDF com os atributos da sombra. Onde o PDF se contradiz (modificador de DES de Gama, Orochi, Abismo, Totalidade e Nue Orochi; PV do Agito), a ficha segue os atributos e cada sombra traz a divergência nas notas. Manifestações Incompletas não ocupam feitiço. Os treinos próprios do PDF (p. 35-36) não entram nas contas.
20. **Contagem do nível:** perícias, TRs, maestrias e atributos são um **mínimo** (talentos e itens podem dar mais). Bônus de atributo da origem: conta a coluna de bônus, ou o que passar de 72 no total (soma dos valores fixos). Os aumentos por nível têm painel próprio na Ficha: 2 pontos a cada 4 níveis de personagem (p. 46; em multiclasse vale o nível total), +1 no valor e no limite do Derivado (p. 32) e +2 em um físico a cada 6 níveis do Restringido (p. 33). Ficha antiga ou importada, que já tinha o aumento somado, marca “já somei”. Afinidade com Técnica soma todos os níveis 5/10/15/20 já alcançados, mesmo se o talento veio depois. Sombras e Rika não contam nas invocações do Controlador. Com as Dez Sombras (ou com a opção “Minha técnica tira o limite” marcada, para homebrew), o limite de quantidade do Controlador some e as sombras não pedem grau liberado; isso foi pedido pelo dono do site, pois nenhum dos dois textos traz a regra escrita. O limite de invocações ativas em campo (p. 90) continua. “Ignorar” desliga o aviso até o número mudar.
21. **Feitiços passivos:** reduzem o PE máximo em 2 × nível (p. 235).
22. **RD automática:** a ficha mostra a RD total por tipo de dano, somando habilidades, aptidões, talentos, escudo e ferramentas em uso. Fontes diferentes somam (p. 365); por isso Aura Excessiva soma com Aura Reforçada nos danos físicos. Habilidades que gastam PE ou estamina (Aura Excessiva, Casulo de Energia, Aura Impenetrável, Conjuração Defensiva, Surto de Adrenalina, Caçador de Feiticeiros, Revestimento de Domínio) só somam com “ativa” marcado; marcar não gasta PE. RD de escudo vale para danos físicos (p. 154). RD contra técnicas ou contra feiticeiros aparece separada do total. Fragilizado zera tudo. Na importação do .xlsx, a RD da planilha é tratada como total, e só o que passar da conta automática vira ajuste manual.
23. **Técnicas prontas da Enciclopédia:** as 20 técnicas do livro além das Dez Sombras (o estilo Renegado fica na aba do Restringido) e 4 Técnicas de Estilo para Sem Técnica. Os textos são resumidos, com página e crédito. Dá para marcar mais de uma técnica, e a lista mostra só o que o nível permite. Onde o livro se contradiz (custo, nível ou título), a ficha usa o padrão do nível e a “Nota:” no feitiço diz o que estava escrito. Custos em PV (Manipulação de Sangue) e bônus de Defesa que dependem de ativação ficam no texto, sem desconto automático. Dados gerados por `gen_dez.py` e depois `python3 gen_prontas.py <pasta do site> -`.
- **Criação guiada (Criar feiticeiro):** usa os três métodos da p. 18. Na compra por pontos, 9 devolve 1 ponto e 8 devolve 2, e 15 é o máximo antes dos bônus. Trocar de origem tira só o bônus que a própria criação lançou.
- **Inventário da criação:** segue a p. 130. Cada grau tem um número de vagas por custo, e uma vaga só aceita item do próprio custo. No 4º grau o uniforme é o comum; as modificações aparecem a partir do 3º. A conta vale só enquanto a criação está aberta, porque depois os itens são gastos em jogo.
- **Espaços:** itens especiais que não são acessórios ocupam meio espaço (p. 129), também no botão “Pegar” do inventário. Kits ocupam 1, porque o livro não diz outro valor.
- **Arma sem treino:** pega na criação, entra nos ataques sem o bônus de treinamento. Com fineza, usa Destreza se for maior.
- **Atributo da arma:** cada ataque escolhe o atributo e a ficha calcula bônus e dano. Força por padrão, Destreza a distância, com Fineza ou com arma marcial de Lutador (p. 49, 135 e 279). “Técnicas de Combate” (Especialista em Técnica: Inteligência ou Sabedoria; Controlador e Suporte: Presença ou Sabedoria) pede duas armas e vale só para elas. “Melhor” usa o maior permitido; “À mão” volta ao número digitado. Ataques antigos continuam à mão até o jogador mudar ou escolher a arma na habilidade.
