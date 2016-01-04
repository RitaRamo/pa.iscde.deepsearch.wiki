# Descrição breve:

Este serviço tem como funcionalidade principal fornecer aos utilizadores os parâmetros que são utilizados na procura bem os resultados que irão resultar do evento de procura. Pretende fornecer também a informação de que ocorreu o evento de procura, permitindo assim aos utilizadores fazerem procuras próprias bem como executar diversos outros tipos de acções. De notar que visto ser apenas um serviço e não um ponto de extensão não irá permitir a criação de novos parâmetros nas Combos existentes, pelo que não irá permitir procuras personalizadas além das possíveis pelos elementos existentes. Um exemplo de utilização poderá ser o seguinte: [Exemplo](../../wiki/SearchEvent-Service#Exemplo).

# Descrição detalhada:

Este serviço envolve duas secções fundamentais:
- [SearchEvent] (../../wiki/SearchEvent-Service#SearchEvent) - corresponde ao fornecimento das informações requeridas pelos utilizadores
- [SearchEventListener] (../../wiki/SearchEvent-Service#SearchEventListener) - corresponde ao evento de procura quando é feito um click no botão "Search"

# SearchEvent

Nesta secção estão associados os seguintes métodos e pertence à interface ISearchEvent:
- public String[] getSearchInElements();
- public String[] getSearchSpecificElements();
- public boolean isAdvanced();
- public boolean isSearchSpecificDisposed();
- public String[] getSearchForElements();
- public String[] getSearchForAtributes();
- public isAtributesDisposed();
- public Map< String, LinkedList< Item > > getResults();
- public Collection< String > getResultParents();
- public void addListener(ISearchEventListener listener);
- public void removeListener(ISearchEventListener listener);

Exemplifica-se a seguir uma pesquisa em que toda a personalização excepto a informação que se pretende procurar é possível de ser extraída pelos métodos fornecidos

(img)

# SearchEventListener

Nesta secção estão associados os seguintes métodos e pertence à interface ISearchEvent:
- public void widgetSelected(String searched, String searchIn_element, String specific_element, String searchFor_element, Collection<String> search_atribute);

Devolve todos os parâmetros utilizados para fazer a procura:
- String searched: Texto pelo qual se pretende procurar
- String searchIn_element: Elemento da Combo SearchIn no qual se pretende procurar (eg. Dentro de uma Classe)
- String searchFor_element: Elemento da Combo SearchFor que a restringe pelo que se quer procurar (eg. Procurar por Métodos)
- ArrayList<String> search_atribute: Lista de Botões com restrições (essencialmente são modificadores) para procura

# Exemplo

```java

    private SearchEvent event = Activator.getInstance().geSearchEvent();

    String[] searchIn_combo_elements = event.getElements_SearchInCombo();

    event.addListener(new SearchEventListener() {

        @Override
        public void widgetSelected(String text_Search, String text_SearchInCombo, String specificText_SearchInCombo,
			String text_SearchForCombo, ArrayList<String> buttonsSelected_SearchForCombo) {
            //Do Something
        }

    });

    Map<String, LinkedList<Item>> results_map = event.getResults();
