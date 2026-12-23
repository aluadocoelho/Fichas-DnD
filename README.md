# Ficha D&D 5e

**Abrir a ficha:** https://aluadocoelho.github.io/Fichas-DnD/

Ficha de personagem de D&D 5ª edição em uma página só (`index.html`), sem instalação e sem servidor.
Tudo fica salvo no navegador.

Foi feita a partir da ficha da Conservação da Caça e reaproveita a base dela:

- vários personagens em bolinhas no topo;
- lixeira por 7 dias;
- salvamento automático e proteção contra duas abas abertas;
- Desfazer;
- caderno flutuante com o diário do jogador e o registro automático da ficha (PV, rolagens, itens, magias), exportável em PDF com capa;
- foto;
- link de compartilhar e JSON;
- tema claro e escuro;
- mochilas flutuantes;
- mesa de dados do RollDDie.

## O que a ficha calcula sozinha

- Modificadores dos atributos e bônus de proficiência pelo nível.
- Salvaguardas e perícias: proficiência e especialização, com um campo de bônus extra.
- Percepção passiva, iniciativa, CD e ataque de magia.
- Ataques: bônus para acertar e dano, com o modificador do atributo.
- Pontos de vida:
  - o dano gasta primeiro os temporários;
  - ao chegar a 0 PV, começam os testes contra a morte;
  - dano maciço mata na hora.
- Descanso curto: gasta dados de vida, cada um rola o dado + Constituição.
- Descanso longo: PV ao máximo, recupera metade dos dados de vida e todos os espaços de magia.
- Carga: Força × 7,5 kg. Os recipientes (mochila, bolsa, aljava...) mostram quanto cabe neles.

Tocar num total (teste, salvaguarda, perícia, ataque, dano) abre a mesa de dados com a conta pronta.

## Guardar e trazer personagens

A ficha abre em branco. Para levar um personagem de um aparelho para outro:

- **PDF:** a ficha exportada traz os dados dentro dela, e o botão **Importar** lê de volta. Não leva a foto nem o registro automático.
- **JSON:** leva tudo, inclusive a foto.
- **Link de compartilhar:** abre a ficha em outro navegador.

O **Importar** também lê o PDF oficial preenchível de D&D 5e, em português ou em inglês.

Para deixar um personagem pronto no site, coloque o JSON em `personagens/nome.json` e abra `index.html#nome`.

Os dados ficam com as chaves `dndSheet`, `dndChars`, `dndChar:<id>` e `dndTrash:<id>`. Assim, não se misturam com a ficha da Conservação no mesmo navegador.

## Licenciamento dos dados de referência

O catálogo de equipamentos, armas, armaduras, classes e raças inclui dados factuais do **System Reference Document 5.1 (SRD 5.1)**, da Wizards of the Coast LLC, licenciado sob **Creative Commons Attribution 4.0 International (CC-BY 4.0)** (`f: 'SRD'`). Itens exclusivos do Livro do Jogador (`f: 'LJ'`) contêm apenas nomes, números e resumos curtos próprios para referência na mesa.

O mesmo vale para o que vem do **Caldeirão de Tasha para Tudo** (`f: 'TCE'`: subclasses, magias, talentos e infusões de artífice), do **Guia de Xanathar para Todas as Coisas** (`f: 'XGE'`: subclasses, magias e talentos raciais) e para as raças de outros livros (`book: 1` em `RACE_DATA`, na versão clássica): só nomes, números e resumos com palavras próprias. Os livros não fazem parte deste repositório.

Os metadados factuais das magias em `dados/livro.js` (nome, nível, escola, tempo de conjuração, alcance em metros, componentes V/S/M, duração, ritual, concentração e classes) foram conferidos a partir de [`avribacki.gitlab.io/magias5e`](https://avribacki.gitlab.io/magias5e/) e cruzados com o **SRD 5.1** / **Livro do Jogador (2014)** para corrigir pequenas divergências da fonte (como nível/escola/ritual de *Falar com Plantas*, ritual de *Arma Espiritual*, alcances de *Sono*, *Flecha Ácida de Melf*, *Barreira de Lâminas* e *Bruxaria*, componentes de *Ilusão Menor* e *Semiplano*, escola de *Muralha de Pedra* e listas de classe), sem reprodução do texto integral das descrições do livro.
