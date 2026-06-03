# Painel de Linhas Móveis · TIM — BRMobile

Painel web estático que exibe a base unificada de linhas móveis TIM da BRMobile
(telefone × ICCID × status × vigência × contrato).

Os dados são carregados **ao vivo** a partir de uma planilha Google Sheets publicada (CSV)
e atualizam **automaticamente** enquanto a página está aberta:

- re-busca a cada 2 minutos;
- re-busca imediata ao voltar o foco para a aba/janela.

## Arquivos

- `index.html` — a página. **Não contém dados embutidos**: todo o conteúdo vem da
  planilha publicada em tempo de execução (gerado a partir do arquivo-fonte local).

> Para que as alterações apareçam aqui, a planilha precisa estar *Publicada na web*
> com "Republicar automaticamente". O Google tem cache de ~5 min, então uma edição
> pode levar alguns minutos para refletir.
