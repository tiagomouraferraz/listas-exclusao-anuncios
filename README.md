# Listas de exclusão para contas de anúncio

Listas de canais do YouTube, sites e apps onde os anúncios não devem aparecer. Cada arquivo `.csv`
é uma lista, lida sozinha pelo upload programado de listas de exclusão do Google Ads.

- Os arquivos são gerados a partir de uma base mantida pela Como Anunciar Online. Não editar à mão:
  a próxima geração sobrescreve.
- Formato de cada linha: `Action,Placement URL,Type,Customer ID`. `Action` é `Add` para incluir o
  endereço na lista e `Remove` para tirá-lo: a leitura programada só acrescenta, então apagar a
  linha do arquivo não tira o endereço da lista. O `Customer ID` é o número da conta do Google Ads
  onde a lista fica (a conta de administrador da Como Anunciar Online), que o Google exige quando
  a lista é dessa conta.
- Não há dado de cliente nem credencial aqui: só endereços públicos e o número da conta, que
  sozinho não dá acesso a ela.
