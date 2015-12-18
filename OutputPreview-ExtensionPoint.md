# Descrição breve:

Este ponto de extensão pretende que cada extensão contribua para popular os resultados , bem como tem tem o intuito de ser definido o preview para cada resultado.

[Img]

# Descrição detalhada:


Este ponto de extensão envolve duas secções fundamentais:
* output - envolve popular os resultados, os quais são representados por uma hierarquia (tree)
* preview- corresponde ao que vai ser mostrado para cada objecto quando selecionado e double-clicking

## Output

Nesta secção estão associados os métodos:
* public void searchForScanner(String text_Search, String text_SearchInCombo, String specificText_ComboSearchIn, String text_AdvancedCombo, ArrayList<String> buttonsSelected_AdvancedCombo);
* public Collection<Item> getParents();
* public Collection<Item> getChildren(String parent);


Assim que se carrega no botão de pesquisa (search), é invocada o método search, que fornece os respectivos dados preenchidos dos campos Search,search In e Search For.

O método getParents permitem popular os parent_items da hierarquia da árvore

O método getChildren permitem popular os children_items de dado pai na hierarquia da árvore

## Preview

Nesta secção está associado o método:
* public void doubleClick(Item e)

O método doubleClick permite que seja definido o que deve ser mostrado quando se dá o double-clicking de um item.

Atenção: Importante ver a interface Item, visto que quando é selecionado (e não double-clicking) o item, há um preview da pesquisa com texto sublinhado (daí ser obrigatório definir o atributo text_Preview e text_Highlighted)
