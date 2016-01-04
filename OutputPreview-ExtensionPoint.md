# Descrição breve:

Este ponto de extensão pretende que cada extensão contribua para popular os resultados , bem como tem o intuito de ser definido o preview para cada resultado.

![](https://scontent-lhr3-1.xx.fbcdn.net/hphotos-xap1/v/t35.0-12/12405238_586432184843962_1678168242_o.jpg?oh=63a5d036a432013e6fcbd67f2c333d6d&oe=56797C56)
# Descrição detalhada:


Este ponto de extensão envolve duas secções fundamentais:
* [Output](../wiki/OutputPreview-ExtensionPoint#output) - envolve popular os resultados, os quais são representados por uma hierarquia (tree)
* [Preview](../wiki/OutputPreview-ExtensionPoint#preview) - corresponde ao que vai ser mostrado para cada objecto quando há double-clicking

## Output

Nesta secção estão associados os métodos:
* public void search(String text_Search, String text_SearchInCombo, String specificText_ComboSearchIn, String text_AdvancedCombo, ArrayList<String> buttonsSelected_AdvancedCombo);
* public Collection<Item> getParents();
* public Collection<Item> getChildren(String parent);


Assim que se carrega no botão de pesquisa (search), é invocada o método search, que fornece os respectivos dados preenchidos dos campos Search,search In e Search For.

O método getParents permitem popular os parent_items da hierarquia da árvore

O método getChildren permitem popular os children_items de dado pai na hierarquia da árvore

![](https://scontent.flis2-1.fna.fbcdn.net/hphotos-xta1/v/t35.0-12/12400163_585083748312139_236576419_o.jpg?oh=2aed4e29193c20670af6f215f6b2dbbb&oe=567691B7)


## Preview

Nesta secção está associado o método:
* public void doubleClick(Item e)

O método doubleClick permite que seja definido o que deve ser mostrado quando se dá o double-clicking de um item. (ex:abrir uma classe quando se carrega num item classe)

Atenção: Importante ver a interface Item, visto que quando é selecionado (e não double-clicking) o item, há um preview da pesquisa com texto sublinhado (daí ser obrigatório definir o atributo text_Preview e text_Highlighted)

![](https://scontent-lhr3-1.xx.fbcdn.net/hphotos-xap1/v/t35.0-12/12405238_586432184843962_1678168242_o.jpg?oh=63a5d036a432013e6fcbd67f2c333d6d&oe=56797C56)





#Brief description:

This extension point aims that each extension contributes with the results, as well as, intends to sets the preview for each result.

#Detailed Description:
This extension point involves two main sections:

Output - involves populating results, which are represented by a hierarchy (tree)
Preview - corresponds to what will be displayed for each object when there is double-clicking

##Output

In this section are associated the following methods:

public void search(String text_Search, String text_SearchInCombo, String specificText_ComboSearchIn, String text_AdvancedCombo, ArrayList buttonsSelected_AdvancedCombo);
public Collection getParents();
public Collection getChildren(String parent);
Assim que se carrega no botão de pesquisa (search), é invocada o método search, que fornece os respectivos dados preenchidos dos campos Search,search In e Search For.


#Preview
In this section are associated the following method:
   public void doubleClick(Item e)
	
This method allows to be defined what should be shown when double-clicking an item. (ex: open a class when double clicking in a class item)

Attention: It is important to see the Item interface, since one when selects an item (not double-clicking), there is a preview of the search with highlighted text (that is why the attribute text_Preview and text_Highlighted are mandatory)

