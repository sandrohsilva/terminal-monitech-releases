# MoniTech Terminal — Notas de versão

## Versão 1.0.0 — Lançamento inicial

_Dezembro de 2026 · Windows 10 e 11 (64 bits) · Distribuição gratuita_

© 2026 Sandro Herculino da Silva / iATech

Primeira versão pública do MoniTech Terminal: um painel de acompanhamento contínuo do avanço científico e tecnológico, inspirado nos terminais usados no mercado financeiro, mas dedicado a ciência e tecnologia.

### O que vem nesta versão

**Acompanhamento por temas**

- 54 temas prontos, chamados de tickers (códigos curtos como `LLM`, `CPQ`, `MED`), em ciência, tecnologia e inteligência artificial.
- Grupo **IA** (ou **AI**): reúne os 11 temas de inteligência artificial e filtra as notícias com um único comando.

**Notícias e sinais**

- Mais de 130 fontes públicas: revistas científicas, repositórios de pré-publicações, agências governamentais e de pesquisa, imprensa científica e de tecnologia, e blogs oficiais de projetos e empresas.
- Atualização automática a cada 2 minutos enquanto o app está aberto.
- Ao abrir, as notícias da sessão anterior aparecem na hora, enquanto as novas são carregadas.
- Destaque automático de **alto impacto**: o mesmo assunto publicado por 2 ou mais fontes diferentes.
- Etiquetas de evento: descoberta, estudo, pré-publicação, ensaio clínico, aprovação, lançamento, vulnerabilidade, financiamento e regulação.
- Faixa de manchetes em rolagem logo abaixo da linha de comando.
- Leitor de notícias embutido, com opção de abrir no navegador.

**Funções do terminal**

| Função | O que mostra |
| :--- | :--- |
| `TOP` | Principais notícias, com filtros (Todas, Global, Radar, Alto impacto) e busca |
| `CN` | Notícias de um tema específico |
| `GP` | Gráfico de atividade: quantas publicações científicas o tema teve por ano, com comparação entre temas |
| `DES` | Ficha do tema: descrição, termos acompanhados e fontes prioritárias |
| `HEAT` | Mapa de calor: quais temas estão mais ativos agora |
| `MON` | Lista de todos os temas e fontes acompanhados |

**Organização da tela**

- Até 4 painéis lado a lado (layouts 2×2, Foco e 3 colunas), com divisórias ajustáveis.
- Painéis podem ser destacados em janelas próprias, por exemplo num segundo monitor.
- Grupos de cor (A e B) para ligar painéis ao mesmo tema.
- Áreas de trabalho salvas com nome e atalhos prontos (F1 e F2).
- Tema clássico (fundo preto e âmbar).

**Idiomas**

- Interface em português, inglês, espanhol, francês, italiano e alemão.
- O idioma do Windows é detectado na instalação; se não for um desses, o app abre em inglês.
- O idioma pode ser trocado a qualquer momento (comando `LANG` ou tela **Sobre**).
- As notícias aparecem no idioma original de cada fonte, a maioria em inglês.

**Abertura, termos e privacidade**

- Tela de abertura com a logo enquanto o terminal carrega.
- Termos de uso apresentados no primeiro uso; depois, acessíveis pelo ícone ⓘ ou pelo comando `ABOUT`.
- Sem cadastro, sem login e sem coleta de dados de uso. Preferências e áreas de trabalho ficam salvas apenas no computador do usuário.
- O app acessa a internet somente para buscar as notícias nas fontes e os dados de publicações científicas (OpenAlex).

### Requisitos

- Windows 10 ou 11, 64 bits.
- Conexão com a internet (sem conexão, o app mostra as últimas notícias guardadas).

### Limitações conhecidas

- **Filtro "Global"**: por enquanto mostra o mesmo que "Todas", porque todas as fontes do catálogo são internacionais.
- **Filtro "Radar"**: considera todos os temas do catálogo. Ainda não é possível escolher os seus próprios temas de interesse.
- **Gráfico de atividade (`GP`)**:
  - mostra só anos completos;
  - o ano em andamento aparece à parte, como parcial;
  - os períodos de 1D a 1Y mostram os mesmos últimos 3 anos (5Y e 10Y ampliam a janela).
- **Atualizações**: não há atualização automática do app. Novas versões precisam ser baixadas e instaladas.
- **Outros sistemas**: esta versão é distribuída apenas para Windows.

### Termos

O MoniTech Terminal é gratuito e fornecido "no estado em que se encontra", sem garantias. As notícias pertencem às suas fontes, e algumas delas podem exigir assinatura ou pagamento para leitura completa. O texto completo está na tela **Sobre · Termos de uso** do aplicativo.
